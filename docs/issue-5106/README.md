# #5106 · 계정 비활성화와 프로젝트 표시 여부

[원본 이슈](https://github.com/litmuschaos/litmus/issues/5106) · [영문 PR 본문](PR.en.md) · [작업 기준 코드](https://github.com/litmuschaos/litmus/tree/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication)

## 작업 결과와 PR 작성 자료

- 개발 브랜치는 [codex/fix-5106-project-visibility](https://github.com/Coen90/litmus/tree/codex/fix-5106-project-visibility)다. [검증한 커밋](https://github.com/Coen90/litmus/commit/4f450948a14e0bd692d8055d7c6b05b7e9ab19f0)까지 기준 master와 비교해 변경한 파일은 인증 모듈의 구현과 회귀 테스트 두 개다.
- 이 문서와 검증 기록은 같은 master에서 분기한 [codex/fix-5106-project-visibility-docs](https://github.com/Coen90/litmus/tree/codex/fix-5106-project-visibility-docs/docs/issue-5106)에만 있다.
- 제안 제목은 `fix(chaoscenter): keep shared projects visible while an active Owner remains`이다.
- [영문 PR 본문](PR.en.md) · [한글 번역](PR.ko.md) · [Red/Green 및 재현 절차](VERIFICATION.md) · [핸들러 비교 코드](HANDLER.md)
- [기존 기여자의 답변](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-7759422562)은 작업을 양보한다는 의미다. 메인테이너의 공식 배정과 구분한다. [담당자 배정 안내](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-3744178590)를 고려해 제출 전 배정 여부를 확인한다. 새 이슈나 업스트림 PR은 이 작업에서 게시하지 않았다.

## 다른 PC에서 이어서 작업하기

`fork`가 `Coen90/litmus`를 가리키는 저장소에서 두 브랜치를 가져온다. 아래 명령은 현재 작업 디렉터리의 파일을 바꾸지 않는다.

```sh
git fetch fork codex/fix-5106-project-visibility codex/fix-5106-project-visibility-docs
git log -1 --oneline fork/codex/fix-5106-project-visibility
git log -1 --oneline fork/codex/fix-5106-project-visibility-docs
```

코드와 테스트를 확인할 때는 개발 브랜치의 `4f450948a`을 기준으로 [검증 절차](VERIFICATION.md#실행-절차)를 따른다. [핸들러 검사](HANDLER.md)는 개발 브랜치를 유지한 채 문서 브랜치에서 예제를 읽어 실행할 수 있다.

## 요구사항과 범위

관리자가 사용자 B를 비활성화해도 프로젝트에 활성 Owner A가 남아 있으면 A는 계속 프로젝트를 볼 수 있어야 한다. 원문에서는 B가 초대 대기 중이었다. [추가 재현](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-7755655703)에서는 B가 초대를 수락하거나 탈퇴한 뒤에도 A의 목록에서 프로젝트가 사라졌다. B를 프로젝트에서 제거한 뒤에는 문제가 재현되지 않았다.

원문은 어떤 사용자를 비활성화해도 프로젝트 표시가 달라지지 않기를 요청했다. [이후 논의](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-6724761945)에서 마지막 활성 Owner에 대한 정책은 확정되지 않았다. 마지막 활성 Owner를 비활성화하면 Editor를 포함한 멤버의 Projects 목록에서 프로젝트를 숨긴다. 기존 Owner 계정을 다시 활성화하거나 다른 활성 사용자가 Owner 초대를 수락하면 프로젝트를 다시 표시한다. PR 초안에 정책 확인 요청을 포함했다.

| 대상 B의 멤버십 | 다른 활성 Owner | B 비활성화 | B 재활성화 |
|---|---|---|---|
| 수락한 Owner | 있음 | 표시 유지 | 표시 |
| 수락한 Owner | 없음 | 숨김 | 표시 |
| 대기, 거절, 탈퇴한 Owner | 무관 | 기존 상태 유지 | 기존 상태 유지 |
| Editor 등 다른 역할 | 무관 | 기존 상태 유지 | 기존 상태 유지 |
| 멤버 기록 없음 | 무관 | 변경 없음 | 변경 없음 |

활성 Owner는 같은 멤버 레코드의 역할이 Owner이고 초대 상태가 Accepted이며 deactivated_at이 누락, null 또는 0인 사용자다. 비활성화 시 대상 멤버의 시각을 기록하고 재활성화 시 0으로 바꾸는 동작은 역할과 무관하게 유지한다.

## 원인

1. [관리자 요청](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/api/handlers/rest/user_handlers.go#L624-L678)은 [UpdateStateTransaction](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/pkg/services/transaction_service.go#L18-L72)으로 사용자와 프로젝트를 함께 갱신한다.
2. [UpdateProjectState](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/pkg/project/repository.go#L343-L388)는 멤버 시각을 갱신한 뒤 B의 Owner 역할만 확인해 프로젝트 전체의 is_removed를 덮어쓴다. [목록 필터](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/api/utils/project_utils.go#L102-L120)가 숨겨진 프로젝트를 제외한다.
3. 기존 [UpdateInvite](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/pkg/project/repository.go#L257-L286)는 초대 수락 시 가입 시각과 초대 상태만 갱신했다. 마지막 활성 Owner를 비활성화한 후 새 Owner가 초대를 수락해도 프로젝트가 계속 숨겨졌다.

## 이전 시도와 경계

[PR #5386](https://github.com/litmuschaos/litmus/pull/5386)은 병합되지 않았다. 리뷰에서 지적한 [누락된 시각](https://github.com/litmuschaos/litmus/pull/5386#discussion_r2674149282), [동일한 BSON 키 중복](https://github.com/litmuschaos/litmus/pull/5386#discussion_r3153312741), [초대 수락 여부](https://github.com/litmuschaos/litmus/pull/5386#discussion_r3153312783)를 검증 대상으로 삼았다.

[PR #5790](https://github.com/litmuschaos/litmus/pull/5790)은 멤버 제거, 탈퇴, 역할 변경을 다룬다. 이번 변경은 관리자 계정 상태 변경과 초대 수락에 적용하며 #5790의 병합에 의존하지 않는다. 기존에 잘못 숨겨진 모든 프로젝트를 일괄 복구하거나 UI, API, 스키마를 변경하지 않는다.

## 구현

고정된 조회 조건, 배열 필터와 업데이트에는 `bson.D`를 사용한다. `Key`와 `Value`를 명시해 `go vet`의 구조체 필드명 생략 경고를 피했다. 재초대할 때 `role`을 추가하는 `set`과 계정을 비활성화할 때 `$not`을 추가하는 `ownerFilter`는 `bson.M`으로 두었다. 초대 수락 파이프라인 안에서도 중첩된 `$map`과 `$cond`를 읽기 쉽게 표현하기 위해 `bson.M`을 사용했다.

[repository.go](https://github.com/Coen90/litmus/blob/4f450948a14e0bd692d8055d7c6b05b7e9ab19f0/chaoscenter/authentication/pkg/project/repository.go#L365-L400)의 UpdateProjectState 안에서 기존 두 번의 UpdateMany와 세션 컨텍스트를 그대로 사용한다.

1. 첫 쿼리의 대상을 `members.user_id`로 좁힌다. 배열 필터로 해당 멤버의 `deactivated_at`만 변경한다. 기존의 광범위한 쿼리는 관계없는 문서에 멤버 배열이 없을 때도 배열 갱신을 시도해 실패했다.
2. 두 번째 쿼리는 대상 ID, Owner 역할, Accepted 초대 상태를 한 `$elemMatch`에 넣는다. 서로 다른 멤버의 조건이 섞이는 것을 막는다.
3. 비활성화할 때에만 같은 `members` 조건에 `$not`과 두 번째 `$elemMatch`를 추가한다. 수락한 Owner 중 `deactivated_at`이 `$in: [null, 0]`인 멤버가 한 명이라도 있으면 숨김 처리에서 제외된다. 누락된 값도 null 조건에 일치한다. 첫 쿼리에서 대상 사용자의 시각이 갱신된 상태이므로 별도로 사용자 수를 세거나 대상 ID를 제외할 필요가 없다.
4. 재활성화하면 수락한 Owner가 속한 프로젝트에만 `is_removed=false`를 적용한다. 탈퇴 기록과 미수락 초대로는 숨김 상태가 해제되지 않는다.

두 쓰기의 원자성은 호출자가 시작한 서비스 트랜잭션에 의존한다. 물리적 프로젝트 삭제는 [별도 DeleteOne](https://github.com/Coen90/litmus/blob/4f450948a14e0bd692d8055d7c6b05b7e9ab19f0/chaoscenter/authentication/pkg/project/repository.go#L648-L662)을 사용하며 재활성화 작업은 문서를 생성하지 않는다.

### B01 · 숨겨진 프로젝트에서 Owner 초대 수락

[`UpdateInvite`](https://github.com/Coen90/litmus/blob/4f450948a14e0bd692d8055d7c6b05b7e9ab19f0/chaoscenter/authentication/pkg/project/repository.go#L256-L322)는 초대 수락을 `acceptInvitation`으로 분리한다. MongoDB 4.2의 업데이트 파이프라인으로 같은 프로젝트 문서에서 초대 상태, 가입 시각, 표시 여부를 한 번에 갱신한다. 인증된 사용자 ID와 일치하고 활성 상태인 Pending 멤버만 Accepted로 변경한다. 그 멤버의 저장된 역할이 Owner이면 `is_removed=false`로 바꾼다. 다른 역할이면 기존 표시 상태를 유지한다.

기존 Owner의 비활성화 시각과 다른 멤버의 데이터는 유지된다. 비활성 계정, 이미 처리한 초대 또는 멤버가 없는 프로젝트는 수락으로 변경되지 않는다. 프로젝트의 `state` 필드와 명시적 삭제 경로도 그대로다.

## 별도로 추적할 현상

아래 세 현상은 B01 수정 전 비교한 기준 master와 개발 브랜치 양쪽에서 재현했다. 번호는 로컬 검증 기록용이며 GitHub 이슈 번호와 다르다.

| 구분 | 재현 조건과 관찰 결과 |
|---|---|
| B02 | 같은 프로젝트의 두 Owner 계정을 동시에 비활성화하면 MongoDB 쓰기 충돌로 한 요청이 HTTP 500을 반환했다. [동일 초대의 중복 수락](VERIFICATION.md#동일-초대의-중복-수락)과는 다른 요청이다. |
| B03 | 대기·거절·탈퇴 상태의 Owner 프로젝트가 Settings → Your Projects에 남았다. Projects 목록에서는 제외됐다. |
| B04 | 유일한 Owner가 다른 사용자를 Owner로 초대했을 때, 수신자의 Invitations에서 Invited By에 수신자 본인이 표시됐다. |

## 검토 기록과 남은 범위

- 독립 코드 리뷰에서 테스트의 기대값을 조회 결과의 다른 필드에서 유추할 경우 오류를 놓칠 수 있다는 의견이 있었다. 초기 표시 상태와 기존 Owner 레코드를 각각 대조하도록 바꿨다. 테스트 DB 정리에서 삭제가 실패해도 연결 종료를 시도한다.
- 이미 숨겨진 프로젝트의 과거 원인은 저장돼 있지 않다. 이 수정은 별도 데이터 보정 작업을 수행하지 않는다. 수정 전에 이미 수락했지만 숨겨져 있는 프로젝트는 자동으로 소급 복원되지 않는다.
- 새 의존성, 화면 변경, 권한 변경, 신규 스키마는 없다. 수정 전후에 사이드 브라우저, 인증 API, MongoDB에서 [초대 수락 후 프로젝트 복원](VERIFICATION.md#b01-브라우저-검증)을 확인했다.
