# API Reference

Base URL: `http://localhost:8080` (로컬) | Railway 배포 URL (운영)

Swagger UI: `/api/swagger-ui.html` (로컬 전용)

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

## 엔드포인트 목록

### 지수 정보 `/api/index-infos`

| method | path | 설명 |
| --- | --- | --- |
| `GET` | `/api/index-infos` | 커서 기반 목록 조회 |
| `GET` | `/api/index-infos/summaries` | 요약 목록 (전체, 페이지네이션 없음) |
| `POST` | `/api/index-infos` | 수동 등록 |
| `PATCH` | `/api/index-infos/{id}` | 수정 |
| `DELETE` | `/api/index-infos/{id}` | 삭제 |

### 지수 데이터 `/api/index-data`

| method | path | 설명 |
| --- | --- | --- |
| `GET` | `/api/index-data` | 커서 기반 목록 조회 |
| `GET` | `/api/index-data/export/csv` | CSV 내보내기 (UTF-8 BOM) |
| `POST` | `/api/index-data` | 수동 등록 |
| `PATCH` | `/api/index-data/{id}` | 수정 |
| `DELETE` | `/api/index-data/{id}` | 삭제 |

### 연동 작업 `/api/sync-jobs`

| method | path | 설명 |
| --- | --- | --- |
| `GET` | `/api/sync-jobs` | 연동 이력 목록 조회 |
| `POST` | `/api/sync-jobs/index-infos` | 지수 정보 수동 동기화 |
| `POST` | `/api/sync-jobs/index-data` | 지수 데이터 수동 동기화 |

### 자동 연동 `/api/auto-sync-configs`

| method | path | 설명 |
| --- | --- | --- |
| `GET` | `/api/auto-sync-configs` | 목록 조회 |
| `PATCH` | `/api/auto-sync-configs/{id}` | 자동 연동 ON/OFF |

### 대시보드

| method | path | 설명 |
| --- | --- | --- |
| `GET` | `/api/index-data/performance/favorite` | 즐겨찾기 지수 성과 (전일/전주/전월 대비) |
| `GET` | `/api/index-data/performance/rank` | 등락률 랭킹 |
| `GET` | `/api/index-data/{id}/chart` | 종가 + 이동평균(MA5·MA20) 차트 |