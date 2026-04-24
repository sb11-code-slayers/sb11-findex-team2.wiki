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

### Railway 배포 리전 이전 (#106)

EU West 리전 배포로 한국 클라이언트와의 왕복 지연(RTT)이 크게 발생. Railway.io의 Southeast Asia(Singapore) 리전으로 이전해 네트워크 지연을 개선.

---

## 성능 최적화 기록

### Dashboard-rank N+1 쿼리 제거 (#126, #136)

| 구분 | Before | After | 개선율 |
| --- | --- | --- | --- |
| 쿼리 수 | 201개 | 1개 | 99.5% 감소 |
| DAILY 응답 | 84ms | 8ms | 90.5% 감소 |
| WEEKLY 응답 | 74ms | 11ms | 85.1% 감소 |
| MONTHLY 응답 | 75ms | 14ms | 81.3% 감소 |

루프 내 개별 지수 조회를 `In-Clause` + `fetchJoin()` 단일 배치 쿼리로 전환. DB 결과를 Java Stream `groupingBy`로 메모리 내 그룹화·연산.

### 커서 페이지네이션 count 쿼리 최적화 (#111, #121)

`cursor == null`인 첫 페이지 요청에서만 count 쿼리를 실행하고, 이후 페이지는 생략. 5000페이지 기준 오프셋 대비 응답속도 37.8% 개선.

### DB 인덱스 적용 (#142, #143)

| 인덱스 | 대상 | 효과 |
| --- | --- | --- |
| `idx_index_data_lookup` (복합) | `index_data(index_info_id, base_date DESC)` | Incremental Sort 부하 제거 (29% 개선) |
| `idx_sync_job_last_success` (부분) | `sync_job WHERE result = 'SUCCESS'` | Seq Scan → Index Only Scan, 20.59ms → 0.10ms (99.5% 개선) |
| `idx_index_info_favorite_true` (부분) | `index_info WHERE favorite = true` | 즐겨찾기 필터 44% 개선 |

### 차트 정렬 Java → DB 이전 (#117, #118)

`DashboardChartService`의 Java `Stream.sorted()`를 제거하고 DB `ORDER BY base_date ASC`로 대체. 정렬 주체를 DB로 이전해 메모리 사용량을 줄이고 시계열 순서 역전 버그를 동시에 해결.

### k6 최종 부하 테스트 결과 (#145, #148)

환경: PostgreSQL 16, Docker / VU 20, 실행 1분 / 시나리오 3개

| 지표 | 결과 | 기준 |
| --- | --- | --- |
| p(95) 응답시간 | 89.83ms | < 500ms ✅ |
| 에러율 | 0.00% | < 1% ✅ |
| 처리량 | 50.6 req/s | — |

---

## 팀원별 트러블슈팅

### M1 — 김호현

**지수 정보 요약 목록 정렬 미보장 (#108)**

`findIndexInfoSummaries()` QueryDSL 쿼리에 `orderBy`가 누락되어 배포 환경(PostgreSQL)에서 응답 순서가 불규칙하게 반환되는 현상 발생. H2는 삽입 순서를 기본으로 반환해 로컬에서 재현되지 않았음. `indexName` 오름차순, 동일 시 `id` 오름차순 정렬 기준을 명시적으로 추가해 해결.

---

### M2 — 김지혜

**@Builder(disableBuilder=true) 충돌 (#45)**

`IndexDataCustomRepositoryImpl`에서 `@Builder`가 붙은 엔티티를 QueryDSL로 조회할 때 `disableBuilder=true` 설정과 충돌 발생. Projections.constructor를 사용하도록 변경하여 해결.

**CSV Export 음수 값 앞 작은따옴표 삽입 및 인코딩 깨짐 (#129, #153)**

음수 숫자가 포함된 셀이 Excel에서 수식으로 인식되어 오류 표시되는 현상 발생. Apache POI 없이 순수 CSV 스트리밍 방식을 유지하면서, 음수 값 앞에 불필요한 작은따옴표가 삽입되는 로직을 제거하고 UTF-8 BOM 처리를 보완해 Excel에서 한글·숫자 모두 정상 출력되도록 수정.

---

### M3 — 김관희

**KRX API endBasDt exclusive 처리 (#61)**

KRX Open API의 `endBasDt` 파라미터가 exclusive(해당 날짜 미포함)로 동작함을 확인. `date.plusDays(1)`로 보정 처리.

**지수 데이터 수집 시 타 분류 데이터 혼입 (#137)**

KRX Open API 응답에 요청한 지수 분류(`indexClassification`)와 다른 분류의 데이터가 혼입되어 차트 값이 비정상적으로 튀는 현상 발생. `IndexMapper`의 변환 메서드에 `indexClassification` 일치 여부 필터를 추가해 수집 단계에서 차단.

**전체 지수 연동 시 indexInfoIds -1 처리 불가 (#140)**

프론트엔드가 "전체 지수 선택" 시 `indexInfoIds: [-1]`을 전송하는 컨벤션을 사용하는데, 백엔드 `IndexDataSyncRequest`가 `List<UUID>` 타입으로 받아 파싱 실패. 타입을 `List<String>`으로 변경하고, 서비스 레이어에서 `-1` 수신 시 전체 `IndexInfo`를 조회해 연동하도록 분기 처리.

**KRX API 응답 Caffeine 캐시 적용 (#119)**

배치 및 수동 연동 시 동일한 날짜 범위로 API를 반복 호출하는 경우 불필요한 외부 API 호출이 발생. `fetchByDateRange`에 Caffeine 캐시(`maximumSize=500, expireAfterWrite=24h`)를 적용해 이미 조회한 날짜 범위는 캐시에서 반환. 당일 데이터(`to >= today`)는 미확정이므로 캐싱 제외.

---

### M4 — 정재현

**MapStruct expression으로 충돌 방지 (#40)**

`IndexDataMapper`에서 여러 소스 필드가 동일한 이름을 가질 때 `expression="java(...)"` 방식으로 명시적 매핑 처리.

**baseDateTo 저장 방식 수정 (#55)**

연동 작업 기록 시 `baseDateTo`를 요청 파라미터가 아닌 실제 수신된 가장 최신 날짜로 저장하도록 수정.

**수동 동기화 후 데이터 중복 저장 (#102)**

`externalDataList` 내부에 동일 날짜가 중복 포함되거나 페이지 경계에서 겹치는 경우, `existingDates` 필터만으로는 API 응답 내부 중복을 차단하지 못해 duplicate INSERT 발생. `seenDates.add()` 패턴으로 DB 기존 데이터 중복과 API 응답 내부 중복을 모두 제거. 또한 저장할 데이터가 없을 때(모든 날짜가 이미 존재) 0건 SUCCESS `SyncJob`이 불필요하게 기록되는 문제도 함께 수정.

---

### M5 — 안준영

<!-- 구현 중 겪은 이슈를 자유롭게 작성해주세요 -->

---

### M6 — 김시현

**MA 데이터 부족 시 처리 (#58)**

MA5/MA20 계산 시 기준 데이터가 부족한 초기 시점에 대해 해당 시점의 이동평균을 생성하지 않는 방식으로 처리. null 대신 해당 항목 미포함으로 응답.

**지수 차트 데이터 시계열 순서 역전 (#146)**

차트 API 응답에서 날짜가 내림차순으로 반환되어 프론트엔드 차트가 역방향으로 그려지는 현상 발생. `IndexDataRepository`에 `findByIndexInfoIdAndBaseDateBetweenOrderByBaseDateAsc()` 메서드를 추가하고, 서비스 레이어의 Java `Stream.sorted()`를 제거해 DB 레벨에서 오름차순 정렬을 보장하도록 변경.

**즐겨찾기 성과 조회 N+1 쿼리 (#126)**

즐겨찾기된 지수마다 개별 조회가 발생해 지수 200개 기준 201개 쿼리가 실행됨. `In-Clause` + `fetchJoin()` 배치 쿼리로 리팩토링해 쿼리 수를 1개로 줄이고, DB에서 가져온 데이터를 Java Stream `groupingBy`로 메모리 내 처리. DAILY 기준 84ms → 8ms(90.5% 감소).
