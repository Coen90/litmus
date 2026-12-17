# #5106 · TDD 및 검증 기록

2026년 12월 16일 최초 검증, 17일 재검증(KST) · Go 1.26.3 · MongoDB 4.2 단일 노드 복제 세트 · [기준 커밋](https://github.com/litmuschaos/litmus/commit/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa) · [검증한 개발 커밋](https://github.com/Coen90/litmus/commit/4f450948a14e0bd692d8055d7c6b05b7e9ab19f0)

## Red → Green → 정리

[회귀 테스트](https://github.com/Coen90/litmus/blob/4f450948a14e0bd692d8055d7c6b05b7e9ab19f0/chaoscenter/authentication/pkg/project/project_state_test.go)는 실제 MongoDB에 저장한 문서와 프로젝트 목록을 대조한다. 테스트를 단계별로 추가하고 실패를 확인한 뒤 구현했다. 개발 브랜치에는 구현과 테스트를 함께 기록했다.

| 단계 | 먼저 확인한 실패 | 변경 후 확인한 결과 |
|---|---|---|
| 1. 대상 사용자 상태 | 초대 대기, 거절, 탈퇴한 Owner를 비활성화하면 is_removed가 false에서 true로 바뀌었다. Editor는 대조군으로 통과했다. | 대상 사용자의 ID, 역할, 초대 수락 여부를 함께 검사했다. 네 상태 모두에서 표시 중인 프로젝트와 숨겨진 프로젝트가 각각 기존 상태를 유지한다. |
| 2. 다른 Owner 유무 | 다른 수락 완료 Owner의 비활성화 시각이 누락, null, 0인 세 경우 모두 잘못 숨겨졌다. 다른 Owner의 목록이 예상 3개에서 실제 0개로 줄었다. | 갱신된 멤버 배열에 활성 Owner가 남은 세 프로젝트가 모두 보인다. 나머지 다섯 조건에서는 숨겨지고 대상 계정 재활성화 후 여덟 개 모두 복원된다. |
| 3. 무관한 문서 | 대상이 더 이상 속한 프로젝트가 없는데도 멤버 배열이 없는 별개 문서에서 배열 업데이트가 실패했다. | 첫 쿼리를 대상 멤버가 있는 프로젝트로 제한했다. 해당 사용자 없이 다른 Owner만 있는 프로젝트와 멤버 필드가 없는 문서는 모두 변경되지 않는다. |
| 4. 마지막 Owner 비활성화 후 초대 수락 | Owner 수락은 HTTP 200이었지만 is_removed가 true로 남아 새 Owner와 기존 Editor 모두 일반 목록에서 프로젝트를 찾지 못했다. | 기존 Owner를 재활성화하기 전에도 두 사용자 모두 프로젝트를 볼 수 있다. Editor, Executor, Viewer 초대 수락은 숨김 상태를 유지한다. |
| 5. 처리 시점의 멤버 상태 | 저장소에 직접 요청하면 비활성 계정이나 거절, 탈퇴, 이미 수락한 멤버도 수락 처리가 됐다. | 초대 수락 시 현재 멤버 상태를 다시 검사한다. 유효한 초대가 없으면 문서는 바뀌지 않는다. |

세 번째 단계에서 MongoDB가 다음 오류를 반환했다.

```text
The path 'members' must exist in the document in order to apply array updates.
```

같은 테스트 파일을 원본 master에서 실행하면 상위 테스트 8개 중 6개가 실패한다. 멤버가 없는 문서의 변경 거부와 수락 외 상태 전환을 검사하는 대조군 2개는 통과했다. 수정본에서는 8개 모두 통과했다.

## 테스트 범위

| 테스트 | 확인한 조건 |
|---|---|
| TestUpdateProjectStateWithoutAcceptedOwnership | Pending, Declined, Exited인 Owner 및 Accepted인 Editor의 비활성화와 재활성화. 기존 Owner의 레코드와 프로젝트 표시 여부를 독립적으로 확인 |
| TestUpdateProjectStateAcceptedOwner | 한 계정이 여덟 프로젝트의 Owner인 상태에서 일괄 변경. 다른 Owner의 시각 누락, null, 0, 양수 및 대기, 거절, 탈퇴, 다른 Owner 없음. 각 프로젝트의 Editor는 활성 상태로 유지 |
| TestUpdateProjectStateUnrelatedProjects | 제거된 사용자처럼 멤버십이 없는 계정으로 요청할 때 관계없는 정상 문서와 members 필드가 없는 문서가 그대로 유지되는지 확인 |
| TestAcceptInvitationVisibility | 네 역할의 초대 수락, 기존 표시 상태 보존, 실제 프로젝트 목록. 다른 대기 중인 Owner가 있거나 요청에서 Owner 역할을 전달해도 저장된 역할로 판단 |
| TestAcceptInvitationRequiresActivePendingMember | 비활성 계정, 거절, 탈퇴, 수락 완료 상태에서 변경 거부 |
| TestAcceptInvitationActiveTimestamps | 비활성화 시각이 null 또는 0인 활성 Owner 초대 수락. 필드 누락은 첫 번째 초대 수락 테스트에서 확인 |
| TestAcceptInvitationWithoutMembership | 멤버 배열이 없는 프로젝트에 대한 수락 요청 거부와 원본 문서 보존 |
| TestUpdateInviteOtherStatesPreserveVisibility | 재초대, 거절, 탈퇴 시 표시 상태 보존과 미지원 상태 거부 |

## 실제 핸들러 비교

[재실행 가능한 비교 코드](HANDLER.md)에서 Gin 요청 컨텍스트에 인증이 끝난 사용자 정보를 주입했다. HTTP 서버와 브라우저를 띄우지 않고 실제 관리자 핸들러, 서비스, MongoDB 트랜잭션, 목록 핸들러를 실행했다. 응답 코드만 보면 두 버전 모두 200이므로 반환된 프로젝트 ID와 DB 값도 확인했다.

A는 세 프로젝트 모두에서 활성 Owner다. 각 프로젝트 이름은 B의 멤버 상태인 Pending, Accepted, Exited다.

| 동작 | 기준 master | 개발 브랜치 |
|---|---|---|
| 처음 A의 프로젝트 조회 | 3개 | 3개 |
| 관리자 계정으로 B 비활성화 후 A의 목록 조회 | 0개 | 3개 |
| A도 비활성화한 후 Accepted 프로젝트 확인 | 숨김 | 숨김 |
| B만 재활성화한 후 B의 목록 조회 | Accepted 1개 | Accepted 1개 |
| 같은 시점에 Pending 및 Exited 프로젝트의 DB 상태 확인 | 잘못 복원됨 | 숨김 유지 |
| A가 비활성인 동안 B가 Pending 프로젝트의 Owner 초대를 수락 | B에게 2개 표시. Pending의 숨김은 앞 단계에서 이미 풀림 | 수락 직후 B에게 2개 표시. A는 계속 비활성 |
| A도 재활성화한 후 A의 목록 조회 | 3개 | 3개 |

B01만 분리한 핸들러 검증에서는 B의 계정을 비활성화하지 않았다. A를 비활성화하고 B가 초대를 수락하면 수정 전에는 HTTP 200과 함께 `is_removed=true`가 남았다. 수정 후에는 3회 모두 `is_removed=false`로 바뀌며 A의 재활성화 전에 B의 목록에 프로젝트가 표시됐다.

## B01 브라우저 검증

2026년 12월 17일에 커밋 `e31b03621`과 동일한 인증 모듈 변경 파일로 사이드 브라우저에서 확인했다. 임시 복사본에서 `scripts/start-dev.sh`의 실행 경로를 별도 MongoDB 복제 세트와 로컬 포트에 맞췄다. 프런트엔드는 루프백 HTTP로 열었다.

1. A가 유일한 활성 Owner인 프로젝트를 만든다. C는 Editor로 초대를 수락하고 B는 Owner 초대를 수락하지 않은 채 둔다. B와 C는 개인 프로젝트와 별도의 비교용 프로젝트에도 참여한다.
2. 관리자가 User Management에서 A를 비활성화한다. C와 B 각각의 Projects에서 대상 프로젝트가 보이지 않는지 확인한다.
3. A를 그대로 두고 B가 Settings → Overview → Invitations에서 Owner 초대를 수락한다.
4. B와 C 모두 Projects에서 대상 프로젝트를 열고 새로고침 후에도 목록과 대시보드에 접근할 수 있는지 확인한다. B는 재로그인 후에도 확인한다.

| 시점 | B의 Projects | C의 Projects | 대상 프로젝트의 is_removed |
|---|---|---|---|
| 최초 API 조회 | 2개 | 3개 | false |
| A 비활성화 후 | 2개 | 2개 | true |
| B 수락 후 | 3개 | 3개 | false |

수락 후 두 계정에서 같은 프로젝트의 대시보드를 열었다. A의 비활성화 시각은 변하지 않았고 B의 멤버 상태가 Pending에서 Accepted로 바뀌었다. 프로젝트의 `state` 값은 계속 `active`였다. 비교용 프로젝트는 매 단계에서 보였다.

수정 전에는 B가 수락해도 A를 재활성화하기 전까지 일반 목록에 프로젝트가 나타나지 않았다. Settings의 소유 목록은 대기 중인 프로젝트도 표시할 수 있어 판정은 Projects, 목록 API와 DB 기록을 사용했다. 초대자 표시와 설정 목록의 기존 문제는 이번 변경에 포함하지 않았다.

## 동일 초대의 중복 수락

BSON 정리 전후 두 커밋(`e31b03621`, `4f450948a`)에서 같은 초대에 대한 `UpdateInvite` 호출 두 개를 동시에 시작했다. Owner와 Editor를 각각 초대하고 처음부터 표시된 프로젝트와 마지막 Owner 비활성화로 숨겨진 프로젝트를 사용했다. 각 커밋에서 네 가지 조합을 10회씩 반복했다. 커밋별 40쌍 모두에서 한 번씩만 수락에 성공했다.

| 초대 역할 | 수락 전 표시 | 수락 전 숨김 |
|---|---|---|
| Owner | 표시 유지 | 표시 복원 |
| Editor | 표시 유지 | 숨김 유지 |

매번 초대가 Accepted로 바뀌고 원래 Owner의 멤버 기록이 그대로인지 확인했다. 이 검사는 임시 저장소 테스트로 따로 실행했으며 인증 모듈 119개 집계에 포함하지 않았다. [B02](README.md#별도로-추적할-현상)는 관리자가 서로 다른 계정을 동시에 비활성화할 때 발생한다.

## 실행 절차

프로젝트 패키지의 회귀 테스트는 `LITMUS_TEST_MONGO_URI`가 없으면 모두 건너뛴다. [기본 CI](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/.github/workflows/build.yml#L103-L118)도 이 변수를 설정하지 않는다. 검증할 때는 출력에서 여덟 테스트가 모두 PASS인지 확인한다.

개발 브랜치 루트에서 임시 MongoDB를 실행한다. [핸들러 비교](HANDLER.md)에는 트랜잭션이 필요하므로 단일 노드 복제 세트를 사용한다.

```sh
docker run --rm --detach --name litmus-5106-tdd --publish 127.0.0.1::27017 mongo:4.2 --replSet rs5106 --bind_ip_all
```

MongoDB가 연결을 받기 시작하면 복제 세트를 초기화한다.

```sh
docker exec litmus-5106-tdd mongo --quiet --eval 'rs.initiate({_id:"rs5106",members:[{_id:0,host:"localhost:27017"}]})'
docker exec litmus-5106-tdd mongo --quiet --eval 'db.isMaster().ismaster'
```

마지막 명령에서 true가 나오면 테스트를 실행한다. 테스트마다 임시 DB를 만들고 종료할 때 해당 DB만 삭제한다.

```sh
cd chaoscenter/authentication
mongo_addr=$(docker port litmus-5106-tdd 27017/tcp)
export LITMUS_TEST_MONGO_URI="mongodb://${mongo_addr}/?directConnection=true"
go test -count=1 -v ./pkg/project
go test -count=1 ./...
go test -race -count=10 -shuffle=on ./pkg/project
go build ./...
gofmt -l pkg/project/repository.go pkg/project/project_state_test.go
go vet -composites=false ./pkg/project
go vet ./...
```

핸들러 비교까지 마치면 `docker stop litmus-5106-tdd`로 임시 컨테이너를 종료한다.

## 최종 결과

BSON 표현을 정리한 `4f450948a`에서 아래 검사와 [핸들러 테스트](HANDLER.md)를 다시 실행했다. 정리 전후에 프로젝트 패키지의 상위 테스트 8개가 모두 통과했고, 파일별 `go vet` 경고 내용과 개수도 같았다. 사이드 브라우저 검증은 `e31b03621`에서 진행했다.

| 검사 | 결과 |
|---|---|
| 인증 모듈 전체 테스트 | 6개 패키지에서 상위 테스트 40개, 하위 테스트 포함 119개 통과. 실패와 건너뜀 0개 |
| 프로젝트 패키지 10회 반복 | 순서 무작위화 및 Go 경쟁 상태 검사 통과 |
| 빌드와 포맷 | 인증 모듈 빌드 통과. 변경 파일 gofmt 및 git diff --check 통과 |
| 프로젝트 패키지 정적 검사 | 기존의 구조체 필드명 생략 경고를 제외한 go vet 통과 |
| 인증 모듈 전체 go vet | 기존 master 169건, 수정 후 147건으로 두 버전 모두 실패. 위치의 행과 열을 빼고 파일별 메시지와 빈도를 대조한 결과 새 경고 0건. 수정한 함수에서 기존 BSON 필드명 생략 경고 22건이 줄어듦 |

로컬 웹 Git 훅에서 Husky 초기화 파일과 문자열 파일 경로를 찾지 못했고 푸시 시 `main` 참조 오류가 발생했다. 두 브랜치 모두 기준 커밋 `7a7a4ebb9`과 `chaoscenter/web`을 직접 비교해 변경이 없음을 확인했다. 위 결과는 로컬 검증에 한정한다.

12월 17일 재검증에서는 문서의 핸들러 테스트가 대상 멤버를 찾지 못해도 통과할 수 있음을 확인했다. 멤버 존재 검사를 추가한 뒤 존재하지 않는 ID로 바꾼 대조 실험은 실패했고 정상 시나리오는 통과했다.
