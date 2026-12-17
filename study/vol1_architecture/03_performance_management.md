# [1권 3장] 오라클 성능 관리

> **SQLP 중요도:** `★★★☆☆` | **DBA 실무 중요도:** `★★★★★` | **난이도:** `★★★☆☆`  
> **관련 문서:** [bookindex.md](file:///C:/db/bookindex.md) · [start.md](file:///C:/db/start.md)

---

## 1. 왜 성능 측정 도구가 중요한가?

튜닝의 기본은 **"감(추측)으로 고치지 않고, 실측 지표로 병목을 확인한다"**는 것이다.
SQLP 시험에서는 실제 SQL의 **실행계획(Execution Plan)**과 **SQL 트레이스(TKPROF)**, **`DBMS_XPLAN` 출력 결과**를 제시하고 이를 해석해 문제점을 찾아내는 문항이 필기와 실기 모두에 출제된다.

---

## 2. 4대 SQL 분석 도구 비교

| 도구 | 실제 실행 여부 | 장점 | 한계 / 주의사항 |
| :--- | :---: | :--- | :--- |
| **`EXPLAIN PLAN`** | X (예상만) | 쿼리를 돌리지 않고 즉시 예상 계획 확인 | 바인드 변수 피킹/실제 데이터 타입 미반영 → **실제 실행계획과 다를 수 있음!** |
| **`AutoTrace`** | 옵션에 따라 O/X | `SET AUTOTRACE ON`으로 계획 + 주요 통계(`consistent gets`, `physical reads`) 간편 확인 | 실행계획 자체는 `EXPLAIN PLAN` 기반일 수 있고, 오퍼레이션별 I/O 분해 불가 |
| **`SQL Trace` + `TKPROF`** | **O (실제 실행)** | Parse/Execute/Fetch별 CPU·Elapsed·Disk·Query·Current·Rows 및 대기 이벤트 완벽 측정 | 서버 파일 접근 및 `tkprof` 변환 필요 |
| **`DBMS_XPLAN.DISPLAY_CURSOR`** | **O (실제 실행)** | `/*+ GATHER_PLAN_STATISTICS */`와 함께 쓰면 **오퍼레이션(단계)별 예상 Row(E-Rows) vs 실제 Row(A-Rows), 실제 블록 I/O(Buffers)** 한눈에 비교! | 실무 및 현대 오라클 튜닝의 최강 도구 |

---

## 3. SQL Trace / TKPROF 결과 읽는 법 (SQLP 핵심)

```text
call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        1      0.00       0.00          0          0          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch       15      0.42       1.85       1200      45000          0         140
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total       17      0.42       1.85       1200      45000          0         140
```

### 핵심 지표 해석
- **`count`:** 각 Call(Parse/Execute/Fetch) 호출 횟수.
  - `Parse count`가 `Execute count`와 똑같이 수천 번이라면 → **바인드 변수 미사용 또는 커서 재사용 실패(하드/소프트 파싱 과다)** 의심!
  - `Fetch count`가 `rows`와 거의 같다면(예: 1만 건 읽는데 Fetch 1만 번) → **Array Size(Fetch Size)가 1로 설정**되어 네트워크 Call 낭비 중!
- **`cpu` vs `elapsed`:**
  - `Response Time(elapsed) = Service Time(cpu) + Wait Time`
  - 위 예시처럼 `elapsed(1.85)`가 `cpu(0.42)`보다 훨씬 크면 → **Wait Time(디스크 I/O 대기, 락 대기 등)**이 병목이다.
  - 반대로 `cpu ≈ elapsed`이고 `query`가 크다면 → **메모리 I/O(Logical I/O) 과다로 인한 CPU 병목**이다.
- **`query` vs `current` vs `disk`:**
  - **`query`:** Consistent 모드(CR)로 읽은 블록 수
  - **`current`:** Current 모드(CU)로 읽은 블록 수
  - **총 Logical I/O = `query + current`** (튜닝의 제1 타겟!)
  - **`disk`:** 디스크에서 읽은 Physical I/O 블록 수
  - 위 예시: 최종 결과는 겨우 `140 rows`인데 블록을 `45,000`개나 읽었다 → **인덱스 비효율 또는 불필요한 Full Scan/Random 액세스 폭증!**

---

## 4. `DBMS_XPLAN.DISPLAY_CURSOR` 핵심 컬럼

```sql
SELECT /*+ GATHER_PLAN_STATISTICS */ * FROM ORDERS WHERE CUST_ID = :ID;

SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST'));
```

- **`Starts`:** 해당 단계(오퍼레이션)가 몇 번 실행되었는가? (NL 조인의 Inner 테이블에서 매우 중요! Outer가 1,000건이면 Inner의 `Starts = 1000`)
- **`E-Rows` vs `A-Rows`:** 옵티마이저가 **예상한 건수(Estimated)** vs **실제 반환된 건수(Actual)**.
  - 둘의 차이가 10배~100배 이상 벌어지면 → **통계정보 오래됨, 히스토그램 누락, 컬럼 간 상관관계, 바인드 변수 피킹 문제**가 원인!
- **`Buffers`:** 해당 단계까지 누적(또는 단계별) Logical I/O(메모리 블록 읽기 수). **가장 급격히 뛰는 라인이 곧 튜닝 포인트다!**
- **`Reads`:** Physical I/O 블록 수.
- **`OMem / 1Mem / Used-Mem`:** Sort/Hash 영역의 메모리 사용량 (Optimal / Onepass / Multipass 여부 확인).

---

## 5. 응답 시간 분석 (Response Time Analysis)과 동적 성능 뷰

- **과거 방식 (Ratio 기반):** 버퍼 캐시 히트율(BCHR)이 99%면 좋다? → **치명적 함정!** (같은 블록을 쓸데없이 100만 번 반복해서 읽어도 히트율은 99.9%가 나오지만 쿼리는 엄청 느리다.)
- **현대 DBA 방식 (Wait Event 기반 응답 시간 분석):**
  $$\text{Response Time} = \text{Service Time (CPU)} + \text{Wait Time (Wait Events)}$$
- **주요 동적 성능 뷰 (Dynamic Performance Views):**
  - `V$SYSSTAT` / `V$SESSTAT`: 시스템/세션 단위 누적 통계 지표
  - `V$SYSTEM_EVENT` / `V$SESSION_EVENT` / `V$SESSION_WAIT`: 대기 이벤트별 대기 횟수 및 대기 시간
  - **핵심 대기 이벤트 암기:**
    - `db file sequential read`: **Single Block I/O** 대기 (주로 인덱스 스캔 / 인덱스 경유 테이블 Random 액세스)
    - `db file scattered read`: **Multiblock I/O** 대기 (주로 Table Full Scan / Index Fast Full Scan)
    - `direct path read`: 버퍼 캐시를 거치지 않고 PGA로 직접 읽기 (병렬 풀스캔, 대용량 정렬 Temp 읽기)
    - `log file sync`: COMMIT 후 LGWR가 Redo를 디스크에 다 쓸 때까지 대기 (과도한 빈번한 커밋 신호)

---

## 6. SQLP 단골 출제 포인트 & 함정
1. **`EXPLAIN PLAN`은 항상 실제 수행되는 실행계획과 동일하다? → (X)**  
   `EXPLAIN PLAN`은 바인드 변수를 무조건 `VARCHAR2`로 취급하거나 Bind Variable Peeking을 수행하지 않으므로 실제 실행계획과 다를 수 있다. 실제 계획은 **`DBMS_XPLAN.DISPLAY_CURSOR`**나 **SQL Trace**로 확인해야 한다.
2. **TKPROF에서 `query`는 Physical I/O를, `disk`는 Logical I/O를 의미한다? → (X)**  
   반대! `query + current`가 **Logical I/O**, `disk`가 **Physical I/O**다.
3. **`db file sequential read`는 Table Full Scan에서, `db file scattered read`는 인덱스 스캔에서 발생한다? → (X)**  
   이름이 헷갈려 시험에 아주 자주 나오는 함정!
   - `sequential read` = **Single Block I/O (인덱스 / Random 액세스)**
   - `scattered read` = **Multiblock I/O (Full Table Scan / Index Fast Full Scan)**

---

## 7. 자가 점검 미니 퀴즈

1. **(객관식)** TKPROF 출력에서 `rows = 100`, `Fetch count = 101`, `elapsed = 2.5s`, `cpu = 0.05s`, `query = 150`일 때 가장 먼저 의심해야 할 원인은?
   - ① Table Full Scan으로 인한 과도한 Disk I/O
   - ② Array Size가 작게 설정되어 과도한 네트워크 Fetch Call 발생
   - ③ 하드파싱으로 인한 CPU 경합
   - ④ Buffer Cache Hit Ratio 저하
2. **(OX)** `DBMS_XPLAN.DISPLAY_CURSOR`에서 `E-Rows`와 `A-Rows`의 괴리가 크다면 통계정보 오류나 히스토그램 부재를 의심할 수 있다.
3. **(단답)** Table Full Scan 시 디스크에서 여러 블록을 한 번에 읽어들일 때 발생하는 오라클 대표 대기 이벤트 이름은?

<details>
<summary>정답 및 해설 보기</summary>

1. **②** — 읽은 블록(`query=150`)과 CPU(`0.05s`)는 아주 작은데, 겨우 100건을 가져오면서 Fetch를 101번이나 호출하여 네트워크 왕복(Wait Time)으로 2.5초가 소요된 전형적인 Fetch Call 과다 패턴이다.
2. **O** — 옵티마이저의 카디널리티 추정이 실제와 크게 어긋났다는 가장 명확한 증거다.
3. **`db file scattered read`**

</details>
