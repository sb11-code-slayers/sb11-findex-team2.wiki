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

## 팀원별 트러블슈팅

### M1 — 김호현

**GlobalExceptionHandler 서버 로그 누락 (#81)**

`GlobalExceptionHandler`가 예외를 JSON 응답으로만 내려주고 서버 로그를 남기지 않아 운영 장애 시 원인 추적 불가.

- 비즈니스 예외(`ApiException`): `log.warn()`으로 코드·메시지 기록
- 예기치 않은 예외(`Exception`): `log.error()`로 스택트레이스 기록

**이동평균 O(n×k) → O(n) 슬라이딩 윈도우 개선 (#83)**

`IndexChartService`의 MA5·MA20 계산이 각 포인트마다 윈도우 전체를 재합산하는 O(n×k) 이중 루프로 구현되어 있었다.

초기 윈도우(windowSize-1개) 합산 후, 이후 포인트에서는 빠지는 값을 빼고 새 값을 더하는 슬라이딩 윈도우 방식으로 전환해 O(n)으로 개선. 초기 구간(k개 미만)은 이동평균을 응답에서 제외 처리.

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

---

### M3 — 김관희

**KRX API endBasDt exclusive 처리 (#61)**

KRX Open API의 `endBasDt` 파라미터가 exclusive(해당 날짜 미포함)로 동작함을 확인. `date.plusDays(1)`로 보정 처리.

**RestTemplate → RestClient 전환 및 휴장일 대응 (#75)**

`RestTemplate`은 Spring 6.1 이후 유지보수 모드. `RestClient`로 전환하면서:
- `fetchByDate`/`fetchByDateRange`의 페이지네이션 while 루프 중복 제거
- `RestClientException` catch 시 cause 미전달로 스택트레이스 소실 → cause 포함 재전파로 수정
- 휴장일(주말·공휴일)에 빈 응답 반환 시 정상 처리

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

---

### M5 — 안준영

**커서 페이지네이션 마지막 페이지 cursor 오반환 및 idAfter null 체크 누락 (#90)**

- `SyncJobCustomRepositoryImpl`에서 `hasNext: false`여도 content가 비어있지 않으면 `nextCursor`가 세팅되어 클라이언트가 마지막 페이지를 인식 못하고 무한 요청 발생
- `IndexInfoCustomRepositoryImpl`의 `cursorCondition`에서 `idAfter == null` 체크 없어 `indexInfo.id.gt(null)` 호출 시 NPE 또는 잘못된 쿼리 발생 가능

`hasNext`가 true일 때만 nextCursor 세팅. `cursorCondition`에 null guard 추가.

**default-sync-days 하드코딩 (#101)**

배치 증분 조회 기본 기간이 `7`로 하드코딩되어 운영 환경에서 조정 불가.

`@Value("${findex.sync.default-sync-days:7}")`로 `application.yml`에서 주입.

---

### M6 — 김시현

**MA 데이터 부족 시 처리 (#58)**

MA5/MA20 계산 시 기준 데이터가 부족한 초기 시점에 대해 해당 시점의 이동평균을 생성하지 않는 방식으로 처리. null 대신 해당 항목 미포함으로 응답.

<!-- 추가 이슈 작성 -->
