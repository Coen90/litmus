# #5106 · Owner 계정 상태와 프로젝트 표시 여부

**2026년 12월 18일 기준** · [이슈 #5106](https://github.com/litmuschaos/litmus/issues/5106) · [개발 브랜치](https://github.com/Coen90/litmus/tree/codex/fix-5106-project-visibility) · [세 커밋 전체 변경](https://github.com/Coen90/litmus/compare/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa...3c5c6aecb6b7c0f49a479d11708fec94b19aaf6b)

이번 변경의 목표는 관리자가 한 계정을 비활성화해도 **다른 활성 Owner가 남은 프로젝트를 계속 볼 수 있게 하는 것**이다. STEP 1~3은 계정 상태가 바뀌는 경로만 수정한다. STEP 4·5는 초대 수락 경로에서 발생하는 별도 문제로 분리했다.

| 바로가기 | 내용 |
|---|---|
| [검증 기록](VERIFICATION.md) | 단계별 실패와 통과, 단위 테스트 실행, 정적 검사 결과 |
| [화면에서 재현하기](HANDLER.md) | 계정과 프로젝트 준비, 인증 서버 재시작, 결과 판정 |
| [STEP 4·5와 후속 이슈](FOLLOW_UP.md) | B01 재현, 이전 실험, 분리 이유, B02~B04 |
| [영문 PR 본문](PR.en.md) · [한글 번역](PR.ko.md) | 이번 개발 브랜치 기준 초안과 마지막 Owner 정책 확인 요청 |

## 작업 경위

- [최초 제보](https://github.com/litmuschaos/litmus/issues/5106)는 다른 Owner가 있는 프로젝트에서 초대 대기 중인 Owner를 비활성화하자 Projects 목록에서 프로젝트가 사라진 사례다.
- [추가 재현 기록](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-7755655703)에서는 초대를 수락한 공동 Owner 또는 탈퇴한 Owner를 비활성화해도 같은 문제가 발생했다. 프로젝트에서 제거되어 멤버 기록이 없는 사용자는 영향을 주지 않았다. 계정을 다시 활성화하면 사라진 프로젝트가 돌아오기도 했다.
- [기존 기여자의 답변](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-7759422562)은 작업을 양보한다는 뜻이다. PR 제출 전 [메인테이너의 배정 안내](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-3744178590)와 실제 담당자를 확인한다.
- [이전 PR #5386](https://github.com/litmuschaos/litmus/pull/5386)의 [누락된 시각](https://github.com/litmuschaos/litmus/pull/5386#discussion_r2674149282), [중복 BSON 키](https://github.com/litmuschaos/litmus/pull/5386#discussion_r3153312741), [초대 수락 상태](https://github.com/litmuschaos/litmus/pull/5386#discussion_r3153312783)에 관한 검토 내용을 참고했다. 멤버 제거·탈퇴·권한 변경을 다루는 [PR #5790](https://github.com/litmuschaos/litmus/pull/5790)과 독립적으로 검토할 수 있다.

## 개발 커밋

제안하는 PR 제목은 `fix(chaoscenter): keep shared projects visible while an active Owner remains`이다.

기준은 [원본 master `7a7a4ebb9`](https://github.com/litmuschaos/litmus/commit/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa)다. 각 커밋에 구현과 해당 단계의 단위 테스트가 함께 있다.

| 순서 | 커밋 | 해결한 문제 |
|---|---|---|
| STEP 1 | [`f19ab8939`](https://github.com/Coen90/litmus/commit/f19ab89391828bfc6fd4a451c441b469bb7956c3) | 프로젝트 표시 여부를 바꿀 수 있는 대상을 초대를 수락한 Owner로 제한한다. |
| STEP 2 | [`a77ffc308`](https://github.com/Coen90/litmus/commit/a77ffc3080218f976b6e188c9eaa9ae775256d98) | 비활성화 후 다른 활성 Owner가 남은 프로젝트를 숨김 대상에서 제외한다. |
| STEP 3 | [`3c5c6aecb`](https://github.com/Coen90/litmus/commit/3c5c6aecb6b7c0f49a479d11708fec94b19aaf6b) | 첫 번째 갱신의 조회 조건에 `members.user_id`를 추가한다. |

개발 변경은 [repository.go](https://github.com/Coen90/litmus/blob/3c5c6aecb6b7c0f49a479d11708fec94b19aaf6b/chaoscenter/authentication/pkg/project/repository.go#L343-L394)와 [repository_test.go](https://github.com/Coen90/litmus/blob/3c5c6aecb6b7c0f49a479d11708fec94b19aaf6b/chaoscenter/authentication/pkg/project/repository_test.go) 두 파일이다. 세 테스트가 모두 `UpdateProjectState`를 호출하므로 파일명을 `project_state_test.go`에서 대상 파일에 맞춘 `repository_test.go`로 바꿨다. API, 스키마, 의존성, UI는 그대로다.

## 프로젝트가 사라진 이유

[관리자의 계정 상태 변경 요청](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/api/handlers/rest/user_handlers.go#L624-L678)은 [UpdateStateTransaction](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/pkg/services/transaction_service.go#L18-L72)에서 계정과 프로젝트 멤버 정보를 함께 갱신한다. 기존 두 번째 `UpdateMany`는 대상 사용자에게 Owner 역할만 있으면 프로젝트 전체의 `is_removed`에 계정 비활성화 여부를 그대로 기록했다.

[Projects 목록](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/api/utils/project_utils.go#L102-L120)은 `is_removed=false`인 프로젝트를 조회한다. 숨겨져도 프로젝트 문서와 `state` 필드는 유지된다. [명시적인 프로젝트 삭제](https://github.com/Coen90/litmus/blob/3c5c6aecb6b7c0f49a479d11708fec94b19aaf6b/chaoscenter/authentication/pkg/project/repository.go#L642-L656)는 별도의 `DeleteOne` 경로다. 이번 변경에는 과거에 잘못 숨겨진 데이터를 일괄 복구하는 작업이 없다.

## 수정 후 동작

활성 Owner는 **같은 멤버 기록**에서 역할이 `Owner`이고 초대 상태가 `Accepted`이며 `deactivated_at`이 누락, `null` 또는 `0`인 사용자다. 아래 표는 계정 B의 상태를 바꿀 때 프로젝트의 `is_removed`에 적용하는 규칙이다.

| B의 멤버 상태 | 다른 활성 Owner | B 비활성화 | B 재활성화 |
|---|---|---|---|
| 수락한 Owner | 있음 | 기존 값 유지 | 표시 |
| 수락한 Owner | 없음 | 숨김 | 표시 |
| 대기·거절·탈퇴한 Owner | 무관 | 기존 값 유지 | 기존 값 유지 |
| Editor, Executor, Viewer | 무관 | 기존 값 유지 | 기존 값 유지 |
| 멤버 기록 없음 | 무관 | 갱신 대상에서 제외 | 갱신 대상에서 제외 |

**마지막 Owner에 대한 정책은 검토가 필요하다.** 최초 제보자는 사용자 비활성화가 프로젝트 표시 여부에 영향을 주지 않기를 요청했다. [후속 논의](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-6724761945)에서 마지막 활성 Owner까지 비활성화할 때의 정책은 확정되지 않았다. 현재 구현은 이때 프로젝트를 숨기므로 Editor도 목록에서 볼 수 없다. 수락한 Owner 계정을 다시 활성화하면 복원된다. PR 초안에서 이 동작에 대한 확인을 요청한다.

## 두 번의 갱신 순서

1. **멤버 시각 갱신** · 첫 번째 `UpdateMany`는 `members.user_id`로 관련 프로젝트를 고른 뒤 `arrayFilters`로 그 사용자만 갱신한다. 비활성화할 때는 시각을 밀리초로 기록하고 재활성화할 때는 0을 기록한다. 이 단계는 역할과 무관하다.
2. **프로젝트 표시 여부 갱신** · 두 번째 `UpdateMany`는 ID, Owner 역할, 수락 상태를 한 `$elemMatch`에서 확인한다. 비활성화할 때만 같은 `members` 키에 `$not`과 두 번째 `$elemMatch`를 붙여 활성 Owner가 남은 프로젝트를 제외한다. 첫 번째 갱신으로 B가 이미 비활성 상태이므로 B를 다시 제외하거나 Owner 수를 별도로 조회할 필요가 없다. 재활성화할 때는 B 자신이 활성 Owner가 되므로 이 조건을 추가하지 않는다.

기존 트랜잭션과 두 번의 쓰기를 유지한다. 고정 조건은 `bson.D`를 쓰고, 비활성화 시 `$not`을 추가하는 `ownerFilter`에만 `bson.M`을 사용한다. 추가한 `bson.D` 항목에는 `Key`와 `Value`를 명시했다.

## 다른 PC에서 이어서 작업하기

**개발은 `codex/fix-5106-project-visibility`, 문서는 `codex/fix-5106-project-visibility-docs`에서 이어간다.** 이 시점의 개발 커밋은 `3c5c6aecb`다. 기존 개발 브랜치의 세 커밋은 [백업 브랜치](https://github.com/Coen90/litmus/tree/codex/backup-5106-before-rework-4f450948a)에 보존했다. 새 이력에는 STEP 1~3만 들어 있다.

### 새 폴더에서 시작하기

아래 명령은 포크를 `fork`, 원본 저장소를 `origin`으로 등록한다. 이전 버전을 이미 받아 둔 PC에서도 별도 폴더를 쓰면 기존 작업을 보존할 수 있다.

```sh
git clone --origin fork --branch codex/fix-5106-project-visibility https://github.com/Coen90/litmus.git litmus-5106
cd litmus-5106
git remote add origin https://github.com/litmuschaos/litmus.git
git status -sb
git log --oneline -3
```

### 기존 저장소를 계속 사용하기

`git remote -v`로 `fork`가 `Coen90/litmus`를 가리키는지 확인한다. 이전 이력에서 바로 `git pull`하면 분기된 이력이 섞일 수 있다. 먼저 원격을 갱신하고 현재 작업을 확인한다.

```sh
git fetch fork
git status -sb
git log --reverse --oneline 7a7a4ebb9..fork/codex/fix-5106-project-visibility
```

이미 새 이력의 개발 브랜치에 있다면 그대로 작업한다. 이전 커밋 `4f450948a`를 사용 중이라면 기존 변경을 먼저 보존한 뒤, 아래처럼 새 이름으로 작업 브랜치를 만든다. 이 명령은 이전 로컬 브랜치를 유지한다.

```sh
git switch --no-track -c codex/continue-5106 fork/codex/fix-5106-project-visibility
```

이 경우 나중에 추가 작업을 같은 포크 개발 브랜치에 올릴 때는 `git push fork HEAD:refs/heads/codex/fix-5106-project-visibility`를 사용한다. 원격에 새 커밋이 있다면 먼저 변경 내역을 검토한다.

### 작업 전 확인

저장소 루트에서 [문서](https://github.com/Coen90/litmus/tree/codex/fix-5106-project-visibility-docs/docs/issue-5106)를 읽고 Go 1.26 환경에서 모의 단위 테스트를 실행한다. 별도 MongoDB나 개발 서버는 필요 없다.

```sh
git show fork/codex/fix-5106-project-visibility-docs:docs/issue-5106/README.md
git diff --stat 7a7a4ebb9...HEAD
(cd chaoscenter/authentication && go test -mod=readonly -count=1 -v ./pkg/project)
```

인계 시점의 변경 파일은 `repository.go`와 `repository_test.go` 두 개이며, 상위 테스트 3개의 하위 사례 6건이 모두 통과한다. 다음 검토 항목은 [화면에서 STEP 1~3 재확인](HANDLER.md)과 [마지막 Owner 정책 확인](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-6724761945)이다. [STEP 4·5](FOLLOW_UP.md)는 별도 이슈에서 다룰 예정이다.
