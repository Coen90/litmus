# LitmusChaos #5052 기여 인수인계

**2026-12-15 · 최종 리뷰 결과는 수정 요청(REQUEST CHANGES)이다.** 공동 Owner 관리와 두 탈퇴 경로의 기본 동작을 확인했다. 추가 검증 5건이 두 버전 모두에서 실패해 PR 제출을 보류했다. 아직 PR이나 후속 이슈를 게시하지 않았다.

[원본 이슈 #5052](https://github.com/litmuschaos/litmus/issues/5052) · [Coen90의 제안](https://github.com/litmuschaos/litmus/issues/5052#issuecomment-7688171782) · [검토한 master](https://github.com/litmuschaos/litmus/commit/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa) · [구현 커밋](https://github.com/Coen90/litmus/commit/42833c6257d6f250dc181e8e0fc8a986b9054e1b)

| 이어서 할 일 | 참고할 문서 |
|---|---|
| 마지막 활성 Owner 보호, 초대 상태 처리, 저장 시점 권한 확인부터 보완한다. | [최종 코드 리뷰와 master 비교표](issue-5052-review/README.md) · [검토 범위와 결과](issue-5052-review/review-receipt.md) |
| 구현한 기능과 기존 테스트 결과를 확인한다. | [5개 커밋과 변경 사항](issue-5052-changes.md) |
| 초대 수락 직후 목록, 직접 링크를 통한 본인 강등, API 생성 결과를 다시 검증한다. | [비교 테스트, 로그와 재실행 방법](issue-5052-review/evidence/README.md) |
| 수정 후 최신 검증 결과와 화면 자료를 반영한다. | [영문 PR 제목과 본문 초안](issue-5052-pr.md) |
| 공동 Owner 계정 비활성화와 탈퇴자 대기 목록 표시는 각각 별도로 추적한다. | [영문 후속 이슈 초안 2건](issue-5052-review/follow-up-issues.md) |

**목표** — Owner가 다른 Owner를 관리하고 스스로 권한을 낮추거나 탈퇴할 수 있게 한다. 각 작업이 끝난 뒤에도 프로젝트를 관리할 수 있는 활성 Owner가 최소 한 명 남아야 한다.

**검증 현황** — 구현 브랜치의 인증 모듈 테스트(동시성 6종 × 15회 포함)와 웹 145개 테스트는 통과했다. 추가 검증에서는 활성 Owner가 남지 않은 경우가 4건, 요청자 권한 검증 실패가 1건이었다. 두 커밋에서 같은 결과가 나왔다. 초대 수락 후 목록 갱신은 이번 변경으로 영향 범위가 넓어져 이 PR에 포함한다.

## 1. 다른 PC에서 시작하기

이 문서는 [포크의 문서 브랜치](https://github.com/Coen90/litmus/blob/codex/5052-notes/docs/issue-5052.md)에만 둔다. 브라우저에서 문서를 열어 두면 구현 브랜치로 이동해도 계속 볼 수 있다. 포크 `master`는 원본과 동일한 상태로 유지한다.

새로 복제할 때 기존 PC와 같은 원격 이름을 지정한다. `origin`은 원본, `fork`는 개인 저장소다.

```bash
git clone -o fork https://github.com/Coen90/litmus.git
cd litmus
git remote add origin https://github.com/litmuschaos/litmus.git
git fetch origin master
git remote -v
git show fork/codex/5052-notes:docs/issue-5052.md
git switch --track fork/codex/fix-5052-project-owner
```

기존 복제본에서는 `git remote -v`와 `git status`부터 확인한다. 원격 이름이 다르면 명령에서 이름을 맞춘다. 문서 브랜치가 안 보이면 `git fetch fork`를 실행한다. 이미 작업 브랜치가 있다면 작업 트리가 깨끗할 때 아래처럼 갱신한다. 로컬 커밋과 갈라졌다면 자동으로 덮어쓰지 않고 중단된다.

```bash
git fetch fork
git switch codex/fix-5052-project-owner
git merge --ff-only fork/codex/fix-5052-project-owner
git show fork/codex/5052-notes:docs/issue-5052-review/README.md
```

예전 `Coen90-fix-project-member-rbac` 브랜치는 [#5512](https://github.com/litmuschaos/litmus/pull/5512)의 멤버 목록 조회 권한 작업이다.

### 로컬 실행

[SETUP.md](../SETUP.md)와 [macOS/Linux 스크립트](../scripts/start-dev.sh), [Windows 스크립트](../scripts/start-dev.ps1)를 기준으로 한다. Git, Docker, Go, Node.js, Yarn을 준비하고 Docker를 실행한다. [인증 모듈](../chaoscenter/authentication/go.mod)과 [GraphQL 모듈](../chaoscenter/graphql/server/go.mod)은 Go 1.26.0을 지정한다. 기존 Mac에서는 Go 1.26.3, Node.js 26.13.0, Yarn 1.22.22로 로그인 화면까지 확인했다.

> **실행 전 주의** — 두 스크립트 모두 기존 `m1`, `m2`, `m3` 컨테이너를 삭제하고 MongoDB를 다시 구성한다. macOS/Linux는 `mongo-cluster` 네트워크도 다시 만들며 Windows는 기존 네트워크를 재사용한다. 같은 이름을 쓰는 다른 작업이나 보존할 데이터가 있는지 먼저 확인한다. 필요하면 hosts 파일에도 항목을 추가한다. 이미 실행 중인 환경에서는 단순한 화면 오류 때문에 스크립트를 다시 실행하지 않는다.

저장소 루트에서 운영체제에 맞는 명령 하나를 실행한다.

| 환경 | 실행 명령 |
| --- | --- |
| macOS / Linux | `./scripts/start-dev.sh` |
| Windows 관리자 PowerShell | `.\scripts\start-dev.ps1` |

MongoDB 4.2 복제 세트와 인증 API, GraphQL, 웹 개발 서버가 시작된다. 새 PC에는 기존 PC의 로컬 계정과 테스트 프로젝트가 복사되지 않는다. 웹 빌드가 끝나면 [Litmus 로그인 화면](https://localhost:8185/login)을 연다. 초기 개발용 계정과 비밀번호는 [SETUP.md](../SETUP.md#5-access-the-application)에서 확인한다. 첫 로그인에서 요구하는 비밀번호 변경을 마친다.

| 확인 대상 | 확인 방법 |
| --- | --- |
| 웹 UI | `8185`는 HTTPS 전용이다. HTTP 접속은 빈 응답을 반환했다. 개발용 자체 서명 인증서 때문에 브라우저가 경고할 수 있다. |
| 인증 API | `http://localhost:3000/status`와 웹 프록시 `https://localhost:8185/auth/status`에서 200 응답을 확인했다. |
| GraphQL | `http://localhost:8080/status`와 웹 프록시 `https://localhost:8185/api/status`에서 200 응답을 확인했다. |
| MongoDB | `docker ps`에서 `m1`, `m2`, `m3`와 포트 `27015`, `27016`, `27017`을 확인한다. |

## 2. 구현 전 master의 재현 절차와 관찰 결과

[시스템 역할](../chaoscenter/authentication/pkg/entities/user.go#L7-L16)은 계정 관리 권한을 정한다. [프로젝트 역할](../chaoscenter/authentication/pkg/entities/project.go#L163-L188)은 프로젝트마다 다르다. 일반 User도 Owner가 될 수 있다. A는 계정 생성을 위해 Admin을 쓰며, 프로젝트에서는 B와 같은 Owner다.

| 사용자 | 시스템 역할 | 프로젝트 역할 | 목적 |
| --- | --- | --- | --- |
| A | Admin | Owner | 프로젝트 생성자 |
| B | User | Owner | 초대를 수락한 공동 Owner |
| C | User | Editor | 일반 멤버 제거와 승격 확인 |

1. A로 로그인해 재현용 프로젝트를 새로 만든다.
2. `Settings → User Management → New User`에서 B와 C 계정을 만든다.
3. `Project Setup → Members → New Member`에서 **처음부터 B는 Owner, C는 Editor로 초대**한다. 검토한 master에서는 활성 멤버의 역할 변경 메뉴가 비활성화되어 있다.
4. B와 C로 각각 로그인해 `Settings → Overview`에서 초대를 수락한다. 브라우저 프로필을 분리하면 동시 요청도 확인하기 쉽다.
5. A로 돌아와 `Members → Active members`에서 C와 B의 메뉴를 비교한다. 원본 이슈의 핵심은 **A가 초대한 B를 제거하거나 B의 역할을 바꾸지 못하는 현상**이다.
6. B의 화면에서도 A의 메뉴와 계정 설정의 탈퇴 기능을 확인한다. 각 변경 테스트는 A와 B가 모두 Owner인 상태로 다시 시작한다. 프로젝트 삭제는 테스트에 필요하지 않다.

**직접 확인한 UI 동작** — Editor는 제거할 수 있었다. Owner 행에는 제거와 역할 변경 메뉴가 없었다. Owner가 여러 명이어도 스스로 나갈 수 없었고 프로젝트 전체 삭제 기능은 제공됐다. 이 관찰만으로 각 API가 같은 요청을 거부한다고 단정할 수 없다.

## 3. 이슈 논의와 제안 범위

| 시점 | 경과 |
| --- | --- |
| 2025-02-19 | [#5052](https://github.com/litmuschaos/litmus/issues/5052)에서 로컬 계정과 외부 OAuth2 계정 모두 같은 현상을 보고했다. 직접 재현한 범위는 로컬 계정이다. |
| 2026-02 | [기존 PR 검토](https://github.com/litmuschaos/litmus/issues/5052#issuecomment-3924773585)에서 함수명과 UI 지원이 논의됐고 [공동 Owner의 자진 탈퇴](https://github.com/litmuschaos/litmus/issues/5052#issuecomment-3924995605)도 제안됐다. |
| 2026-04-28 | [CI 확인 요청](https://github.com/litmuschaos/litmus/pull/5385#issuecomment-4205900690) 후 [#5385가 활동 중단으로 미병합 종료](https://github.com/litmuschaos/litmus/pull/5385#issuecomment-4334319627)됐다. [#5052는 기여자를 다시 모집](https://github.com/litmuschaos/litmus/issues/5052#issuecomment-4334322950)했다. |
| 2026-05 ~ 10 | [Coen90이 기여 의사를 전달](https://github.com/litmuschaos/litmus/issues/5052#issuecomment-4472878303)했다. [PriteshKiri가 접근 방법 공유와 중복 작업 방지](https://github.com/litmuschaos/litmus/issues/5052#issuecomment-6120025755)를 요청했다. |
| 2026-12-14 | [영문 댓글 게시 완료](https://github.com/litmuschaos/litmus/issues/5052#issuecomment-7688171782). 재현 결과, 마지막 Owner 보호, 원자적 업데이트, UI 갱신과 동시성 회귀 테스트 계획을 공유했다. |
| 2026-12-15 | [구현 브랜치](https://github.com/Coen90/litmus/tree/codex/fix-5052-project-owner)에 5개 커밋을 반영하고 [추가 검증과 코드 리뷰](issue-5052-review/README.md)를 마쳤다. 후속 수정이 남았다. |

### 제안한 동작과 유지할 정책

| 작업 | 활성 Owner가 한 명 | 활성 Owner가 여러 명 |
| --- | --- | --- |
| 본인을 Editor, Executor, Viewer로 강등 | 금지 | 허용 |
| 본인 탈퇴 | 금지 | 허용 |
| 다른 활성 Owner 강등 또는 제거 | 대상 없음 | 허용 |
| 일반 멤버 관리 및 Owner 승격 | 허용 | 허용 |
| 프로젝트 자체 삭제 | 기존 정책 유지 | 기존 정책 유지 |

- 유효한 Owner는 역할이 `Owner`이고 멤버십이 `Accepted`이며 계정이 활성 상태인 사용자다. 생성자도 생성 시 `Accepted`로 등록된다. `Pending`, `Declined`, `Exited`, 비활성 계정은 제외한다.
- 본인 제거는 `Leave Project`로 처리한다. 다른 사람을 내보내는 `Remove Member`와 구분한다. 프로젝트 전체를 지우는 `Delete Project`는 별도 동작이다.
- 마지막 Owner에게는 먼저 다른 멤버를 Owner로 승격하거나 새 Owner가 초대를 수락할 때까지 기다리라고 안내한다. 마지막 Owner도 다른 멤버를 관리할 수 있어야 한다.

**아직 합의할 사항** — 생성자도 초대받은 Owner와 동일하게 강등·제거할 수 있도록 제안하는 방향이다. 생성 이력 `CreatedBy`는 보존한다. 자진 탈퇴와 본인 강등을 같은 PR에 포함할지 새 피드백을 확인한다. 프로젝트 삭제 정책 변경, 계정 비활성화 정책, 감사 이력과 알림은 별도 논의로 둔다.

## 4. 구현 전 master에서 확인한 원인

아래 경로는 2026-12-14에 확인한 코드 기준이다. 다른 PC에서 원본이 바뀌면 함수명으로 다시 찾는다.

### 화면과 API

| 위치 | 확인한 동작과 수정할 부분 |
| --- | --- |
| [InviteUsersTable.tsx](../chaoscenter/web/src/views/InviteNewMembers/InviteUsersTable.tsx#L97-L122) · [ActiveMembersTable.tsx](../chaoscenter/web/src/views/ProjectMembers/ActiveMembersTable.tsx#L53-L91) | 초대 시 Owner와 Editor를 선택할 수 있다. 활성 멤버 표는 Owner 행에서 작업 메뉴 전체를 숨기고, 역할 수정 메뉴도 주석 처리했다. 본인 행에는 권한 변경과 탈퇴를, 다른 멤버 행에는 권한 변경과 제거를 구분해 제공한다. |
| [계정 설정의 프로젝트 목록](../chaoscenter/web/src/controllers/AccountSettingsOverviewProjects/AccountSettingsOverviewProjects.tsx#L23-L61) · [Your Projects](../chaoscenter/web/src/views/UserCreatedProjects/UserCreatedProjects.tsx#L81-L116) · [Projects Joined](../chaoscenter/web/src/views/ProjectsJoined/ProjectsJoined.tsx#L80-L110) | 소유 목록과 참여 목록은 별도 조회다. 탈퇴 버튼은 참여 목록에만 있다. Owner에게는 소유 목록에서 탈퇴를 제공하면 같은 프로젝트가 두 목록에 중복되는 것을 피할 수 있다. |
| [LeaveProject.tsx](../chaoscenter/web/src/views/LeaveProject/LeaveProject.tsx#L34-L41) · [탈퇴 후 갱신](../chaoscenter/web/src/controllers/LeaveProject/LeaveProject.tsx#L20-L29) | 탈퇴 요청은 프로젝트와 사용자 ID를 보낸다. 성공 시 소유 목록, 참여 목록, 현재 역할과 프로젝트 선택 상태도 갱신한다. 본인 강등 시 접근 가능한 화면으로, 탈퇴 시 프로젝트 목록으로 이동한다. |
| [인증 API 훅](../chaoscenter/web/src/api/auth/hooks/) · [생성 스크립트](../chaoscenter/web/scripts/services.mjs) | 제거와 탈퇴 훅이 있다. 역할 변경은 웹 훅이 없어 API 명세와 생성 경로를 먼저 확인한다. 자동 생성 파일을 직접 수정하지 않는다. |
| [삭제 메뉴](../chaoscenter/web/src/components/ProjectDashboardCardContainer/ProjectDashboardCardContainer.tsx#L59-L73) · [삭제 처리](../chaoscenter/authentication/api/handlers/rest/project_handler.go#L1052-L1076) | 전체 프로젝트 삭제는 별도의 Owner 권한이다. 탈퇴와 삭제의 대상과 영향을 화면에서 명확히 구분한다. |

### 인증 서버와 저장소

[라우터](../chaoscenter/authentication/api/routes/project_router.go#L12-L32) → [권한 규칙](../chaoscenter/authentication/pkg/validations/roles.go#L5-L16)과 [검증](../chaoscenter/authentication/pkg/validations/rbac_validator.go#L12-L50) → [프로젝트 서비스](../chaoscenter/authentication/pkg/services/project_service.go) → [MongoDB 저장소](../chaoscenter/authentication/pkg/project/repository.go) 순서로 따라간다. 웹의 `/auth` 접두사는 [개발 프록시](../chaoscenter/web/config/webpack.dev.js#L29-L63)에서 제거한다.

| API 또는 함수 | 현재 동작 | 구현 시 확인할 점 |
| --- | --- | --- |
| [LeaveProject](../chaoscenter/authentication/api/handlers/rest/project_handler.go#L695-L751) · `POST /leave_project` | 요청 본문의 역할로 Owner 보호 검사 여부를 정하고, 별도 쓰기로 로그인한 사용자를 `Exited`로 바꾼다. | 인증된 본인과 저장된 멤버십을 기준으로 판단하고 검사와 변경을 하나로 묶는다. 일반 멤버의 탈퇴도 유지한다. |
| [RemoveInvitation](../chaoscenter/authentication/api/handlers/rest/project_handler.go#L769-L838) · `POST /remove_invitation` | 본인 제거는 탈퇴 경로로 안내한다. 수락한 멤버 제거와 대기 중인 초대 취소 모두 [배열에서 제거](../chaoscenter/authentication/pkg/project/repository.go#L229-L254)한다. | 다른 Owner 제거 시 마지막 Owner를 보호한다. 대기 중인 초대 취소가 기존대로 동작해야 한다. |
| [UpdateMemberRole](../chaoscenter/authentication/api/handlers/rest/project_handler.go#L928-L970) · `POST /update_member_role` | 현재 본인 변경은 일괄 거부한다. 저장소는 [대상 역할을 갱신](../chaoscenter/authentication/pkg/project/repository.go#L315-L331)한다. | 다른 유효한 Owner가 남으면 본인 강등도 허용한다. 이미 나간 멤버, 없는 대상, 같은 역할 재선택을 구분한다. |
| [GetProjectOwners](../chaoscenter/authentication/pkg/project/repository.go#L437-L457) · [GetOwnerProjects](../chaoscenter/authentication/pkg/project/repository.go#L389-L435) | 전자는 `Owner + Accepted`를 센다. 후자는 프로젝트를 고를 때 해당 사용자의 수락 상태를 확인하지 않는다. | 비활성·탈퇴·대기 상태를 구분한다. 탈퇴 후 [일반 로그인](../chaoscenter/authentication/api/handlers/rest/user_handlers.go#L340-L385)과 [Dex 로그인](../chaoscenter/authentication/api/handlers/rest/dex_auth_handler.go#L164-L211)에서 이전 프로젝트가 다시 선택되지 않아야 한다. |
| [ListInvitations](../chaoscenter/authentication/pkg/project/repository.go#L556-L618) · [응답 매핑](../chaoscenter/authentication/api/handlers/rest/project_handler.go#L293-L318) | 참여 목록에서 Owner를 제외한다. 응답의 `projectOwner`는 단일 필드이고 `invitationRole`은 Owner 이외의 멤버에서 가져온다. | 목록 필터만 제거하면 본인 역할이나 초대자 표시가 틀릴 수 있다. 여러 Owner인 경우도 확인한다. |

별도 검토할 부분은 [계정 비활성화 트랜잭션](../chaoscenter/authentication/pkg/services/transaction_service.go#L18-L70)과 [UpdateProjectState](../chaoscenter/authentication/pkg/project/repository.go#L343-L387)다. 현재는 한 Owner의 계정 상태가 바뀌면 소유 프로젝트의 `is_removed`도 변경한다. 공동 Owner가 남아 있는 경우의 정책은 별도로 논의한다. 재활성화하면 멤버의 `deactivated_at`이 `0`일 수 있으므로 활성 상태 판정도 테스트한다.

## 5. #5385에서 참고할 원자적 업데이트

[PR #5385의 최종 변경](https://github.com/litmuschaos/litmus/pull/5385/files)은 미병합 상태다. [멤버 제거](https://github.com/litmuschaos/litmus/blob/a0bed5da797e768306c6e4650ced2bd8f0747978/chaoscenter/authentication/pkg/project/repository.go#L258-L291)와 [권한 변경](https://github.com/litmuschaos/litmus/blob/a0bed5da797e768306c6e4650ced2bd8f0747978/chaoscenter/authentication/pkg/project/repository.go#L370-L402) 모두 최종 버전에서 이미 원자적 조건을 썼다. 자진 탈퇴, 본인 강등 허용, 웹 화면, 회귀 테스트는 이 PR에 포함되지 않았다.

한 프로젝트의 `members`는 단일 MongoDB 문서 안의 배열이다. #5385는 Owner 수를 먼저 읽어 두는 대신 다음 조건을 `UpdateOne`의 필터에 넣었다. 아래는 원래 필터를 풀어쓴 의사 코드다.

```text
프로젝트 ID가 일치하고 다음 두 조건 중 하나를 만족한다.
  1. 대상 멤버가 존재하며 역할이 Owner가 아니다.
  2. 대상과 다른 사용자 중 역할이 Owner이고 초대를 수락한 멤버가 있다.
```

- `$or`로 두 조건을 묶고 `$elemMatch`로 사용자 ID, 역할, 수락 상태가 같은 멤버에 속하도록 했다.
- 조건을 만족하면 제거는 `$pull`, 역할 변경은 `arrayFilters`와 `$set`을 썼다. 조건과 변경은 한 번의 쓰기로 처리했다.
- A와 B만 Owner인 상태에서 서로를 동시에 제거한다고 가정한다. A가 B를 먼저 제거하면 다음 쓰기 시점에는 A 외에 수락한 Owner가 없다. 두 번째 요청의 필터가 일치하지 않으므로 A가 남는다. [MongoDB 단일 문서 원자성](https://www.mongodb.com/docs/manual/core/write-operations-atomicity/)에 따른 동작이다.

**#5385와 비교해 확인할 사항**

1. 변경 시점에도 요청자가 해당 작업을 할 권한이 있는지, 대상의 멤버십이 기대 상태인지 확인한다. 프로젝트의 멤버 상태와 인증된 사용자 ID를 사용한다.
2. 강등, 제거, 탈퇴가 활성 Owner를 줄일 때 공통 조건을 적용한다. 본인 탈퇴는 [기존의 `Exited` 상태 전환](../chaoscenter/authentication/pkg/project/repository.go#L256-L300)을 보존한다. 정상적인 역할 승격과 일반 멤버 작업을 막지 않는다.
3. #5385는 `MatchedCount == 0`을 모두 `ErrLastProjectOwner`로 처리했다. 프로젝트나 대상이 없거나, 권한 또는 멤버십이 이미 바뀐 경우를 구분하고 변경 결과를 확인한다.
4. 단일 문서 원자성은 해당 프로젝트 문서에만 적용된다. 계정 컬렉션과의 정합성은 별도로 검토한다. 화면에서는 마지막 Owner인 경우 이유를 알려 주고, 동시에 상태가 바뀌어 거절되면 최신 목록을 다시 불러온다.

## 6. 검증 계획과 PR 준비

아래는 **수정 후 확인할 동작**이다. 실제 통과 여부는 [검증 기록](issue-5052-review/README.md)을 참고한다. 매 시나리오마다 원래 멤버 구성으로 되돌리거나 별도 테스트 프로젝트를 준비한다.

| 조건과 작업 | 기대 결과 |
| --- | --- |
| A와 B가 Owner이고 A가 C(Editor)를 제거 | 기존 기능 유지. A와 B는 남는다. |
| A가 B를 Editor, Executor, Viewer로 각각 변경하거나 제거 | A가 남는다. 강등된 B는 새 역할만 사용하고 제거된 B는 접근할 수 없다. |
| B가 생성자 A를 강등하거나 제거 | Owner 동등 권한 제안이 수용되면 허용한다. 생성 이력은 유지한다. |
| A 또는 B가 스스로 강등하거나 탈퇴 | 다른 Owner가 남는다. 본인 메뉴와 현재 화면이 즉시 갱신된다. |
| A만 활성 Owner이고 B는 초대 대기, 거절, 탈퇴 또는 비활성 | A의 강등·제거·탈퇴를 막는다. 대기 중인 초대 취소는 가능하다. |
| A가 C를 Owner로 승격한 뒤 탈퇴 | 활성 Owner C가 남는다. 재로그인과 프로젝트 전환을 확인한다. |
| 일반 멤버가 다른 멤버를 관리하거나 스스로 탈퇴 | 관리 요청은 거절하고 본인 탈퇴는 허용한다. 다른 프로젝트의 같은 사용자 권한은 변하지 않는다. |
| A와 B가 동시에 서로 제거, 동시 탈퇴, 탈퇴와 강등을 각각 시도 | 두 명 모두 사라지는 결과를 막는다. 실제 MongoDB에서 응답과 최종 문서의 활성 Owner를 함께 확인한다. |
| 다른 탭에서 권한 변경 후 다시 작업하거나 동일 요청을 재시도 | 최신 권한을 적용한다. 없는 대상과 이미 처리된 작업을 마지막 Owner 오류로 오인하지 않는다. |
| 탈퇴 또는 제거 이후 재초대 및 수락 | 프로젝트가 올바른 목록에 한 번만 표시된다. 새 역할로 접근한다. |

### 테스트 실행

기존 [TestInvitationHandlersActOnTheCaller](../chaoscenter/authentication/api/handlers/rest/project_handler_test.go#L331-L394)는 초대 수락·거절·탈퇴가 로그인한 본인에게 적용되는지 확인한다. 이 회귀 테스트를 유지하고 [#5600](https://github.com/litmuschaos/litmus/pull/5600)의 동작을 보존한다. 핸들러 테스트와 별도로 격리된 MongoDB에서 동시 작업을 검증한다. 웹에서는 메뉴 노출, 비활성 사유, 성공 후 이동과 목록 갱신을 테스트한다.

저장소 루트에서 각 블록을 별도 터미널로 실행한다. 기준 커밋에서 `-run`으로 지정한 기존 테스트는 수락·거절·탈퇴 3개 하위 사례가 모두 통과했다. 추가 검증에는 [별도 테스트 절차](issue-5052-review/evidence/README.md)를 사용한다. 아래는 구현 브랜치에서 다시 실행할 기본 명령이다.

```bash
cd chaoscenter/authentication
go test ./api/handlers/rest -run '^TestInvitationHandlersActOnTheCaller$' -count=1
go test ./api/handlers/rest ./pkg/project -count=1
go test ./...
go vet ./...
```

```bash
cd chaoscenter/web
yarn typecheck
yarn lint
yarn test
```

### 기여 절차

1. [기여 가이드](../CONTRIBUTING.md)와 [PR 템플릿](../.github/PULL_REQUEST_TEMPLATE.md)을 확인한다. [#5512](https://github.com/litmuschaos/litmus/pull/5512)의 멤버 조회 규칙과 [#5509](https://github.com/litmuschaos/litmus/pull/5509)의 프로젝트 전환 동작도 보존한다.
2. 저장소 루트에서 `git status --short`로 변경 파일을 확인한다. 웹 실행 중 `chaoscenter/web/src/strings/types.ts`와 `ChaosProbeConfiguration.module.scss.d.ts`에 자동 변경이 생긴 적이 있다. 작업과 무관한 변경이나 로컬 설정은 스테이징에서 제외한다.
3. 관련 파일만 `git add`로 선택하고 `git diff --cached`로 검토한다. 모든 코드 커밋에 DCO 서명(`git commit -s`)을 넣는다. 예시는 아래와 같다.

```bash
git commit -s -m "fix(chaoscenter): allow owners to manage membership while preserving the last owner"
git fetch origin master
git diff --check origin/master...HEAD
git diff --stat origin/master...HEAD
```

4. 원본과의 차이를 확인하고 수정한 구현 브랜치에서 테스트를 다시 실행한다. 결과를 확인한 뒤 `git push -u fork HEAD`로 구현 브랜치를 푸시한다.
5. `Coen90/litmus`의 구현 브랜치에서 `litmuschaos/litmus:master`로 PR을 연다. [#5052](https://github.com/litmuschaos/litmus/issues/5052)를 연결하고 기존 PR에서 참고한 부분, 동시성 테스트 결과, 변경 전후 UI 스크린샷을 첨부한다. 문서 브랜치는 PR에 포함하지 않는다.

## 부록. 역할이 달라진 배경

| 한국 시간 기준 | 프로젝트 역할 | 변경 내용 |
| --- | --- | --- |
| 2020-08-31 | Owner, Editor, Viewer | [#1931](https://github.com/litmuschaos/litmus/pull/1931)에서 세 역할을 정의했다. |
| 2024-07-02 | Owner, Executor, Viewer | [#4737](https://github.com/litmuschaos/litmus/pull/4737)에서 Editor를 Executor로 교체했다. #5052가 등록된 2025년 2월에는 이 구성이었다. |
| 2026-10-27 | Owner, Editor, Executor, Viewer | [#5339](https://github.com/litmuschaos/litmus/issues/5339)의 요구에 따라 [#5340](https://github.com/litmuschaos/litmus/pull/5340)에서 Editor가 다시 추가됐다. |

[현재 GraphQL 권한 규칙](../chaoscenter/graphql/server/pkg/authorization/roles.go#L64-L90)에서 Viewer는 조회, Executor는 실험 재실행·중지, Editor는 실험 생성·수정·삭제까지 할 수 있다. 멤버 관리는 프로젝트 Owner 권한으로 구분한다. 현재 재현 절차에서 C를 Editor로 초대한 이유는 일반 멤버 동작을 비교하기 위해서다.
