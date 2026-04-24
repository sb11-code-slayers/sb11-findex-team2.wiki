# Tech Stack

## 기술 스택

![기술 스택](tech-stack.png)

## 기술 스택 버전

| 구분 | 기술 | 버전 |
| --- | --- | --- |
| Language | Java | 17 |
| Framework | Spring Boot | 3.5.13 |
| ORM | Spring Data JPA / Hibernate | 6.6 |
| Query | QueryDSL (Jakarta) | 5.1.0 |
| Mapper | MapStruct | 1.5.5 |
| Boilerplate | Lombok | 1.18 |
| API 문서화 | SpringDoc OpenAPI (Swagger UI) | 2.8.16 |
| Connection Pool | HikariCP | Spring Boot 내장 |
| DB (prod) | PostgreSQL | — |
| DB (dev/test) | H2 | — |
| Build | Gradle | 8.x |
| Deploy | Railway.io | — |
| External API | 금융위원회 공공데이터포털 Open API | — |

---

## 기술 선택 이유

### QueryDSL

JPQL 문자열 방식은 동적 필터링과 런타임 결정 정렬 필드에서 타입 안전성을 보장할 수 없다. QueryDSL의 `BooleanExpression` null 반환 패턴으로 동적 조건을 컴파일 타임에 검증하고, `Projections.constructor`로 필요한 컬럼만 조회하는 최적화를 동시에 달성했다.

→ 관련 ADR: [ADR-001](ADR.md#adr-001-목록-조회-동적-쿼리-구현-방식-34), [ADR-002](ADR.md#adr-002-querydsl-custom-repository-패턴-37)

### MapStruct

Open API 응답 DTO → 엔티티 변환이 빈번하게 발생한다. 런타임 리플렉션 기반의 ModelMapper 대비 컴파일 타임 코드 생성으로 성능과 타입 안전성을 확보했다.

**주의**: `annotationProcessor` 선언 순서를 `lombok` → `mapstruct-processor` 순으로 지정해야 한다. 역순이면 Lombok이 생성한 생성자를 MapStruct가 인식하지 못한다. (#27)

### UUID PK

예측 불가능성과 분산 환경 대응을 위해 UUID를 PK로 채택. auto increment 대비 보안성과 확장성이 높다. (#29)

### H2 (PostgreSQL 모드)

로컬 개발 환경에서 별도 DB 설치 없이 실행 가능하도록 H2 인메모리 DB를 사용하되, `MODE=PostgreSQL`로 prod 환경과 동작 일관성을 유지한다.

### Railway

별도 인프라 관리 없이 PostgreSQL + Spring Boot를 단일 플랫폼에서 운영 가능. 환경 변수 기반 설정으로 prod/local 분리가 간단하다.

---

## 검토 후 제외한 기술

| 기술 | 검토 이유 | 제외 이유 |
| --- | --- | --- |
| JPQL 동적 쿼리 | 기본 JPA 방식 | 타입 안전성 없음, 런타임 오류 위험 |
| Spring Data JPA Specification | 동적 쿼리 표준 방식 | 복잡한 쿼리에서 가독성 저하 |
| 오프셋 페이지네이션 | 단순 구현 | 데이터 증가 시 성능 저하 (`OFFSET N` 스캔 비용) |
| 이벤트 기반 AutoSyncConfig 생성 | 느슨한 결합 | 정합성 보장 복잡도 증가 대비 이점 없음 |
| ModelMapper | 런타임 매핑 | 리플렉션 기반 성능 저하, 타입 안전성 없음 |

---

## 핵심 설계 패턴

### 커서 기반 페이지네이션

```
cursor (정렬 필드 값) + idAfter (UUID tiebreaker)
```

동일한 정렬 값이 여러 건일 때 `idAfter`로 중복 없이 다음 페이지를 특정한다. 정렬 필드 타입에 따라 `ComparableExpression`(String)과 `NumberExpression`(Integer)을 오버로딩으로 분리 처리.

### CursorPageResponse

```java
record CursorPageResponse<T>(
    List<T> content,
    String nextCursor,   // 정렬 필드 값 (String으로 통일)
    UUID nextIdAfter,
    int size,
    Long totalElements,   // cursor != null이면 null 반환 가능
    boolean hasNext
)
```

### `org.springframework.transaction.annotation.Transactional`

`jakarta.transaction.Transactional`과 혼동 주의. Spring AOP 기반 트랜잭션 관리는 `org.springframework.transaction.annotation.Transactional`만 인식한다. JPA 엔티티 클래스 내부에 jakarta 버전이 자동 import되는 경우가 있어 명시적 import 확인 필요.

### UriComponentsBuilder

KRX Open API URL 조립 시 API 키 등 파라미터를 문자열로 직접 이어붙이면 특수문자 포함 시 `IllegalArgumentException` 런타임 오류 발생. `UriComponentsBuilder.fromHttpUrl().queryParam()`으로 파라미터를 개별 추가하면 자동 URL 인코딩 처리.

### BooleanExpression null 반환 패턴

```java
private BooleanExpression eqClassification(String value) {
    return value != null ? indexInfo.indexClassification.eq(value) : null;
}
```

`where()`에 null을 전달하면 QueryDSL이 해당 조건을 자동으로 무시한다.

### Projections.constructor DTO 직접 매핑

```java
queryFactory.select(
    Projections.constructor(IndexInfoSummaryResponse.class,
        indexInfo.id,
        indexInfo.indexName,
        indexInfo.indexClassification
    )
)
```

`SELECT *` 대신 필요한 컬럼만 조회해 불필요한 데이터 전송을 줄인다. 엔티티 → DTO 변환 비용도 제거.

### 슬라이딩 윈도우 이동평균

```
초기 구간: window[0..k-2] 합산
이후: sum += 신규값 - 이탈값 (O(1) 갱신)
```

MA5·MA20 계산을 O(n×k) 이중 루프에서 O(n) 단일 패스로 개선. 초기 windowSize-1개 데이터가 부족한 구간은 응답에서 해당 항목 제외 (ADR-013).

### QueryCondition 검증 패턴

```java
record IndexInfoQueryCondition(
    String indexClassification,
    // ...
) {
    // compact constructor: default 값 처리만
    public IndexInfoQueryCondition {
        if (pageSize == null) pageSize = 10;
    }

    // @AssertTrue: 조합 검증
    @AssertTrue(message = "cursor와 idAfter는 함께 전달해야 합니다.")
    public boolean isCursorValid() {
        return (cursor == null) == (idAfter == null);
    }
}
```

단순 필드 기본값은 compact constructor, 필드 간 조합 검증은 `@AssertTrue`로 분리. 비즈니스 예외는 `IllegalArgumentException` 대신 `ApiException(ERROR.COMMON_INVALID_REQUEST)` 사용 — `GlobalExceptionHandler`가 `IllegalArgumentException`을 처리하지 않아 500이 반환됨.
