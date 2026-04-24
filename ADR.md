# ADR (Architecture Decision Records)

아키텍처 및 설계 과정에서 내린 주요 결정들을 기록합니다.

---

## 목차

### 쿼리 · 조회
- [ADR-001: 목록 조회 동적 쿼리 구현 방식](#adr-001-목록-조회-동적-쿼리-구현-방식-34)
- [ADR-002: QueryDSL Custom Repository 패턴](#adr-002-querydsl-custom-repository-패턴-37)
- [ADR-003: 커서 기반 페이지네이션 및 동적 정렬](#adr-003-커서-기반-페이지네이션-및-동적-정렬-구현-방식-49)
- [ADR-010: IndexData 날짜 범위 조회 메서드](#adr-010-indexdata-날짜-범위-조회-메서드-7)
- [ADR-013: 이동평균 계산 방식](#adr-013-이동평균-계산-방식--인메모리-슬라이딩-윈도우-vs-db-윈도우-함수-93)

### 아키텍처 · 설계
- [ADR-004: 엔티티 PK 및 API ID 타입](#adr-004-엔티티-pk-및-api-id-타입-결정-29)
- [ADR-005: IndexInfo 삭제 시 SyncJob 처리 방식](#adr-005-indexinfo-삭제-시-syncjob-처리-방식-24)
- [ADR-006: AutoSyncConfig 자동 생성 방식](#adr-006-autosyncconfig-자동-생성-방식-6)
- [ADR-007: Open API 연동 시 생성/수정 책임 위치](#adr-007-open-api-연동-시-indexinfo-생성수정-책임-위치-20-31)
- [ADR-008: 대시보드 API 엔드포인트 구조](#adr-008-대시보드-api-엔드포인트-구조-25)
- [ADR-009: Open API 클라이언트 메서드 시그니처](#adr-009-open-api-클라이언트-메서드-시그니처-5)
- [ADR-011: IndexDataMapper 패키지 위치](#adr-011-indexdatamapper-패키지-위치-19)

### 배치 · 트랜잭션
- [ADR-012: 배치 트랜잭션 경계 분리](#adr-012-배치-트랜잭션-경계-분리-35-38)

---

## ADR-001: 목록 조회 동적 쿼리 구현 방식 (#34)

**배경**
동적 필터링(분류명, 지수명, 즐겨찾기)과 런타임 결정 정렬 필드를 처리해야 했음.

**검토 안**
- 안 A: Spring Data JPA Specification
- 안 B: JPQL 문자열 조합
- 안 C: QueryDSL

**결정: 안 C — QueryDSL 채택**
타입 안전성, IDE 자동완성, 복잡한 동적 쿼리 지원 모두 만족. JPQL 문자열 방식은 런타임 오류 위험, Specification은 가독성 저하.

---

## ADR-002: QueryDSL Custom Repository 패턴 (#37)

**배경**
QueryDSL 코드를 어느 위치에, 어떤 패턴으로 작성할지 결정 필요.

**검토 안**
- 안 A: `JpaRepository`에 `@Query` + QueryDSL 혼용
- 안 B: Custom Repository 인터페이스 분리

**결정: 안 B 채택**
`IndexInfoRepository extends JpaRepository<IndexInfo, UUID>, IndexInfoCustomRepository` 구조. 인터페이스 분리로 Spring Data와의 결합을 유지하면서 QueryDSL 구현체를 독립적으로 관리.
패키지: `repository/querydsl/impl/`

---

## ADR-003: 커서 기반 페이지네이션 및 동적 정렬 구현 방식 (#49)

**배경**
오프셋 페이지네이션은 데이터 증가 시 성능 저하. 정렬 필드가 런타임에 결정되는 구조.

**검토 안**
- 단일 cursor (정렬 필드 값만)
- 복합 cursor: `cursor` + `idAfter`(UUID)

**결정: 복합 커서 + Switch 패턴 채택**
`cursor`(정렬 필드 값) + `idAfter`(UUID) 조합으로 동일 값 중복 처리. 정렬 필드별 타입이 달라(`String`, `Integer`) Switch 패턴으로 분기 — `ComparableExpression`(String)과 `NumberExpression`(Integer)을 오버로딩으로 처리.

---

## ADR-004: 엔티티 PK 및 API ID 타입 결정 (#29)

**배경**
PK를 UUID로 유지할지 int64(auto increment)로 변경할지 논의.

**검토 안**
- 안 A: UUID 유지
- 안 B: int64 전환

**결정: 안 A — UUID 유지 (전원 합의)**
예측 불가능성, 분산 환경 대응, 기존 설계 일관성 유지.

---

## ADR-005: IndexInfo 삭제 시 SyncJob 처리 방식 (#24)

**배경**
`IndexInfo` 삭제 시 연관된 `SyncJob` 이력을 어떻게 처리할지 결정 필요.

**검토 안**
- 안 A: `ON DELETE CASCADE` — DB 레벨에서 자동 삭제
- 안 B: Soft delete — 이력 보존

**결정: 안 A 채택**
삭제된 지수의 연동 이력은 재활용 가능성이 없음. DB 레벨 CASCADE로 단순하게 처리.

---

## ADR-006: AutoSyncConfig 자동 생성 방식 (#6)

**배경**
`IndexInfo` 등록 시 `AutoSyncConfig`를 언제, 어디서 생성할지 결정 필요.

**검토 안**
- 안 A: `IndexInfoService`에서 `AutoSyncConfigRepository` 직접 주입, 같은 트랜잭션에 생성
- 안 B: 이벤트 기반 비동기 생성

**결정: 안 A 채택**
`IndexInfo`와 `AutoSyncConfig`는 항상 함께 존재해야 하는 관계. 같은 트랜잭션에서 생성하여 정합성 보장. 이벤트 기반은 과도한 복잡성.

---

## ADR-007: Open API 연동 시 IndexInfo 생성/수정 책임 위치 (#20, #31)

**배경**
KRX API로 지수 정보를 동기화할 때 생성/수정 로직의 위치 결정 필요.

**검토 안**
- 안 A: `IndexInfoService`에 위임 (M3 → M1 단방향 의존)
- 안 B: M3 클라이언트에서 직접 Repository 접근

**결정: 안 A 채택**
단방향 의존으로 순환 참조 방지. 조회는 Repository 직접 사용, 생성/수정은 Service에 위임.

---

## ADR-008: 대시보드 API 엔드포인트 구조 (#25)

**배경**
대시보드 기능을 단일 API로 합칠지, 분리할지 프론트엔드 실사용 기준으로 결정 필요.

**결정: 기능별 분리 채택**

| 기능 | 엔드포인트 |
| --- | --- |
| 지수 정보 요약 목록 | `GET /api/index-infos/summaries` |
| 즐겨찾기 지수 성과 | `GET /api/index-data/performance/favorite` |
| 차트 (종가 + MA) | `GET /api/index-data/{id}/chart` |
| 성과 랭킹 | `GET /api/index-data/performance/rank` |

---

## ADR-009: Open API 클라이언트 메서드 시그니처 (#5)

**배경**
KRX Open API 호출 메서드의 파라미터 구조 결정 필요.

**검토 안**
- 안 A: DTO 객체로 묶어서 전달
- 안 B: `fetchByDateRange(String indexCode, LocalDate from, LocalDate to)` 명시적 파라미터

**결정: 안 B 채택**
파라미터 수가 적고 의미가 명확해 별도 DTO 래핑 불필요.

---

## ADR-010: IndexData 날짜 범위 조회 메서드 (#7)

**배경**
대시보드 차트용과 랭킹 계산용 쿼리 특성이 달라 메서드 분리 여부 결정 필요.

**결정: 용도별 두 메서드 모두 채택**

| 용도 | 메서드 |
| --- | --- |
| 차트 (특정 지수) | `findByIndexInfoIdAndBaseDateBetween` |
| 랭킹 (전체 지수) | `findByBaseDateBetween` |

---

## ADR-011: IndexDataMapper 패키지 위치 (#19)

**배경**
MapStruct Mapper를 공통 패키지에 둘지, 도메인 패키지 내부에 둘지 결정 필요.

**검토 안**
- 안 A: `global/mapper/` 공통 패키지
- 안 B: `domain/indexdata/` 내부

**결정: 안 B 채택**
도메인 응집도 우선. 외부 DTO(Open API 응답) 변환 책임도 해당 도메인이 갖는 것이 자연스러움.

---

## ADR-012: 배치 트랜잭션 경계 분리 (#35, #38)

**배경**
배치 실행 중 특정 지수의 API 호출 실패가 전체 배치를 롤백시키는 문제.

**결정: 지수별 `REQUIRES_NEW` 트랜잭션 적용**
`SyncBatchService`에서 지수별로 독립 트랜잭션을 분리해 단일 실패가 전체에 영향을 주지 않도록 처리. 마지막 성공 연동 날짜를 `SyncJob` 이력에서 조회해 증분 동기화 구현.

---

## ADR-013: 이동평균 계산 방식 — 인메모리 슬라이딩 윈도우 vs DB 윈도우 함수 (#93)

**배경**
`IndexChartService`의 MA5/MA20 계산 로직이 O(n×k) 이중 루프로 구현되어 있어 개선 방식 결정 필요.

**검토 안**
- 안 A: 인메모리 슬라이딩 윈도우 — 초기 윈도우 선합산 후 슬라이딩으로 O(n) 달성
- 안 B: DB 윈도우 함수 — `AVG(closing_price) OVER (ROWS BETWEEN k-1 PRECEDING AND CURRENT ROW)`

**결정: 안 A 채택**
차트 API는 전체 rows를 반환해야 하므로 DB 윈도우 함수의 이점이 없음(데이터 전송량 동일). H2/PostgreSQL 환경 무관하게 동작하며, 현재 규모(지수 수십 개, 일별 데이터)에서 인메모리 O(n)으로 충분. MA5/MA20 초기 구간 처리도 애플리케이션에서 일관되게 제어 가능.
