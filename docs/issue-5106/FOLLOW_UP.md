# #5106에서 분리한 작업

[현재 개발 범위](README.md)는 관리자가 계정을 비활성화하거나 재활성화할 때 실행되는 `UpdateProjectState`에 한정한다. **STEP 4와 5는 이번 PR에서 제외했다.** 아래 번호는 로컬 작업 기록용이며 GitHub 이슈 번호가 아니다.

## 분리한 이유

[이슈 본문](https://github.com/litmuschaos/litmus/issues/5106)과 [추가 재현 댓글](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-7755655703)은 계정 상태 변경이 다른 멤버의 목록에 주는 영향을 다룬다. 초대 대기 중인 사용자를 **비활성화**하는 경우는 STEP 1에 속한다. 반대로 원래 Owner가 비활성화된 뒤 다른 사용자가 **초대를 수락**하면 [UpdateInvite](https://github.com/Coen90/litmus/blob/3c5c6aecb6b7c0f49a479d11708fec94b19aaf6b/chaoscenter/authentication/pkg/project/repository.go#L256-L300)가 실행된다. 이 두 동작은 서로 다른 시점에 다른 API로 시작한다.

초대 수락을 포함하면 기존 배열 필터를 쓰는 갱신 방식과 초대 유효성 검사, 동시 요청 처리까지 검토해야 한다. 그 변경은 별도 이슈와 PR에서 함께 다루기로 했다. 지금은 `UpdateInvite`가 기준 master와 동일하다.

## STEP 4 · B01 · 새 Owner가 초대를 수락해도 프로젝트가 계속 숨겨짐

### 재현 방법

1. 일반 사용자 A가 프로젝트를 만든다. A는 유일한 활성 Owner다.
2. C는 Editor 초대를 수락하고 B의 Owner 초대는 Pending으로 남긴다.
3. 관리자가 A를 비활성화한다. 프로젝트가 숨겨진다.
4. A를 다시 활성화하지 않은 채 B가 Settings → Overview → Invitations에서 Owner 초대를 수락한다.
5. B와 C의 Projects 목록 및 `GET /list_projects` 결과를 확인한다. Settings의 소유 프로젝트 목록과 혼동하지 않는다.

**관찰한 문제** · 수락 요청이 HTTP 200이고 B가 Accepted Owner가 되어도 `is_removed=true`가 남아 B와 C의 목록에서 프로젝트가 보이지 않았다. `state`는 `active`로 유지됐다. 기존 구현은 초대 상태와 `joined_at`만 변경한다.

**후속 제안** · 수락 당사자의 저장된 역할이 Owner라면 `is_removed=false`로 복원한다. Editor, Executor, Viewer가 수락하면 기존 표시 여부를 유지한다. 기존 Owner의 비활성화 시각과 다른 멤버의 정보도 보존한다. 계정 비활성화 시 프로젝트를 숨기는 정책 자체가 변경되면 이 요구사항도 다시 검토한다.

### 구현과 원복 경위

개발을 단계별로 다시 진행할 때 `TestUpdateInviteRestoresVisibilityOnlyForOwner`가 조건부 복원 누락으로 실패했다. `acceptInvitationPipeline`을 추가한 뒤 당시 하위 테스트 7건이 통과했다. 이 실험에서는 `$map`으로 대상 멤버만 수정하고 `$anyElementTrue`와 `$cond`로 표시 상태를 결정했다. 수락 API가 역할을 `nil`로 넘기므로 DB의 멤버 역할을 기준으로 삼았다. 범위를 확정한 뒤 STEP 4 구현과 테스트를 함께 원복했다. STEP 3 완료 시점과 두 파일의 해시가 일치했다.

## STEP 5 · 유효한 초대만 한 번 수락

이번 단계별 작업에서는 설계 논의까지만 진행했다. 후속 작업에서는 다음 조건을 테스트부터 작성한다.

- 저장 시점에 사용자 ID가 일치하고 현재 멤버가 활성 상태이며 초대가 Pending인지 같은 멤버 레코드에서 확인한다. 요청이 시작됐을 때 API 검사를 통과한 뒤에도 상태는 바뀔 수 있다.
- 비활성 계정, 이미 수락·거절한 초대, 탈퇴·제거된 멤버는 수락할 수 없어야 한다. 거절한 뒤 다시 초대됐다면 새 Pending 상태로 판단한다.
- 초대 상태, 가입 시각, 프로젝트 표시 여부를 하나의 원자적 갱신으로 처리한다. 같은 초대에 두 요청이 들어오면 한 건만 성공하고 나머지는 가입 시각과 기존 멤버를 바꾸지 않아야 한다.
- 모의 테스트에서는 갱신 조건과 일치·변경 건수별 처리를 검증한다. 실제 동시 요청에 대한 보장은 별도 통합 검증으로 확인한다.

## 이전 실험과 재사용 자료

12월 17일의 [이전 개발 브랜치 백업](https://github.com/Coen90/litmus/tree/codex/backup-5106-before-rework-4f450948a)은 초대 수락 변경도 포함하고 있다. [이전 검증 기록](https://github.com/Coen90/litmus/blob/43c9f7c9bf544764df69bb49bb93aab0b932ab68/docs/issue-5106/VERIFICATION.md)과 [당시의 핸들러 예제](https://github.com/Coen90/litmus/blob/43c9f7c9bf544764df69bb49bb93aab0b932ab68/docs/issue-5106/HANDLER.md)는 그 버전 전용이다. 예제의 마지막 검사는 B가 초대를 수락한 직후의 복원을 기대하므로 현재 STEP 1~3의 통과 기준으로 쓸 수 없다.

| 이전에 확인한 항목 | 이전 구현에서의 관찰 |
|---|---|
| 모듈 테스트 | 실제 MongoDB를 포함해 하위 테스트까지 119개 통과 |
| B01 핸들러 | 별도 시나리오에서 수락 직후 복원 3회 확인 |
| B01 사이드 브라우저 | A 비활성화 후 B와 C의 목록은 각각 2개, B 수락 후 각각 3개. 새로고침과 B 재로그인 후에도 접근 가능 |
| 중복 수락 | Owner·Editor와 표시·숨김 조합을 10회씩 반복. 두 이전 커밋에서 각각 40쌍 중 매번 한 요청만 성공 |

이 결과는 후속 설계 참고용이다. [현재 검증 결과](VERIFICATION.md)는 STEP 1~3에 해당하는 모의 테스트를 기준으로 한다.

## 별도로 관찰한 현상

아래 현상은 과거 기준 master와 당시 개발 버전 양쪽에서 관찰했다. 이번 커밋의 실서버 재검증 대상에서는 제외했다.

| 구분 | 재현 조건과 결과 |
|---|---|
| B02 | 같은 프로젝트의 서로 다른 두 Owner 계정을 동시에 비활성화하면 MongoDB 쓰기 충돌로 한 요청이 HTTP 500을 반환한 사례가 있었다. STEP 5의 중복 수락과는 별개다. |
| B03 | 대기·거절·탈퇴 상태의 Owner 프로젝트가 Settings → Your Projects에 남았고, 일반 Projects 목록에서는 제외됐다. |
| B04 | 유일한 Owner가 보낸 초대에서 수신자가 Invitations의 Invited By에 본인 이름을 봤다. |
