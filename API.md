# API Reference

Base URL: `http://localhost:8080` (로컬) | Railway 배포 URL (운영)

Swagger UI: `/api/swagger-ui.html` (로컬 전용)

---

## 목차

- [공통 응답 포맷](#공통-응답-포맷)
  - [목록 응답 (커서 페이지네이션)](#목록-응답-커서-페이지네이션)
  - [에러 응답](#에러-응답)
  - [에러 코드](#에러-코드)
- [지수 정보 `/api/index-infos`](#지수-정보-apiindex-infos)
- [지수 데이터 `/api/index-data`](#지수-데이터-apiindex-data)
- [연동 작업 `/api/sync-jobs`](#연동-작업-apisync-jobs)
- [자동 연동 `/api/auto-sync-configs`](#자동-연동-apiauto-sync-configs)
- [대시보드](#대시보드)

---

## 공통 응답 포맷

### 목록 응답 (커서 페이지네이션)

```json
{
  "content": [...],
  "nextCursor": "2024-01-15",
  "nextIdAfter": "uuid",
  "size": 10,
  "totalElements": 100,
  "hasNext": true
}
```

> `totalElements`는 첫 페이지 요청(`cursor` 없음)에서만 반환되며, 이후 페이지에서는 `null`일 수 있음.
> `cursor`와 `idAfter`는 항상 함께 전달해야 함.

### 에러 응답

```json
{
  "status": 400,
  "message": "잘못된 요청입니다.",
  "code": "COMMON_001"
}
```

### 에러 코드

| code | message | status |
| --- | --- | --- |
| `INDEX_001` | 지수 정보를 찾을 수 없습니다. | 404 |
| `INDEX_002` | 이미 존재하는 지수 정보입니다. | 409 |
| `INDEX_DATA_001` | 지수 데이터를 찾을 수 없습니다. | 404 |
| `INDEX_DATA_002` | 이미 존재하는 지수 데이터입니다. | 409 |
| `SYNC_001` | 연동 작업을 찾을 수 없습니다. | 404 |
| `SYNC_002` | Open API 호출에 실패했습니다. | 502 |
| `AUTO_SYNC_001` | 자동 연동 설정을 찾을 수 없습니다. | 404 |
| `COMMON_001` | 잘못된 요청입니다. | 400 |
| `COMMON_002` | 예기치 않은 오류가 발생했습니다. | 500 |

---

## 지수 정보 `/api/index-infos`

### `GET /api/index-infos` — 커서 기반 목록 조회

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `indexClassification` | String | - | 분류명 부분 일치 필터 |
| `indexName` | String | - | 지수명 부분 일치 필터 |
| `favorite` | Boolean | - | 즐겨찾기 여부 필터 |
| `sortField` | String | - | 정렬 기준 필드 |
| `sortDirection` | String | - | `ASC` / `DESC` (기본: `ASC`) |
| `cursor` | String | idAfter와 함께 | 다음 페이지 기준 커서 값 |
| `idAfter` | UUID | cursor와 함께 | 다음 페이지 기준 ID (tiebreaker) |
| `pageSize` | Integer | - | 한 페이지 크기 (기본: 10) |

### `GET /api/index-infos/summaries` — 요약 목록

페이지네이션 없이 전체 지수를 `indexName` 오름차순으로 반환. 차트·랭킹 드롭다운 등 UI 전체 목록 표시에 사용.

### `POST /api/index-infos` — 수동 등록

`sourceType: USER`로 저장. 등록 시 `AutoSyncConfig`가 비활성화 상태로 자동 생성됨.

### `PATCH /api/index-infos/{id}` — 수정

`sourceType: USER` 항목에 한해 수정 가능.

### `DELETE /api/index-infos/{id}` — 삭제

연관된 `IndexData`, `SyncJob`, `AutoSyncConfig` 레코드가 `ON DELETE CASCADE`로 함께 삭제됨.

---

## 지수 데이터 `/api/index-data`

### `GET /api/index-data` — 커서 기반 목록 조회

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `indexInfoId` | UUID | - | 특정 지수 필터 |
| `startDate` | LocalDate | - | 조회 시작 날짜 (inclusive) |
| `endDate` | LocalDate | - | 조회 종료 날짜 (inclusive) |
| `sortField` | String | - | 정렬 기준 필드 |
| `sortDirection` | String | - | `ASC` / `DESC` (기본: `ASC`) |
| `cursor` | String | idAfter와 함께 | 다음 페이지 기준 커서 값 |
| `idAfter` | UUID | cursor와 함께 | 다음 페이지 기준 ID (tiebreaker) |
| `pageSize` | Integer | - | 한 페이지 크기 (기본: 10) |

### `GET /api/index-data/export/csv` — CSV 내보내기

목록 조회와 동일한 필터 파라미터 적용 (페이지네이션 제외). 전체 결과를 한 번에 반환.

- `Content-Type: text/csv; charset=UTF-8`
- UTF-8 BOM(`\uFEFF`) 포함 — Excel 한글 깨짐 방지

### `POST /api/index-data` — 수동 등록

`sourceType: USER`로 저장. 동일 날짜·지수 조합 중복 시 `INDEX_DATA_002` 반환.

### `PATCH /api/index-data/{id}` — 수정

### `DELETE /api/index-data/{id}` — 삭제

---

## 연동 작업 `/api/sync-jobs`

### `GET /api/sync-jobs` — 연동 이력 목록 조회

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `type` | String | - | `INDEX_INFO` / `INDEX_DATA` |
| `indexInfoId` | UUID | - | 특정 지수 이력 필터 |
| `worker` | String | - | 작업자 IP (마스킹 적용: `xxx.xxx.*.*`) |
| `result` | String | - | `SUCCESS` / `FAILURE` |
| `jobTimeFrom` | LocalDateTime | - | 작업 시작 시각 이후 필터 |
| `jobTimeTo` | LocalDateTime | - | 작업 시작 시각 이전 필터 |
| `sortField` | String | - | 정렬 기준 필드 |
| `sortDirection` | String | - | `ASC` / `DESC` |
| `cursor` | String | idAfter와 함께 | 다음 페이지 기준 커서 값 |
| `idAfter` | UUID | cursor와 함께 | 다음 페이지 기준 ID (tiebreaker) |
| `pageSize` | Integer | - | 한 페이지 크기 (기본: 10) |

### `POST /api/sync-jobs/index-infos` — 지수 정보 수동 동기화

KRX Open API에서 지수 정보를 조회해 신규 등록 또는 수정. 동기화 성공 시 `IndexData`도 함께 저장. 작업 결과는 `SyncJob` 이력에 기록됨.

### `POST /api/sync-jobs/index-data` — 지수 데이터 수동 동기화

| Body 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `indexInfoIds` | List\<UUID\> | - | 대상 지수 ID 목록. `[-1]` 전달 시 전체 지수 대상 |
| `startDate` | LocalDate | O | 수집 시작 날짜 |
| `endDate` | LocalDate | O | 수집 종료 날짜 |

지수별로 트랜잭션이 분리되어 단일 지수 실패가 전체를 롤백하지 않음.

---

## 자동 연동 `/api/auto-sync-configs`

### `GET /api/auto-sync-configs` — 목록 조회

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `sortField` | String | - | 정렬 기준 필드 |
| `sortDirection` | String | - | `ASC` / `DESC` |
| `cursor` | String | idAfter와 함께 | 다음 페이지 기준 커서 값 |
| `idAfter` | UUID | cursor와 함께 | 다음 페이지 기준 ID (tiebreaker) |
| `pageSize` | Integer | - | 한 페이지 크기 (기본: 10) |

### `PATCH /api/auto-sync-configs/{id}` — 자동 연동 ON/OFF

`enabled` 필드 토글. `@Scheduled(cron = "${sync.cron}", zone = "Asia/Seoul")`로 매일 새벽 1시에 `enabled=true` 지수에 대해 증분 배치 실행.

---

## 대시보드

### `GET /api/index-data/performance/favorite` — 즐겨찾기 성과

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `period` | String | O | `DAILY` / `WEEKLY` / `MONTHLY` |

즐겨찾기(`favorite=true`) 지수의 종가 기준 등락률 반환. N+1 제거 후 단일 쿼리 + 메모리 `groupingBy` 방식.

### `GET /api/index-data/performance/rank` — 등락률 랭킹

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `period` | String | O | `DAILY` / `WEEKLY` / `MONTHLY` |
| `count` | Integer | - | 상위 N개 (기본: 5) |

### `GET /api/index-data/{id}/chart` — 종가 + 이동평균 차트

| 파라미터 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `period` | String | O | `MONTHLY` / `QUARTERLY` / `YEARLY` |

종가(closing price), MA5, MA20을 포함한 시계열 데이터 반환. MA는 인메모리 슬라이딩 윈도우 O(n)으로 계산. 데이터 부족 구간은 해당 항목을 응답에서 제외.
