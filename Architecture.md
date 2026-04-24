# Architecture

## 시스템 구조도

![시스템 구조도](arc.png)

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

```
@Scheduled (매일 새벽 1시)
    │
    ▼
AutoSyncConfig (enabled=true) 조회
    │
    ▼ (지수별 독립 트랜잭션)
SyncJob에서 마지막 성공일 조회
    │
    ▼
KrxOpenApiClient.fetchByDateRange() 호출 (M3)
    │
    ▼
IndexData 저장 (M2)
    │
    ▼
SyncJob 이력 기록 SUCCESS / FAILED (M4)
```

지수별로 트랜잭션을 분리해 단일 지수 실패가 전체 배치를 롤백시키지 않음.

---

## 모듈 간 의존 관계

1. `global/common` → 모든 모듈 (응답 포맷, 페이지네이션)
2. `IndexInfo (M1)` → M2, M3, M4, M5, M6 모두 외래키 의존
3. `M3 syncclient` → M4, M5가 HTTP 클라이언트 인터페이스 공유
4. `M4 SyncJob.findLastSuccessDate()` → M5 배치에서 증분 동기화 기준으로 사용
5. `M2 IndexData` 날짜 범위 쿼리 → M6 대시보드 차트·랭킹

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