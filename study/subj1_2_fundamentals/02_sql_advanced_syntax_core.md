# [2과목 & 실기 보완] SQL 고급 문법 · 분석함수 · 계층형 질의 핵심 정리

> **SQLP 비중:** 필기 2과목 **20문항 (20점 / 과락 8점 미만)** + **실기 서술형 1문항(고급 SQL 작성형 15점)**의 핵심 무기!  
> **전략:** 일반 DML/JOIN은 이미 실무로 완벽하므로, **SQLP에서 함정을 파거나 실기 손코딩에 단골로 쓰이는 고급 SQL 기능**만 집중 정리한다.

---

## 1. 그룹 함수 (`ROLLUP`, `CUBE`, `GROUPING SETS`, `GROUPING`)

- **`ROLLUP(A, B)`:** 계층적 소계 생성 → `(A, B)`, `(A)`, `()` 총 $N+1$가지 조합 (**인자 순서 중요!** `ROLLUP(A, B) ≠ ROLLUP(B, A)`)
- **`CUBE(A, B)`:** 가능한 **모든 조합**의 다차원 소계 생성 → `(A, B)`, `(A)`, `(B)`, `()` 총 $2^N$가지 (**순서 무관**, 시스템 부하 큼)
- **`GROUPING SETS(A, B)`:** 지정한 그룹 조합만 선택 집계 → `(A)`, `(B)` (전체 합계 `()`는 명시해야 나옴!)
- **`GROUPING(COL)`:** 해당 컬럼이 소계/총계로 집계되어 `NULL`이 만들어진 경우 **`1`**, 원래 데이터(실제 NULL 포함)이면 **`0`** 반환!
  ```sql
  SELECT CASE WHEN GROUPING(DEPT_NO) = 1 THEN '전체합계' ELSE DEPT_NO END AS DEPT,
         SUM(SAL)
    FROM EMP
   GROUP BY ROLLUP(DEPT_NO);
  ```

---

## 2. 윈도우 함수 / 분석 함수 (★ SQLP 실기 15점 필수 무기!)

`SELECT` 절과 `ORDER BY` 절에서만 사용 가능 (WHERE 절 직접 사용 불가 → 인라인 뷰로 감싸서 필터링!).

### 2.1 순위 함수 3종 차이
- **`RANK()`:** 동점 시 같은 순위, 다음 순위 **건너뜀** (`1, 2, 2, 4`)
- **`DENSE_RANK()`:** 동점 시 같은 순위, 다음 순위 **안 건너뜀** (`1, 2, 2, 3`)
- **`ROW_NUMBER()`:** 동점이어도 **고유 순번** 강제 부여 (`1, 2, 3, 4`)

### 2.2 행 순서 / 비율 함수
- **`FIRST_VALUE(COL)` / `LAST_VALUE(COL)`:** 파티션 내 첫 번째 / 마지막 값.
  - **★ 최빈출 함정:** `LAST_VALUE(SAL) OVER(PARTITION BY DEPT ORDER BY SAL)`만 쓰면 기본 윈도우 프레임이 **`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`**라서 **자기 자신(`CURRENT ROW`)**이 나와버린다!!
  - 진짜 파티션 마지막 값을 뽑으려면 반드시 **`ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`**을 명시해야 한다!
- **`LAG(COL, offset, default)` / `LEAD(COL, offset, default)`:** 이전 행 / 다음 행 값 참조 (SQLP 실기에서 이력 기간 연속성/직전 거래 대비 증감 구할 때 초필수 — 셀프 조인 제거!)
- **`RATIO_TO_REPORT(COL)`:** 파티션 합계 대비 현재 행 비율 ($0 \sim 1$, `ORDER BY` 사용 불가!)
- **`NTILE(n)`:** 파티션 행들을 `n`개 그룹으로 균등 분할 (나머지는 앞쪽 버킷부터 1개씩 추가 배분)

### 2.3 윈도우 프레임: `ROWS` vs `RANGE` (★ 함정 단골!)
- **`ROWS`:** 물리적 **행(Row) 개수** 기준 (`ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` → 직전 1행 ~ 직후 1행)
- **`RANGE` (기본값!):** **값(Value)의 논리적 범위** 기준!
  - `ORDER BY SAL`에서 `RANGE`를 쓰면 **같은 `SAL` 값을 가진 동점 행들이 모두 같은 프레임에 한꺼번에 묶여 누적 합산**된다!
  - 누적합(`SUM(AMT) OVER(ORDER BY DT)`)을 구할 때 동일 `DT`가 있으면 `RANGE`와 `ROWS`의 결과가 달라지므로 **SQLP 실기에서 의도에 맞게 정확히 구분**해야 한다!

---

## 3. 계층형 질의 (`CONNECT BY` — 오라클 특화, 단골 출제!)

```sql
SELECT LEVEL,
       LPAD(' ', (LEVEL - 1) * 2) || EMP_NAME AS TREE_NM,
       CONNECT_BY_ROOT EMP_NAME               AS ROOT_NM,
       CONNECT_BY_ISLEAF                      AS IS_LEAF,
       SYS_CONNECT_BY_PATH(EMP_NAME, '/')     AS PATH_STR
  FROM EMP
 START WITH MGR_ID IS NULL            -- 1. 루트(시작) 노드 지정
CONNECT BY PRIOR EMP_ID = MGR_ID      -- 2. 전개 방향: PRIOR 자식(이전행) = 부모(현재행) → 순방향(하향)!
 ORDER SIBLINGS BY EMP_NAME;          -- 3. 계층 구조 유지한 채 형제 노드끼리만 정렬!
```

- **전개 방향 암기 공식 (`PRIOR` 위치):**
  - `PRIOR 부모쪽컬럼(PK) = 자식쪽컬럼(FK)` → **순방향 전개 (Top-Down: 부모 → 자식)**
  - `PRIOR 자식쪽컬럼(FK) = 부모쪽컬럼(PK)` → **역방향 전개 (Bottom-Up: 자식 → 부모)**
- **실행 순서 함정:** `START WITH` → `CONNECT BY` (계층 전개 완료) → **`WHERE` 절 (마지막 필터링!)**
  - 전개 도중에 특정 노드의 하위 트리까지 통째로 자르려면 `WHERE`가 아니라 **`CONNECT BY` 절에 조건**을 넣어야 한다!
- **무한 루프 방지:** `CONNECT BY NOCYCLE PRIOR ...` + `CONNECT_BY_ISCYCLE` 가상 컬럼.

---

## 4. `NULL` · 조인 · `TOP-N` · `PIVOT` 빈출 함정

1. **집계 함수와 `NULL`:**
   - `COUNT(*)`는 NULL 포함 전체 행 수, `COUNT(COL)`·`SUM`·`AVG`는 **NULL을 제외**하고 계산한다!
   - `SUM(COL1) + SUM(COL2)` vs `SUM(COL1 + COL2)`: 행 단위로 한쪽이 NULL이면 `COL1 + COL2`가 `NULL`이 되어 결과값이 완전히 달라진다!
2. **`NOT IN`과 `NULL`:**
   - `WHERE COL NOT IN (1, 2, NULL)` → `COL != 1 AND COL != 2 AND COL != NULL(UNKNOWN)` → **결과 0건!**
3. **ANSI `ON` 절 조건 vs `WHERE` 절 조건 (`LEFT OUTER JOIN`):**
   - `LEFT OUTER JOIN B ON (A.ID = B.ID AND B.STAT = 'Y')`: 조인 시점에 `B`만 필터링 → `A`의 모든 행 유지!
   - `LEFT OUTER JOIN B ON (A.ID = B.ID) WHERE B.STAT = 'Y'`: 조인 후 `B.STAT`가 NULL인 행까지 다 잘려나가 **사실상 `INNER JOIN`으로 변질!**
4. **실기 단골 — 1-Pass 이력/기간 병합 & 행 복제(Copy_T):**
   - 테이블을 여러 번 읽지 않고 **단 1번 스캔(1-Pass)**으로 집계/분리할 때: `CASE WHEN ... THEN ... END` 조건부 집계, `CONNECT BY LEVEL <= N`을 이용한 행 복제(`COPY_T`), `LAG`/`LEAD`를 이용한 연속 구간 그룹핑(`SUM(FLAG) OVER(...)`)은 SQLP 실기에서 **매우 자주 쓰이는 핵심 패턴**이다!
