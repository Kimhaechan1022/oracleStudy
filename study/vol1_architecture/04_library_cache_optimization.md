# [1권 4장] 라이브러리 캐시 최적화 원리

> **SQLP 중요도:** `★★★★☆` | **DBA 실무 중요도:** `★★★★☆` | **난이도:** `★★★☆☆`  
> **관련 문서:** [bookindex.md](file:///C:/db/bookindex.md) · [start.md](file:///C:/db/start.md)

---

## 1. SQL 처리 과정과 Soft Parsing vs Hard Parsing

SQL은 컴파일 언어처럼 미리 컴파일되어 저장되지 않고, 실행 시점에 파싱과 최적화를 거치는 **인터프리터 성격**을 띤다. 그래서 이미 만든 실행계획을 **라이브러리 캐시(Shared Pool 내부)**에 캐싱해 두고 재사용하는 것이 생명이다.

```text
[SQL 입력]
  ├─ 1. Syntax Check (문법 검사)
  ├─ 2. Semantic Check (객체 존재 여부, 권한 검사)
  ├─ 3. Shared Pool(Library Cache) 해시 탐색
  │     ├─ [찾음] ──> Soft Parsing (기존 실행계획 즉시 재사용!)
  │     └─ [없음] ──> Hard Parsing (옵티마이저 최적화 + Row-Source 생성 + Shared Pool 적재)
  └─ 4. Execute & Fetch
```

- **Hard Parsing이 치명적인 이유:**
  - 옵티마이저가 수십~수천 가지 실행계획 후보의 비용을 계산하느라 **CPU 사용량이 폭증**한다.
  - Shared Pool에 새 커서를 올리고 오래된 커서를 밀어내는 과정에서 **`shared pool latch` / `library cache latch`** 경합이 발생해 **전체 DB가 멈춘 것처럼 느려진다.**

---

## 2. 커서 공유(Cursor Sharing)와 바인드 변수

### 2.1 라이브러리 캐시가 "같은 SQL"로 인식하는 조건
- 오라클은 SQL 문자열 자체를 해시 변환하여 라이브러리 캐시를 찾는다.
- 따라서 **공백 1칸, 대소문자, 주석, 리터럴 값(`WHERE ID = 1` vs `WHERE ID = 2`)**이 조금이라도 다르면 **전혀 다른 SQL로 취급해 매번 하드파싱**한다.
- 심지어 SQL 문장은 완전히 같아도 **실행하는 스키마(Owner), 옵티마이저 파라미터, 바인드 변수 길이/타입**이 다르면 Parent Cursor는 공유하되 별도의 **Child Cursor**가 생성된다.

### 2.2 바인드 변수 (Bind Variable)의 중요성
```sql
-- [나쁜 예: Literal SQL] → 호출할 때마다 하드파싱 발생!
SELECT * FROM MEMBER WHERE MEM_ID = 'USER001';
SELECT * FROM MEMBER WHERE MEM_ID = 'USER002';

-- [좋은 예: Bind Variable] → 최초 1회만 하드파싱, 이후 모두 소프트파싱!
SELECT * FROM MEMBER WHERE MEM_ID = :MEM_ID;
```

### 2.3 바인드 변수의 부작용 (Bind Variable Peeking)과 해법
- **문제 상황:** `STATUS` 컬럼에 `'COMPLETE'`가 99.9%(100만 건), `'READY'`가 0.1%(100건) 있는 편향(Skew) 분포 테이블에서 `WHERE STATUS = :ST`를 실행할 때:
  - 오라클은 최초 하드파싱 시 첫 번째로 들어온 바인드 값(`'READY'`)을 슬쩍 엿보고(**Bind Variable Peeking**) 인덱스 스캔 실행계획을 만들어 캐싱한다.
  - 바로 다음에 `'COMPLETE'`(100만 건)가 들어와도 **이미 캐싱된 인덱스 스캔 계획을 그대로 재사용**해 대참사가 발생한다! (반대로 `'COMPLETE'`가 먼저 들어오면 `'READY'`도 Full Scan을 타게 됨)
- **해법 4가지:**
  1. **리터럴 SQL 사용:** OLTP가 아닌 배치/DW이거나, 값의 종류가 극소수(2~3개)이고 실행 빈도가 낮다면 아예 리터럴로 분기.
  2. **`UNION ALL` 분기 처리 (실무/SQLP 단골 기법):**
     ```sql
     SELECT /*+ INDEX(A IDX_STATUS) */ * FROM ORDERS A WHERE :ST = 'READY'    AND A.STATUS = 'READY'
     UNION ALL
     SELECT /*+ FULL(A) */             * FROM ORDERS A WHERE :ST = 'COMPLETE' AND A.STATUS = 'COMPLETE';
     ```
     → 필터 조건(`:ST = ...`)이 거짓인 분기는 실행조차 되지 않아(`FILTER` 단락 평가) 값에 따라 최적 실행계획을 분리할 수 있다!
  3. **적응형 커서 공유 (ACS, Adaptive Cursor Sharing, 11g+):** 실행 통계가 크게 다르면 오라클이 자동으로 Child Cursor를 추가 생성.
  4. **파티셔닝 / 조건 분리:** 업무적으로 대량 상태와 소량 상태를 분리 설계.

---

## 3. 커서 캐싱 (Soft Parsing조차 줄이는 기법)

1. **세션 커서 캐싱 (`SESSION_CACHED_CURSORS`):**
   - 한 세션 내에서 같은 SQL이 반복(기본 3회 이상) 수행되면, 커서를 닫더라도 라이브러리 캐시 위치 포인터를 **세션의 PGA에 캐싱**해 두어 해시 탐색과 `library cache latch` 획득을 줄인다(**Softer Soft Parse**).
2. **애플리케이션 커서 캐싱 (Java/Spring `PreparedStatement` 재사용):**
   - 클라이언트(WAS)가 커서를 닫지 않고 `PreparedStatement`를 유지한 채 바인드 값만 바꿔 반복 `Execute`하면 **Parse Call 자체를 0번으로 줄일 수 있다!** (예: `Parse = 1, Execute = 10000`)

---

## 4. Static SQL vs Dynamic SQL (SI 실무 핵심)

MyBatis의 `<if test="...">` 남용은 대표적인 **Dynamic SQL**이다. 조건 조합이 10개만 되어도 경우의 수($2^{10} = 1,024$개)만큼 서로 다른 SQL이 라이브러리 캐시에 쌓인다.

### Static SQL로 통합하는 실무 기법과 주의점
- **`LIKE` / `NVL` / `DECODE`를 이용한 조건 통합:**
  - `WHERE CUST_NAME LIKE :NAME || '%'` (단, `:NAME`이 NULL이면 인덱스 풀스캔 위험 → 변별력 높은 필수 조건이 선두 컬럼일 때만 유효)
  - `WHERE DEPT_CD = NVL(:DEPT_CD, DEPT_CD)` → 오라클이 **OR-Expansion(Concatenation)**으로 자동 분기해주므로, `:DEPT_CD`가 들어오면 인덱스, NULL이면 Full Scan을 타도록 최적화 가능! (단, `DEPT_CD` 컬럼이 `NOT NULL`이어야 함!)
- **Dynamic SQL을 써야 하는 경우:**
  - 선택 조건 조합이 많고, 각 조건별로 타야 할 인덱스가 완전히 다를 때 (예: 고객명 검색 vs 주문번호 검색 vs 기간 검색). 이때도 **값 부분은 반드시 바인드 변수(`#{}`, `?`)를 사용**해야 한다 (`${}` 절대 금지!).

---

## 5. SQLP 단골 출제 포인트 & 함정
1. **바인드 변수를 사용하면 모든 상황에서 항상 리터럴보다 성능이 우수하다? → (X)**  
   데이터 분포가 극도로 편향(Skew)되어 있고, 값에 따라 실행계획(Index vs Full Scan)이 달라져야 하는 저빈도/배치 쿼리에서는 바인드 변수 피킹 부작용으로 성능이 크게 저하될 수 있다.
2. **세션 커서 캐싱을 활성화하면 하드파싱이 발생하지 않는다? → (X)**  
   세션 커서 캐싱은 **소프트파싱 시 라이브러리 캐시 탐색 부하**를 줄여주는 것이지, 최초 하드파싱을 없애는 기능이 아니다.
3. **`WHERE COL = NVL(:B1, COL)` 패턴은 `COL`에 `NULL` 값이 존재할 때 결과 오류가 발생한다? → (O)**  
   `NULL = NULL`은 `FALSE(UNKNOWN)`이므로, `:B1`이 NULL일 때 `COL`이 NULL인 행이 결과에서 누락된다! (`NOT NULL` 컬럼에서만 안전하게 사용 가능)

---

## 6. 자가 점검 미니 퀴즈

1. **(객관식)** 다음 중 애플리케이션에서 동일한 SQL을 10,000번 반복 수행할 때 Parse Call을 1번으로 줄일 수 있는 가장 효과적인 방법은?
   - ① 리터럴 SQL 사용
   - ② 루프 안에서 매번 `PreparedStatement`를 새로 생성하고 닫기
   - ③ 루프 밖에서 `PreparedStatement`를 한 번 생성해 바인드 값만 바꿔 재사용 (애플리케이션 커서 캐싱)
   - ④ `EXPLAIN PLAN` 사전 실행
2. **(OX)** 두 SQL의 텍스트가 완전히 동일하고 바인드 변수를 사용했더라도, 실행하는 스키마나 옵티마이저 모드 설정이 다르면 별도의 Child Cursor가 생성된다.
3. **(단답)** 편향된 데이터 분포에서 바인드 변수 최초 실행 값에 의해 실행계획이 고정되어 버리는 현상을 무엇이라 하는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **③** — 애플리케이션 커서 캐싱을 적용하면 Parse Call 자체를 생략하고 Execute만 반복할 수 있다.
2. **O** — 실행 환경이나 참조 객체가 다르면 Parent Cursor 아래에 Child Cursor가 추가된다.
3. **바인드 변수 피킹 (Bind Variable Peeking)**

</details>
