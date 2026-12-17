# [1권 2장] 트랜잭션과 Lock

> **SQLP 중요도:** `★★★★★` | **DBA 실무 중요도:** `★★★★★` | **난이도:** `★★★★☆`  
> **관련 문서:** [bookindex.md](file:///C:/db/bookindex.md) · [start.md](file:///C:/db/start.md)

---

## 1. 트랜잭션 동시성 제어와 격리 수준 (Isolation Level)

동시성(Concurrency)을 높이면 데이터 일관성(Consistency)이 깨지기 쉽고, 일관성을 강하게 잠그면 동시성이 떨어진다. SQL 표준은 3가지 이상 현상과 4단계 격리 수준을 정의한다.

### 1.1 3가지 동시성 이상 현상
1. **Dirty Read:** 아직 **커밋되지 않은** 다른 트랜잭션의 변경 데이터를 읽음 (롤백 시 존재하지 않은 데이터를 읽은 꼴)
2. **Non-Repeatable Read:** 한 트랜잭션 안에서 같은 행을 두 번 읽었는데, 그사이 다른 세션의 `UPDATE/DELETE + COMMIT`으로 **값이 달라짐**
3. **Phantom Read:** 같은 조건으로 범위 조회를 두 번 했는데, 그사이 다른 세션의 `INSERT + COMMIT`으로 **없던 행(유령 행)이 나타남**

### 1.2 격리 수준 비교 (오라클 기준 포함)
| 격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read | 오라클 지원 여부 |
| :--- | :---: | :---: | :---: | :--- |
| **Read Uncommitted** | 발생 | 발생 | 발생 | 미지원 |
| **Read Committed** | 방지 | 발생 | 발생 | **오라클 기본값 (문장수준 읽기 일관성)** |
| **Repeatable Read** | 방지 | 방지 | 발생 | 미지원 *(MySQL InnoDB 기본값)* |
| **Serializable** | 방지 | 방지 | 방지 | 지원 (트랜잭션 수준 읽기 일관성, 충돌 시 `ORA-08177`) |

> **오라클의 차별점:** 오라클은 `Read Committed`에서도 **Undo 기반 MVCC**를 사용하므로 읽기 시 공유 락(Shared Lock)을 걸지 않는다. `Serializable`로 설정하면 트랜잭션 시작 SCN 기준으로 모든 쿼리가 동작하며, 이미 변경된 행을 갱신하려 하면 `ORA-08177: can't serialize access for this transaction` 에러를 발생시킨다.

---

## 2. 비관적 동시성 제어 vs 낙관적 동시성 제어

실무 SI(재고 차감, 예약, 계좌 이체, 정산)에서 Lost Update(갱신 분실)를 막기 위한 두 가지 핵심 전략이다.

### 2.1 비관적 동시성 제어 (Pessimistic Concurrency Control)
- **전제:** "충돌이 자주 발생할 것이다." → **읽는 시점에 미리 Lock을 건다.**
- **구현:** `SELECT ... FOR UPDATE [NOWAIT | WAIT n | SKIP LOCKED]`
- **장점:** 데이터 정합성이 강력하게 보장됨.
- **단점:** 락 대기 시간 증가로 동시성 저하, 데드락 위험 존재.
- **실무 팁:** `FOR UPDATE`만 쓰면 무한 대기할 수 있으므로 **`NOWAIT`**(즉시 에러 반환)이나 **`WAIT 3`**(3초 대기 후 에러) 옵션을 사용하는 것이 안전하다.

### 2.2 낙관적 동시성 제어 (Optimistic Concurrency Control)
- **전제:** "충돌은 드물게 발생할 것이다." → **조회 시 Lock을 걸지 않고, UPDATE 시점에 변경 여부를 검증한다.**
- **구현:** `VERSION` 번호 컬럼 또는 최종 수정일시(`MOD_DT`)를 `WHERE` 절에 포함
  ```sql
  UPDATE PRODUCT
     SET STOCK_QTY = STOCK_QTY - :BUY_QTY,
         VERSION   = VERSION + 1
   WHERE PROD_ID = :PROD_ID
     AND VERSION = :PREV_VERSION; -- 조회했던 버전과 같을 때만 갱신!
  ```
- **처리:** `SQL%ROWCOUNT = 0`이면 다른 사용자가 먼저 수정한 것이므로, 사용자에게 재조회 안내 또는 애플리케이션 레벨에서 재시도(Retry).
- **적합한 곳:** 조회 후 사용자가 화면에서 입력·수정하는 시간이 긴 업무(게시글 수정, 주문 상태 변경 등).

---

## 3. 오라클 Lock 메커니즘 (TX Lock vs TM Lock)

오라클은 타 DBMS와 달리 **Row Lock을 메모리의 별도 Lock 테이블에 관리하지 않고, 데이터 블록 자체(ITL 슬롯 + 행 헤더의 Lock Byte)에 기록**한다. 따라서 수백만 건을 갱신해도 **Lock Escalation(행 락 → 테이블 락 승격)이 발생하지 않는다.**

### 3.1 DML Lock의 두 축
1. **TX Lock (트랜잭션 락 — Row Level):**
   - 트랜잭션이 처음 데이터를 변경할 때 Undo 세그먼트 헤더의 트랜잭션 테이블 슬롯을 할당받으며 획득한다.
   - 다른 세션이 **이미 잠긴 행을 수정**하려 하면 `enq: TX - row lock contention` 대기 이벤트가 발생한다.
   - **TX Lock이 발생하는 대표 상황:**
     - 동일 행에 대한 동시 `UPDATE / DELETE`
     - **Unique 인덱스(PK/UK)에 동일 키 값을 동시 `INSERT`** (커밋 전까지 후행 세션 대기)
     - **Bitmap 인덱스** 키 값 변경 (비트맵 세그먼트 범위 전체가 잠겨 OLTP에서 심각한 경합 유발!)
     - **ITL 슬롯 부족** (블록 내 동시 갱신 트랜잭션 수가 ITL 슬롯을 초과할 때 `enq: TX - allocate ITL entry`)
2. **TM Lock (테이블 락 — Table Level):**
   - DML 수행 시 해당 테이블의 구조가 변경(DDL: `ALTER/DROP`)되지 않도록 보호하는 락.
   - 일반 DML은 테이블에 **RS(Row Share / SX: Sub-Exclusive)** 모드의 TM Lock을 걸어 다른 DML과는 공존하고 DDL만 차단한다.
   - **★ 실무/시험 최빈출 함정 (FK 인덱스 누락):**
     - 자식 테이블의 **외래키(FK) 컬럼에 인덱스가 없을 때**, 부모 테이블의 PK를 `UPDATE`하거나 `DELETE`하면 자식 테이블 전체에 **Share Lock(S Lock)**이 걸려 자식 테이블의 모든 DML이 블로킹된다!
     - **결론:** 부모 테이블의 PK가 변경·삭제될 가능성이 있는 관계에서는 **자식 테이블 FK 컬럼에 반드시 인덱스를 생성**해야 한다.

### 3.2 Lock vs Latch vs Enqueue 비교
| 구분 | 보호 대상 | 특징 |
| :--- | :--- | :--- |
| **Enqueue (Lock)** | 데이터베이스 리소스 (테이블, 행, 트랜잭션 등) | **FIFO 대기 큐** 존재, 순서대로 락 획득 (TM, TX 락) |
| **Latch** | SGA 메모리 내부 자료구조 (버퍼 체인, 라이브러리 캐시 등) | 큐가 없음, 스핀(Spin) 후 슬립, 초단기 잠금 |

### 3.3 교착상태 (Deadlock)
- 두 세션이 서로 상대방이 점유한 리소스의 Lock을 기다리며 무한 대기에 빠지는 상태.
- 오라클은 수 초 내에 자동으로 Deadlock을 감지하고, **후행 대기 문장 하나만 강제 취소(`ORA-00060`)**시킨다. (트랜잭션 전체가 롤백되는 것이 아니라 **해당 문장만 롤백**되므로, 앱에서 반드시 예외 처리 후 `ROLLBACK` 해야 함!)
- **예방책:** 여러 테이블/행을 갱신할 때 **모든 트랜잭션이 동일한 순서(예: PK 오름차순)**로 Lock을 획득하도록 설계.

---

## 4. SQLP 단골 출제 포인트 & 함정
1. **오라클은 Row Lock 수가 많아지면 메모리 절약을 위해 자동으로 Table Lock으로 Lock Escalation을 수행한다? → (X)**  
   오라클은 행 헤더에 Lock 정보를 저장하므로 Lock Escalation이 없다.
2. **Deadlock(`ORA-00060`)이 발생하면 오라클이 해당 트랜잭션 전체를 자동 롤백한다? → (X)**  
   데드락을 유발한 **단일 SQL 문장만 롤백**한다. 이전 DML 변경분은 여전히 남아 있으므로 애플리케이션이 명시적으로 롤백/재처리해야 한다.
3. **자식 테이블 FK에 인덱스가 없으면 자식 테이블에 INSERT할 때 부모 테이블에 전체 락이 걸린다? → (X)**  
   반대다! **부모 테이블의 PK를 UPDATE/DELETE할 때 자식 테이블에 전체 락(Share Lock)**이 걸린다. (단, 9i 이후 일부 완화되었으나 여전히 부모 PK 갱신/삭제 시 자식 테이블 Full Scan 및 락 경합 이슈의 핵심 원인)

---

## 5. 자가 점검 미니 퀴즈

1. **(객관식)** 다음 중 오라클에서 `enq: TX - row lock contention` 대기 이벤트를 유발하는 원인이 **아닌** 것은?
   - ① 서로 다른 세션이 같은 행을 동시에 UPDATE
   - ② 서로 다른 세션이 같은 PK 값을 동시에 INSERT
   - ③ 한 세션이 테이블을 UPDATE하는 동안 다른 세션이 그 테이블을 일반 SELECT
   - ④ Bitmap 인덱스가 걸린 컬럼을 여러 세션이 동시에 UPDATE
2. **(OX)** 낙관적 동시성 제어는 조회 시 `SELECT FOR UPDATE NOWAIT`를 사용해 충돌을 사전에 차단하는 방식이다.
3. **(단답)** 오라클에서 부모 테이블의 PK 삭제 시 자식 테이블의 DML 경합과 Full Scan을 방지하기 위해 자식 테이블에 반드시 고려해야 할 오브젝트는?

<details>
<summary>정답 및 해설 보기</summary>

1. **③** — 오라클은 MVCC(읽기 일관성) 덕분에 일반 SELECT는 TX Lock을 기다리지 않는다. (④ 비트맵 인덱스는 하나의 엔트리가 여러 행을 가리키므로 동시 DML 시 TX 경합 발생)
2. **X** — `SELECT FOR UPDATE NOWAIT`는 **비관적 동시성 제어**다. 낙관적 동시성 제어는 락 없이 조회 후 `UPDATE ... WHERE VERSION = :V`로 검증한다.
3. **외래키(FK) 컬럼에 대한 인덱스**

</details>
