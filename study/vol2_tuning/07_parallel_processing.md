# [2권 7장] 병렬 처리 (Parallel Processing)

> **SQLP 중요도:** `★★★☆☆` | **DBA 실무 중요도:** `★★★★☆` | **난이도:** `★★★★☆`  
> **관련 문서:** [bookindex.md](file:///C:/db/bookindex.md) · [start.md](file:///C:/db/start.md)

---

## 1. 병렬 처리 기본 개념과 프로세스 구조

하나의 대용량 SQL 작업을 여러 개의 서버 프로세스가 나누어 동시에 처리함으로써 **응답 시간(Elapsed Time)을 단축**하는 기술이다.

### 1.1 핵심 구성 요소
- **QC (Query Coordinator):** 병렬 실행을 지시하고, 병렬 서버 프로세스들로부터 최종 결과를 취합해 클라이언트에 전달하는 지휘관(원래 유저의 서버 프로세스).
- **Parallel Server Set (병렬 슬레이브 프로세스):** 실제 데이터를 읽고·정렬하고·조인하는 일꾼 프로세스들.
  - **Producer Set (생산자):** 데이터를 읽어 다음 단계로 분배하는 서버 집합
  - **Consumer Set (소비자):** 분배받은 데이터를 받아 정렬/집계/조인을 수행하는 서버 집합
- **★ 핵심 주의 (프로세스 수 = DOP × 2):**
  - 단순 Full Scan만 병렬로 돌면 `DOP(병렬 도수)`만큼 프로세스가 쓰이지만, `ORDER BY`·`GROUP BY`·`JOIN`처럼 **데이터 재분배(Inter-Operation 병렬성)**가 필요하면 **Producer Set + Consumer Set 2개 세트가 동시에 할당되어 총 `DOP × 2`개의 프로세스**가 가동된다!

### 1.2 Intra-Operation vs Inter-Operation 병렬성
- **Intra-Operation 병렬성:** 하나의 작업(예: Table Full Scan)을 여러 프로세스가 서로 독립적인 Granule(블록 범위 또는 파티션)로 나눠 **동시에 수행**하는 것.
- **Inter-Operation 병렬성:** Producer가 읽은 데이터를 **테이블 큐(Table Queue, `PX SEND / PX RECEIVE`)**라는 파이프라인을 통해 Consumer에게 **실시간으로 넘겨주며 동시 병행 처리**하는 것.

---

## 2. 데이터 재분배 (Table Queue) 5가지 방식

Producer가 읽은 데이터를 Consumer에게 어떻게 분배하느냐를 실행계획의 `PX SEND ...` 항목으로 확인한다.

| 실행계획 표시 (`PX SEND`) | 분배 방식 | 주요 사용처 |
| :--- | :--- | :--- |
| **`PX SEND RANGE`** | 키 값의 **범위(Range)** 기준으로 분배 | **병렬 `ORDER BY`** (각 Consumer가 자기 범위만 정렬해 QC에 순서대로 전달!) |
| **`PX SEND HASH`** | 조인/그룹 키에 **해시 함수** 적용해 같은 키는 같은 Consumer로 전송 | **병렬 `GROUP BY`**, **병렬 Hash/Sort Merge 조인** |
| **`PX SEND BROADCAST`** | Producer가 읽은 **작은 테이블 전체를 모든 Consumer에게 복제 전송** | **작은 테이블 + 큰 테이블 병렬 조인** (큰 테이블은 재분배 안 해도 됨!) |
| **`PX SEND ROUND-ROBIN`** | 키와 무관하게 순환하며 균등 분배 | 단순 데이터 분산 |
| **`PX SEND QC (RANDOM / ORDER)`** | 최종 결과를 QC에게 전달 | 병렬 처리의 마지막 단계 (`ORDER BY` 있으면 `ORDER`, 없으면 `RANDOM`) |

---

## 3. 병렬 조인과 `PQ_DISTRIBUTE` 힌트 (★ SQLP 필기 핵심!)

대용량 두 테이블(`A`, `B`)을 병렬로 조인할 때, **양쪽 테이블의 파티션 여부**와 **크기 차이**에 따라 어떤 분배 방식을 선택하느냐가 성능의 핵심이다.

### 3.1 `PQ_DISTRIBUTE` 힌트 문법
```sql
/*+ LEADING(A B) USE_HASH(B) PARALLEL(A 4) PARALLEL(B 4)
    PQ_DISTRIBUTE(B, <A의 분배방식>, <B의 분배방식>) */
```
*(주의: 첫 번째 인자는 **Inner(후행) 테이블 `B`**, 두 번째 인자는 **Outer(`A`) 분배 방식**, 세 번째 인자는 **Inner(`B`) 분배 방식**!)*

### 3.2 4가지 핵심 병렬 조인 패턴 (필수 암기!)

| 패턴 (`PQ_DISTRIBUTE` 옵션) | 적용 조건 (파티션 / 크기) | 동작 원리 & 장점 |
| :--- | :--- | :--- |
| **1. `NONE, NONE`** *(Full Partition-Wise Join)* | **양쪽 테이블 모두 조인 키로 동일하게 파티셔닝**되어 있을 때 | 데이터 **재분배(Table Queue) 0!** 각 프로세스가 짝이 맞는 파티션 쌍끼리 독립적으로 조인 → **최강의 성능!** |
| **2. `PARTITION, NONE`** 또는 **`NONE, PARTITION`** *(Partial Partition-Wise Join)* | **한쪽 테이블만 조인 키로 파티셔닝**되어 있을 때 | 파티션된 쪽(`NONE`)은 가만히 있고, **반대쪽만 파티션 기준에 맞춰 재분배(`PARTITION`)**하여 조인 |
| **3. `BROADCAST, NONE`** 또는 **`NONE, BROADCAST`** | **한쪽 테이블(또는 결과 집합)이 매우 작고** 반대쪽이 매우 클 때 | 작은 쪽을 모든 Consumer에게 **복제(`BROADCAST`)**하고, 큰 쪽은 재분배 없이(`NONE`) 각자 읽은 데이터로 즉시 조인! *(단, 작은 쪽이 생각보다 크면 메모리/네트워크 폭탄!)* |
| **4. `HASH, HASH`** | **양쪽 모두 크고, 조인 키로 파티셔닝되어 있지 않을 때** | 양쪽 테이블 모두 조인 키로 **해시 분배(`HASH`)**하여 같은 키끼리 같은 Consumer에서 조인 (가장 범용적) |

---

## 4. 병렬 처리 실무 주의사항 (DBA 필수 상식)

1. **OLTP 환경에서 병렬 처리 절대 남용 금지!**
   - 병렬 쿼리는 CPU와 디스크 I/O를 독점하고 `Direct Path Read`를 사용하므로, 동시 사용자가 많은 OLTP에서 쓰면 시스템 전체가 마비된다. **야간 배치 / DW / 대용량 통계 전용**으로 사용!
2. **병렬 DML (`INSERT/UPDATE/DELETE`) 활성화 조건:**
   - `/*+ PARALLEL */` 힌트만 쓰면 `SELECT`만 병렬로 돌고 DML 자체는 직렬로 돈다!
   - DML까지 병렬로 돌리려면 반드시 세션에서 **`ALTER SESSION ENABLE PARALLEL DML;`**을 선언해야 하며, **Direct Path Insert**로 동작하므로 **테이블에 Exclusive(X) 락**이 걸린다.
3. **병렬 인덱스 스캔 주의:**
   - 일반 비파티션 인덱스에 `/*+ PARALLEL_INDEX */`를 주면 병렬 처리가 안 된다! **`PARALLEL_INDEX`는 파티션 인덱스**에서만 제대로 동작한다. (비파티션 인덱스는 `INDEX_FFS`와 조합 시에만 병렬 가능)
4. **병목 지점 (Parallel Skew):**
   - 특정 조인/그룹 키에 NULL이나 특정 값이 몰려 있으면(`HASH` 분배 시), 1개의 Consumer 프로세스만 혼자 90%의 데이터를 처리하느라 병렬 효과가 완전히 사라진다!

---

## 5. SQLP 단골 출제 포인트 & 함정
1. **`/*+ PARALLEL(T 4) */`로 `ORDER BY`가 포함된 쿼리를 실행하면 최대 4개의 병렬 서버 프로세스가 사용된다? → (X)**  
   `ORDER BY`는 데이터 재분배(Inter-Operation)가 필요하므로 Producer 4개 + Consumer 4개 = **총 8개(`DOP × 2`)의 병렬 서버 프로세스**가 할당된다!
2. **`PQ_DISTRIBUTE(B, BROADCAST, NONE)`은 `B` 테이블을 모든 프로세스에게 Broadcast 한다는 의미다? → (X)**  
   순서 함정! `PQ_DISTRIBUTE(후행테이블, 선행분배, 후행분배)`이므로 `BROADCAST`는 **선행(Outer) 테이블 `A`**, `NONE`은 **후행(Inner) 테이블 `B`**에 적용된다!
3. **병렬 `Table Full Scan`은 DB 버퍼 캐시를 거쳐 읽으므로 캐시 오염을 일으킨다? → (X)**  
   병렬 Full Scan은 버퍼 캐시를 경유하지 않고 **`Direct Path Read`**로 디스크에서 PGA로 직접 읽는다! (단, 그 직전에 해당 테이블의 Dirty 블록을 디스크에 내리는 **세그먼트 체크포인트**가 발생한다.)

---

## 6. 자가 점검 미니 퀴즈

1. **(객관식)** 대용량 테이블 `SALES`(1억 건, 비파티션)와 소량 테이블 `CODE`(500건, 비파티션)를 `LEADING(CODE SALES) USE_HASH(SALES)`로 병렬 조인하려 한다. 큰 테이블 `SALES`의 데이터 재분배를 피하기 위한 가장 알맞은 `PQ_DISTRIBUTE` 힌트는?
   - ① `PQ_DISTRIBUTE(SALES, BROADCAST, NONE)`
   - ② `PQ_DISTRIBUTE(SALES, NONE, BROADCAST)`
   - ③ `PQ_DISTRIBUTE(SALES, NONE, NONE)`
   - ④ `PQ_DISTRIBUTE(CODE, BROADCAST, NONE)`
2. **(OX)** 양쪽 테이블이 모두 조인 키로 동일하게 파티셔닝되어 있을 때 `Full Partition-Wise Join`이 수행되면, 테이블 큐(Table Queue)를 통한 프로세스 간 데이터 재분배가 발생하지 않는다.

<details>
<summary>정답 및 해설 보기</summary>

1. **①** — 후행 테이블은 `SALES`, 선행 테이블(`CODE`, 500건)을 `BROADCAST`, 후행 테이블(`SALES`, 1억 건)을 `NONE`으로 지정해야 하므로 `PQ_DISTRIBUTE(SALES, BROADCAST, NONE)`이 정답이다!
2. **O** — `NONE, NONE` 분배로, 같은 파티션 번호 쌍끼리 각 병렬 프로세스가 독립 조인하므로 재분배 비용이 0이 되어 가장 빠르다.

</details>
