# #5106 · TDD 및 검증 기록

2026년 12월 16일 KST · Go 1.26.3 · MongoDB 4.2 단일 노드 복제 세트 · [기준 커밋](https://github.com/litmuschaos/litmus/commit/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa) · [개발 커밋](https://github.com/Coen90/litmus/commit/a6d29de6662a18c30748ce6654fd36be2652a732)

## Red → Green → 정리

[최종 회귀 테스트](https://github.com/Coen90/litmus/blob/a6d29de6662a18c30748ce6654fd36be2652a732/chaoscenter/authentication/pkg/project/project_state_test.go)는 실제 MongoDB에 저장한 문서와 프로젝트 목록을 대조한다. 테스트를 단계별로 추가하고 실패를 확인한 뒤 구현했다. 포크에는 통과하는 구현과 테스트를 한 커밋으로 묶었다.

| 단계 | 먼저 확인한 실패 | 변경 후 확인한 결과 |
|---|---|---|
| 1. 대상 사용자 상태 | 초대 대기, 거절, 탈퇴한 Owner를 비활성화하면 is_removed가 false에서 true로 바뀌었다. Editor는 대조군으로 통과했다. | 대상 사용자의 ID, 역할, 초대 수락 여부를 함께 검사했다. 네 상태 모두에서 표시 중인 프로젝트와 숨겨진 프로젝트가 각각 기존 상태를 유지한다. |
| 2. 다른 Owner 유무 | 다른 수락 완료 Owner의 비활성화 시각이 누락, null, 0인 세 경우 모두 잘못 숨겨졌다. 다른 Owner의 목록이 예상 3개에서 실제 0개로 줄었다. | 갱신된 멤버 배열에 활성 Owner가 남은 세 프로젝트가 모두 보인다. 나머지 다섯 조건에서는 숨겨지고 대상 계정 재활성화 후 여덟 개 모두 복원된다. |
| 3. 무관한 문서 | 대상이 더 이상 속한 프로젝트가 없는데도 멤버 배열이 없는 별개 문서에서 배열 업데이트가 실패했다. | 첫 쿼리를 대상 멤버가 있는 프로젝트로 제한했다. 해당 사용자 없이 다른 Owner만 있는 프로젝트와 멤버 필드가 없는 문서는 모두 변경되지 않는다. |

세 번째 단계의 실패 메시지는 다음과 같다.

```text
The path 'members' must exist in the document in order to apply array updates.
```

최종 테스트 파일을 원본 master의 인증 모듈에서도 실행했다. 상위 테스트 3개가 모두 실패했다. 같은 테스트 파일이 수정본에서는 전부 통과했다.

## 테스트 범위

| 테스트 | 확인한 조건 |
|---|---|
| TestUpdateProjectStateWithoutAcceptedOwnership | Pending, Declined, Exited인 Owner 및 Accepted인 Editor의 비활성화와 재활성화. 기존 Owner의 레코드와 프로젝트 표시 여부를 독립적으로 확인 |
| TestUpdateProjectStateAcceptedOwner | 한 계정이 여덟 프로젝트의 Owner인 상태에서 일괄 변경. 다른 Owner의 시각 누락, null, 0, 양수 및 대기, 거절, 탈퇴, 다른 Owner 없음. 각 프로젝트의 Editor는 활성 상태로 유지 |
| TestUpdateProjectStateUnrelatedProjects | 제거된 사용자처럼 멤버십이 없는 계정으로 요청할 때 관계없는 정상 문서와 members 필드가 없는 문서가 그대로 유지되는지 확인 |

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
| A도 재활성화한 후 A의 목록 조회 | 3개 | 3개 |

## 실행 절차

개발 브랜치 루트에서 실행한다. 테스트 DB 생성과 삭제 권한이 있는 격리 환경을 쓴다. 테스트는 매번 무작위 이름의 DB를 만들고 종료 시 해당 DB만 정리한다. 주소가 없으면 저장소 테스트는 건너뛰므로 로그의 SKIP 여부를 확인한다.

```sh
cd chaoscenter/authentication
export LITMUS_TEST_MONGO_URI='mongodb://127.0.0.1:27017/?directConnection=true'
go test -count=1 -v ./pkg/project -run TestUpdateProjectState
go test -count=1 ./...
go test -race -count=10 -shuffle=on ./pkg/project
go build ./...
gofmt -l pkg/project/repository.go pkg/project/project_state_test.go
go vet -composites=false ./pkg/project
go vet ./...
```

위 포트는 예시다. 이번 비교에서는 Docker가 임의로 배정한 로컬 포트를 사용했다. 기존 개발 DB와 별도인 MongoDB 4.2에서 다음 순서로 단일 노드 복제 세트를 준비할 수 있다.

```sh
docker run --rm --detach --name litmus-5106-tdd --publish 127.0.0.1::27017 mongo:4.2 --replSet rs5106 --bind_ip_all
docker exec litmus-5106-tdd mongo --quiet --eval 'rs.initiate({_id:"rs5106",members:[{_id:0,host:"localhost:27017"}]})'
docker exec litmus-5106-tdd mongo --quiet --eval 'db.isMaster().ismaster'
docker port litmus-5106-tdd 27017/tcp
```

MongoDB가 연결 요청을 받을 수 있을 때 초기화하고, primary 여부가 true가 되면 출력된 포트에 맞춰 URI를 설정한다. 비교가 끝나면 `docker stop litmus-5106-tdd`로 이 임시 컨테이너만 종료한다.

## 최종 결과

| 검사 | 결과 |
|---|---|
| 인증 모듈 전체 테스트 | 6개 패키지에서 상위 테스트 35개, 하위 테스트 포함 105개 통과. 실패와 건너뜀 0개 |
| 프로젝트 패키지 10회 반복 | 순서 무작위화 및 Go 경쟁 상태 검사 통과. 동시 관리자 요청 부하 시험은 수행하지 않음 |
| 빌드와 포맷 | 인증 모듈 빌드 통과. 변경 파일 gofmt 및 git diff --check 통과 |
| 프로젝트 패키지 정적 검사 | 기존의 구조체 필드명 생략 경고를 제외한 go vet 통과 |
| 인증 모듈 전체 go vet | 기존 master 169건, 수정 후 159건으로 두 버전 모두 실패. 위치의 행과 열을 빼고 파일별 메시지와 빈도를 대조한 결과 새 경고 0건. 수정한 함수에서 기존 BSON 필드명 생략 경고 10건이 줄어듦 |

저장소의 웹 전용 Git 훅은 별도 작업 디렉터리에서 Husky 초기화 파일과 main 브랜치를 찾지 못했다. 기준 브랜치는 master이며 개발 변경 경로는 인증 모듈 두 파일뿐이다. 웹 파일은 수정하지 않았고 웹 테스트 결과를 검증 근거에 포함하지 않았다.
