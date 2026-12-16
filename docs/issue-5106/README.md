# #5106 · 계정 비활성화와 프로젝트 표시 여부

[원본 이슈](https://github.com/litmuschaos/litmus/issues/5106) · [영문 PR 본문](PR.en.md) · [작업 기준 코드](https://github.com/litmuschaos/litmus/tree/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication)

## 작업 결과와 PR 작성 자료

- 개발 브랜치는 [codex/fix-5106-project-visibility](https://github.com/Coen90/litmus/tree/codex/fix-5106-project-visibility)다. [개발 커밋](https://github.com/Coen90/litmus/commit/a6d29de6662a18c30748ce6654fd36be2652a732)에는 인증 모듈의 구현과 회귀 테스트 두 파일만 포함한다.
- 이 문서와 검증 기록은 같은 master에서 분기한 [codex/fix-5106-project-visibility-docs](https://github.com/Coen90/litmus/tree/codex/fix-5106-project-visibility-docs/docs/issue-5106)에만 있다.
- 제안 제목은 `fix(chaoscenter): keep shared projects visible when an Owner is disabled`이다.
- [영문 PR 본문](PR.en.md) · [한글 번역](PR.ko.md) · [Red/Green 및 재현 절차](VERIFICATION.md) · [핸들러 비교 코드](HANDLER.md)
- [기존 기여자의 답변](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-7759422562)은 작업을 양보한다는 의미다. 메인테이너의 공식 배정과 구분한다. [담당자 배정 안내](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-3744178590)를 고려해 제출 전 배정 여부를 확인한다. 새 이슈나 업스트림 PR은 이 작업에서 게시하지 않았다.

## 요구사항과 범위

관리자가 사용자 B를 비활성화해도 프로젝트에 활성 Owner A가 남아 있으면 A는 계속 프로젝트를 볼 수 있어야 한다. 원문에서는 B가 초대 대기 중이었다. [추가 재현](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-7755655703)에서는 B가 초대를 수락하거나 탈퇴한 뒤에도 A의 목록에서 프로젝트가 사라졌다. B를 프로젝트에서 제거한 뒤에는 문제가 재현되지 않았다.

원문은 어떤 사용자를 비활성화해도 프로젝트 표시가 달라지지 않기를 요청했다. [이후 논의](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-6724761945)에서 마지막 활성 Owner에 대한 정책은 확정되지 않았다. 이 변경에서는 기존의 마지막 Owner 비활성화 시 숨김, 재활성화 시 복원을 유지하기로 가정한다. 이는 리뷰에서 확인할 정책이다.

| 대상 B의 멤버십 | 다른 활성 Owner | B 비활성화 | B 재활성화 |
|---|---|---|---|
| 수락한 Owner | 있음 | 표시 유지 | 표시 |
| 수락한 Owner | 없음 | 숨김 | 표시 |
| 대기, 거절, 탈퇴한 Owner | 무관 | 기존 상태 유지 | 기존 상태 유지 |
| Editor 등 다른 역할 | 무관 | 기존 상태 유지 | 기존 상태 유지 |
| 멤버 기록 없음 | 무관 | 변경 없음 | 변경 없음 |

활성 Owner는 같은 멤버 레코드의 역할이 Owner이고 초대 상태가 Accepted이며 deactivated_at이 누락, null 또는 0인 사용자다. 비활성화 시 대상 멤버의 시각을 기록하고 재활성화 시 0으로 바꾸는 동작은 역할과 무관하게 유지한다.

## 원인과 개발 순서

1. [관리자 요청](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/api/handlers/rest/user_handlers.go#L624-L678)은 [UpdateStateTransaction](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/pkg/services/transaction_service.go#L18-L72)으로 사용자와 프로젝트를 함께 갱신한다.
2. [UpdateProjectState](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/pkg/project/repository.go#L343-L388)는 멤버 시각을 갱신한 뒤 B의 Owner 역할만 확인해 프로젝트 전체의 is_removed를 덮어쓴다. [목록 필터](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/api/utils/project_utils.go#L102-L120)가 숨겨진 프로젝트를 제외한다.
3. 실제 MongoDB에서 대기 및 탈퇴 상태로 실패를 먼저 확인한다. 수락한 Owner만 프로젝트 표시를 바꿀 수 있도록 제한하고 다시 검증한다.
4. 공동 Owner와 마지막 Owner 조건을 테스트에 추가한다. 멤버 시각 갱신 후 같은 트랜잭션에서 남은 활성 Owner를 검사하도록 한다. 사용자별 프로젝트 혼합 사례와 재활성화를 확인한다.
5. 대조군과 예외 상황을 보강하고 전체 인증 모듈 테스트와 정적 검사를 실행한다. 코드는 개발 브랜치에, 분석과 검증 기록 및 PR 초안은 `codex/fix-5106-project-visibility-docs` 브랜치에 둔다.

## 이전 시도와 경계

[PR #5386](https://github.com/litmuschaos/litmus/pull/5386)은 병합되지 않았다. 리뷰에서 지적한 [누락된 시각](https://github.com/litmuschaos/litmus/pull/5386#discussion_r2674149282), [동일한 BSON 키 중복](https://github.com/litmuschaos/litmus/pull/5386#discussion_r3153312741), [초대 수락 여부](https://github.com/litmuschaos/litmus/pull/5386#discussion_r3153312783)를 검증 대상으로 삼았다.

[PR #5790](https://github.com/litmuschaos/litmus/pull/5790)은 멤버 제거, 탈퇴, 역할 변경을 다룬다. 이번 변경은 관리자 계정 상태 변경 경로에만 적용하며 #5790의 병합에 의존하지 않는다. 기존에 잘못 숨겨진 모든 프로젝트를 일괄 복구하거나 UI, API, 스키마를 변경하지 않는다.

## 최종 구현

[repository.go](https://github.com/Coen90/litmus/blob/a6d29de6662a18c30748ce6654fd36be2652a732/chaoscenter/authentication/pkg/project/repository.go#L343-L375)의 UpdateProjectState 안에서 기존 두 번의 UpdateMany와 세션 컨텍스트를 그대로 사용한다.

1. 첫 쿼리의 대상을 `members.user_id`로 좁힌다. 배열 필터로 해당 멤버의 `deactivated_at`만 변경한다. 기존의 광범위한 쿼리는 관계없는 문서에 멤버 배열이 없을 때도 배열 갱신을 시도해 실패했다.
2. 두 번째 쿼리는 대상 ID, Owner 역할, Accepted 초대 상태를 한 `$elemMatch`에 넣는다. 서로 다른 멤버의 조건이 섞이는 것을 막는다.
3. 비활성화할 때에만 같은 `members` 조건에 `$not`과 두 번째 `$elemMatch`를 추가한다. 수락한 Owner 중 `deactivated_at`이 `$in: [null, 0]`인 멤버가 한 명이라도 있으면 숨김 처리에서 제외된다. 누락된 값도 null 조건에 일치한다. 첫 쿼리에서 대상 사용자의 시각이 갱신된 상태이므로 별도로 사용자 수를 세거나 대상 ID를 제외할 필요가 없다.
4. 재활성화하면 수락한 Owner가 속한 프로젝트에만 `is_removed=false`를 적용한다. 탈퇴 기록과 미수락 초대로는 숨김 상태가 해제되지 않는다.

사용자를 조회해 Go에서 수를 센 뒤 별도로 저장하는 절차는 추가하지 않았다. 두 쓰기를 묶는 범위는 기존 서비스 트랜잭션이다. 개별 저장소 호출이 독립적으로 여러 문서의 원자성을 보장한다고 가정하지 않는다. 물리적 프로젝트 삭제는 [별도 DeleteOne](https://github.com/litmuschaos/litmus/blob/a6d29de6662a18c30748ce6654fd36be2652a732/chaoscenter/authentication/pkg/project/repository.go#L623-L638)을 사용하며 재활성화 작업은 문서를 생성하지 않는다.

## 검토 기록과 남은 범위

- 독립 코드 리뷰에서 테스트의 기대값을 조회 결과의 다른 필드에서 유추할 경우 오류를 놓칠 수 있다는 의견이 있었다. 초기 표시 상태와 기존 Owner 레코드를 각각 대조하도록 바꿨다. 테스트 DB 정리에서 삭제가 실패해도 연결 종료를 시도한다.
- 이미 숨겨진 프로젝트의 과거 원인은 저장돼 있지 않다. 이 수정은 별도 데이터 보정 작업을 수행하지 않는다. 마지막 Owner가 비활성화된 뒤 초대를 새로 수락하는 경로도 이번 계정 상태 변경 범위 밖이다.
- 새 의존성, 화면 변경, 권한 변경, 신규 스키마는 없다. 실제 브라우저와 인증 미들웨어는 이번 검증 범위에 포함하지 않았다.
