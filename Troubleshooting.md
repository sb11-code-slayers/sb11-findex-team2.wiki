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

## 팀원별 트러블슈팅

### M1 — 김호현

<!-- 구현 중 겪은 이슈를 자유롭게 작성해주세요 -->

---

### M2 — 김지혜

**@Builder(disableBuilder=true) 충돌 (#45)**

`IndexDataCustomRepositoryImpl`에서 `@Builder`가 붙은 엔티티를 QueryDSL로 조회할 때 `disableBuilder=true` 설정과 충돌 발생. Projections.constructor를 사용하도록 변경하여 해결.

<!-- 추가 이슈 작성 -->

---

### M3 — 김관희

**KRX API endBasDt exclusive 처리 (#61)**

KRX Open API의 `endBasDt` 파라미터가 exclusive(해당 날짜 미포함)로 동작함을 확인. `date.plusDays(1)`로 보정 처리.

<!-- 추가 이슈 작성 -->

---

### M4 — 정재현

**MapStruct expression으로 충돌 방지 (#40)**

`IndexDataMapper`에서 여러 소스 필드가 동일한 이름을 가질 때 `expression="java(...)"` 방식으로 명시적 매핑 처리.

**baseDateTo 저장 방식 수정 (#55)**

연동 작업 기록 시 `baseDateTo`를 요청 파라미터가 아닌 실제 수신된 가장 최신 날짜로 저장하도록 수정.

<!-- 추가 이슈 작성 -->

---

### M5 — 안준영

<!-- 구현 중 겪은 이슈를 자유롭게 작성해주세요 -->

---

### M6 — 김시현

**MA 데이터 부족 시 처리 (#58)**

MA5/MA20 계산 시 기준 데이터가 부족한 초기 시점에 대해 해당 시점의 이동평균을 생성하지 않는 방식으로 처리. null 대신 해당 항목 미포함으로 응답.

<!-- 추가 이슈 작성 -->
