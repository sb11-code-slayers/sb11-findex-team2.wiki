# Troubleshooting

팀원별 담당 모듈과 구현 과정에서 겪은 이슈를 기록합니다.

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

### base_point_in_time 컬럼 타입 불일치 (#28)

**현상**
schema SQL에 `VARCHAR(50)`으로 정의된 `base_point_in_time`이 엔티티에서는 `LocalDate`로 선언되어 데이터 저장/조회 오류 발생.

**해결**
`schema-h2.sql`, `schema-postgresql.sql` 양쪽 모두 `DATE` 타입으로 수정.

---

### sync_job FK ON DELETE CASCADE 누락 (#43)

**현상**
`IndexInfo` 삭제 시 `sync_job.index_info_id` FK 제약 위반으로 삭제 실패.

**원인**
DDL에서 `sync_job` 테이블의 FK 정의에 `ON DELETE CASCADE` 누락.

**해결**
`schema-h2.sql`, `schema-postgresql.sql` FK 정의에 `ON DELETE CASCADE` 추가.

---

### 커서 페이지네이션 DESC 정렬 오류 및 주말 배치 중복 조회 (#70)

**현상**
- DESC 정렬 2페이지 이후 결과가 비거나 1페이지와 중복됨
- 주말에 KRX API 빈 응답으로 `SyncJob` 미기록 → 다음 배치 실행 시 `findLastSuccessDate()`가 null 반환 → 오늘 기준 -7일부터 재조회(중복 수집)

**원인**
- DESC 정렬 시 id tiebreaker 방향이 반대로 적용됨 (`id.gt` → `id.lt` 이어야 함)
- 배치 실행 결과 데이터 없으면 `SyncJob` 미기록 → 다음 실행의 증분 기준 소실

**해결**
- `cursorCondition`에서 DESC일 때 idAfter 비교 방향을 `lt`로 수정
- 빈 응답도 `SyncJob`에 기록하거나 `findLastSuccessDate()`가 null일 때 당일 기준으로 fallback 처리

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

### ConstraintViolationException 미처리로 인한 500 에러 (PR #64 리뷰)

**현상**
`@Validated` + `@Min(1)` 등 `@RequestParam`에 Bean Validation을 적용하면 유효성 실패 시 `ConstraintViolationException`이 발생하는데, `GlobalExceptionHandler`에 처리 핸들러가 없어 500 반환.

**해결**
파라미터를 개별 `@RequestParam`으로 받는 대신 `QueryCondition` DTO에 묶고 `@Valid @ModelAttribute`로 바인딩. `MethodArgumentNotValidException`은 기존 핸들러가 처리해 400 반환.

---

### countQuery에 커서 조건 포함 시 집계 오류 (PR #33 리뷰)

**현상**
`totalElements` 산출용 count 쿼리에 커서 조건(`WHERE id > :idAfter`)이 함께 적용되어 첫 페이지 이후부터 count가 실제보다 작게 반환됨.

**해결**
count 쿼리는 커서 조건 없이 WHERE 필터 조건만 포함. 커서 조건은 데이터 조회 쿼리에만 적용.

---

### H2 vs PostgreSQL 동작 차이 (T-06)

| 항목 | H2 (PostgreSQL mode) | PostgreSQL |
| --- | --- | --- |
| LIKE 대소문자 | case-insensitive | case-sensitive |
| UUID 타입 | VARCHAR로 처리 | native UUID |

현재 코드는 `containsIgnoreCase()` → `ILIKE`로 변환되어 두 환경 모두 대소문자 무시 동작. `contains()`/`containsIgnoreCase()` 선택이 H2에서 검증되지 않는 차이를 만들 수 있으므로 명시적 `ILIKE` 사용.

---

### Railway 배포 환경 타임존 차이

Railway 서버 기본 시간은 **UTC**. `@Scheduled(cron = "0 0 1 * * *")`는 타임존 미지정 시 UTC 기준으로 실행되어 한국 시간 오전 10시에 배치가 돌게 됨.

```java
@Scheduled(cron = "${sync.cron}", zone = "Asia/Seoul")
```

`zone = "Asia/Seoul"` 명시적 지정 필요.

---

## 팀원별 트러블슈팅

### M1 — 김호현

**GlobalExceptionHandler 서버 로그 누락 (#81)**

`GlobalExceptionHandler`가 예외를 JSON 응답으로만 내려주고 서버 로그를 남기지 않아 운영 장애 시 원인 추적 불가.

- 비즈니스 예외(`ApiException`): `log.warn()`으로 코드·메시지 기록
- 예기치 않은 예외(`Exception`): `log.error()`로 스택트레이스 기록

**이동평균 O(n×k) → O(n) 슬라이딩 윈도우 개선 (#83)**

`IndexChartService`의 MA5·MA20 계산이 각 포인트마다 윈도우 전체를 재합산하는 O(n×k) 이중 루프로 구현되어 있었다.

초기 윈도우(windowSize-1개) 합산 후, 이후 포인트에서는 빠지는 값을 빼고 새 값을 더하는 슬라이딩 윈도우 방식으로 전환해 O(n)으로 개선. 초기 구간(k개 미만)은 이동평균을 응답에서 제외 처리.

**application.yml 환경 설정 분리 (#82)**

로컬/운영 환경 구분 없이 단일 `application.yml`로 관리되어 민감 정보·환경별 설정이 섞이는 구조. `application-local.yml`(H2·개발용)과 `application-prod.yml`(PostgreSQL·운영용)으로 분리하고 Spring Profile 기반 활성화.

**서비스 배포 주소 CORS allowCredentials 불필요 (#84)**

Railway 운영 배포 후 CORS 설정 시 `allowCredentials(true)`를 추가했으나, 현재 서비스에 인증 쿠키·세션·Spring Security가 없어 불필요하며 오히려 보안 위험. 팀원 리뷰 후 `false`로 변경(또는 제거).

**QueryDSL Custom Repository 구현체 네이밍 규칙 (#41)**

docs 예시에 구현체 클래스명을 `IndexInfoRepositoryImpl`로 작성했으나, Spring Data JPA fragment 패턴은 인터페이스명 + `Impl`이어야 한다. Custom 인터페이스가 `IndexInfoCustomRepository`이면 구현체는 반드시 `IndexInfoCustomRepositoryImpl`이어야 Spring이 자동 조합.

**CursorPageMapper 제거 후 nextCursor 타입 변경 (#50)**

`CursorPageMapper`를 제거하면서 `CursorPageResponse.nextCursor` 타입을 `UUID` → `String`으로 변경했는데, 기존 호출부가 여전히 `UUID`를 전달해 컴파일 오류 발생. 전체 도메인 구현체의 `nextCursor` 추출 로직을 일괄 수정.

**IndexInfo 목록 조회 cursor/idAfter partial 전달 silent fallback (#32)**

`cursorCondition()`에서 cursor나 idAfter 중 하나만 없어도 조용히 첫 페이지로 폴백. 잘못된 요청인데 에러 없이 다른 결과를 반환하는 문제. `@AssertTrue`로 cursor/idAfter는 반드시 함께 전달해야 한다는 조합 검증을 `IndexInfoQueryCondition`에 추가.

**IndexInfo 삭제 DataIntegrityViolationException 범위 과도 (#18)**

`create()` 메서드에서 `DataIntegrityViolationException` 전체를 `INDEX_INFO_DUPLICATED(409)`로 처리. 지수명 중복 이외의 다른 제약 조건 위반도 모두 409로 응답될 위험. 현재는 유일한 유니크 제약이라 실질 문제 없으나, 향후 제약 추가 시 오류 분기 필요.

---

### M2 — 김지혜

**@Builder(disableBuilder=true) 충돌 (#45)**

`IndexDataCustomRepositoryImpl`에서 `@Builder`가 붙은 엔티티를 QueryDSL로 조회할 때 `disableBuilder=true` 설정과 충돌 발생. `Projections.constructor`를 사용하도록 변경하여 해결.

**잘못된 cursor 값 입력 시 500 에러 (#78)**

`GET /api/index-data?cursor=invalid` 요청 시 `IllegalArgumentException`이 발생하지만 `GlobalExceptionHandler`가 처리하지 않아 500 반환.

`IllegalArgumentException` 대신 `ApiException(ERROR.COMMON_INVALID_REQUEST)`로 변환하고, `IndexDataQueryCondition` compact constructor에서 유효성 검증 수행.

**CSV Export N+1 쿼리 (#76)**

`streamForExport()` 쿼리에서 `IndexData.indexInfo`가 LAZY 로딩으로 설정되어, `exportCsv()`에서 `indexInfo.indexClassification` 접근 시 데이터 건수만큼 추가 쿼리 발생.

JPQL에 `JOIN FETCH d.indexInfo` 추가하여 단일 쿼리로 해결.

**CSV 이스케이프 및 Excel 수식 인젝션 방어 누락 (#77)**

지수명에 쉼표·따옴표·개행이 포함된 경우 CSV 포맷 깨짐. `=`, `+`, `-`, `@`로 시작하는 값이 Excel에서 수식으로 해석될 수 있음.

문자열 컬럼을 따옴표로 감싸고, 수식 시작 문자 앞에 작은따옴표 prefix 추가.

**IndexDataQueryCondition 검증 로직 DTO 내부 이동 (#96)**

`IndexDataService`에서 날짜 역전, cursor/idAfter 동시 여부, sortField 유효성을 검증하여 검증 누락 가능성 존재. compact constructor로 이동하고 `@AssertTrue`로 조합 검증 분리.

**`@Transactional(readOnly=true)` Stream 지연 로딩 오류 (T-05)**

`exportCsv()`에서 `Stream<IndexData>` 처리 중 트랜잭션 종료 시점에 영속성 컨텍스트가 닫혀 `LazyInitializationException` 발생 가능. `@QueryHints`의 `FETCH_SIZE=1000` 설정으로 커서 기반 스트리밍 유지, 트랜잭션 범위 내 처리 보장.

**DESC 정렬 시 id tiebreaker 방향 버그 (PR #45 리뷰)**

`IndexDataCustomRepositoryImpl`에서 DESC 정렬 시에도 id tiebreaker를 `id.asc()`로 지정해 페이지 경계에서 데이터 중복/누락 발생. DESC 정렬이면 `id.desc()`로 수정.

**`jakarta.transaction` vs `org.springframework.transaction` (PR #23 리뷰)**

`@Transactional` import를 `jakarta.transaction.Transactional`로 사용하면 Spring AOP 프록시 기반 트랜잭션 관리가 적용되지 않을 수 있음. 항상 `org.springframework.transaction.annotation.Transactional` 사용.

---

### M3 — 김관희

**KRX API endBasDt exclusive 처리 (#61)**

KRX Open API의 `endBasDt` 파라미터가 exclusive(해당 날짜 미포함)로 동작함을 확인. `date.plusDays(1)`로 보정 처리.

**RestTemplate → RestClient 전환 및 휴장일 대응 (#75)**

`RestTemplate`은 Spring 6.1 이후 유지보수 모드. `RestClient`로 전환하면서:
- `fetchByDate`/`fetchByDateRange`의 페이지네이션 while 루프 중복 제거
- `RestClientException` catch 시 cause 미전달로 스택트레이스 소실 → cause 포함 재전파로 수정
- 휴장일(주말·공휴일)에 빈 응답 반환 시 정상 처리

**KRX API URL 직접 조립 시 특수문자 인코딩 문제 (PR #17 리뷰)**

API 키를 URL 문자열에 직접 이어붙이면(`"?" + apiKey`) 특수문자 포함 시 `IllegalArgumentException` 발생. `UriComponentsBuilder`로 파라미터를 개별 추가해 자동 인코딩 처리.

**KRX API HTTP 200 + 오류코드 응답 미감지 (PR #17 리뷰)**

KRX Open API는 API 키 만료·호출 한도 초과 시에도 HTTP 200을 반환하고 응답 본문 `header.resultCode`에 오류 코드를 담음. HTTP 상태만 확인하면 오류를 정상으로 처리. 응답 파싱 후 `resultCode` 체크 로직 추가.

**`createByOpenAPI` 반환 타입 불일치 (D-05)**

`IndexInfoService.createByUser()`는 `IndexInfoResponse`(DTO)를 반환하는데, `createByOpenAPI()`는 `IndexInfo`(Entity)를 반환. M3 클라이언트가 엔티티를 직접 받아 처리하는 구조로 내부/외부 반환 타입이 혼용됨. `createByOpenAPI` 반환 타입을 `IndexInfoResponse`로 통일하거나, 내부 전용임을 명시해 엔티티 반환 유지.

---

### M4 — 정재현

**MapStruct expression으로 충돌 방지 (#40)**

`IndexDataMapper`에서 여러 소스 필드가 동일한 이름을 가질 때 `expression="java(...)"` 방식으로 명시적 매핑 처리.

**baseDateTo 저장 방식 수정 (#55)**

연동 작업 기록 시 `baseDateTo`를 요청 파라미터가 아닌 실제 수신된 가장 최신 날짜로 저장하도록 수정.

**Self-invocation으로 인한 트랜잭션 무력화 (#68)**

`SyncJobServiceImpl.syncIndexData()`에서 동일 클래스 내의 `@Transactional saveData()`를 직접 호출 → Spring AOP 프록시 우회 → 트랜잭션 미적용 → 예외 발생해도 롤백되지 않고 부분 저장.

`@Transactional` 메서드는 반드시 프록시를 통해 호출해야 함. 별도 빈으로 분리하거나 `ApplicationContext`를 통해 자기 자신의 프록시를 조회하는 방식으로 해결.

**연동 관리 대시보드 요약 수치 0건 및 날짜 필터링 버그 (#88)**

두 가지 독립 버그:
1. `SyncJobQueryCondition`에 `@DateTimeFormat` 패턴 미지정 → 프론트가 보내는 `yyyy-MM-dd'T'HH:mm:ss` 형식 파싱 실패 → 날짜 필터 무효
2. `CursorPageResponse.totalElements`가 null 반환 → 프론트가 기본값 0으로 렌더링

`@DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm:ss")` 추가, `totalElements` 집계 쿼리 수정.

**예외 처리 흐름 개선 및 감사 로깅 강화 (#95)**

신규 지수 생성 실패 시 `SyncJob`의 `index_info_id` NOT NULL 제약으로 이력 저장 불가, 실패 원인 추적 어려움.

`DataIntegrityViolationException` 유발 대신 상세 워크플로우 위반 경고 로그로 대체. 부분 실패 허용 트랜잭션 구조 유지하되 에러 메시지 포맷 구체화.

**@Schema example과 @DateTimeFormat 패턴 불일치 (PR #55 리뷰)**

`SyncJobQueryCondition`의 날짜 필드에 `@DateTimeFormat(pattern = "yyyy-MM-dd'T'HH:mm:ss")`를 지정했으나 `@Schema(example = "2024-04-01")`로 날짜만 표기. Swagger UI에서 잘못된 형식으로 입력 유도 → example을 `"2024-04-01T00:00:00"` 형식으로 통일.

---

### M5 — 안준영

**커서 페이지네이션 마지막 페이지 cursor 오반환 및 idAfter null 체크 누락 (#90)**

- `SyncJobCustomRepositoryImpl`에서 `hasNext: false`여도 content가 비어있지 않으면 `nextCursor`가 세팅되어 클라이언트가 마지막 페이지를 인식 못하고 무한 요청 발생
- `IndexInfoCustomRepositoryImpl`의 `cursorCondition`에서 `idAfter == null` 체크 없어 `indexInfo.id.gt(null)` 호출 시 NPE 또는 잘못된 쿼리 발생 가능

`hasNext`가 true일 때만 nextCursor 세팅. `cursorCondition`에 null guard 추가.

**default-sync-days 하드코딩 (#101)**

배치 증분 조회 기본 기간이 `7`로 하드코딩되어 운영 환경에서 조정 불가.

`@Value("${findex.sync.default-sync-days:7}")`로 `application.yml`에서 주입.

**AutoSyncConfig 배치 cursor 반환 버그 (PR #54 리뷰)**

`AutoSyncConfigCustomRepositoryImpl`에서 `nextCursor`에 정렬 필드 값 대신 id를 String으로 반환. `sortField=indexInfo.indexName`이면 지수명을, `sortField=enabled`이면 enabled 값을 cursor로 반환해야 함.

**배치 동시성 제어 없음 (D-04)**

단일 인스턴스 환경에서는 문제 없으나, Railway 스케일아웃 시 여러 인스턴스가 동시에 배치를 실행할 경우 동일 지수 데이터 중복 수집 가능. `saveIndexDataAndRecordSuccess()`의 read-then-write 패턴에 race condition 존재. 현재는 DB `UNIQUE(index_info_id, base_date)` 제약으로 중복 INSERT 방어. 다중 인스턴스 환경이 필요할 경우 ShedLock 등 분산 락 도입 검토.

---

### M6 — 김시현

**MA 데이터 부족 시 처리 (#58)**

MA5/MA20 계산 시 기준 데이터가 부족한 초기 시점에 대해 해당 시점의 이동평균을 생성하지 않는 방식으로 처리. null 대신 해당 항목 미포함으로 응답.

**IllegalArgumentException → ApiException 미변환 (PR #58 리뷰)**

차트 API에서 유효하지 않은 파라미터 입력 시 `IllegalArgumentException`을 던지면 `GlobalExceptionHandler`가 처리하지 않아 500 반환. `ApiException(ERROR.COMMON_INVALID_REQUEST)`로 변환.

**즐겨찾기 성과 조회 정렬 기준 오류 (PR #36 리뷰)**

`IndexInfo`별 IndexData를 최신 날짜 내림차순으로 정렬한 후 `sorted.get(sorted.size() - 1)`으로 값을 꺼내 가장 오래된 데이터를 기준값으로 사용하는 버그. `sorted.get(0)`으로 수정.

**즐겨찾기 성과 조회 N+1 및 전체 이력 로드 (#72)**

`findAll()` 1회 + 즐겨찾기 지수 수(N)만큼 `IndexData` 전체 이력 조회(N+1). 각 지수당 1900-01-01부터 현재까지 전체를 메모리에 올린 후 최신값·기준값 2건만 사용. 즐겨찾기 지수만 DB에서 조회하고 "최신 1건 + 기준일 이하 최근 1건" 쿼리로 교체.

**DTO 오타 — `perfomance` → `performance` (PR #62 리뷰)**

`RankedIndexPerformanceResponse`의 필드명 오타가 API 응답 JSON 키로 노출됨. 즉시 수정.
