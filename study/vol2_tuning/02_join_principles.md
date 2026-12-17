# [2권 2장] 조인 원리와 활용

> **SQLP 중요도:** `★★★★★` *(필기·실기 최빈출 2순위)* | **DBA 실무 중요도:** `★★★★★` | **난이도:** `★★★★☆`  
> **관련 문서:** [bookindex.md](file:///C:/db/bookindex.md) · [start.md](file:///C:/db/start.md)

---

## 1. 3대 조인 메커니즘 완벽 비교

| 구분 | **Nested Loops (NL) 조인** | **Sort Merge (SM) 조인** | **Hash 조인** |
| :--- | :--- | :--- | :--- |
| **핵심 원리** | 중첩 `for`문과 동일. Outer 1건 읽을 때마다 Inner 인덱스를 탐색해 Random 액세스 | 양쪽 테이블을 조인 키로 **정렬(PGA)**한 뒤 병합(Merge) 스캔 | 작은 쪽(Build Input)으로 **해시 테이블(PGA)** 생성 후 큰 쪽(Probe Input)을 스캔하며 해시 탐색 |
| **인덱스 의존성** | **매우 높음** (Inner 조인 컬럼 인덱스 필수) | **없음** (정렬 후 메모리 스캔) | **없음** (인덱스 없이도 대용량 초고속) |
| **조인 조건 제약** | 모든 조건 (`=`, `>`, `<`, `BETWEEN` 가능) | 모든 조건 (`=`, `>`, `<`, `BETWEEN` 가능) | **등치(`=`) 조인 조건만 가능!** |
| **부분범위처리** | **가능 (최고 강점!)** | 불가 (양쪽 정렬 완료 후 출력 시작) | 제한적 (Build 완료 후 Probe 단계부터 부분 출력 가능) |
| **최적 사용처** | **소량 데이터, OLTP, Top-N 페이징** | 대량 데이터 + **비등치(`BETWEEN`, `>`) 조인** 또는 이미 정렬된 데이터 | **대량 데이터 등치(`=`) 조인, 배치/DW/통계** |
| **주요 힌트** | `USE_NL(inner)` | `USE_MERGE(inner)` | `USE_HASH(inner)` + `SWAP_JOIN_INPUTS` |

---

## 2. Nested Loops (NL) 조인 심화

### 2.1 동작 메커니즘과 성능 공식
```sql
SELECT /*+ LEADING(E D) USE_NL(D) INDEX(E IDX_EMP_HIREDATE) INDEX(D PK_DEPT) */
       E.EMP_NAME, D.DEPT_NAME
  FROM EMP E, DEPT D
 WHERE E.DEPT_NO = D.DEPT_NO
   AND E.HIREDATE >= '20270101';
```
- **Driving(Outer) 테이블(`E`):** 조건절로 결과 건수가 **적게 추려지는 쪽**을 먼저 읽어야 한다.
- **Driven(Inner) 테이블(`D`):** Outer 결과 건수만큼 반복 탐색(`Starts = Outer 건수`)되므로, **조인 컬럼(`D.DEPT_NO`)에 반드시 효율적인 인덱스**가 있어야 한다!
- **NL 조인이 느려지는 3대 원인:**
  1. Outer 결과 건수가 너무 많음 (예: 10만 건 → Inner Random 액세스 수십만 번 폭발!)
  2. Inner 조인 컬럼에 인덱스가 없거나 비효율적임 (Full Scan이 Outer 건수만큼 반복 → 시스템 마비!)
  3. 조인 후 필터 조건 때문에 Inner 테이블 Random 액세스 후 대부분 버려짐 → **Inner 인덱스에 필터 컬럼 추가!**

### 2.2 NL 조인 Prefetch & 배치 I/O (11g+)
- 실행계획에 `NESTED LOOPS`가 두 번 중첩되어 보일 때: 오라클이 Inner 인덱스 탐색 후 테이블 Random 액세스 시 디스크 I/O를 줄이기 위해 **배치 I/O(Batch I/O)**를 적용한 것.
- **★ 주의 함정:** `NLJ_BATCHING`이 발동하면 **정렬 순서가 미세하게 바뀔 수 있다!** `ORDER BY`를 생략하는 부분범위 쿼리에서 순서 보장이 절대적이라면 `ORDER BY`를 명시하거나 `NO_NLJ_BATCHING`을 고려해야 한다.

---

## 3. Sort Merge 조인 심화

- **2단계 수행:**
  1. **Sort 단계:** 양쪽 집합을 각각 읽어 **PGA의 Sort Area**에 조인 컬럼 기준으로 정렬 (메모리 초과 시 Temp 디스크 사용).
  2. **Merge 단계:** 정렬된 두 집합을 위에서 아래로 스캔하며 매칭.
- **왜 Hash 조인이 있는데도 Sort Merge 조인을 쓰는가?**
  - **비등치 조인(`BETWEEN`, `>`, `<`, `LIKE`)**에서는 Hash 조인을 쓸 수 없다! 대용량 비등치 조인의 유일한 구원투수.
  - PGA 메모리(Private)에서 수행되므로 **SGA 버퍼 캐시 Latch 경합이 없다.**
  - 한쪽(First Table)이 이미 조인 키로 정렬된 인덱스를 타면 그쪽 정렬을 생략할 수 있다.

---

## 4. Hash 조인 심화 (SQLP 단골 핵심!)

### 4.1 동작 원리
1. **Build 단계:** 두 테이블 중 **결과 집합 크기가 작은 쪽(Build Input)**을 읽어 조인 키에 해시 함수를 적용해 **PGA의 Hash Area에 해시 테이블 생성** (PGA에 다 들어가야 최강 성능! 넘치면 Temp 디스크에 분할 저장 → Grace Hash Join으로 느려짐).
2. **Probe 단계:** **큰 쪽(Probe Input)**을 읽어 해시 함수로 해시 테이블을 즉시 탐색해 조인 성공 건을 출력.

### 4.2 Build Input 제어 힌트 (★ SQLP 실기 필수!)
```sql
-- 기본: LEADING(A B) USE_HASH(B) → 앞에 온 A가 Build Input, B가 Probe Input
SELECT /*+ LEADING(A B) USE_HASH(B) */ ...

-- 만약 조인 순서는 A → B인데, B가 더 작아서 B를 Build Input으로 바꾸고 싶다면?
SELECT /*+ LEADING(A B) USE_HASH(B) SWAP_JOIN_INPUTS(B) */ ...

-- 반대로 B가 절대 Build Input이 되지 못하게(Probe로 고정) 막고 싶다면?
SELECT /*+ LEADING(A B) USE_HASH(B) NO_SWAP_JOIN_INPUTS(B) */ ...
```
- **핵심 체크:** 실행계획에서 `HASH JOIN` 바로 아래 **위쪽(첫 번째 자식)이 Build Input**, **아래쪽(두 번째 자식)이 Probe Input**이다!

### 4.3 Hash 조인의 치명적 약점
- 조인 키에 **중복 값이 극도로 많으면(Hash Collision)** 해시 버킷의 연결 리스트가 길어져 성능이 급격히 떨어진다.
- **OLTP에서 수행 빈도가 매우 높은 쿼리에 남용 금지:** Hash Area(PGA)는 쿼리 끝날 때 즉시 해제되므로, 수백 세션이 동시에 큰 해시 테이블을 만들면 **서버 메모리 고갈 및 CPU 폭주**를 유발한다.

---

## 5. 조인 순서 · Outer 조인 · 스칼라 서브쿼리

### 5.1 Outer 조인 주의사항
- `A LEFT OUTER JOIN B`에서 **NL 조인**을 쓸 때는 반드시 **Outer(기준) 테이블인 `A`가 Driving(선행) 테이블**이어야 한다 (`B`를 먼저 읽을 수 없음).
- 반면 **Hash Outer 조인(Right Outer Hash Join, 10g+)**에서는 **`B`가 더 작다면 `B`를 Build Input으로 먼저 올리고 `A`를 Probe로 읽는 `HASH JOIN RIGHT OUTER`**가 가능하다! (`SWAP_JOIN_INPUTS(B)`)

### 5.2 스칼라 서브쿼리 (Scalar Subquery)
- `SELECT` 절에 1행 1컬럼만 반환하는 서브쿼리. 내부적으로 **메인 쿼리 → 서브쿼리 방향의 `LEFT OUTER NL 조인`**처럼 동작하되, **입력값 → 출력값을 메모리(캐시)에 저장하는 캐싱 효과**가 있다!
- **언제 유리한가?** 입력값의 종류(Distinct Value)가 적고(예: 코드, 부서, 등급) 캐시 히트율이 높을 때.
- **언제 불리한가?** 입력값 종류가 수십만 개(예: 주문번호, 고객ID)여서 캐시 미스가 계속 날 때 → **일반 `LEFT OUTER JOIN` (특히 대량이면 Hash Outer Join)으로 변환**해야 한다!
- **1개 이상의 컬럼을 가져와야 할 때 안티패턴:** 같은 테이블을 스칼라 서브쿼리로 3번 반복 호출 → 테이블 조인을 3배 낭비! **해법:** 일반 Outer Join으로 전환하거나, 부득이 캐싱이 필요하면 문자열 결합(`COL1 || '|' || COL2`) 후 바깥에서 `SUBSTR` 분리.

---

## 6. SQLP 단골 출제 포인트 & 함정
1. **Hash 조인은 조인 조건에 `BETWEEN`이나 `>` 조건이 포함되어도 사용할 수 있다? → (X)**  
   Hash 조인은 **등치(`=`) 조인 조건**이 최소 1개 이상 있어야 사용할 수 있다.
2. **Outer 조인(`A LEFT OUTER JOIN B`)은 어떤 조인 방식을 쓰든 절대 `B`를 먼저 읽을 수 없다? → (X)**  
   NL 조인은 `A`가 반드시 먼저지만, **Hash 조인에서는 `HASH JOIN RIGHT OUTER`(`SWAP_JOIN_INPUTS`)를 통해 `B`를 Build Input으로 먼저 읽을 수 있다!**
3. **NL 조인에서 `USE_NL(A B)` 힌트는 `A`가 Driving, `B`가 Driven 테이블임을 보장한다? → (X)**  
   `USE_NL`은 조인 **방식**만 지정할 뿐 조인 **순서**를 고정하지 않는다! 순서를 고정하려면 반드시 **`LEADING(A B)`** (또는 `ORDERED`)를 함께 써야 한다.

---

## 7. 자가 점검 미니 퀴즈

1. **(객관식)** 대용량 테이블 `SALES(5,000만 건)`와 소량 테이블 `STORE(200건)`를 `STORE_ID = STORE_ID`로 전체 집계 조인한다. 가장 적절한 조인 전략과 힌트는?
   - ① `/*+ LEADING(SALES STORE) USE_NL(STORE) */`
   - ② `/*+ LEADING(STORE SALES) USE_HASH(SALES) */`
   - ③ `/*+ LEADING(SALES STORE) USE_HASH(STORE) NO_SWAP_JOIN_INPUTS(STORE) */`
   - ④ `/*+ LEADING(SALES STORE) USE_MERGE(STORE) */`
2. **(OX)** 스칼라 서브쿼리는 메인 쿼리 1건당 1번씩 무조건 서브쿼리 테이블을 액세스하므로, 항상 일반 NL 조인보다 성능이 나쁘다.

<details>
<summary>정답 및 해설 보기</summary>

1. **②** — 전체 집계 대용량 등치 조인이므로 **Hash 조인**이 최적이며, 작은 테이블인 `STORE(200건)`를 **Build Input**으로 먼저 올려 메모리를 최소화해야 한다. (③은 5,000만 건인 `SALES`를 Build Input으로 강제해 PGA/Temp 대참사 유발!)
2. **X** — 스칼라 서브쿼리는 **입력값-출력값 캐싱**을 수행하므로, 조인 키의 값 종류(NDV)가 적으면 오히려 일반 NL 조인보다 I/O를 크게 줄일 수 있다.

</details>
