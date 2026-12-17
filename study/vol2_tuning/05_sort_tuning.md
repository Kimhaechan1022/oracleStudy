# [2권 5장] 소트 튜닝 (Sort Tuning)

> **SQLP 중요도:** `★★★★★` *(필기·실기 최빈출 3순위)* | **DBA 실무 중요도:** `★★★★★` | **난이도:** `★★★★☆`  
> **관련 문서:** [bookindex.md](file:///C:/db/bookindex.md) · [start.md](file:///C:/db/start.md)

---

## 1. 소트(Sort)가 성능의 적(Enemy)인 이유

1. **메모리(PGA) & Temp 디스크 소모:** 정렬할 데이터가 PGA의 Sort Area를 넘어가면 **Temp 테이블스페이스(디스크)**에 썼다 읽는 **Disk Sort (Onepass / Multipass)**가 발생해 속도가 수십 배 느려진다.
2. **부분범위처리 차단 (Blocking Operation):** 전체 데이터를 **끝까지 다 읽어 정렬을 완료하기 전까지는 단 1건도 출력할 수 없다!** (10건짜리 1페이지를 보여주려고 100만 건을 전부 읽고 정렬하는 대참사 발생!)

---

## 2. 소트를 발생시키는 오퍼레이션 (실행계획 판독 필수!)

| 실행계획 오퍼레이션 | 발생 SQL 구문 | **실제 정렬(Sort Area 대량 사용) 여부** |
| :--- | :--- | :--- |
| **`SORT AGGREGATE`** | `SUM`, `MAX`, `MIN`, `COUNT` (Group By 없음) | **X (정렬 안 함!)** — 변수 1개에 누적 갱신만 수행 |
| **`SORT ORDER BY`** | `ORDER BY` | **O (소트 발생)** — 인덱스 정렬로 생략 가능 |
| **`SORT GROUP BY`** | `GROUP BY` (정렬 포함) | **O (소트 발생)** — 10g+에서는 정렬 필요 없으면 `HASH GROUP BY` 사용 |
| **`SORT UNIQUE`** | `DISTINCT`, `UNION`, `MINUS`, `INTERSECT`, `IN` 서브쿼리 중복제거 | **O (소트 발생)** — `UNION ALL`, `EXISTS`로 회피 가능 |
| **`SORT JOIN`** | Sort Merge Join | **O (소트 발생)** |
| **`WINDOW SORT`** | 분석 함수 (`ROW_NUMBER()`, `RANK()`, `SUM() OVER(...)`) | **O (소트 발생)** — `ROW_NUMBER() <= N`은 `WINDOW SORT PUSHED RANK`로 메모리 절감 |

> **★ 함정 주의:** 실행계획에 `SORT AGGREGATE`가 나왔다고 "소트 튜닝이 필요하다"고 판단하면 오답이다! **`SORT AGGREGATE`는 실제 정렬을 하지 않는다!**

---

## 3. 소트가 발생하지 않도록 SQL 작성 (4대 필수 패턴)

### 3.1 `UNION` → `UNION ALL` 전환
- `UNION`은 상·하단 집합의 중복을 제거하기 위해 **무조건 `SORT UNIQUE`를 수행**한다.
- 상·하단 집합이 조건상 **서로 배타적(중복될 수 없음)**이라면 반드시 **`UNION ALL`**을 써서 소트를 완전히 제거한다! (만약 일부 겹친다면 한쪽 `WHERE` 절에 `LNNVL` 또는 배타 조건을 추가해 `UNION ALL`로 변경)

### 3.2 `DISTINCT` → `EXISTS` 전환
- 1:M 조인에서 1쪽의 중복을 없애려고 `SELECT DISTINCT A.* FROM A, B WHERE A.ID = B.ID`를 쓰면, `B`와 전부 조인한 뒤 거대한 `SORT UNIQUE`가 발생한다!
- **튜닝:** **`EXISTS` 서브쿼리**로 바꾸면 `B`에서 조건을 만족하는 **첫 번째 1건만 찾고 즉시 멈추며(Semi Join), `SORT UNIQUE`가 사라지고 부분범위처리까지 가능해진다!**
  ```sql
  SELECT A.*
    FROM A
   WHERE EXISTS (SELECT 1 FROM B WHERE B.ID = A.ID AND B.STAT = 'Y');
  ```

### 3.3 조인 후 `GROUP BY` vs `GROUP BY` 후 조인
- 대용량 상세 테이블을 마스터 테이블과 먼저 조인해서 데이터 건수와 행 크기를 키운 뒤 `GROUP BY`하는 대신, **먼저 상세 테이블에서 최소 컬럼만 `GROUP BY`로 행 수를 확 줄인 뒤 마스터 테이블과 조인**한다.

---

## 4. 인덱스를 이용한 소트 연산 대체 (★ SQLP 실기 핵심 무기!)

인덱스는 이미 키 컬럼 순서대로 정렬되어 저장되어 있다. 따라서 **인덱스 구성 컬럼과 `ORDER BY` / `GROUP BY` 컬럼의 순서를 일치**시키면 오라클이 `SORT ORDER BY` / `SORT GROUP BY`를 통째로 생략한다!

### 4.1 소트 생략(NOSORT)의 절대 조건
인덱스가 `[A + B + C]`일 때:
- `WHERE A = :1 ORDER BY B, C` → **소트 생략 가능!** (`A`가 `=`로 고정되어 `B, C` 순서 유지)
- `WHERE A = :1 ORDER BY B DESC, C DESC` → **소트 생략 가능!** (`INDEX RANGE SCAN DESCENDING`)
- `WHERE A = :1 ORDER BY B ASC, C DESC` → **소트 생략 불가!** (정렬 방향이 서로 반대)
- `WHERE A BETWEEN :1 AND :2 ORDER BY B` → **소트 생략 불가!** (선두 `A`가 범위 조건이면 `B`의 전체 정렬이 깨짐)
- `WHERE A = :1 AND B = :2 ORDER BY C` → **소트 생략 가능!**

### 4.2 Top-N 쿼리와 부분범위처리 (`COUNT STOPKEY`)
```sql
SELECT *
  FROM (
        SELECT /*+ INDEX_DESC(A IDX_ORD_CUST_DT) */
               ORD_NO, ORD_DT, AMT
          FROM ORDERS A
         WHERE CUST_ID = :CUST_ID     -- '=' 선두 조건
         ORDER BY ORD_DT DESC         -- 인덱스 2번째 컬럼 역순 → SORT ORDER BY 생략!
       )
 WHERE ROWNUM <= 10;                  -- ★ COUNT (STOPKEY): 딱 10건만 읽고 즉시 종료!
```
- **주의:** 만약 인덱스를 못 타더라도 `ORDER BY` + `ROWNUM <= 10`을 감싸면 오라클이 **`SORT ORDER BY STOPKEY`** 알고리즘을 발동한다! 전체 100만 건을 다 정렬 메모리에 올리는 게 아니라 **크기 10짜리 배열(Top-N 버퍼)만 유지하며 교체**하므로 Sort Area(PGA)와 Temp 디스크 사용량을 극적으로 줄여준다!

### 4.3 `MIN` / `MAX` 값 구하기 튜닝 (`FIRST ROW (MIN/MAX)`)
- 인덱스 `[DEPT_NO + SAL]`가 있을 때 `SELECT MAX(SAL) FROM EMP WHERE DEPT_NO = 10`:
  - 인덱스 리프 블록의 **맨 오른쪽 끝 1건**만 읽고 즉시 종료 (`INDEX RANGE SCAN (MIN/MAX)` → 블록 I/O 단 3~4개!).
- **주의:** `MAX(SAL)`과 함께 다른 일반 컬럼(`EMP_NAME`)도 같이 뽑아야 한다면 `MIN/MAX` 스캔 대신 **`INDEX_DESC` + `ROWNUM <= 1` (Top-N 쿼리)** 패턴을 쓰면 똑같이 단 1건만 읽고 끝낼 수 있다!
- **함정:** `SELECT MIN(SAL), MAX(SAL) FROM EMP WHERE DEPT_NO = 10`처럼 **한 쿼리에 `MIN`과 `MAX`를 동시에 쓰면** `FIRST ROW (MIN/MAX)` 최적화가 깨져 인덱스 전체를 다 스캔한다! → `UNION ALL`이나 스칼라 서브쿼리 2개로 분리하면 각각 1건씩만 읽고 끝난다!

---

## 5. Sort Area를 적게 사용하도록 SQL 작성
- 어쩔 수 없이 정렬을 해야 한다면 **정렬 대상 레코드의 길이(Width)를 최소화**한다!
  - `SELECT *`로 50개 컬럼을 들고 정렬하지 말고, **PK와 정렬 컬럼만 인라인 뷰에서 정렬(Top-N)**한 뒤 최종 10건만 원본 테이블과 조인해 나머지 컬럼을 가져온다!
- 가공하지 않은 원래 컬럼(예: `ORD_DT`)으로 정렬 후 최종 `SELECT` 절에서만 `TO_CHAR(ORD_DT, ...)` 변환.

---

## 6. SQLP 단골 출제 포인트 & 함정
1. **인덱스 `[A + B]`가 있을 때, `WHERE A IN (1, 2) ORDER BY B`는 소트를 생략할 수 있다? → (X)**  
   `A = 1` 안에서는 `B`가 정렬되고, `A = 2` 안에서도 `B`가 정렬되지만, **둘을 합친 전체 결과에서는 `B`가 정렬되어 있지 않으므로 `SORT ORDER BY`가 발생**한다!
2. **`SORT ORDER BY STOPKEY`가 실행계획에 나타나면 전체 데이터를 모두 정렬한 뒤 상위 N건만 버리는 방식이므로 Disk Sort가 발생한다? → (X)**  
   `STOPKEY` 알고리즘은 상위 `N`건 크기의 메모리 버퍼만 유지하므로 **전체 데이터를 메모리에 쌓지 않아 Temp(Disk) 소트를 극적으로 방지**한다! (단, 전체 스캔 자체는 수행함 — 스캔까지 멈추려면 인덱스 소트 생략 + `COUNT STOPKEY`!)
3. **인덱스 컬럼에 `NULL`이 허용되어 있을 때, `ORDER BY COL`만 있으면 `INDEX FULL SCAN`으로 소트를 생략할 수 있다? → (X)**  
   단일 B*Tree 인덱스는 `NULL` 행을 저장하지 않으므로, `COL IS NOT NULL` 조건이나 `NOT NULL` 제약이 없으면 **인덱스만으로 전체 결과를 보장할 수 없어 Table Full Scan + Sort**가 발생한다!

---

## 7. 자가 점검 미니 퀴즈

1. **(실기 단골)** `EMP` 테이블(100만 건)에 인덱스 `IDX_EMP(DEPT_NO, HIREDATE)`가 있다. 다음 쿼리에서 `SORT ORDER BY`가 생략되지 않고 발생하는 이유 2가지를 찾아라.
   ```sql
   SELECT EMP_NO, EMP_NAME, HIREDATE
     FROM EMP
    WHERE DEPT_NO IN ('D01', 'D02')
    ORDER BY HIREDATE DESC;
   ```
   *(힌트: `IN` 조건 + `NULL` 가능성 고려!)*
2. **(OX)** 실행계획의 `SORT AGGREGATE`는 `GROUP BY` 없는 집계 쿼리에서 나타나며, 대량의 PGA Sort Area 메모리를 소모한다.

<details>
<summary>정답 및 해설 보기</summary>

1. **이유 1:** 선두 컬럼 `DEPT_NO`가 단일 `=` 조건이 아닌 **`IN` 조건(2개 값)**이므로, `D01`의 `HIREDATE`와 `D02`의 `HIREDATE`가 섞여 전체 정렬이 보장되지 않는다. (해결: `UNION ALL`로 `D01`, `D02` 각각 Top-N 후 합치기)  
   **이유 2 (추가 체크):** 만약 `DEPT_NO`가 단일 `=`였더라도, `HIREDATE` 컬럼이 `NULL` 허용인데 `INDEX FULL SCAN` 상황이라면 `NOT NULL` 보장이 필요하며, 본 쿼리는 `DEPT_NO = ...`이므로 `DEPT_NO`가 `NOT NULL`이라 엔트리는 다 인덱스에 포함된다. 핵심 원인은 **`IN` 조건**!
2. **X** — `SORT AGGREGATE`는 이름만 `SORT`일 뿐 실제 정렬을 수행하지 않고 단일 누적 변수로 계산하므로 Sort Area를 거의 쓰지 않는다.

</details>
