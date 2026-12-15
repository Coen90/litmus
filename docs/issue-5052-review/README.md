# LitmusChaos #5052 최종 코드 리뷰

2026-12-15 KST · [원본 이슈](https://github.com/litmuschaos/litmus/issues/5052) · [기여자가 제안한 범위](https://github.com/litmuschaos/litmus/issues/5052#issuecomment-7688171782) · [인수인계](../issue-5052.md) · [구현 변경 사항](../issue-5052-changes.md) · [영문 PR 초안](../issue-5052-pr.md) · [후속 이슈 초안](follow-up-issues.md)

**최종 판정은 REQUEST CHANGES다.** 공동 Owner 관리와 두 탈퇴 경로의 일반적인 사용 흐름은 통과했다. 다만 동시 처리 순서를 제어한 추가 테스트 5개가 두 버전에서 모두 실패했다. 그중 4개는 활성 Owner가 0명이 됐고, 1개는 권한을 잃은 사용자의 역할 변경 요청이 반영됐다. 현재 커밋을 그대로 머지하는 것은 권하지 않는다.

## 1. master와의 비교

GitHub의 원격 브랜치와 로컬 커밋이 같은지 확인했다. 비교 기준은 `litmuschaos/litmus:master`의 `7a7a4ebb9`와 `Coen90/litmus:codex/fix-5052-project-owner`의 `42833c625`다. 계정 비활성화와 탈퇴자 표시는 별도 이슈로 다룬다. 초대 수락 직후 목록 갱신은 이번 PR에서 처리한다.

| 조건 | master | #5052 | 판단 |
|---|---|---|---|
| 공동 Owner B의 시스템 계정 비활성화 | A의 Projects에서 사라짐. Settings의 Owner 목록 응답에는 남음 | A의 두 목록에서 모두 사라짐 | 프로젝트의 `is_removed` 변경은 기존 문제. Settings에서까지 제외되는 차이는 이번 필터 변경의 결과 |
| B가 자진 탈퇴한 후 B 계정 비활성화 | A의 Projects에서 사라짐 | 동일 | 기존 문제. B를 재활성화하면 양쪽 모두 복구됨 |
| A가 B를 멤버에서 제거한 후 B 계정 비활성화 | A의 프로젝트 유지 | 동일 | 정상 대조군. Editor 계정 비활성화도 프로젝트에 영향 없음 |
| Owner 또는 Editor가 탈퇴 | 활성 1명, 대기 응답에 `Exited` 1명, Remove 400 | 동일. 오류 응답 형식만 다름 | 기존 문제. master의 Owner 탈퇴는 핸들러로, Editor는 동일한 일반 탈퇴 경로로 비교 |
| 설정 화면을 열어 둔 뒤 Owner 초대 도착 및 수락 | 수락 직후 1개, 화면 재진입 후 2개 | 동일 | 기존 조회 누락 |
| 초대가 이미 도착한 뒤 설정 화면을 열어 수락 | 대기 중부터 2개가 보이고 수락 후 멤버 정보가 낡은 상태로 유지됨 | 대기 중에는 1개가 정상. 수락 후에도 1개로 남고 재진입 후 2개 | **이번 변경으로 목록 누락이 추가로 드러난 경우. PR에 포함 권장** |
| Editor 초대 수락 | Projects Joined에 즉시 반영 | 동일 | 정상 대조군 |

첫 두 문제는 [별도 이슈 초안](follow-up-issues.md)으로 분리했다. [계정 상태 변경 코드](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/authentication/pkg/project/repository.go#L487-L529)는 대상의 Owner 역할을 기준으로 프로젝트 전체의 삭제 표시를 갱신한다. [대기 멤버 조회](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/authentication/pkg/project/repository.go#L658-L673)는 Accepted 이외의 상태를 모두 반환하고 [제거 API](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/authentication/api/handlers/rest/project_handler.go#L849-L864)는 Exited를 거절한다. 현재 master에서는 Owner 본인의 탈퇴 메뉴가 없으므로, 이슈 2의 UI 재현 예시는 Editor로 작성했다.

### 검증 방법과 한계

- 두 커밋의 Git 아카이브에 동일한 Go 테스트를 각각 추가했다. 테스트 전용 사용자와 프로젝트를 무작위 이름의 독립 MongoDB DB에 만들고 테스트 종료 후 해당 DB만 정리했다. Gin 핸들러, 서비스, 저장소, 계정 상태 변경 트랜잭션을 사용했다. 인증된 사용자 문맥은 테스트가 주입했다. [테스트](evidence/compare5052_test.go.txt) · [master 결과](evidence/master-compare.log) · [구현 결과](evidence/feature-compare.log)
- 초대 수락은 실제 Settings 컴포넌트와 React Query를 jsdom에서 실행했다. HTTP 응답은 두 버전의 서버 실측값에 맞춰 모의했다. 화면 재진입 시 컴포넌트를 다시 마운트했다. 두 버전 모두 수락 전후 Owner 조회 횟수가 1회였고 재진입 후 2회가 됐다. [테스트와 로그](evidence/ui-owner-invite.md)
- 이번 비교에는 실제 브라우저에서 master 전체를 실행하는 절차와 외부 OAuth 계정이 포함되지 않았다. 구현 브랜치에서 앞서 수행한 사이드 브라우저 검증은 기본 흐름의 보조 근거다. 기존 사용자의 테스트 프로젝트는 변경하지 않았다.

## 2. 머지 전 수정할 사항

추가 테스트는 작업 순서를 고정해 각 변경이 저장된 후의 멤버십을 확인했다. 두 커밋에서 같은 5개 검증이 실패했다. 이 결과는 일반적인 사용 중 문제가 발생할 확률을 뜻하지 않는다. 기존 동시성 테스트 90회와는 별도 검증이다.

| 우선순위 | 확인한 문제 | 각 커밋에서 실패한 검증 | 수정 후 통과 기준 |
|---|---|---|---|
| High 1 | 한 계정에 중복 멤버 기록이 있을 때 마지막 Owner 보호가 일관되지 않다. | 탈퇴·제거·강등 3건에서 활성 Owner가 0명으로 줄었다. | 사용자 ID 기준으로 활성 Owner를 판정한다. 중복 등록을 방지하고 기존 중복 데이터에서도 다른 활성 Owner가 남는지 확인한다. |
| High 2 | 지연된 초대 응답이 최신 멤버 상태를 덮어쓸 수 있다. | 초대 상태 변경 1건에서 활성 Owner가 0명이 됐다. | 저장할 때도 허용된 이전 상태인지 검사한다. 이미 처리된 초대는 그대로 보존한다. 재전송 경로는 정적 검토만 했다. |
| High 3 | 요청자의 권한이 처리 도중 바뀌면 저장 결과가 최신 권한과 달라질 수 있다. | 역할 변경 1건에서 권한 변경이 저장 조건에 반영되지 않았다. | 멤버 역할 변경과 제거 시점에 요청자의 활성 Owner 권한을 다시 확인한다. 본인 강등과 일반 멤버의 자진 탈퇴는 각 정책에 맞게 검증한다. |

세 항목 모두 `master`에서 재현됐다. #5052가 약속하는 마지막 Owner 보호와 멤버 관리 권한에 직접 영향을 주므로 이번 변경에서 수정한다. [검증 기록](review-receipt.md)에 결과를 요약했다. 민감한 권한 경합의 상세 재현 코드와 원본 로그는 공개 자료에서 제외했다. 보안 관련 제보 절차는 [SECURITY.md](../../SECURITY.md)를 따른다.

## 3. 그 밖의 리뷰 결과

| 등급 | 관찰과 영향 | 권장 조치 |
|---|---|---|
| Medium | [초대 성공 콜백](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/web/src/views/ProjectInvitations/ProjectInvitations.tsx#L115-L119)에 Owner 목록 갱신이 없다. 새 필터로 수락 직후 프로젝트를 찾기 어려워진다. | [상위 컨트롤러](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/web/src/controllers/AccountSettingsOverviewProjects/AccountSettingsOverviewProjects.tsx#L24-L28)의 refetch를 전달하거나 해당 쿼리를 무효화한다. 초대 도착 시점 2개를 모두 테스트한다. |
| Medium | [본인 강등](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/web/src/controllers/UpdateMemberRole/UpdateMemberRole.tsx#L25-L49)은 URL의 B로 요청하고 [저장된 ID 기준](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/web/src/hooks/useRouteWithBaseUrl.ts#L17-L25)으로 A에 이동했다. 저장소에도 A와 B의 새 역할이 함께 기록됐다. [재현 로그](evidence/ui-route-self-demote.log). 다른 사용자가 바꾼 역할도 [현재 프로젝트 조회](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/web/src/controllers/ProjectSelector/ProjectSelector.tsx#L11-L21)가 이름만 갱신해 오래된 메뉴가 남을 수 있다. 후자는 정적 검토 결과다. | URL 프로젝트와 로그인 사용자의 서버 멤버십을 기준으로 ID와 역할을 함께 저장한다. 최초 진입·화면 복귀 시 재확인하고 접근 권한이 없어지면 상태를 비운다. |
| Medium | [API 생성 설정](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/web/config/oats.config.ts#L10-L14)과 실제 API가 다르다. 양쪽 버전에서 [생성 명령](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/web/scripts/services.mjs#L21-L24)을 실행하면 같은 31개 파일만 만들어지고 타입 검사가 실패한다. 이번에 추가한 역할 변경 훅도 사라진다. | 원본 명세에 역할 변경, deactivatedAt, 지원 역할을 반영하고 재생성 결과를 검증한다. 기존 생성기 문제와 새 훅 유실을 구분한다. |
| Medium | [실패 분류](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/authentication/pkg/project/repository.go#L271-L301)에서 실패 직후 다른 Owner가 추가되면 멤버가 존재해도 멤버 없음으로 보고할 수 있다. 정적 검토 결과다. | 후속 조회로 원인을 확정할 수 없을 때 재시도 가능한 충돌을 반환한다. |
| Low | [Members](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/web/src/views/ProjectMembers/ActiveMembersTable.tsx#L30-L49)와 [Your Projects](https://github.com/Coen90/litmus/blob/42833c6257d6f250dc181e8e0fc8a986b9054e1b/chaoscenter/web/src/views/UserCreatedProjects/UserCreatedProjects.tsx#L115-L132)의 제한 사유가 마우스 호버에 의존한다. | 키보드로 포커스 가능한 설명을 제공하거나 메뉴 안에 사유를 표시한다. |

## 4. 검증 결과와 제출 준비

| 검증 | 결과 |
|---|---|
| [인증 모듈 Go 전체 테스트](evidence/auth-suite.log) | 추가 테스트가 없는 구현 커밋에서 `go test -race -v -count=1 ./...` 통과. MongoDB 동시성 테스트 6종 × 15회 포함 |
| [웹 단위 테스트](evidence/web-suite.log) | 35개 스위트, 145개 테스트 통과 |
| [TypeScript](evidence/tsc.log) · [ESLint](evidence/lint.log) | 체크인된 API 클라이언트 기준 통과. ESLint 대상은 [20개 파일](evidence/web-files.txt) |
| 임시 검증 | 두 버전의 화면 비교 3개씩, 구현 브랜치의 프로젝트 이동 비교 1개에서 관찰한 현상을 재현했다. 테스트가 현상 자체를 확인하므로 PASS가 제품 정상 동작을 의미하지 않는다. 추가 무결성 테스트는 두 버전 모두 5개 실패 |
| API 재생성 | [master](evidence/regen-master.log)와 [구현](evidence/regen.log) 모두 생성 후 타입 검사 실패. [master 타입 오류](evidence/regen-master-tsc.log) · [구현 타입 오류](evidence/regen-tsc.log) |
| 정적 검사 | 변경 Go 파일 gofmt 및 git diff --check 통과. `go vet -composites=false ./...`실행 시 [master](evidence/vet-master.log)와 [구현](evidence/vet-feature.log)에서 같은 기존 context 취소 경고 발생 |
| 제출 조건 | 5개 커밋의 [DCO 서명](evidence/signoffs.txt)이 작성자와 일치한다. 원격 CI는 미실행이다. 수정 후 UI 스크린샷과 최종 테스트 결과를 PR에 반영한다. |

**판정 근거** 독립 코드 리뷰 REQUEST CHANGES, 아키텍처 리뷰 BLOCK. 28개 파일을 검토했으며 중복을 합친 결과 Critical 0건, High 3건, Medium 4건, Low 1건이다. [검토 범위와 증거 기록](review-receipt.md) · [비교 테스트 재실행 절차](evidence/README.md)

## 5. 다음 작업 순서

1. High 3건을 먼저 수정한다. 기존 동시성 테스트 90회와 추가 검증 5건을 각각 실행하고, 응답과 DB에 남은 활성 Owner 수를 모두 확인한다.
2. Owner 초대 수락 직후 목록을 다시 조회한다. 설정 화면을 열기 전후 두 경우를 확인하고, 다른 프로젝트 링크를 직접 열었을 때 ID와 역할이 함께 갱신되는지 확인한다.
3. API 명세와 생성 결과를 맞춘다. 오류 분류와 키보드 안내도 점검한다.
4. 인증 모듈과 웹 검사를 다시 실행한다. 실제 브라우저에서 두 계정으로 검증한 뒤 화면 자료와 최신 결과를 [영문 PR 초안](../issue-5052-pr.md)에 반영한다.
5. 구현 브랜치만 #5052 PR에 올린다. [계정 비활성화와 탈퇴자 표시 문제](follow-up-issues.md)는 각각 별도 이슈로 추적한다.
