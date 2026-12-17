# [1권 6장] I/O 효율화 원리

> **SQLP 중요도:** `★★★★★` | **DBA 실무 중요도:** `★★★★★` | **난이도:** `★★★☆☆`  
> **관련 문서:** [bookindex.md](file:///C:/db/bookindex.md) · [start.md](file:///C:/db/start.md)

---

## 1. SQL 튜닝의 제1원칙: "블록 I/O를 줄여라"

오라클에서 데이터 입출력의 최소 단위는 행(Row)이 아니라 **블록(Block, 기본 8KB)**이다.
- 1개의 행(100바이트)을 읽더라도 오라클은 **반드시 8KB 블록 전체를 읽는다.**
- **Logical I/O (메모리 I/O):** DB 버퍼 캐시에서 블록을 읽는 횟수 (`query + current`). 메모리라 빠르다고 착각하기 쉽지만, 매 블록마다 **해시 체인 탐색 + Latch/Pin 획득**이라는 CPU 연산과 직렬화 경합이 수반된다.
- **Physical I/O (디스크 I/O):** 버퍼 캐시에 블록이 없어 디스크에서 읽어 버퍼 캐시에 적재하는 횟수 (`disk`).
- **핵심 진리:** Physical I/O는 통제 불가능한 변수(버퍼 캐시 상태)에 따라 매번 달라지지만, **Logical I/O는 SQL과 인덱스로 100% 통제 가능**하다. **Logical I/O를 줄이면 Physical I/O와 CPU, Latch 경합이 모두 동시에 줄어든다!**

---

## 2. Single Block I/O vs Multiblock I/O

| 구분 | **Single Block I/O** | **Multiblock I/O** |
| :--- | :--- | :--- |
| **읽기 단위** | 한 번의 I/O Call로 **1개 블록** 읽기 | 한 번의 I/O Call로 인접한 **여러 블록** 한 번에 읽기 (`DB_FILE_MULTIBLOCK_READ_COUNT`, 보통 16~128개) |
| **주요 사용처** | **인덱스 스캔**, 인덱스 경유 **테이블 Random 액세스** | **Table Full Scan**, **Index Fast Full Scan** |
| **대기 이벤트** | `db file sequential read` | `db file scattered read` |
| **유리한 상황** | 소량 데이터 추출 (OLTP), 부분범위처리 | 대량 데이터 추출 (배치/집계, 보통 테이블의 **5~20% 이상** 조회 시) |

> **실무 핵심 통찰:**  
> Multiblock I/O는 하나의 익스텐트(Extent) 경계를 넘지 못한다. 또한 같은 블록을 두 번 읽지 않고 익스텐트 단위로 훑기 때문에, **테이블 전체의 15~20% 이상을 읽을 때는 인덱스를 타고 블록을 중복 Random 액세스하는 것보다 Table Full Scan이 훨씬 빠르다!**

---

## 3. Sequential 액세스 vs Random 액세스

- **Sequential 액세스:** 물리적/논리적으로 연결된 순서대로 쭉 따라 읽는 방식 (Table Full Scan, 인덱스 리프 블록 스캔).
- **Random 액세스:** 레코드 하나를 읽기 위해 **ROWID를 들고 매번 새로운 블록으로 점프**해 읽는 방식 (인덱스 → 테이블 액세스).
- **튜닝 전략 2가지:**
  1. **Sequential 액세스의 선택도(Selectivity) 높이기:** 읽은 총 건수 대비 최종 결과 건수 비율을 높인다 (예: 파티셔닝, 인덱스 선두 컬럼 최적화).
  2. **Random 액세스 발생량 줄이기:** 인덱스 컬럼 추가로 테이블 액세스 자체를 없애거나(Covered Index), 클러스터링 팩터 개선, 대량이면 과감히 Full Scan/Hash 조인 전환!

---

## 4. Prefetch & Direct Path I/O

### 4.1 Prefetch
- 디스크 I/O 대기 횟수를 줄이기 위해, **곧 읽게 될 블록들을 미리 한 번의 I/O Call로 버퍼 캐시에 적재**해 두는 기능.
  - **테이블 Prefetch:** 인덱스 리프 블록에 나열된 ROWID들을 미리 보고, 앞으로 Random 액세스할 테이블 블록들을 한 번에 읽어옴 (`db file parallel read`).
  - **인덱스 Prefetch:** 인덱스 브랜치 블록을 보고 곧 읽을 리프 블록들을 미리 읽어옴.

### 4.2 Direct Path I/O
- **일반 I/O:** 디스크 → **DB 버퍼 캐시** → PGA (버퍼 캐시 탐색/Latch 경합 발생, 대용량 스캔 시 기존 OLTP용 버퍼 캐시를 오염시킴).
- **Direct Path I/O:** **DB 버퍼 캐시를 거치지 않고 디스크 ↔ PGA 간 직접 I/O!**
- **발생 대표 사례 3가지:**
  1. **병렬 쿼리(Parallel Full Scan):** `direct path read`
  2. **Temp 테이블스페이스 읽기/쓰기:** 대용량 Sort/Hash가 PGA를 넘칠 때 (`direct path write temp` / `direct path read temp`)
  3. **Direct Path Insert (`/*+ APPEND */`):** 버퍼 캐시와 Freelist 탐색을 건너뛰고 테이블의 **HWM(High-Water Mark) 너머 새 영역에 고속 적재** (`NOLOGGING`과 조합 시 Redo까지 최소화! 단, 적재 중 테이블에 Exclusive Lock(TM X-Lock)이 걸려 다른 DML이 전면 차단되므로 야간 배치에서만 사용!)

---

## 5. RAC 캐시 퓨전(Cache Fusion)과 Result Cache

### 5.1 RAC (Real Application Clusters) 캐시 퓨전
- 여러 대의 서버(노드)가 하나의 공유 디스크를 바라보는 클러스터 환경.
- 노드 A가 필요한 블록이 노드 B의 버퍼 캐시에 있다면, 디스크를 거치지 않고 **고속 인터커넥트 네트워크를 통해 메모리 간 블록을 직접 전송**하는 기술이 **Cache Fusion**이다.
- **튜닝 관점 핵심:** RAC 환경에서는 동일 블록을 여러 노드가 동시에 수정하면 노드 간 블록 전송 대기(`gc buffer busy`, `gc cr/current block` 대기 이벤트)가 폭증한다. 따라서 **업무/파티션별 노드 분리(Service Affinity)** 및 **시퀀스 `CACHE` 크기 확대 (`NOORDER`)**가 매우 중요하다!

### 5.2 Result Cache (11g+)
- 블록 자체가 아니라 **SQL 쿼리의 최종 결과 집합 자체를 Shared Pool(Result Cache Memory)에 캐싱**하는 기능 (`/*+ RESULT_CACHE */`).
- **적합한 곳:** 변경(DML)은 거의 없는데(예: 공통 코드, 기준 정보, 일일 집계) 수많은 세션이 반복 조회하는 쿼리.
- **주의:** 참조 테이블에 DML이 발생하면 캐시가 즉시 무효화(Invalidation)되므로, DML이 잦은 테이블에 쓰면 오히려 캐시 관리 경합만 커진다.

---

## 6. SQLP 단골 출제 포인트 & 함정
1. **버퍼 캐시 히트율(BCHR)이 99.9%라면 해당 SQL은 완벽하게 튜닝된 것이다? → (X)**  
   불필요한 인덱스/NL 조인으로 동일 블록을 수십만 번 반복해서 메모리에서 읽어도 BCHR은 99.9%가 나온다. 핵심은 히트율이 아니라 **Logical I/O 총량 자체를 줄이는 것**이다.
2. **`/*+ APPEND */` 힌트를 사용한 Direct Path Insert는 OLTP 환경에서 동시성을 높여준다? → (X)**  
   Direct Path Insert는 **테이블에 Exclusive(X) 락**을 걸고 HWM 위에 쓰기 때문에, 다른 세션의 모든 DML을 블로킹하므로 **배치 전용**이다! (또한 삭제된 빈 공간(Freelist)을 재사용하지 않아 공간 낭비 가능)
3. **Multiblock I/O는 익스텐트(Extent) 경계를 넘어 연속된 여러 익스텐트를 한 번에 읽을 수 있다? → (X)**  
   한 번의 Multiblock I/O는 **하나의 익스텐트 경계 내**에서만 동작한다.

---

## 7. 자가 점검 미니 퀴즈

1. **(객관식)** 다음 중 DB 버퍼 캐시를 경유하지 않고 Direct Path I/O 방식으로 동작하는 사례로 옳지 **않은** 것은?
   - ① 병렬 쿼리(Parallel Query)를 이용한 Table Full Scan
   - ② PGA 크기를 초과한 대용량 Hash Join의 Temp 영역 쓰기/읽기
   - ③ `/*+ APPEND */` 힌트를 이용한 `INSERT /*+ APPEND */ INTO ... SELECT ...`
   - ④ 일반 `INSERT /*+ APPEND */ INTO ... VALUES (...)` 단건 입력
2. **(OX)** RAC 환경에서 시퀀스 생성 시 `ORDER` 옵션을 주고 `CACHE` 값을 작게 잡으면 노드 간 경합이 줄어들어 성능이 향상된다.
3. **(단답)** Direct Path Insert 수행 시 오라클이 기존 Freelist를 무시하고 데이터를 적재하기 시작하는 블록 경계 지점을 무엇이라 하는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **④** — `INSERT ... VALUES`에는 `/*+ APPEND */` 힌트가 무시된다! (`APPEND_VALUES` 힌트를 별도로 써야 Direct Path로 동작하며, 일반 `APPEND`는 `INSERT ... SELECT`에서만 동작)
2. **X** — 정반대! RAC에서 `ORDER` + 작은 `CACHE`는 노드 간 시퀀스 동기화 경합(`DFS lock handle` / `SQ enqueue`)을 극심하게 유발한다. `NOORDER` + 넉넉한 `CACHE`가 정석이다.
3. **HWM (High-Water Mark)**

</details>
