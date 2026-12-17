# [2권 6장] 파티셔닝 (Partitioning)

> **SQLP 중요도:** `★★★★☆` | **DBA 실무 중요도:** `★★★★★` | **난이도:** `★★★☆☆`  
> **관련 문서:** [bookindex.md](file:///C:/db/bookindex.md) · [start.md](file:///C:/db/start.md)

---

## 1. 파티셔닝의 목적 (성능 + 관리성)

수억 건이 쌓이는 대용량 테이블을 논리적으로는 하나의 테이블로 다루면서, **물리적으로는 여러 세그먼트(파티션)로 분할 저장**하는 기술이다.
1. **성능(Performance):** 쿼리 조건에 해당하는 파티션만 골라 읽는 **파티션 Pruning**으로 Full Scan / 인덱스 스캔 범위를 1/N로 축소 + 병렬 처리 효율 극대화.
2. **관리성(Manageability):** 5년 지난 이력 데이터를 `DELETE`하면 수 시간 동안 Undo/Redo 폭탄이 터지지만, 월별 파티션은 **`ALTER TABLE ... DROP PARTITION`**으로 **1초 만에 삭제** 완료! (파티션 단위 백업/복구/압축 가능)

---

## 2. 테이블 파티셔닝 4가지 유형

| 유형 | 분할 기준 | 특징 및 대표 사용처 |
| :--- | :--- | :--- |
| **Range 파티셔닝** | 연속된 값의 **범위** (날짜, 금액, 시퀀스) | **가장 많이 사용!** 월별/일별 거래 이력, 로그 테이블 (`MAXVALUE` 파티션 활용) |
| **Hash 파티셔닝** | 파티션 키에 **해시 함수** 적용해 균등 분배 | 범위 기준이 없을 때 데이터 균등 분산, I/O 경합 완화 (`=`/`IN` 조건에서만 Pruning 가능! 범위 조건 불가!) |
| **List 파티셔닝** | 명시적인 **이산 값 목록** (지역, 코드, 법인) | `'SEOUL'`, `'BUSAN'` 등 명확한 카테고리별 분할 (`DEFAULT` 파티션 활용) |
| **Composite 파티셔닝** | 두 가지 방식 조합 (`Range-Hash`, `Range-List`, `Range-Range`) | 예: 월별 `Range`로 관리성 확보 + 그 안에서 고객ID `Hash`로 병렬 조인/I/O 분산 극대화! |

---

## 3. 파티션 Pruning (Partition Pruning)

옵티마이저가 조건절을 분석해 **필요 없는 파티션을 스캔 대상에서 아예 제외**하는 핵심 기능이다.

### 3.1 정적(Static) Pruning vs 동적(Dynamic) Pruning
- **정적 Pruning:** SQL 파싱(컴파일) 시점에 액세스할 파티션 번호가 확정됨 (리터럴 상수 조건: `WHERE ORD_DT BETWEEN '20270101' AND '20270131'`).
  - 실행계획: `PSTART = 1`, `PSTOP = 1` (실제 숫자 표시)
- **동적 Pruning:** 바인드 변수(`WHERE ORD_DT = :DT`)나 **NL 조인의 조인 조건**, 서브쿼리 결과에 의해 **실행 시점(Runtime)**에 액세스할 파티션이 결정됨.
  - 실행계획: `PSTART = KEY`, `PSTOP = KEY` (또는 `ROW LOCATION`)

### 3.2 파티션 Pruning이 깨지는 대표 실수 (★ 시험 단골!)
1. **파티션 키 컬럼 가공:** `WHERE SUBSTR(ORD_DT, 1, 6) = '202701'` → **모든 파티션을 다 읽음 (`PARTITION RANGE ALL`)!**
   - 해결: `WHERE ORD_DT BETWEEN '20270101' AND '20270131'`
2. **묵시적 형변환:** `VARCHAR2` 파티션 키에 숫자 비교, 또는 `DATE` 파티션 키에 `TO_CHAR(ORD_DT, ...)` 가공.
3. **Hash 파티션에 범위 조건(`BETWEEN`, `>`, `<`) 사용:** 해시 함수는 순서가 없으므로 `=` 또는 `IN` 조건에서만 Pruning 가능!

---

## 4. 인덱스 파티셔닝 (★ SQLP 필기 최빈출 4가지 조합!)

파티션 테이블에 생성하는 인덱스는 **테이블과 1:1 종속 여부(Local vs Global)**와 **인덱스 선두 컬럼이 파티션 키인지 여부(Prefixed vs Non-Prefixed)**로 4가지로 나뉜다.

| 인덱스 유형 | 구조 및 특징 | 관리성 (Drop/Truncate 시) | 주의사항 & 제약 조건 |
| :--- | :--- | :---: | :--- |
| **Local Prefixed** | 테이블 파티션과 **1:1 매핑** + 인덱스 **선두 = 파티션 키** | **최상** (자동 동기화, Unusable 없음) | 파티션 Pruning + 인덱스 범위 스캔 모두 우수 |
| **Local Non-Prefixed** | 테이블 파티션과 **1:1 매핑** + 인덱스 **선두 ≠ 파티션 키** | **최상** (자동 동기화) | **★ 조건절에 파티션 키가 없으면 모든 파티션 인덱스를 전부 탐색(Probe)해야 함!** (파티션 수 많으면 OLTP I/O 폭발!) |
| **Global Prefixed** | 테이블과 **독립적**인 파티션 기준 + 인덱스 **선두 = 인덱스 파티션 키** | **나쁨** (테이블 파티션 Drop 시 `UPDATE GLOBAL INDEXES` 없으면 **UNUSABLE** 상태!) | 테이블 파티션 키와 다른 조건으로 OLTP 단건 조회가 많을 때 유리 |
| **Global Non-Prefixed** | **오라클에서 지원하지 않음!** | - | 시험 보기에 나오면 즉시 오답 처리! |

> **★ SQLP 절대 암기 규칙 (Unique Index 제약):**
> - **Local Unique Index (PK 포함)**를 만들려면 **반드시 테이블의 파티션 키 컬럼이 인덱스 구성 컬럼에 포함**되어 있어야 한다! (파티션 키가 없으면 파티션 간 중복 검사를 할 수 없기 때문)
> - 만약 PK에 파티션 키를 넣을 수 없다면? → **Global (또는 비파티션) Unique Index**로 생성해야 한다!

---

## 5. SQLP 단골 출제 포인트 & 함정
1. **Hash 파티션 테이블에서 `WHERE PART_KEY BETWEEN 10 AND 20` 조건을 주면 파티션 Pruning이 발생한다? → (X)**  
   Hash 파티션은 **`=` 또는 `IN` 조건**에서만 Pruning이 가능하다.
2. **오라클은 `Global Non-Prefixed` 파티션 인덱스를 지원한다? → (X)**  
   지원하지 않는다! (`Local Prefixed`, `Local Non-Prefixed`, `Global Prefixed`, 그리고 일반 비파티션 인덱스만 존재)
3. **테이블 파티션을 `DROP PARTITION` 할 때 Local 인덱스는 `UNUSABLE` 상태가 되어 재구축(Rebuild)해야 한다? → (X)**  
   `DROP PARTITION` 시 **`UNUSABLE`이 되는 것은 Global 인덱스(및 비파티션 인덱스)**다! Local 인덱스는 해당 파티션 인덱스도 함께 깔끔하게 삭제되므로 관리성이 압도적으로 좋다.

---

## 6. 자가 점검 미니 퀴즈

1. **(객관식)** 월별 Range 파티션 테이블 `ORDERS` (파티션 키: `ORD_YM`, 60개 파티션)에 `Local Non-Prefixed` 인덱스 `(CUST_ID)`를 생성했다. `WHERE CUST_ID = 'C001'` (파티션 키 조건 없음) 쿼리를 실행할 때 발생하는 현상은?
   - ① 정적 파티션 Pruning으로 1개 파티션 인덱스만 탐색한다
   - ② 60개 모든 파티션의 인덱스를 각각 수직 탐색(60번 프로브)해야 해 OLTP 성능이 저하된다
   - ③ 인덱스가 자동으로 `UNUSABLE` 상태가 된다
   - ④ 오라클이 `Global Non-Prefixed` 인덱스로 자동 변환한다
2. **(OX)** 파티션 키가 `ORD_YM`인 Range 파티션 테이블에서, `ORD_NO` 단일 컬럼만으로 `Local Unique Index`를 생성할 수 있다.

<details>
<summary>정답 및 해설 보기</summary>

1. **②** — 조건절에 파티션 키(`ORD_YM`)가 없으므로 파티션 Pruning이 불가능해 **60개 파티션 인덱스를 전부 다 뒤져야** 한다(`PARTITION RANGE ALL`). 이런 조회가 OLTP의 주력이라면 비파티션/Global 인덱스나 쿼리에 `ORD_YM` 조건 추가가 필요하다.
2. **X** — **Local Unique Index**는 반드시 **파티션 키(`ORD_YM`)를 인덱스 컬럼에 포함**해야 생성할 수 있다.

</details>
