# Troubleshooting

팀원별 담당 모듈과 구현 과정에서 겪은 이슈를 기록합니다.

---

## 목차

- [담당 모듈](#담당-모듈)
- [공통 이슈](#공통-이슈)
  - [source_type 컬럼 타입 불일치](#source_type-컬럼-타입-불일치-10)
  - [Lombok / MapStruct annotationProcessor 순서](#lombok--mapstruct-annotationprocessor-순서-27)
  - [sync_job FK ON DELETE CASCADE 누락](#sync_job-fk-on-delete-cascade-누락-43)
- [성능 최적화 기록](#성능-최적화-기록)
  - [Dashboard-rank N+1 쿼리 제거](#dashboard-rank-n1-쿼리-제거-126-136)
  - [커서 페이지네이션 count 쿼리 최적화](#커서-페이지네이션-count-쿼리-최적화-111-121)
  - [DB 인덱스 적용](#db-인덱스-적용-142-143)
  - [차트 정렬 Java → DB 이전](#차트-정렬-java--db-이전-117-118)
  - [k6 최종 부하 테스트 결과](#k6-최종-부하-테스트-결과-145-148)
- [팀원별 트러블슈팅](#팀원별-트러블슈팅)
  - [M1 — 김호현](#m1--김호현)
  - [M2 — 김지혜](#m2--김지혜)
  - [M3 — 김관희](#m3--김관희)
  - [M4 — 정재현](#m4--정재현)
  - [M5 — 안준영](#m5--안준영)
  - [M6 — 김시현](#m6--김시현)

---

## 담당 모듈

| 팀원 | 담당 모듈 |
| --- | --- |
| 김호현 (pintordev) | M1 — 지수 정보 CRUD, 목록 조회, 요약 목록 |
| 김지혜 (gim00001) | M2 — IndexData CRUD, 목록 조회, CSV Export |
| 김관희 (rhksgml54) | M3 — KRX Open API 클라이언트, 지수 정보 연동 |
| 정재현 (jeongjae5310) | M4 — 지수 데이터 연동 API, 연동 작업 목록 조회 |
| 안준영 (Junyeong-An) | M5 — AutoSyncConfig 설정 API, Spring Scheduler 배치 |
| 김시현 (shyunii) | M6 — 즐겨찾기 성과 요약, 차트 API, 랭킹 API |

---

## 공통 이슈

### source_type 컬럼 타입 불일치 (#10)

**현상**
H2에서 `source_type` 컬럼이 `enum('OPEN_API','USER')`로 생성되어 데이터 삽입 실패.

**원인**
`@Enumerated` 애노테이션 미지정 시 JPA 기본값이 ordinal로 처리되거나 H2 DDL 자동 생성이 enum 타입으로 컬럼을 만드는 문제.

**해결**
`@Enumerated(EnumType.STRING)` 명시 + schema SQL에서 `VARCHAR(10)`으로 명시적 지정.

---

### Lombok / MapStruct annotationProcessor 순서 (#27)

**현상**
MapStruct 생성 코드에서 Lombok `@Builder`, `@AllArgsConstructor` 등이 인식되지 않아 컴파일 오류 발생.

**원인**
`build.gradle`의 `annotationProcessor` 선언 순서가 `mapstruct-processor` → `lombok` 순이면, MapStruct가 코드를 생성할 시점에 Lombok이 아직 생성자를 만들지 않은 상태.

**해결**
```groovy
annotationProcessor 'org.projectlombok:lombok'
annotationProcessor 'org.mapstruct:mapstruct-processor:...'
```
`lombok`을 먼저 선언.

---

### sync_job FK ON DELETE CASCADE 누락 (#43)

**현상**
`IndexInfo` 삭제 시 `sync_job.index_info_id` FK 제약 위반으로 삭제 실패.

**원인**
DDL에서 `sync_job` 테이블의 FK 정의에 `ON DELETE CASCADE` 누락.

**해결**
`schema-h2.sql`, `schema-postgresql.sql` FK 정의에 `ON DELETE CASCADE` 추가.

---

## 성능 최적화 기록

### Dashboard-rank N+1 쿼리 제거 (#126, #136)

![N+1 쿼리 성능 개선](perf-n-plus-one.png)

| 구분 | Before | After | 개선율 |
| --- | --- | --- | --- |
| 쿼리 수 | 201개 | 1개 | 99.5% 감소 |
| DAILY 응답 | 84ms | 8ms | 90.5% 감소 |
| WEEKLY 응답 | 74ms | 11ms | 85.1% 감소 |
| MONTHLY 응답 | 75ms | 14ms | 81.3% 감소 |

루프 내 개별 지수 조회를 `In-Clause` + `fetchJoin()` 단일 배치 쿼리로 전환. DB 결과를 Java Stream `groupingBy`로 메모리 내 그룹화·연산.

### 커서 페이지네이션 count 쿼리 최적화 (#111, #121)

![count 쿼리 최적화 성능 측정](perf-count-query.png)

`cursor == null`인 첫 페이지 요청에서만 count 쿼리를 실행하고, 이후 페이지는 생략. 이후 페이지는 `totalElements: null`을 반환하며 클라이언트가 초기 값을 재사용.

데이터 기준: 100,161건 / 측정: 워밍업 1회 + 본측정 10회 평균

| 페이지 | 커서-count O | 커서-count X | 오프셋 | count O→X 개선율 | offset→X 개선율 |
| --- | --- | --- | --- | --- | --- |
| 1페이지 | 9.2ms | ≒ count O | 11.7ms | — | — |
| 100페이지 | 10.2ms | 7.5ms | 11.8ms | 26.5% | 36.4% |
| 1,000페이지 | 18.0ms | 15.0ms | 21.0ms | 16.7% | 28.6% |
| 3,000페이지 | 34.3ms | 27.0ms | 43.4ms | 21.3% | 37.8% |
| 5,000페이지 | 51.4ms | 41.8ms | 67.2ms | 18.7% | 37.8% |

커서 방식도 페이지 깊이에 따라 선형 증가 (OR 조건이 복합 인덱스 range scan을 못 타는 것으로 추정, 별도 개선 여지 있음).

### DB 인덱스 적용 (#142, #143)

![DB 인덱스 유효성 및 쿼리 성능 검증](perf-db-index.jpeg)

`index_data` (430만 건) 복합 인덱스, `sync_job` (12만 건) 부분 인덱스, `index_info` 부분 인덱스 신설.

| ID | 도메인 | 주요 기능 | AS-IS | TO-BE | 개선율 | 수행 계획 변화 |
| --- | --- | --- | --- | --- | --- | --- |
| S1 | Sync | 마지막 성공 날짜 조회 | 20.59ms | 0.10ms | **99.5%** | Seq Scan → Index Only Scan |
| I5 | Info | 검색 결과 카운트 | 0.33ms | 0.16ms | 51.5% | Bitmap Scan 활용 |
| I2 | Info | 즐겨찾기 목록 조회 | 0.25ms | 0.14ms | 44.0% | Partial Index Scan |
| D3 | Data | 커서 페이지 조회 (4.3M) | 0.31ms | 0.22ms | 29.0% | Incremental Sort 최적화 |
| D4 | Data | FetchJoin 기간 조회 | 0.09ms | 0.07ms | 22.2% | JOIN 효율 향상 |
| S2 | Sync | 이력 동적 페이징 | 62.65ms | 60.91ms | 2.8% | 정렬 부하 지속 모니터링 |

### 차트 정렬 Java → DB 이전 (#117, #118)

`DashboardChartService`의 Java `Stream.sorted()`를 제거하고 DB `ORDER BY base_date ASC`로 대체. 정렬 주체를 DB로 이전해 메모리 사용량을 줄이고 시계열 순서 역전 버그를 동시에 해결.

### k6 최종 부하 테스트 결과 (#145, #148)

환경: Spring Boot + PostgreSQL 16, Docker / VU 20, 실행 1분 / 시나리오 3개 (2026-04-23)

| 지표 | 결과 | 기준 |
| --- | --- | --- |
| p(95) 응답시간 | 89.83ms | < 500ms ✅ |
| 에러율 | 0.00% | < 1% ✅ |
| 총 요청 수 | 3,103건 | — |
| 처리량 | 50.6 req/s | — |

**시나리오별 응답시간**

| 시나리오 | 평균 | 중앙값 | p(95) |
| --- | --- | --- | --- |
| list (조회) | 18.5ms | 14.6ms | 37.2ms ✅ |
| dashboard | 58.7ms | 69.4ms | 126.9ms ✅ |
| config (설정) | 17.8ms | 14.9ms | 29.1ms ✅ |

**H2 vs PostgreSQL 비교**

| 지표 | H2 | PostgreSQL | 증가율 |
| --- | --- | --- | --- |
| p(95) 전체 | 29.27ms | 89.83ms | +3.1x |
| list p(95) | 18.6ms | 37.2ms | +2.0x |
| dashboard p(95) | 40.9ms | 126.9ms | +3.1x |
| config p(95) | 11.0ms | 29.1ms | +2.6x |
| 에러율 | 0.00% | 0.00% | — |

---

## 팀원별 트러블슈팅

### M1 — 김호현

**[메인] H2 vs PostgreSQL ORDER BY 미보장으로 요약 목록 정렬 불규칙 (#108, #110)**

**현상**
`GET /api/index-infos/summaries` 응답 순서가 배포 환경(PostgreSQL)에서 호출마다 달라짐. 로컬(H2)에서는 항상 일정하게 반환되어 재현 불가.

**원인**
`findIndexInfoSummaries()` QueryDSL 쿼리에 `orderBy` 절이 없었음. H2는 삽입 순서를 기본으로 반환하지만, PostgreSQL은 `ORDER BY` 없이 순서를 보장하지 않음.

**해결**
`indexName` 오름차순, 동일 시 `id` 오름차순 정렬을 명시적으로 추가.

---

**[메인] Dashboard 랭킹 API N+1 쿼리 제거 (#136)**

**현상**
즐겨찾기 성과 조회 API에서 지수 200개 기준 쿼리가 201개 실행되어 DAILY 응답이 84ms에 달함. 지수 수에 비례해 쿼리가 선형 증가하는 구조.

**원인**
`DashboardRankService`가 루프 내에서 지수별로 `IndexData` 이력을 개별 조회. ORM 기본 동작인 N+1 패턴으로 지수마다 SELECT가 한 번씩 추가 발생.

**해결**
`In-Clause` + `fetchJoin()` 조합으로 단일 배치 쿼리로 전환. DB에서 전체 결과를 한 번에 가져온 뒤 Java Stream `groupingBy`로 메모리 내 그룹화·연산.

| 구분 | Before | After | 개선율 |
| --- | --- | --- | --- |
| 쿼리 수 | 201개 | 1개 | 99.5% 감소 |
| DAILY 응답 | 84ms | 8ms | 90.5% 감소 |
| WEEKLY 응답 | 74ms | 11ms | 85.1% 감소 |
| MONTHLY 응답 | 75ms | 14ms | 81.3% 감소 |

---

**[서브]**

- **GlobalExceptionHandler 서버 로그 누락 (#85)** — `ApiException`·`MethodArgumentNotValidException`·`Exception` 각 케이스에 `log.warn` / `log.error` 추가. 배포 후 에러 추적 불가 문제 해결.
- **CORS 설정 누락 (#86)** — 배포 주소를 `allowedOrigins`에 추가하지 않아 프론트엔드 API 호출 전면 차단. `WebMvcConfigurer`에 명시적 등록.
- **입력 type 오류 에러 미처리 (#109)** — 잘못된 타입 입력(예: UUID 필드에 문자열) 시 `MethodArgumentTypeMismatchException`이 500으로 반환되던 문제. `GlobalExceptionHandler`에 핸들러 추가.
- **이동평균 O(n×k) → O(n) 슬라이딩 윈도우 (#92)** — MA5/MA20 계산 시 매 포인트마다 윈도우 전체를 재합산하던 이중 루프를 슬라이딩 윈도우로 개선. 초기 windowSize-1개 선합산 후 진입·이탈 값만 갱신.
- **DashboardChartService Java sorted() → DB ORDER BY (#118)** — 차트 데이터 정렬을 애플리케이션 레이어에서 DB 레이어로 이전. 시계열 순서 역전 버그를 구조적으로 해결.
- **커서 페이지네이션 count 쿼리 최적화 (#121)** — 전 모듈 `cursor == null` 조건으로 첫 페이지에서만 count 실행, 이후 페이지는 생략. 37.8% 응답 개선.
- **지수 데이터 수집 시 타 분류 데이터 혼입 수정 (#138)** — KRX API 응답에 다른 `indexClassification` 데이터가 섞이는 현상. `IndexMapper` 변환 시 분류 일치 여부 필터 추가.
- **DB 인덱스 적용 (#143)** — `index_data` 복합 인덱스, `sync_job`·`index_info` 부분 인덱스 신설. S1 쿼리 Seq Scan → Index Only Scan, 20.59ms → 0.10ms.
- **차트 시계열 순서 역전 수정 (#147)** — `findByIndexInfoIdAndBaseDateBetweenOrderByBaseDateAsc()` 추가로 DB 레벨 오름차순 보장.

---

### M2 — 김지혜

**[메인] CSV Export 음수 값 작은따옴표 삽입 및 Excel 인코딩 깨짐 (#129, #130, #153, #154)**

**현상**
내보낸 CSV를 Excel에서 열면 음수 값이 수식으로 인식되어 오류 표시(`#NAME?` 등). 일부 환경에서 한글이 깨지는 현상도 발생.

**원인**
음수 값 앞에 Excel 수식 오인 방지용 작은따옴표(`'`)를 삽입하는 로직이 실제로는 불필요하게 적용됨. UTF-8 BOM 처리가 누락된 경우도 존재.

**해결**
음수 값 앞 작은따옴표 삽입 로직 제거. UTF-8 BOM(`\uFEFF`) 처리 보완. Apache POI 없이 순수 스트리밍 방식 유지.

---

**[서브]**

- **@Builder(disableBuilder=true) 충돌 (#45)** — QueryDSL `Projections.constructor`를 사용하는 `IndexDataCustomRepositoryImpl`에서 `@Builder`와 충돌. `Projections.constructor`로 명시적 매핑 방식으로 변경.
- **IndexDataQueryCondition 유효성 검증 위치 (#100)** — 조합 검증(cursor + idAfter 동시 여부, 날짜 역전 등)을 서비스 레이어가 아닌 `@AssertTrue` 메서드로 DTO 내부에서 처리하도록 이전. `IllegalArgumentException` 대신 `ApiException` 사용.

---

### M3 — 김관희

**[메인] 수동 동기화 후 데이터 중복 저장 (#114)**

**현상**
동일 날짜 범위로 수동 동기화를 반복 실행하면 duplicate INSERT 오류 발생. 또한 이미 모든 날짜가 존재할 때도 0건 SUCCESS `SyncJob`이 불필요하게 기록됨.

**원인**
`existingDates` 필터가 DB 기존 데이터만 걸러내고, API 응답 내부에서 페이지 경계 겹침 등으로 동일 날짜가 중복 포함되는 케이스를 처리하지 못함.

**해결**
`seenDates.add()` 패턴으로 DB 중복과 API 응답 내부 중복을 모두 차단. `indexDataList`가 비어있을 때 `saveIndexDataAndHistory` 호출 자체를 스킵.

---

**[서브]**

- **KRX API endBasDt exclusive 처리 (#61)** — `endBasDt` 파라미터가 exclusive(해당 날짜 미포함)로 동작. `date.plusDays(1)`로 보정.
- **KrxOpenApiClientImpl 운영 안정성 개선 (#80)** — `RestTemplate` → `RestClient` 전환. `validateResponse()`로 `resultCode != "00"` 명시적 에러 처리. 휴장일·장 개장 전 404 대응을 위해 최대 14일 순차 조회 추가.
- **Caffeine 캐시 적용 (#123)** — 동일 날짜 범위 반복 호출 시 불필요한 KRX API 재호출 방지. `maximumSize=500, expireAfterWrite=24h`. 당일 데이터(`to >= today`)는 미확정이므로 캐싱 제외.
- **createByOpenAPI 반환 타입 통일 (#131)** — `IndexInfoService.createByOpenAPI()` 반환 타입을 `IndexInfoResponse`로 통일해 호출 측 타입 불일치 제거.
- **전체 지수 연동 시 indexInfoIds -1 처리 불가 (#144)** — 프론트엔드가 전체 선택 시 `[-1]`을 전송하는데 `List<UUID>` 타입 파싱 실패. `List<String>`으로 변경 후 서비스에서 `-1` 감지 시 전체 `IndexInfo` 조회로 분기.
- **지수 정보 연동 시 지수 데이터 함께 저장 (#150)** — 기존에는 지수 정보·데이터 연동을 별도 API로 2회 호출해야 했음. 지수 정보 연동 성공 시 동일 KRX API 응답에서 `IndexData`도 함께 저장. `IndexData` 저장 실패는 try-catch로 격리해 `IndexInfo` 연동 결과에 영향을 주지 않음.
- **연동 작업자 IP 마스킹 (#152)** — `SyncJobController`에 `maskIp()` 추가. IPv4/IPv6 구분 없이 `xxx.xxx.*.*` 형태로 통일 처리.

---

### M4 — 정재현

**[메인] Spring AOP Self-invocation으로 트랜잭션 무력화 (#69)**

**현상**
지수 데이터 연동 중 예외 발생 시 롤백이 되지 않고 일부 데이터만 저장되는 부분 저장 문제 발생.

**원인**
`SyncJobService` 내부에서 `@Transactional` 메서드를 `this.saveData()` 형태로 직접 호출하면 Spring AOP 프록시를 우회해 트랜잭션이 적용되지 않음.

**해결**
`saveData()` 책임을 `IndexDataSyncProcessor`로 분리해 외부 Bean 호출 구조로 변경. 프록시가 정상 적용되어 예외 시 롤백 보장.

---

**[서브]**

- **MapStruct expression으로 충돌 방지 (#40)** — `IndexDataMapper`에서 여러 소스 필드가 동일한 이름을 가질 때 `expression="java(...)"` 방식으로 명시적 매핑 처리.
- **baseDateTo 저장 방식 수정 (#55)** — 연동 작업 기록 시 `baseDateTo`를 요청 파라미터가 아닌 실제 수신된 가장 최신 날짜로 저장하도록 수정.
- **연동 이력 날짜 필터링 파싱 오류 및 totalElements 0건 (#89)** — `jobTimeFrom/To` 필드에 `@DateTimeFormat` 누락으로 날짜 파싱 실패. count 쿼리 미적용으로 `totalElements`가 항상 0으로 반환되던 문제도 함께 수정.
- **지수 연동 예외 처리 흐름 개선 (#99)** — 신규 지수 생성 실패 시 `DataIntegrityViolationException` 위험 제거. 다건 연동 중 개별 실패 시 `SyncJob` 이력에 부분 실패·요청 기간 명시해 장애 추적 용이하게 개선.

---

### M5 — 안준영

**[메인] DESC 정렬 tiebreaker 방향 불일치 + 주말 배치 중복 조회 (#71)**

**현상**
`AutoSyncConfig` 목록을 DESC 정렬로 요청 시 페이지 경계에서 중복·누락 발생. 주말에 배치가 실행되면 KRX API 빈 응답 이후 다음 배치 실행 시 같은 날짜를 재조회.

**원인**
DESC 정렬 시 tiebreaker로 `id.gt` + `Order.ASC`를 사용해 커서 방향이 반전됨. 주말 빈 응답 시 마지막 성공 이력을 기록하지 않아 다음 실행 시 기준 날짜가 갱신되지 않음.

**해결**
DESC 정렬 tiebreaker를 `id.lt` + `Order.DESC`로 수정. 주말 빈 응답 시에도 `recordSuccess()`를 호출해 마지막 성공 날짜를 갱신, 다음 배치의 중복 조회 방지.

---

**[서브]**

- **커서 마지막 페이지 nextCursor null 반환 누락 (#91)** — 마지막 페이지에서 `!content.isEmpty()` 조건이 `hasNext`로 처리되어 `nextCursor`, `nextIdAfter`가 null로 반환되지 않는 문제. `hasNext` 기반으로 수정. `idAfter == null` 시 NPE 방지 null 체크도 추가.
- **default-sync-days 하드코딩 (#97)** — 배치 최초 실행 시 조회 기준일 기본값이 코드에 하드코딩되어 있어 변경 시 재배포 필요. `application.yml`의 `sync.default-sync-days`로 분리해 `@Value`로 주입.

---

### M6 — 김시현

**[메인] 즐겨찾기 성과 조회 N+1 → 2N+1 → 최종 해결 (#73, #120)**

**현상**
즐겨찾기 성과 조회 API에서 지수 수만큼 쿼리가 반복 실행되는 N+1 문제 발생. 1차 수정 후 `2N+1` 구조로 악화.

**원인**
초기 구조: 전체 `IndexInfo` 조회 후 애플리케이션에서 즐겨찾기 필터링 → 지수별 이력 전체 조회(N번). 1차 수정에서 즐겨찾기 조회는 개선됐으나 지수별 최신·기준 데이터를 각 2번씩 조회하는 `2N+1` 구조가 됨.

**해결**
`findAllByFavoriteTrue()`로 즐겨찾기 목록 1회 조회 후, 최신 데이터 1건·기준 시점 이전 최근 데이터 1건만 각각 조회하는 방식으로 최소화.

---

**[서브]**

- **MA 데이터 부족 처리 (#58)** — MA5/MA20 계산 시 초기 시점에 기준 데이터가 부족한 경우 null 대신 해당 시점 항목 자체를 미포함으로 응답.
- **toIndexPerformance null → Optional 명시 (#135)** — 성과 데이터가 없을 때 null을 반환하던 메서드를 `Optional<IndexPerformance>`로 변경해 호출 측 NPE 위험 제거.
