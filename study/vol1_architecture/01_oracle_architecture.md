# [1권 1장] 오라클 아키텍처

> **SQLP 중요도:** `★★★★☆` | **DBA 실무 중요도:** `★★★★★` | **난이도:** `★★★★★`  
> **관련 문서:** [bookindex.md](file:///C:/db/bookindex.md) · [start.md](file:///C:/db/start.md)  
> **학습 진도:** `2026-12-17` — 책 **p.38**까지 완료 *(다음 학습: p.39부터 이어서)*

---

## 1. 기본 아키텍처 (Instance vs Database)

오라클은 **Instance(메모리 + 백그라운드 프로세스)**와 **Database(디스크 파일 집합)**의 조합으로 동작한다.

```text
[Client / App] ──> [Server Process] ──> [SGA (공유 메모리)]
                                          ├─ DB Buffer Cache (데이터 블록 캐싱)
                                          ├─ Shared Pool (Library Cache + Data Dictionary Cache)
                                          └─ Redo Log Buffer (변경 이력 버퍼)
                                        [PGA (세션 전용 메모리: Sort Area, Hash Area)]
                                              │
                         [Background Processes: DBWn, LGWR, CKPT, SMON, PMON]
                                              ▼
                       [Database Files: Datafiles, Online Redo Logs, Control Files]
```

- **DBWn (Database Writer):** Buffer Cache의 Dirty 블록을 데이터 파일로 기록 (커밋 시점이 아닌 **체크포인트, Free 버퍼 부족** 등 비동기 시점에 기록)
- **LGWR (Log Writer):** Redo Log Buffer의 변경 이력을 Online Redo Log 파일에 기록 (**COMMIT 시점에 동기적으로 기록 → Fast Commit의 핵심**)
- **SMON:** 인스턴스 장애 복구(Instance Recovery), 임시 세그먼트 정리
- **PMON:** 비정상 종료된 유저 프로세스 정리, 미커밋 트랜잭션 롤백 및 Lock 해제

---

## 2. DB 버퍼 캐시와 버퍼 Lock

### 2.1 DB 버퍼 캐시 탐색 및 리스트 관리 구조
- 오라클은 디스크 I/O를 줄이기 위해 블록 단위로 메모리에 캐싱한다.
- 특정 블록(DBA: Data Block Address)을 찾을 때 **해시 함수**로 **Hash Bucket**을 찾고, 그 버킷에 연결된 **Hash Chain(연결 리스트)**을 탐색한다.
- **버퍼 상태 3가지:**
  1. **Free Buffer:** 비어있거나 디스크와 내용이 동일해 언제든 덮어써도 되는 재사용 가능한 버퍼
  2. **Dirty Buffer:** 메모리에서 변경되었으나 아직 디스크에 기록되지 않은 버퍼
  3. **Pinned Buffer:** 현재 다른 세션이 읽거나 쓰고 있어 교체할 수 없는 버퍼
- **버퍼 관리 리스트 (LRU & LRUW):** *(고정 크기 블록이라 조각모음 없이 포인터 리스트로 관리)*
  - **핵심 구조:** 버퍼의 상태는 `Free / Dirty / Pinned` **3가지**이지만, 실질적인 관리 리스트는 **`LRU`와 `LRUW` 2가지**뿐이다 (`LRU + LRUW = 전체 DB 버퍼 캐시`). **Pinned 버퍼**는 별도 리스트로 빠지는 것이 아니라, 기존 `LRU` 또는 `LRUW` 리스트에 그대로 매달린 채 버퍼 헤더에 **Buffer Lock(Pin) 처리**를 표시하는 방식으로 물리적으로 관리된다.
  1. **LRU 리스트 (Least Recently Used List):** Free 버퍼와 사용 빈도별 버퍼들을 관리하는 리스트. 서버 프로세스가 디스크에서 새 블록을 적재할 **Free 버퍼**를 찾을 때 끝(Cold 영역)부터 스캔하며, 스캔 중 **Dirty 버퍼**를 발견하면 **LRUW 리스트로 이동**시킨다. *(일정 임계치까지 탐색해도 Free 버퍼를 못 찾으면 DBWn에게 Flush를 요청하며 `free buffer waits` 대기 발생)*
  2. **LRUW 리스트 (Dirty List / Write List):** 아직 디스크에 기록되지 않은 **Dirty 버퍼**들을 모아두는 리스트. **DBWn**이 체크포인트 발생이나 Free 버퍼 부족 시 이 리스트의 Dirty 버퍼들을 Datafile에 기록(Flush)한 뒤, **Free 상태로 전환해 다시 LRU 리스트로 반환**한다.

### 2.2 메모리 직렬화 메커니즘: Latch vs Buffer Lock (Pin)
- **DB 버퍼 캐시 핵심 Latch 2가지:**
  1. **Cache Buffers Chains Latch:** **Hash Chain**을 탐색하거나 변경할 때 체인 구조가 깨지지 않도록 걸리는 초단기 메모리 잠금. (동일 블록을 과도하게 읽는 Hot Block 경합 시 `latch: cache buffers chains` 대기 이벤트 폭증)
  2. **Cache Buffers LRU Chain Latch:** **LRU 리스트 및 LRUW 리스트**를 탐색·변경할 때(Free 버퍼 탐색, Dirty 버퍼의 LRUW 이동, DBWn의 기록 후 리스트 갱신 등) 걸리는 잠금. *(※ LRU와 LRUW 리스트는 별도 래치가 아니라 Working Set 단위의 **`cache buffers lru chain` 래치**가 함께 보호하며, 경합 시 `latch: cache buffers lru chain` 대기 이벤트 발생)*
- **Buffer Lock (Buffer Pin):**
  - 해시 체인에서 원하는 버퍼를 찾은 뒤, 블록 내용을 읽거나(Shared) 수정(Exclusive)하는 동안 다른 세션의 교체(덮어쓰기)나 동시 수정을 막기 위해 버퍼 헤더에 거는 잠금. (**Buffer Lock을 거는 행위 = Pinning**, 그 **결과 상태 = Pinned 버퍼**로 본질은 같다. 경합 시 `buffer busy waits` 대기 이벤트 유발)
  - **동작 순서:** `cache buffers chains` Latch 획득 → 해시 체인 탐색 → 버퍼 헤더에 **Buffer Lock(Pin) 설정(Pinned 상태)** → **Latch 즉시 해제** → 블록 읽기(S)/수정(X) → 작업 완료 후 Latch 재획득 → **Buffer Lock(Pin) 해제** → Latch 해제

---

## 3. Redo와 Undo의 역할

### 3.1 Redo와 Undo의 기본 개념
- **Redo (Re-do, 다시 하기 — Roll Forward):** 장애 발생 시 변경 작업을 그대로 **다시 실행(재현)**하기 위해 블록의 물리적 변경 내역(Change Vector)을 순차적으로 기록해 두는 **변경 이력 로그**. *(테이블·인덱스뿐 아니라 Undo 블록의 변경도 Redo에 기록됨)*
- **Undo (되돌리기 — Rollback & MVCC):** 작업을 **취소(Rollback)**하거나 다른 세션의 **읽기 일관성(과거 시점 조회)**을 제공하기 위해 변경 이전의 원본 데이터(**Before Image**)를 저장하는 영역.
- **인스턴스 장애 복구(SMON) 2단계:**
  1. **1단계 — Roll Forward (Redo):** 마지막 체크포인트 이후의 Redo 로그를 재실행하여, 커밋됐지만 DBWn이 아직 Datafile에 못 쓴 변경분(+ 미커밋 변경분 및 Undo 블록까지)을 장애 직전 메모리 상태 그대로 재현
  2. **2단계 — Rollback (Undo):** 1단계로 살아난 Undo 블록을 이용해, 커밋되지 않은 트랜잭션(DBWn이 미리 써버린 미커밋 찌꺼기 포함)만 원래 값으로 되돌림

| 구분 | **Redo (복구용 — Forward)** | **Undo (취소/읽기 일관성용 — Backward)** |
| :--- | :--- | :--- |
| **목적** | 장애 발생 시 변경사항 재현(Roll Forward) 및 Fast Commit | 롤백(Rollback) 및 **읽기 일관성(MVCC)** 제공 |
| **저장 위치** | Redo Log Buffer → Online Redo Log 파일 *(→ Archived Redo Log)* | Undo 테이블스페이스의 Undo 세그먼트 (데이터 블록 형태) |
| **핵심 원리** | **WAL (Write-Ahead Logging):** 데이터 블록이 디스크에 쓰이기 전에 반드시 Redo가 먼저 기록됨 | 변경 **이전 이미지(Before Image)** 저장. Undo 자체의 변경도 Redo에 기록됨! |
| **커밋과의 관계** | `Log Force at Commit`: 커밋 시점에 LGWR가 즉시 Redo를 디스크에 기록 (Fast Commit) | 커밋 시점에 Undo가 즉시 지워지지 않고, 다른 쿼리의 읽기 일관성을 위해 일정 시간(`UNDO_RETENTION`) 유지됨 |

### 3.2 Redo 로그의 3가지 목적과 Fast Commit
1. **Database Recovery (미디어 복구):** 물리 디스크 장애 시 과거 백업본 + **Archived Redo Log**를 순서대로 재실행해 장애 직전 시점까지 복구
2. **Cache Recovery (인스턴스 복구):** 인스턴스 비정상 종료로 DB 버퍼 캐시의 Dirty 블록이 유실되었을 때, **Online Redo Log**로 Roll Forward하여 복구
3. **Fast Commit (빠른 커밋):** *(별도 커밋 명령이 아닌 오라클 일반 `COMMIT`의 동작 특성)*
   - 대용량 데이터 처리 등에서 커밋 시점에 **DBWn**이 물리 DB(Datafile)에 직접 Random I/O로 기록하면 작업 시간이 매우 오래 걸린다.
   - 따라서 커밋 순간에는 **LGWR**가 Online Redo Log 파일에 변경 이력을 **Sequential I/O로 먼저 기록(`Log Force at Commit`)**하고 즉시 "커밋 완료" 응답을 돌려준다. *(블록 정리도 미루고 Undo 헤더에만 커밋 표시)*
   - **LGWR가 Redo Log Buffer를 Online Redo Log 파일에 기록(Flush)하는 4가지 시점:**
     1. **3초마다** (주기적 기록)
     2. **DBWn 프로세스로부터 신호를 받을 때** *(WAL 원칙: DBWn이 Dirty 블록을 Datafile에 쓰기 전 Redo 선기록 보장)*
     3. **Redo Log Buffer의 1/3이 차거나, Redo 레코드 양이 1MB를 넘을 때**
     4. **사용자가 `COMMIT` 또는 `ROLLBACK` 명령을 날릴 때** (`Log Force at Commit`)
   - **실제 물리 DB(Datafile)에 Dirty 블록이 기록(Flush)되는 작업**은 커밋과 별개로 아래 **DBWn의 4가지 조건**이 발생했을 때 비동기적으로 수행된다:
     1. **체크포인트(CKPT) 발생 시** (예: Redo Log Switch 등)
     2. **Free 버퍼가 부족할 때** (서버 프로세스가 LRU 리스트 탐색 중 임계치 초과)
     3. **LRUW(Dirty) 리스트가 일정 임계치 이상 찼을 때**
     4. **주기적 타임아웃(3초)** 등

---

## 4. 문장수준 읽기 일관성 & Consistent vs Current 모드

### 4.1 문장수준 읽기 일관성 (Statement-Level Read Consistency)
- 오라클의 기본 원칙: **읽기는 쓰기를 막지 않고, 쓰기도 읽기를 막지 않는다.**
- 하나의 SQL이 시작된 시점의 **SCN(System Change Number)**을 기준으로, 쿼리 실행 도중 다른 세션이 데이터를 변경하고 커밋하더라도 **쿼리 시작 시점의 일관된 데이터**만 읽어낸다.
- 만약 읽으려는 블록의 SCN이 내 쿼리의 시작 SCN보다 크다면, 블록 헤더의 **ITL(Interested Transaction List)**을 통해 Undo 블록을 찾아 과거 시점의 **CR(Consistent Read) 블록**을 메모리에서 복제·조립한다.

### 4.2 Consistent 모드 vs Current 모드 읽기
| 구분 | **Consistent 모드 (CR)** | **Current 모드 (CU)** |
| :--- | :--- | :--- |
| **의미** | 쿼리 시작 시점(Snapshot SCN) 기준으로 과거 이미지를 맞춰 읽음 | 시점과 무관하게 **현재 시점의 최신 원본 블록**을 그대로 읽음 |
| **사용 시점** | 일반적인 `SELECT` 조회 | `INSERT / UPDATE / DELETE` 시 **실제 데이터를 갱신할 대상 블록**을 찾을 때 (Lost Update 방지!) |
| **트레이스 지표** | `cr` / `query` | `cu` / `current` |

> **핵심 함정:** `UPDATE` 문은 조건에 맞는 대상을 찾을 때는 **Consistent 모드**로 읽다가, 실제 값을 변경하기 직전에는 **Current 모드**로 최신 블록을 다시 확인한다. (이미 다른 세션이 값을 바꿔 커밋했다면 **Write Consistency**에 따라 문장을 재시작(Restart)할 수 있다.)

---

## 5. 블록 클린아웃(Block Cleanout)과 Snapshot too old

### 5.1 지연된 블록 클린아웃 (Delayed Block Cleanout)
- 대량 데이터를 수정하고 `COMMIT`할 때, 오라클은 빠른 커밋(Fast Commit)을 위해 수정된 모든 블록의 ITL 슬롯에 커밋 정보를 일일이 다 기록하지 않고 **트랜잭션 테이블(Undo 세그먼트 헤더)에만 커밋 표시**를 남긴다.
- 이후 다른 세션이 그 블록을 처음 읽을 때, Undo 헤더를 확인해 "아, 이거 이미 커밋됐네"라고 확인하고 **블록 헤더의 ITL을 정리(Cleanout)**해 준다.
- **부작용:** 단순 `SELECT`만 했는데도 블록을 정리하느라 **Dirty 블록과 Redo가 발생**할 수 있다!

### 5.2 Snapshot too old (`ORA-01555`) 발생 원인과 해결
- **발생 원인 3가지:**
  1. 장시간 수행되는 `SELECT` 쿼리가 과거 시점의 CR 블록을 만들려고 Undo 블록을 찾았는데, **이미 다른 트랜잭션에 의해 Undo 영역이 덮어씌워진(Overwrite) 경우**
  2. **Fetch Across Commit:** 커서를 열어두고 루프를 돌면서 중간중간 `COMMIT`을 수행할 때 (본인이 만든 Undo를 본인이 덮어씀)
  3. **지연된 블록 클린아웃 + Undo 헤더 덮어쓰기:** 오래전 대량 DML 후 커밋된 블록을 뒤늦게 읽으려는데, 커밋 SCN을 확인할 Undo 트랜잭션 테이블 슬롯마저 덮어씌워진 경우
- **해결 방안:**
  - Undo 테이블스페이스 크기 확장 및 `UNDO_RETENTION` 증가
  - SQL 튜닝으로 **쿼리 실행 시간 자체를 단축** (가장 근본적인 해결책)
  - 불필요한 빈번한 커밋 및 Fetch Across Commit 제거
  - 대량 배치 작업 직후 Full Table Scan 등으로 블록 클린아웃 미리 유도

---

## 6. SQLP 단골 출제 포인트 & 함정
1. **COMMIT 시점에 DBWn이 Dirty 블록을 디스크에 쓴다? → (X)**  
   커밋 시점에 동기 기록하는 것은 **LGWR(Redo Log)**이며, DBWn은 비동기(체크포인트 등)로 기록한다.
2. **SELECT 문은 절대 Redo를 발생시키지 않는다? → (X)**  
   **Delayed Block Cleanout**이 발생하면 SELECT 중에도 Redo가 생성될 수 있다.
3. **Undo 데이터 변경은 Redo에 기록되지 않는다? → (X)**  
   Undo 블록 자체도 데이터 블록이므로, 인스턴스 장애 복구 시 미커밋 트랜잭션을 롤백하려면 Undo도 복구되어야 한다. 따라서 **Undo 변경 내역도 반드시 Redo에 기록**된다.

---

## 7. 자가 점검 미니 퀴즈

1. **(OX)** 오라클에서 `UPDATE` 문은 대상 행을 찾을 때와 갱신할 때 모두 Current 모드로만 블록을 읽는다.
2. **(OX)** `ORA-01555 (Snapshot too old)`는 대량 데이터를 수정한 뒤 아무런 변경이 없는 테이블을 장시간 조회할 때도 Delayed Block Cleanout 원인으로 발생할 수 있다.
3. **(단답)** 동시 접속자가 동일한 Hot Block을 반복 조회할 때 해시 체인 탐색 과정에서 주로 발생하는 래치 경합 대기 이벤트 이름은?

<details>
<summary>정답 및 해설 보기</summary>

1. **X** — 조건에 맞는 대상 행을 찾을 때는 **Consistent 모드**로 읽고, 실제 변경 대상 블록을 수정할 때 **Current 모드**로 읽는다.
2. **O** — 커밋 시점에 클린아웃되지 않은 블록을 뒤늦게 읽을 때, Undo 헤더의 트랜잭션 슬롯이 이미 덮어씌워져 커밋 시점(SCN)을 알 수 없게 되면 `ORA-01555`가 발생한다.
3. **`latch: cache buffers chains`** (참고: 버퍼 헤더 자체의 Pin 경합은 `buffer busy waits`)

</details>
