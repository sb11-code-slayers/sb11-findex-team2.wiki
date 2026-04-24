# Architecture

## 시스템 구조도

![시스템 구조도](arc.png)

---

## 프로젝트 요구사항

![프로젝트 요구사항](requirements.png)

---

## 도메인 모듈 구조

패키지 루트: `com.sprint.mission.findex`

| 모듈 | 패키지 | 역할 |
| --- | --- | --- |
| M1 | `domain/indexinfo` | 지수 정보 CRUD, 커서 기반 목록 조회, 요약 목록 |
| M2 | `domain/indexdata` | OHLCV 시계열 데이터 CRUD, 목록 조회, CSV export |
| M3 | `domain/syncclient` | 금융위원회 Open API HTTP 클라이언트 |
| M4 | `domain/syncjob` | 연동 작업 이력 관리 |
| M5 | `domain/autosyncconfig` | 지수별 자동 연동 설정 + `@Scheduled` 배치 |
| M6 | `domain/dashboard` | 즐겨찾기 성과, 차트(종가 + MA5·MA20), 랭킹 |

공통: `global/common/dto/`, `global/exception/`, `global/config/`

---

## ERD

![ERD](erd.png)

모든 테이블 PK: UUID. `IndexInfo` 삭제 시 연관 레코드 `ON DELETE CASCADE`.

---

## 배치 프로세스 플로우

![FlowChart](FlowChart.png)

### 실행 흐름

1. `@Scheduled(cron = "${sync.cron}", zone = "Asia/Seoul")` 트리거 (기본: 매일 새벽 1시)
2. `AutoSyncConfig.enabled = true`인 지수 목록 조회
3. 각 지수에 대해 `SyncJob` 이력에서 마지막 성공 날짜 조회 → 증분 시작일 결정
4. KRX Open API 클라이언트(M3)로 날짜 범위 데이터 수집
5. `IndexData` 저장 + `SyncJob` 결과(`SUCCESS` / `FAILURE`) 기록

### 트랜잭션 격리

지수별로 `REQUIRES_NEW` 독립 트랜잭션을 적용. 단일 지수 API 호출 실패 또는 저장 실패가 전체 배치를 롤백시키지 않음 (ADR-012).

### 주말·휴장일 처리

KRX API가 빈 응답을 반환해도 `recordSuccess()`를 호출해 마지막 성공 날짜를 갱신. 다음 배치 실행 시 중복 조회 방지.

---

## 모듈 간 의존 관계

![개발 작업 의존 관계](module-dependency.jpeg)

| 의존 방향 | 설명 |
| --- | --- |
| `global/common` → 전체 | `CursorPageResponse<T>`, `ApiException`, `ErrorResponse` 공통 사용 |
| `M1 IndexInfo` → M2·M4·M5·M6 | 모든 도메인이 `index_info_id` FK 의존 |
| `M3 syncclient` → M4·M5 | KRX API 인터페이스를 M4(수동), M5(배치)가 공유 |
| `M4 SyncJob` → M5 | `findLastSuccessDate()`로 증분 동기화 기준일 제공 |
| `M2 IndexData` → M6 | 날짜 범위 쿼리 결과를 차트·랭킹 계산에 사용 |

### 순환 참조 방지

M3 클라이언트는 조회는 Repository 직접 사용, 생성/수정은 M1 Service에 위임하는 단방향 구조 유지 (ADR-007).

---

## 주요 패턴

**QueryDSL Custom Repository**
```
{Domain}Repository
  extends JpaRepository<Entity, UUID>
  extends {Domain}CustomRepository

{Domain}CustomRepositoryImpl  (querydsl/impl/)
  implements {Domain}CustomRepository
```

**Swagger 스키마 분리**
- `{Domain}Api` 인터페이스: `@Operation`, `@ApiResponses` 선언
- `{Domain}Controller`: 인터페이스 구현, 매핑 애노테이션만 보유

---

## 배포 환경 (Railway.io)

### 배포 구조도

![배포 구조도](deploy.png)

- **Region**: Southeast Asia (Singapore) — EU West(Amsterdam) 대비 응답 속도 약 75% 개선 (0.53s → 0.13s)
- **배포 주소**: https://findex-by-code-slayers.up.railway.app

### 필수 환경변수

| 변수 | 설명 |
| --- | --- |
| `SPRING_PROFILES_ACTIVE` | `prod` |
| `PUBLIC_DATA_API_KEY` | 공공데이터포털 인증키 |
| `SPRING_DATASOURCE_URL` | PostgreSQL 연결 URL |
| `sync.cron` | 배치 cron 표현식 (기본 `0 0 1 * * *`) |

### 배포 체크리스트

| 항목 | 내용 |
| --- | --- |
| 프로필 분리 | `application-local.yml`(H2) / `application-prod.yml`(PostgreSQL) 확인 |
| CORS | `allowedOrigins`에 실제 프론트엔드 Railway URL 등록 |
| 타임존 | Railway 서버는 UTC — `@Scheduled`에 `zone = "Asia/Seoul"` 명시 필수 |
| 첫 배포 후 | `POST /api/sync-jobs/index-infos`, `POST /api/sync-jobs/index-data`로 수동 동기화 1회 실행 |
| H2 → PostgreSQL 차이 | LIKE 대소문자, UUID 타입 사전 검증 |

### H2 vs PostgreSQL 주요 차이

| 항목 | H2 | PostgreSQL |
| --- | --- | --- |
| INSERT 후 조회 순서 | 삽입 순서 보장 | `ORDER BY` 없으면 순서 미보장 |
| LIKE 대소문자 | 대소문자 구분 없음 | 기본 대소문자 구분 |
| UUID 컬럼 타입 | `VARCHAR` 자동 처리 | `UUID` 명시 권장 |
| 부분 인덱스 | 미지원 | `WHERE` 조건 Partial Index 지원 |

→ `MODE=PostgreSQL` H2 설정으로 일관성을 높이되, 배포 전 PostgreSQL 환경에서 별도 검증 필수.