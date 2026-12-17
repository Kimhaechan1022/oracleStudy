# [1권 5장] 데이터베이스 Call 최소화 원리

> **SQLP 중요도:** `★★★☆☆` | **DBA 실무 중요도:** `★★★★☆` | **난이도:** `★★☆☆☆`  
> **관련 문서:** [bookindex.md](file:///C:/db/bookindex.md) · [start.md](file:///C:/db/start.md)

---

## 1. 데이터베이스 Call의 종류와 성능 영향

DB가 아무리 빨라도, WAS(Spring)와 DB 서버 사이를 네트워크로 수만 번 왕복하면 **네트워크 레이턴시(Round-Trip)와 컨텍스트 스위칭**만으로 수십 초가 걸린다.

| 구분 | 정의 | 발생 주체 | 대표 사례 |
| :--- | :--- | :--- | :--- |
| **User Call** | 클라이언트(WAS) → 오라클 서버로 요청하는 Call | 외부 애플리케이션 | `Parse`, `Execute`, `Fetch` Call |
| **Recursive Call** | 오라클 내부에서 스스로 발생시키는 추가 SQL Call | 오라클 커널 내부 | 딕셔너리 조회(하드파싱 시), **SQL 내 사용자 정의 PL/SQL 함수 호출**, 트리거 실행 |

> **핵심 원칙:** 네트워크를 타는 **User Call**은 물론, SQL 실행 도중 행마다 내부적으로 반복 호출되는 **Recursive Call**을 최소화해야 한다.

---

## 2. 절차적 루프 처리 vs One-SQL (집합적 사고)

SI 현업에서 개발자들이 가장 자주 저지르는 치명적 안티패턴이다.

### 나쁜 예 (Procedural Loop — 10만 건이면 User Call 20만 번!)
```java
List<Order> orders = orderDao.selectTargetOrders(); // 10만 건 조회
for (Order o : orders) {
    Customer c = customerDao.selectById(o.getCustId()); // User Call 10만 번
    orderDao.updateOrderGrade(o.getId(), c.getGrade()); // User Call 10만 번
}
```

### 좋은 예 (One-SQL — User Call 단 1번!)
```sql
MERGE INTO ORDERS O
USING CUSTOMER C
   ON (O.CUST_ID = C.CUST_ID)
 WHEN MATCHED THEN
      UPDATE SET O.ORDER_GRADE = C.GRADE
       WHERE O.TARGET_YN = 'Y';
```
- **효과:** 수십 분 걸리던 배치가 **수 초 이내**로 단축된다. SQLP 실기에서도 절차적 로직을 **One-SQL(`MERGE`, 조인, 분석 함수)**로 통합하는 문제가 종종 출제된다.

---

## 3. Array Processing & Fetch Size 최적화

### 3.1 Array Processing (대량 INSERT / UPDATE / DELETE)
- 10만 건을 1건씩 `INSERT`하면 Execute Call이 10만 번 발생한다.
- JDBC의 `addBatch()` / `executeBatch()` (MyBatis `ExecutorType.BATCH` 또는 `FORALL` PL/SQL)로 1,000건씩 묶어 전송하면 **Call 횟수가 100번으로 1/1000 감소**한다.

### 3.2 Fetch Call 최소화 (Array Size / Fetch Size)
- SELECT 결과 10,000건을 가져올 때:
  - `Fetch Size = 1` → Fetch Call **10,000번**
  - `Fetch Size = 100` → Fetch Call **100번**
- **주의할 트레이드오프:**
  - 대량 데이터 전체를 읽는 배치/엑셀 다운로드에서는 Fetch Size를 크게(예: 100~1,000) 잡는 것이 유리하다.
  - 반면 **OLTP 화면에서 앞쪽 10건만 보고 멈추는 부분범위처리**에서는 Fetch Size를 너무 크게 잡으면 불필요한 뒷부분 데이터까지 미리 읽어와 오히려 손해다!

---

## 4. 페이지 처리 (Pagination)의 중요성

- 100만 건이 있는 게시판에서 전체를 다 읽어 WAS 메모리에서 자르거나, 모든 행을 정렬한 뒤 자르면 DB와 네트워크가 모두 죽는다.
- **올바른 페이지 처리 핵심:**
  1. **인덱스 정렬 순서를 활용**해 전체 소트(`SORT ORDER BY`)를 생략한다.
  2. `ROWNUM <= :END_ROW`로 **앞쪽 필요한 만큼만 읽고 즉시 멈춘다 (`COUNT STOPKEY` + 부분범위처리)**.
  ```sql
  SELECT *
    FROM (
          SELECT ROWNUM AS RN, A.*
            FROM (
                  SELECT /*+ INDEX_DESC(B IDX_BOARD_REGDT) */
                         BOARD_ID, TITLE, REG_DT
                    FROM BOARD B
                   WHERE CATEGORY = :CAT
                   ORDER BY REG_DT DESC
                 ) A
           WHERE ROWNUM <= :PAGE * :SIZE       -- ★ 여기서 STOPKEY 발동!
         )
   WHERE RN > (:PAGE - 1) * :SIZE;
  ```
  *(※ 12c+의 `OFFSET ... FETCH FIRST` 구문도 내부적으로 윈도우 함수/STOPKEY로 변환되나, SQLP 실기에서는 여전히 위 3단 인라인 뷰 + `ROWNUM` 패턴이 가장 명확하고 검증된 정석이다.)*

---

## 5. 사용자 정의 PL/SQL 함수의 성능 부하와 해소 방안

SQL의 `SELECT` 절이나 `WHERE` 절에 사용자 정의 함수(`FN_GET_CODE_NAME(A.CD)`)를 넣으면 편해 보이지만, **3가지 심각한 부하**를 일으킨다.

1. **가상머신 컨텍스트 스위칭(Context Switching):** SQL 엔진과 PL/SQL 엔진 사이를 **행마다 왕복**한다. (100만 건이면 100만 번 스위칭!)
2. **Recursive Call 폭증:** 함수 내부에 `SELECT` 쿼리가 있다면 100만 번의 추가 SQL 실행(Recursive Call)이 발생한다.
3. **읽기 일관성 깨짐 위험:** 메인 SQL의 시작 SCN과 함수 내부 SQL의 시작 SCN이 달라, 메인 쿼리 실행 도중 다른 세션이 커밋한 데이터가 함수 결과에 섞여 **문장수준 읽기 일관성이 깨질 수 있다!**

### 해소 방안 4가지
1. **가장 좋은 방법 — 일반 SQL 조인(`LEFT OUTER JOIN`)으로 풀기:** 컨텍스트 스위칭·Recursive Call 0, 읽기 일관성 완벽 보장!
2. **스칼라 서브쿼리로 감싸기 (캐싱 효과 활용):**
   ```sql
   SELECT (SELECT FN_GET_CODE_NAME(A.CD) FROM DUAL) AS CD_NM
     FROM ORDERS A;
   ```
   - `A.CD`의 값 종류(카디널리티)가 적을 때(예: 코드값 20종), 스칼라 서브쿼리의 **입력값→출력값 캐싱** 덕분에 100만 건이어도 함수가 최대 20번만 호출된다!
3. **`DETERMINISTIC` 함수 선언** (동일 입력 시 동일 출력 보장 시 캐싱 유도) / **Result Cache (`RESULT_CACHE`)** 활용 (11g+)
4. **함수 호출 최소화 위치로 이동:** `WHERE` 절이나 페이징 안쪽(100만 건 대상)이 아니라, **페이징이 끝난 최외곽 `SELECT` 절(10건 대상)**에서만 호출!

---

## 6. SQLP 단골 출제 포인트 & 함정
1. **SQL 내 사용자 정의 함수에 포함된 SELECT 문은 메인 쿼리와 동일한 시점(SCN)의 읽기 일관성을 보장한다? → (X)**  
   함수 내부 SQL은 호출되는 시점의 SCN으로 실행되므로 **메인 쿼리와 시점이 달라져 읽기 일관성이 깨질 수 있다!**
2. **스칼라 서브쿼리로 감싼 함수(`(SELECT FN(COL) FROM DUAL)`)는 컬럼의 값 종류가 수십만 개로 매우 많을 때도 큰 성능 향상을 보인다? → (X)**  
   스칼라 서브쿼리 캐시 크기에는 한계가 있어(해시 충돌 발생), 입력값의 종류가 매우 많으면 캐시 히트율이 떨어져 오히려 부하가 커질 수 있다. 이때는 **일반 조인**이 정답이다.

---

## 7. 자가 점검 미니 퀴즈

1. **(객관식)** 100만 건 테이블을 조회해 10건씩 페이징하는 쿼리에서 `FN_CODE_NM(CODE)` 함수 때문에 속도가 느리다. 가장 효과적이고 안전한 개선 방법은? (단, `CODE`는 종류가 5개뿐이며 조인 테이블 변경이 어렵다)
   - ① `WHERE` 절로 함수를 이동한다
   - ② 페이징(`ROWNUM`) 처리가 완료된 최외곽 `SELECT` 절로 함수 호출을 빼거나, 스칼라 서브쿼리로 감싼다
   - ③ `PARALLEL(4)` 힌트를 추가한다
   - ④ `Fetch Size`를 10,000으로 늘린다
2. **(OX)** PL/SQL 사용자 정의 함수 안에서 수행되는 SQL은 `User Call`로 집계된다.

<details>
<summary>정답 및 해설 보기</summary>

1. **②** — 페이징 최외곽으로 빼면 호출 횟수가 100만 번 → 10번으로 줄어들며, 스칼라 서브쿼리로 감싸면 5번 캐싱으로 급감한다. (가장 근본적으로는 일반 Outer Join 전환)
2. **X** — DB 서버 내부에서 발생하는 호출이므로 **`Recursive Call`**로 집계된다.

</details>
