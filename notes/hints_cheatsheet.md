# SQLP 필수 오라클 힌트 치트시트 (Hints Cheatsheet)

> **실기 작성 절대 규칙:**
> 1. `FROM` 절에 **테이블 별칭(Alias)**을 지정했다면 힌트 안에도 **반드시 별칭**을 써야 한다! (테이블 원명을 쓰면 힌트가 무시됨)
> 2. 힌트 안에 콤마(`,`)는 테이블 나열이 아닌 **옵션 구분자**에만 쓰거나 아예 공백으로 구분한다. (`LEADING(A B C)` ← 콤마 없이 공백 권장)

---

## 1. 액세스 경로 (Access Path) 힌트
| 힌트 | 의미 및 용도 |
| :--- | :--- |
| `FULL(t)` | Table Full Scan 유도 (Multiblock I/O) |
| `INDEX(t idx)` | 지정한 인덱스 사용 (`INDEX_ASC`와 동일) |
| `INDEX_DESC(t idx)` | 인덱스 **역순 스캔** (최신순 페이징 / `MAX` 추출 / 소트 생략) |
| `INDEX_FFS(t idx)` | Index Fast Full Scan (Multiblock I/O, 정렬 미보장, Covered Index 필수) |
| `INDEX_SS(t idx)` | Index Skip Scan (선두 컬럼 조건 없을 때, 선두 NDV 소수일 때) |
| `NO_INDEX(t idx)` | 특정 인덱스 사용 금지 |

---

## 2. 조인 순서 & 조인 방식 힌트
| 힌트 | 의미 및 용도 |
| :--- | :--- |
| `LEADING(a b c)` | 조인 순서를 **`a → b → c`**로 강제 고정 (`ORDERED`보다 유연해 실기 표준!) |
| `ORDERED` | `FROM` 절에 기술된 순서대로 조인 고정 |
| `USE_NL(b)` | `b`를 Inner(Driven) 테이블로 **Nested Loops 조인** 유도 |
| `USE_HASH(b)` | `b`를 Inner로 **Hash 조인** 유도 (기본: 앞선 집합이 Build Input) |
| `USE_MERGE(b)` | `b`와 **Sort Merge 조인** 유도 |
| `SWAP_JOIN_INPUTS(b)` | Hash 조인에서 후행 테이블 **`b`를 Build Input**으로 변경 (작은 테이블이 뒤에 올 때!) |
| `NO_SWAP_JOIN_INPUTS(b)` | Hash 조인에서 **`b`를 Probe Input**으로 고정 |
| `NLJ_BATCHING(b)` / `NO_NLJ_BATCHING(b)` | NL 조인 배치 I/O 허용 / 차단 (순서 보장 중요 시 차단 고려) |

---

## 3. 쿼리 변환 (Query Transformation) 힌트
| 힌트 | 의미 및 용도 |
| :--- | :--- |
| `UNNEST` / `NO_UNNEST` | 서브쿼리를 조인으로 풀기(Unnesting) / 필터로 유지 |
| `NL_SJ` / `HASH_SJ` / `MERGE_SJ` | Unnesting된 `IN`/`EXISTS` 서브쿼리를 **Semi Join** 방식으로 지정 |
| `NL_AJ` / `HASH_AJ` / `MERGE_AJ` | Unnesting된 `NOT IN`/`NOT EXISTS` 서브쿼리를 **Anti Join** 방식으로 지정 |
| `PUSH_SUBQ` / `NO_PUSH_SUBQ` | `NO_UNNEST`된 서브쿼리 필터링을 최대한 먼저 / 나중에 실행 |
| `MERGE(v)` / `NO_MERGE(v)` | 인라인 뷰를 메인 쿼리와 병합 / 독립 유지 |
| `PUSH_PRED(v)` / `NO_PUSH_PRED(v)` | `NO_MERGE` 뷰 안으로 외부 **조인 조건 밀어 넣기 (`VIEW PUSHED PREDICATE`)** |
| `USE_CONCAT` / `NO_EXPAND` | `OR` 조건을 `UNION ALL`로 분기(OR-Expansion) 유도 / 차단 |

---

## 4. 옵티마이저 · 병렬 · 기타 핵심 힌트
| 힌트 | 의미 및 용도 |
| :--- | :--- |
| `ALL_ROWS` / `FIRST_ROWS(n)` | 전체 처리량 최적화 / 최초 `n`건 응답 시간 최적화 |
| `PARALLEL(t 4)` / `NO_PARALLEL(t)` | 테이블 병렬 Full Scan 도수 4 지정 / 병렬 차단 |
| `PARALLEL_INDEX(t idx 4)` | 파티션 인덱스 병렬 스캔 |
| `PQ_DISTRIBUTE(b, outer, inner)` | 병렬 조인 분배 방식 (`NONE`/`PARTITION`/`BROADCAST`/`HASH`) |
| `APPEND` | `INSERT /*+ APPEND */ INTO ... SELECT` Direct Path Insert (배치 전용, TM X-Lock 주의!) |
| `RESULT_CACHE` | 쿼리 결과 집합을 Shared Pool에 캐싱 |
| `GATHER_PLAN_STATISTICS` | `DBMS_XPLAN.DISPLAY_CURSOR('ALLSTATS LAST')` 실측 통계 수집용 |
