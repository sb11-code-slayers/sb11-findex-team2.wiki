# Convention

## 브랜치 전략

```mermaid
%%{init: { 'theme': 'base', 'themeVariables': {
  'git0': '#6366f1',
  'git1': '#22c55e',
  'git2': '#f59e0b',
  'git3': '#f59e0b',
  'gitBranchLabel0': '#ffffff',
  'gitBranchLabel1': '#ffffff',
  'gitBranchLabel2': '#000000',
  'gitBranchLabel3': '#000000'
} } }%%
gitGraph
   commit id: "init"
   branch upstream/dev
   checkout upstream/dev
   branch feat/A
   checkout feat/A
   commit id: "A-work-1"
   commit id: "A-work-2"
   checkout upstream/dev
   merge feat/A id: "Squash Merge A"
   branch feat/B
   checkout feat/B
   commit id: "B-work-1"
   commit id: "B-work-2"
   checkout upstream/dev
   merge feat/B id: "Squash Merge B"
   checkout main
   merge upstream/dev id: "Release"
```

- `main`: 배포 브랜치
- `upstream/dev`: 통합 브랜치 (PR 타겟)
- `feat/{domain}/{description}`: 기능 개발 브랜치 (fork origin에서 작업)

PR 병합 전 **2 approvals** 필요. CodeRabbit 자동 리뷰 사용. **Squash and Merge** 전략으로 feature 브랜치 커밋을 하나로 압축.

---

## 커밋 컨벤션

| prefix | 용도 |
| --- | --- |
| `feat:` | 새로운 기능 |
| `fix:` | 버그 수정 |
| `refactor:` | 코드 리팩토링 |
| `docs:` | 문서 수정 |
| `test:` | 테스트 추가·수정 |
| `deploy:` | 배포 관련 |
| `chore:` | 빌드·설정 변경 |

커밋 메시지는 **한국어**로 작성.

---

## 이슈 컨벤션

제목 형식: `[PREFIX] 작업 내용`

예시: `[FIX] DashboardPerformanceService getFavoriteIndexPerformance 2N+1 쿼리`

이슈 템플릿: `.github/ISSUE_TEMPLATE/` 참고 (fix, feat, refactor, docs, test, deploy, chore, adr)

---

## PR 컨벤션

- **제목**: 커밋이 1개면 커밋 메시지를 그대로 사용
- **assignee**: 본인
- **reviewers**: 팀원 전체
- **label**: 작업 유형에 맞게 (fix, feat, refactor 등)
- **병합 전략**: Squash and Merge
- PR 템플릿: `.github/pull_request_template.md` 참고

---

## 코드 스타일

- API 경로: kebab-case (`/api/index-infos`, `/api/sync-jobs`)
- DB 컬럼: snake_case
- 패키지 루트: `com.sprint.mission.findex`
- QueryCondition record의 검증은 compact constructor(default 처리) + `@AssertTrue`(조합 검증) 분리
- 비즈니스 예외: `ApiException(ERROR.*)` 사용 — `IllegalArgumentException` 직접 사용 금지 (`GlobalExceptionHandler` 미처리로 500 반환)
- `@Transactional` import는 반드시 `org.springframework.transaction.annotation.Transactional` 사용 (`jakarta.transaction.Transactional` 혼용 금지)
- `.claude/settings.local.json`, `.idea/` 등 로컬 도구 설정 파일은 `.gitignore`에 등록 후 커밋 — `git add .` 대신 작업 파일만 명시적으로 stage