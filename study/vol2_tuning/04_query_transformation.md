# [2권 4장] 쿼리 변환 (Query Transformation)

> **SQLP 중요도:** `★★★★☆` | **DBA 실무 중요도:** `★★★★☆` | **난이도:** `★★★★★`  
> **관련 문서:** [bookindex.md](file:///C:/db/bookindex.md) · [start.md](file:///C:/db/start.md)

---

## 1. 쿼리 변환이란?

옵티마이저의 **Query Transformer**가 사용자가 작성한 SQL을 **결과는 100% 동일하지만 더 나은 실행계획을 생성할 수 있는 형태로 자동 재작성**하는 과정이다.
- **휴리스틱(Heuristic) 쿼리 변환:** 비용 계산 없이 무조건 변환하는 것이 유리하다고 판단해 수행 (예: 조건절 이행, 단순 뷰 머징 등)
- **비용 기반(Cost-Based) 쿼리 변환:** 변환 전·후의 비용(Cost)을 비교해 더 낮은 쪽을 채택 (예: 복잡한 서브쿼리 Unnesting, OR-Expansion, 조건절 Pushing 등)

---

## 2. 핵심 쿼리 변환 5대 기법 (SQLP 최빈출!)

### 2.1 서브쿼리 Unnesting (Subquery Unnesting)
- `WHERE` 절의 중첩 서브쿼리(`IN`, `EXISTS`)를 **메인 쿼리와 같은 레벨의 조인 형태로 풀어내는 변환**.
- **Unnesting을 안 하면 (`NO_UNNEST`):** 메인 쿼리 1건마다 서브쿼리를 필터(`FILTER`) 방식으로 반복 실행 → 메인 결과가 많으면 대참사! (단, 메인 결과가 극소수이고 서브쿼리 캐싱 효과가 클 때는 오히려 유리할 수도 있음)
- **Unnesting을 하면 (`UNNEST`):** 서브쿼리가 일반 조인, **Semi Join (`NL_SJ`, `HASH_SJ`, `MERGE_SJ`)**, 또는 **Anti Join (`NL_AJ`, `HASH_AJ`, `MERGE_AJ`)**으로 풀려 **Hash 조인이나 서브쿼리 쪽이 먼저 Driving하는 실행계획**까지 가능해진다!
- **핵심 힌트:**
  - 서브쿼리 내부에 `/*+ UNNEST HASH_SJ */` 또는 `/*+ UNNEST NL_SJ */`
  - Unnesting 막고 필터로 처리: `/*+ NO_UNNEST */` (실행 시점을 뒤로 미루려면 `PUSH_SUBQ` / `NO_PUSH_SUBQ` 조합)
  - 서브쿼리 집합이 1쪽(Unique)이 아닐 때 중복 제거를 위해 `VW_NSO_1` 인라인 뷰가 생성됨.

### 2.2 뷰 Merging (View Merging)
- 인라인 뷰(`FROM (SELECT ...)`)나 저장 뷰를 **외부 메인 쿼리와 하나로 합쳐서** 옵티마이저가 자유롭게 조인 순서와 인덱스를 선택하게 하는 변환.
- **제어 힌트:** `/*+ MERGE(v) */` vs `/*+ NO_MERGE(v) */`
- **뷰 Merging이 불가능한 대표 사례 (자동 차단):** 뷰 내부에 `ROWNUM`, `GROUP BY`(단순 뷰 머징 불가 → 복합 뷰 머징 조건부), `DISTINCT`, 집합 연산자(`UNION`, `INTERSECT`, `MINUS`), `CONNECT BY`, 분석 함수(`OVER(...)`)가 포함된 경우.
- **실무 주의:** `GROUP BY` 인라인 뷰가 메인 쿼리와 무리하게 Merge(복합 뷰 머징)되면 대량 조인 후 나중에 Group By를 하게 되어 오히려 느려질 수 있다 → 이때는 `/*+ NO_MERGE */`로 뷰를 먼저 집계하게 고정!

### 2.3 조건절 Pushing (Predicate Pushing)
- 뷰 Merging이 불가능하거나 `NO_MERGE`가 걸린 뷰에 대해, **외부 메인 쿼리의 `WHERE` 조건이나 조인 조건을 뷰 안쪽으로 밀어 넣어** 뷰 내부에서 먼저 데이터를 확 줄이고 나오게 하는 변환!
- **종류:**
  1. **일반 조건절 Pushing:** `WHERE V.DEPT_NO = 10`을 `GROUP BY` 뷰 안쪽으로 밀어 넣어 10번 부서만 집계.
  2. **조인 조건 Pushdown (`PUSH_PRED`):** 메인 테이블과 `GROUP BY` / `UNION ALL` 뷰를 **NL 조인**할 때, 조인 키(`V.CUST_ID = M.CUST_ID`)를 뷰 안쪽으로 밀어 넣어 뷰가 전체 테이블을 집계하지 않고 **해당 고객 1건만 인덱스로 집계**하도록 만듦!
  - 실행계획 표시: **`VIEW PUSHED PREDICATE`** (SQLP 실기에서 엄청나게 강력한 튜닝 무기!)
  - 제어 힌트: `/*+ NO_MERGE(V) PUSH_PRED(V) */` (반대: `NO_PUSH_PRED(V)`)

### 2.4 조건절 이행 (Predicate Transitivity)
- `A.COL = B.COL` 이고 `B.COL = 10` 이면, 옵티마이저가 자동으로 **`A.COL = 10`** 조건을 추가해 `A` 테이블도 인덱스를 타거나 먼저 필터링할 수 있게 만든다.
- **주의:** `A`와 `B`에 중복 필터링이 적용되면서 옵티마이저가 카디널리티를 과소 추정할 때도 있음.

### 2.5 조인 제거 (Join Elimination)
- `1:M` 관계에서 **FK(참조 무결성) 제약조건과 `NOT NULL` 제약**이 존재하고, `SELECT`·`WHERE` 절에서 부모(`1`쪽) 테이블의 컬럼을 전혀 쓰지 않는다면, 옵티마이저가 **부모 테이블 조인 자체를 실행계획에서 통째로 삭제**해 버린다! (단, PK/FK 제약조건이 `ENABLE VALIDATE` 상태여야 함)

---

## 3. 기타 알아둘 쿼리 변환 기법
- **OR-Expansion (`USE_CONCAT` / 12c+ `OR_EXPAND`):** `WHERE A = :1 OR B = :2`처럼 `OR` 조건으로 인덱스를 못 탈 때, 내부적으로 `UNION ALL` + `LNNVL()` 형태로 분리해 각각 인덱스를 타도록 변환. (차단 힌트: `NO_EXPAND`)
- **Outer 조인 → Inner 조인 변환:** `A LEFT OUTER JOIN B`인데 `WHERE` 절에 `B.COL = 'X'`처럼 `B`의 NULL을 걸러내는 조건이 있으면, 옵티마이저가 자동으로 **Inner 조인**으로 변환한다. (개발자가 실수로 Outer 조건을 잘못 썼을 때 자주 발생!)
- **공통 표현식 제거:** `WHERE (A = 1 AND B = 2) OR (A = 1 AND C = 3)` → `WHERE A = 1 AND (B = 2 OR C = 3)`으로 공통 조건 추출.
- **실체화 뷰(Materialized View) 쿼리 재작성 (`QUERY_REWRITE_ENABLED`):** 집계 쿼리 실행 시 원본 대용량 테이블 대신 미리 만들어 둔 MV로 자동 우회.
- **집합 연산을 조인으로 변환:** `MINUS` / `INTERSECT`를 각각 `Anti Join` / `Semi Join`으로 변환.

---

## 4. SQLP 단골 출제 포인트 & 함정
1. **`PUSH_PRED` 힌트를 쓰면 뷰가 메인 쿼리와 합쳐져(View Merging) 조인된다? → (X)**  
   정반대! `PUSH_PRED`(조인 조건 Pushdown)는 **`NO_MERGE`로 뷰가 독립적으로 유지된 상태**에서 외부 조인 조건을 뷰 내부로 밀어 넣는 기법이다.
2. **서브쿼리에 `NO_UNNEST` 힌트를 주면 메인 쿼리와 Hash Semi Join으로 풀릴 수 있다? → (X)**  
   `NO_UNNEST`는 서브쿼리를 조인으로 풀지 않고 **필터(Filter) 오퍼레이션**으로 처리하라는 뜻이다. `HASH_SJ`를 쓰려면 반드시 **`UNNEST`** 상태여야 한다!
3. **실행계획에 `LNNVL(...)` 필터가 보이면 어떤 쿼리 변환이 일어난 것인가?**  
   → **`OR-Expansion` (`CONCATENATION` / `UNION ALL`)** 과정에서 양쪽 분기의 **중복 행을 제거**하기 위해 오라클이 자동 삽입한 함수다! (`LNNVL(조건)`은 조건이 `FALSE`이거나 `UNKNOWN(NULL)`일 때 `TRUE`를 반환)

---

## 5. 자가 점검 미니 퀴즈

1. **(실전 이해)** 고객 테이블 `CUST`(소량 필터링: 5명)와 월별 거래 집계 인라인 뷰 `V (SELECT CUST_ID, SUM(AMT) FROM TR_HIST GROUP BY CUST_ID)`를 조인하는데, `V`가 전체 1억 건을 다 `GROUP BY`한 뒤 5명과 조인해서 너무 느리다. 가장 적절한 쿼리 변환 힌트 조합은?
   - ① `/*+ MERGE(V) USE_HASH(V) */`
   - ② `/*+ LEADING(CUST V) USE_NL(V) NO_MERGE(V) PUSH_PRED(V) */`
   - ③ `/*+ NO_UNNEST(V) FULL(V) */`
   - ④ `/*+ NO_EXPAND(V) */`
2. **(OX)** `NOT IN` 서브쿼리가 Anti Join으로 안전하게 변환되려면, 조인 컬럼에 `NULL`이 없어야(NOT NULL 제약 또는 `IS NOT NULL` 조건) Null-Aware Anti Join 외의 일반 Anti Join이 정상 동작한다.

<details>
<summary>정답 및 해설 보기</summary>

1. **②** — `CUST` 5명을 먼저 읽고(`LEADING`), 뷰를 머징하지 않은 채(`NO_MERGE`), 조인 조건(`CUST_ID`)을 뷰 내부로 밀어 넣어(`PUSH_PRED` + `USE_NL`) 5명의 거래 이력만 인덱스로 골라 집계하는 **`VIEW PUSHED PREDICATE`**가 최강의 해법이다!
2. **O** — `NOT IN`은 서브쿼리 결과에 `NULL`이 하나라도 있으면 전체 결과가 공집합이 되므로, `NOT NULL` 보장이 없으면 일반 Anti Join으로 풀리지 못하거나(`FILTER` 저하) 11g+의 `HASH JOIN RIGHT ANTI NA` 같은 특수 처리가 필요하다. (실무에서는 `NOT EXISTS` 사용을 권장)

</details>
