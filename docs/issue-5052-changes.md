# LitmusChaos #5052 변경 사항 정리 및 다른 PC 인수인계

> **수정 필요** · 아래는 `42833c625`에서 구현한 기능 및 기본 검증 기록이다. [최종 리뷰와 master 비교](issue-5052-review/README.md)에서 High 3건, Medium 4건, Low 1건을 확인했다. 추가 검증 5건이 양쪽에서 실패했다. 수정과 재검증 후 PR 초안을 갱신한다.

2026-12-15 기준 · [원본 이슈 #5052](https://github.com/litmuschaos/litmus/issues/5052) · [Coen90 코멘트](https://github.com/litmuschaos/litmus/issues/5052#issuecomment-7688171782) · [초기 분석 문서](./issue-5052.md) · [PR 제목/본문 초안](./issue-5052-pr.md)

- **구현 브랜치**: `fork/codex/fix-5052-project-owner` (기준 커밋: `origin/master` `7a7a4ebb9`)
- **문서 브랜치**: `fork/codex/5052-notes` (PR에는 포함하지 않음)
- **총 변경 규모**: 28 files changed, +1,991 / -144 lines (5 commits, 전 커밋 DCO `-s` 서명 완료)

---

## 1. 다른 컴퓨터에서 이어서 확인하기

```bash
# 원격지 최신화 (origin: litmuschaos/litmus, fork: Coen90/litmus)
git fetch origin
git fetch fork

# 문서 확인 (구현 브랜치에 영향 없이 바로 조회 가능)
git show fork/codex/5052-notes:docs/issue-5052-review/README.md
git show fork/codex/5052-notes:docs/issue-5052-changes.md
git show fork/codex/5052-notes:docs/issue-5052-pr.md

# 로컬 구현 브랜치가 없는 경우에만 실행한다. 기존 복제본은 인수인계 문서 1절을 따른다.
git switch --track fork/codex/fix-5052-project-owner

# 원본과 변경 범위 비교
git diff --check origin/master...HEAD
git diff --stat origin/master...HEAD
```

- GitHub PR 생성 경로: `Coen90/litmus:codex/fix-5052-project-owner` → `litmuschaos/litmus:master`
- [PR 초안](issue-5052-pr.md)에는 현재 남은 작업을 표시했습니다. 수정 후 검사 결과와 스크린샷을 갱신하세요. [별도 이슈 2건](issue-5052-review/follow-up-issues.md)은 원본에서도 재현됐습니다.
- `docs/issue-5052*.md`와 `docs/issue-5052-review/` 자료는 `codex/5052-notes`에만 두며 `codex/fix-5052-project-owner`에는 포함하지 않습니다.

---

## 2. 목표 동작과 현재 구현

프로젝트의 **활성 수락 Owner(Active Accepted Owner)**를 다음 조건으로 통일하고, 모든 멤버십 변경 경로(권한 변경, 멤버 제거, 프로젝트 탈퇴)와 동시 요청에서 **최소 1명의 활성 Owner를 유지**하는 것이 목표입니다. 아래 흐름은 일반적인 처리 경로입니다. [추가 검증에서 확인된 예외](issue-5052-review/README.md)를 함께 확인하세요.

- **활성 수락 Owner 기준**:
  - `role == "Owner"`
  - `invitation == "Accepted"`
  - `deactivated_at`이 없거나 `nil` 또는 `0` (비활성화 후 재활성화된 사용자의 `deactivated_at == 0`을 활성으로 인식, MongoDB 필터: `{$not: {$gt: 0}}`)
- **허용되는 작업**:
  - Owner가 다른 Owner의 역할 변경(강등 포함) 및 제거 (`Remove Member`)
  - Owner 본인의 역할 자진 강등 (`Owner → Editor/Executor/Viewer`) 및 프로젝트 탈퇴 (`Leave Project`)
- **차단되는 작업**:
  - 대상이 해당 프로젝트의 **마지막 활성 수락 Owner**인 경우 강등, 제거, 탈퇴 모두 거부 (`400 Bad Request` / `ErrLastProjectOwner`)
  - `Pending` 초대를 받은 Owner는 활성 Owner 수에 포함하지 않음

```mermaid
flowchart TD
    A["UI Action: Edit Role / Remove Member / Leave Project"] --> B{"Active Accepted Owners <= 1?"}
    B -- "Yes (Last Owner)" --> C["Disable Menu Item + DarkPopover Tooltip"]
    B -- "No" --> D["POST /auth/..."]
    D --> E["REST Handler: ValidateProjectAccess + Pre-check"]
    E -- "Last Active Owner" --> F["400 ErrLastProjectOwner"]
    E -- "Valid" --> G["MongoDB Atomic UpdateOne with $elemMatch + $or Guard"]
    G -- "MatchedCount == 1" --> H["200 OK + UI State/Redirect Sync"]
    G -- "MatchedCount == 0 (Race Lost)" --> I["classifyMembershipMutationFailure"]
    I --> J["400 ErrLastProjectOwner / ErrProjectMemberNotFound / ErrProjectNotFound"]
```

---

## 3. 커밋 히스토리 (`codex/fix-5052-project-owner`)

| 순서 | 커밋 | 요약 |
| --- | --- | --- |
| 1 | `bcf8acc1f` | `fix(chaoscenter): enforce last active owner check in LeaveProject` |
| 2 | `8720a2e84` | `fix(chaoscenter): allow owner self-demotion while protecting the last owner` |
| 3 | `ccf946772` | `fix(chaoscenter): enforce atomic last-owner protection for concurrent membership updates` |
| 4 | `78563359a` | `feat(chaoscenter): add UI support for owner role management and leaving projects` |
| 5 | `42833c625` | `chore(chaoscenter): use keyed BSON struct literals for go vet compliance` |

---

## 4. 백엔드 변경 사항 (`chaoscenter/authentication`)

### 4.1 RBAC 및 권한 검증
- `chaoscenter/authentication/pkg/validations/rbac_validator.go`
  - `ValidateProjectAccess(...) (*entities.Project, error)`를 추출하고 기존 `RbacValidator`가 이를 감싸도록 구성했습니다.
  - 추가 DB 조회 없이 접근 검증 결과로 조회된 `*entities.Project`를 핸들러에서 바로 재사용합니다.

### 4.2 REST 핸들러 정책 적용
- `chaoscenter/authentication/api/handlers/rest/project_handler.go`
  - 공통 헬퍼 추가: `isActiveAcceptedOwner`, `isLastActiveOwner`, `findProjectMember`, `handleMembershipMutationError`.
  - **`LeaveProject`**:
    - 요청 바디의 `member.Role`을 신뢰하던 기존 우회 가능 pre-check를 제거했습니다.
    - `CheckInitialLogin` → `ValidateProjectAccess` → `isLastActiveOwner(project, uid)` 검증 후 `UpdateInvite(..., ExitedProject, nil)`를 호출합니다.
  - **`RemoveInvitation`**:
    - `ValidateProjectAccess` 및 `findProjectMember`로 전환하고, 존재하지 않는 멤버 제거 시 `200`이 반환되던 버그를 수정했습니다.
    - `Accepted` 상태의 마지막 활성 Owner 제거를 차단합니다.
  - **`UpdateMemberRole`**:
    - `UserID` 필수 검증, `ValidateProjectAccess` 적용, 대상 멤버의 `Accepted` 상태 확인, 동일 역할 요청 no-op 처리를 추가했습니다.
    - `uid == member.UserID` 전면 차단 조건을 제거해 Owner 자진 강등을 허용하되, 마지막 활성 Owner 강등 시 `400`으로 차단합니다.

### 4.3 동시성 원자적 보호 및 쿼리 정합성
- `chaoscenter/authentication/pkg/utils/errors.go`
  - `ErrLastProjectOwner` (`400`) 및 `ErrProjectMemberNotFound` (`400`)와 대응 상태 코드/설명 매핑을 추가했습니다.
- `chaoscenter/authentication/pkg/project/repository.go`
  - **단일 문서 원자적 가드**: `RemoveInvitation`, `UpdateInvite`(`ExitedProject`), `UpdateMemberRole`의 MongoDB `UpdateOne` 필터에 `$elemMatch` + `$or` 조건(대상이 활성 Owner가 아니거나 다른 활성 수락 Owner가 존재함)을 포함해 기존 동시성 테스트 6종에서 마지막 Owner를 보호했습니다. 중복 데이터와 초대 상태 변경에는 추가 보완이 필요합니다.
  - **실패 원인 분류**: `MatchedCount == 0` 발생 시 `classifyMembershipMutationFailure`로 `ErrProjectNotFound`, `ErrProjectMemberNotFound`, `ErrLastProjectOwner`를 구분합니다. 후속 조회 시점에 상태가 바뀌는 경우의 오류 분류는 보완이 필요합니다.
  - **조회 정합성 보완**:
    - `GetProjectOwners`: `isActiveAcceptedOwner` 기준으로 `deactivated_at > 0`인 비활성 Owner를 제외하고 `nil`/`0`은 포함합니다.
    - `GetOwnerProjects`: `is_removed: false`, `invitation: Accepted`, `deactivated_at: {$not: {$gt: 0}}` 조건을 명시했습니다.
  - **`go vet` 대응 (`42833c625`)**: 수정·추가한 `repository.go` 함수들과 `rbac_validator.go`의 `bson.D`/`bson.E` 리터럴을 keyed 필드(`Key`/`Value`)로 정리했습니다.

### 4.4 백엔드 테스트
- `chaoscenter/authentication/api/handlers/rest/project_handler_test.go`
  - 기존 테스트 컨벤션(`mocks.MockedApplicationService`)에 맞춰 `TestLeaveProject`, `TestUpdateMemberRole`, `TestRemoveInvitation` 및 동시성 에러 매핑 케이스를 추가했습니다.
  - 기존 `#5600` 회귀 테스트(`TestInvitationHandlersActOnTheCaller`)가 그대로 통과합니다.
- `chaoscenter/authentication/pkg/project/repository_test.go`
  - 실제 MongoDB 대상 단위·동시성 테스트를 추가했습니다 (`LITMUS_TEST_MONGO_URI` 미설정 시 자동 skip되어 기본 CI 단위 테스트에 영향 없음).
  - 상호 제거, 동시 탈퇴, 동시 강등, 탈퇴+강등, 탈퇴+제거, 3인 동시 탈퇴 등 6종 동시성 시나리오(각 15회 반복 = 총 90회 레이스)를 검증합니다.

---

## 5. 프론트엔드 변경 사항 (`chaoscenter/web`)

### 5.1 API 훅, 스키마, 유틸리티, 다국어 문자열
- `chaoscenter/web/src/api/auth/hooks/useUpdateMemberRoleMutation.ts`, `chaoscenter/web/src/api/auth/index.ts`: `POST /auth/update_member_role` React Query mutation 훅 추가 및 export.
- `chaoscenter/web/src/api/auth/schemas/ProjectMember.ts`: `deactivatedAt?: number` 필드 추가.
- `chaoscenter/web/src/utils/projectMembers.ts`, `chaoscenter/web/src/utils/index.ts`: `isActiveAcceptedOwner`, `countActiveAcceptedOwners`, `getAuthErrorMessage` 헬퍼 추가.
- `chaoscenter/web/src/utils/userDetails.ts`: `projectRole`이 빈 문자열(`''`)일 때도 `localStorage.projectRole`을 정상 초기화하도록 수정.
- `chaoscenter/web/src/strings/strings.en.yaml`, `chaoscenter/web/src/strings/types.ts`: `editRole`, `editRoleDescription`, `lastOwnerRestriction`, `leaveProjectSuccess`, `memberRoleUpdatedSuccess` 추가.

### 5.2 역할 변경 모달 및 멤버 관리 UI
- `chaoscenter/web/src/controllers/UpdateMemberRole/UpdateMemberRole.tsx`, `chaoscenter/web/src/views/UpdateMemberRole/UpdateMemberRole.tsx`
  - 멤버 역할(`Owner`, `Editor`, `Executor`, `Viewer`) 변경 모달을 신규 구현했습니다.
  - 본인 역할 강등 성공 시 `localStorage`와 `AppStoreContext`의 `projectRole`을 즉시 갱신하고 프로젝트 Dashboard(`paths.toDashboard()`)로 리다이렉트합니다. 직접 링크의 프로젝트가 마지막 선택과 다를 때는 이동 대상과 저장된 역할이 어긋날 수 있습니다.
  - 에러 발생 시 에러 토스트 표시 후 멤버 목록을 재조회해 UI를 최신화합니다.
- `chaoscenter/web/src/views/ProjectMembers/ActiveMembersTable.tsx`
  - 기존 `if (data.role === 'Owner') return <></>;` 제한을 제거해 Owner 행에서도 3-dot 액션 메뉴가 표시되도록 변경했습니다.
  - 본인 행: `Edit Role` + `Leave Project`, 타인 행: `Edit Role` + `Remove Member` 표시.
  - 마지막 활성 Owner인 경우 `Edit Role`, `Leave Project`, `Remove Member`를 비활성화하고 `DarkPopover` 기반 다크 툴팁(`lastOwnerRestriction`)을 제공합니다.

### 5.3 프로젝트 탈퇴, 멤버 제거, 내비게이션 상태 동기화
- `chaoscenter/web/src/controllers/LeaveProject/LeaveProject.tsx`: 성공/에러 토스트, 선택적 refetch 콜백(`getOwnerProjectsRefetch`, `getMembersRefetch`, `projectsJoinedRefetch`, `getUserWithProjectsRefetch`), 현재 선택된 프로젝트 탈퇴 시 `projectID`/`projectRole` 초기화 및 `onLeaveSuccess` 지원 추가.
- `chaoscenter/web/src/controllers/RemoveMember/RemoveMember.tsx`: 에러 토스트, 멤버 재조회, 모달 닫기 처리 추가.
- `chaoscenter/web/src/controllers/AccountSettingsOverviewProjects/AccountSettingsOverviewProjects.tsx`, `chaoscenter/web/src/views/UserCreatedProjects/UserCreatedProjects.tsx`: `Settings → Overview → Your Projects` 3-dot 메뉴에 `Leave Project` 항목 추가 (활성 Owner가 1명 이하이면 비활성화 + `DarkPopover` 툴팁).
- `chaoscenter/web/src/components/SideNav/SideNav.tsx`, `chaoscenter/web/src/components/ProjectCard/ProjectCard.tsx`, `chaoscenter/web/src/components/ProjectDashboardCardContainer/ProjectDashboardCardContainer.tsx`: `SideNav`가 `useAppStore().projectRole`을 우선 참조하고 프로젝트 전환 시 `updateAppStore({ projectRole })`를 동기화해 새로고침 없이 `Project Setup` 노출이 즉시 반영됩니다.

### 5.4 프론트엔드 테스트
- `chaoscenter/web/src/utils/__tests__/projectMembers.test.ts`: 활성 Owner 판별·카운트 및 인증 에러 메시지 파싱 단위 테스트.
- `chaoscenter/web/src/views/ProjectMembers/__tests__/ActiveMembersTable.test.tsx`: 단독 Owner 잠금, Pending Owner 비카운트, 다중 Owner 메뉴 활성화 등 컴포넌트 테스트.

---

## 6. 구현 당시의 기본 검증 결과

아래 표는 구현 과정의 기본 검증 기록입니다. 최종 리뷰에서 변경된 TypeScript 파일 20건의 ESLint와 기존 클라이언트의 타입 검사는 통과했습니다. 두 버전 모두 API 클라이언트 재생성 후 타입 검사가 실패했고, `go vet -composites=false ./...`는 기존 context 취소 경고를 보고했습니다. [추가 검증 방법과 로그](issue-5052-review/evidence/README.md)를 함께 확인하세요.

```bash
# Backend 단위 테스트 (MongoDB 없이 CI 동일 모드)
cd chaoscenter/authentication
gofmt -d pkg/project/repository.go pkg/validations/rbac_validator.go api/handlers/rest/project_handler.go api/handlers/rest/project_handler_test.go pkg/project/repository_test.go pkg/utils/errors.go
go test -race -count=1 ./...

# 별도 테스트용 MongoDB 복제 세트의 URI를 환경 변수로 설정한 후 실행
(
  : "${LITMUS_TEST_MONGO_URI:?Set a disposable MongoDB replica set URI first}"
  export LITMUS_TEST_MONGO_URI
  go test -v -race -count=1 ./pkg/project
)

# Frontend 정적 검사 및 단위 테스트
cd ../web
yarn typecheck
yarn lint
yarn format:check
yarn strings:check
yarn test
```

| 영역 | 실행 항목 | 결과 |
| --- | --- | --- |
| Backend 포맷/정적분석 | `gofmt -d`, `go vet -composites=true` (수정 영역) | PASS (경고 0건) |
| Backend 단위 테스트 | `go test -race -count=1 ./...` | PASS (전 패키지) |
| Backend MongoDB 동시성 | `go test -v -race -count=1 ./pkg/project` | PASS (6종 동시성 시나리오 포함, `2.185s`) |
| Frontend 정적/문자열 검사 | `tsc --noEmit`, `eslint`, `prettier`, `yamlStringsCheck.js`, Husky `lint-staged` | PASS (에러/경고 0건) |
| Frontend 단위 테스트 | `jest --maxWorkers=2` | PASS (**35/35 suites, 145/145 tests**) |
| 로컬 E2E 브라우저 테스트 | `scripts/start-dev.sh` + 실제 UI 7개 시나리오 (단독/Pending Owner 잠금, 역할 변경, 본인 강등 + SideNav 즉시 반영, Members/Your Projects 탈퇴, 타 Owner 제거, 다크 툴팁 대비) | PASS |

> 참고: 로컬에서 `yarn dev` 실행 시 `chaoscenter/web/src/views/ChaosProbeConfiguration/ChaosProbeConfiguration.module.scss.d.ts`나 `chaoscenter/web/src/strings/types.ts` 들여쓰기가 자동 수정될 수 있으니 커밋·PR 전 `git status --short`를 확인하세요.
