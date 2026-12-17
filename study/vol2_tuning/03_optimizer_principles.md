# [2권 3장] 옵티마이저 원리

> **SQLP 중요도:** `★★★★☆` | **DBA 실무 중요도:** `★★★★★` | **난이도:** `★★★★★`  
> **관련 문서:** [bookindex.md](file:///C:/db/bookindex.md) · [start.md](file:///C:/db/start.md)

---

## 1. 비용 기반 옵티마이저 (CBO)의 동작 원리

옵티마이저(Optimizer)는 SQL을 가장 효율적으로 실행할 실행계획을 찾아내는 오라클의 두뇌다.
과거 규칙 기반(RBO)은 완전히 퇴역했고, 현재는 **비용 기반 옵티마이저(CBO, Cost-Based Optimizer)**가 **통계정보**를 바탕으로 각 후보 실행계획의 **예상 비용(Cost: 예상 I/O + CPU 연산 시간)**을 계산해 가장 낮은 비용의 계획을 선택한다.

### 옵티마이저 3대 구성 모듈
```text
[SQL] ──> 1. Query Transformer (쿼리 변환기: 동등한 더 빠른 SQL로 재작성)
             │
             ▼
          2. Estimator (비용 산정기: 통계정보 기반 Selectivity → Cardinality → Cost 계산)
             │
             ▼
          3. Plan Generator (계획 생성기: 조인 순서/방식/인덱스 후보 조합 생성 및 최적 선택)
```

### 옵티마이저 모드 (`OPTIMIZER_MODE`)
- **`ALL_ROWS` (기본값):** 전체 결과 집합을 가장 빠르게 처리(Throughput 최적화) → 대량이면 Hash 조인, Full Scan 선호.
- **`FIRST_ROWS_n` (`/*+ FIRST_ROWS(10) */`):** 최초 `n`건의 응답 시간 최적화(Response Time 최적화) → 인덱스 스캔, NL 조인, 부분범위처리 선호.

---

## 2. 선택도(Selectivity) · 카디널리티(Cardinality) · 비용(Cost)

SQLP 필기에서 **직접 계산 문제**로 출제되는 핵심 공식들이다!

### 2.1 기본 공식 (균등 분포 & 히스토그램 없음 가정)
- **선택도 (Selectivity):** 전체 레코드 중 조건절에 의해 선택될 예상 비율 ($0 \sim 1$)
  - 등치(`=`) 조건: $\text{Selectivity} = \frac{1}{\text{NDV (Distinct Value 수)}}$
  - NULL이 있는 컬럼: $\text{Selectivity} = \frac{1 - \text{Null 비율}}{\text{NDV}}$
  - 범위 조건(`>`, `<`, `BETWEEN`): $\frac{\text{조건 구간 길이}}{\text{Max Value} - \text{Min Value}}$
  - **AND 결합 (독립 가정):** $S(A \text{ AND } B) = S(A) \times S(B)$
  - **OR 결합:** $S(A \text{ OR } B) = S(A) + S(B) - S(A) \times S(B)$
- **카디널리티 (Cardinality):** 조건을 만족할 예상 결과 건수 (`E-Rows`)
  $$\text{Cardinality} = \text{총 행 수 (Num\_Rows)} \times \text{Selectivity}$$

### 2.2 인덱스 스캔 비용(Cost) 산정 공식 개념
$$\text{Cost} = \text{Blevel (수직 탐색)} + (\text{Leaf Blocks} \times \text{유효 인덱스 선택도}) + (\text{Clustering Factor} \times \text{유효 테이블 선택도})$$
- **핵심 통찰:** 공식에 **Clustering Factor(CF)**가 그대로 곱해진다! 즉, 같은 선택도라도 **CF가 나쁘면 옵티마이저가 계산하는 인덱스 비용이 폭증해 인덱스를 버리고 Table Full Scan을 선택**하게 된다!

---

## 3. 히스토그램 (Histogram)과 통계정보 관리

### 3.1 히스토그램이 왜 필요한가?
- 기본 CBO는 컬럼 값이 **균등 분포(Uniform Distribution)**라고 가정한다.
- 하지만 실무 데이터는 대부분 편향(Skew)되어 있다 (예: 주문 상태 `완료` 99%, `취소요청` 1%).
- **히스토그램**은 컬럼의 실제 값 분포를 버킷(Bucket)에 저장해 두어, `'완료'`일 때는 Full Scan, `'취소요청'`일 때는 Index Scan을 선택하게 돕는다.

### 3.2 히스토그램의 종류 (오라클 12c+ 포함)
1. **도수분포 히스토그램 (Frequency Histogram):** 컬럼의 고유값 개수(NDV) ≤ 버킷 수(기본 254)일 때. 값마다 정확한 빈도수를 저장 → **정확도 최상!**
2. **높이균형 히스토그램 (Height-Balanced Histogram, 11g 이하):** NDV > 버킷 수일 때, 각 버킷에 동일한 건수가 들어가도록 구간 분할 (인기값/비인기값 구분).
3. **하이브리드(Hybrid) / Top-Frequency 히스토그램 (12c+):** 높이균형 히스토그램의 부정확함을 보완한 차세대 히스토그램.

### 3.3 통계정보의 4가지 유형
1. **테이블 통계:** 총 행 수(`NUM_ROWS`), 블록 수(`BLOCKS`), 평균 행 길이(`AVG_ROW_LEN`)
2. **인덱스 통계:** `BLEVEL`, 리프 블록 수(`LEAF_BLOCKS`), 고유 키 수(`DISTINCT_KEYS`), **클러스터링 팩터(`CLUSTERING_FACTOR`)**
3. **컬럼 통계:** `NUM_DISTINCT(NDV)`, `NUM_NULLS`, `LOW_VALUE`, `HIGH_VALUE`, 히스토그램
4. **시스템 통계 (System Statistics):** CPU 속도, Single Block Read 시간(`SREADTIM`), Multiblock Read 시간(`MREADTIM`), 평균 Multiblock Read Count(`MBRC`) → 하드웨어 성능까지 비용 공식에 반영!

---

## 4. 옵티마이저의 한계 (왜 튜닝 전문가가 필요한가?)

옵티마이저가 아무리 발전해도 다음 5가지 상황에서는 카디널리티를 심각하게 오판한다.

1. **부정확한 통계정보:** 대량 적재/삭제 후 통계를 갱신하지 않거나, `LOW_VALUE`/`HIGH_VALUE` 밖의 최신 날짜(Out-of-Range)를 조회할 때 카디널리티를 1건으로 과소평가 → 엉뚱한 NL 조인 선택!
2. **컬럼 간 상관관계 (Column Correlation):**
   - 예: `WHERE 도 = '경기도' AND 시 = '수원시'` — 실제로는 수원시가 100% 경기도에 속하므로 독립이 아닌데, 옵티마이저는 $S(\text{경기도}) \times S(\text{수원시})$로 곱해버려 카디널리티를 터무니없이 작게 추정한다!
   - **해법:** **확장 통계 (Extended Statistics / Column Group)** 생성 (`DBMS_STATS.CREATE_EXTENDED_STATS`) 또는 Dynamic Sampling!
3. **바인드 변수 사용:** 바인드 변수는 파싱 시점에 값을 모르므로 히스토그램을 활용하기 어렵고, Bind Variable Peeking 부작용 발생.
4. **조건절에 연산자/함수 가공:** `WHERE SAL * 12 > 5000`처럼 가공하면 컬럼 통계를 못 쓰고 기본 선택도(5% 등)를 찍어버림.
5. **복잡한 조인/서브쿼리:** 조인 단계가 3~4번 넘어갈수록 카디널리티 추정 오차가 기하급수적으로 누적됨.

---

## 5. SQLP 단골 출제 포인트 & 함정
1. **카디널리티 계산 문제:**
   - 테이블 `100,000건`, `A` 컬럼 NDV = 100 (`NOT NULL`), `B` 컬럼 NDV = 50 (`NOT NULL`)일 때 `WHERE A = 'X' AND B = 'Y'`의 예상 카디널리티는?
   - 풀이: $100,000 \times \frac{1}{100} \times \frac{1}{50} = \mathbf{20\text{건}}$
2. **히스토그램은 모든 컬럼에 무조건 많이 생성할수록 옵티마이저 성능이 좋아진다? → (X)**  
   히스토그램 수집 비용이 늘어나고, 바인드 변수 피킹과 맞물려 **불필요한 실행계획 변동(Plan Instability)**을 유발할 수 있다. 편향 분포(Skew)가 심하고 조건절에 자주 쓰이는 컬럼에만 선별적으로 수집(`METHOD_OPT => 'FOR ALL COLUMNS SIZE SKEWONLY'` 등)하는 것이 DBA 정석이다.
3. **통계정보가 없거나 오래된 테이블에 대해 실행 시점에 소수 블록을 샘플링해 동적으로 통계를 추정하는 기능은?** → **동적 샘플링 (`DYNAMIC_SAMPLING` 힌트 / `OPTIMIZER_DYNAMIC_SAMPLING`)**

---

## 6. 자가 점검 미니 퀴즈

1. **(계산)** 총 행 수가 `500,000`건인 테이블에서 `DEPT_CD`(NDV=10, NULL 없음)와 `JOB_CD`(NDV=5, NULL 없음)가 히스토그램 없이 균등 분포로 가정될 때, `WHERE DEPT_CD = 'D01' AND JOB_CD = 'DEV'`의 예상 카디널리티는?
2. **(객관식)** 다음 중 CBO가 인덱스 스캔 비용(Cost)을 계산할 때 **직접적인 가중치로 반영하는 인덱스 통계 항목**으로, 값이 나쁠수록 Table Full Scan을 유도하는 핵심 지표는?
   - ① `AVG_ROW_LEN`
   - ② `CLUSTERING_FACTOR`
   - ③ `PCT_FREE`
   - ④ `UNDO_RETENTION`
3. **(OX)** 두 컬럼 간에 강한 종속성(상관관계)이 있을 때 CBO는 자동으로 상관관계를 파악해 정확한 카디널리티를 계산한다.

<details>
<summary>정답 및 해설 보기</summary>

1. **`10,000`건** — $500,000 \times \frac{1}{10} \times \frac{1}{5} = 10,000$
2. **② `CLUSTERING_FACTOR`** — 테이블 Random 액세스 예상 비용 계산에 직접 곱해진다.
3. **X** — 기본 CBO는 컬럼 간 독립성을 가정해 선택도를 곱하므로 카디널리티를 과소평가한다. 해결하려면 **확장 통계(Extended Statistics)**를 생성해야 한다.

</details>
