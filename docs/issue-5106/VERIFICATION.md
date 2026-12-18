# #5106 검증 기록

2026년 12월 18일 KST · Go 1.26.3 · [기준 master](https://github.com/litmuschaos/litmus/commit/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa) · [최종 개발 커밋](https://github.com/Coen90/litmus/commit/3c5c6aecb6b7c0f49a479d11708fec94b19aaf6b)

## 이번 검증의 범위

[repository_test.go](https://github.com/Coen90/litmus/blob/3c5c6aecb6b7c0f49a479d11708fec94b19aaf6b/chaoscenter/authentication/pkg/project/repository_test.go)는 MongoDB Go 드라이버의 `mtest.Mock`으로 `UpdateProjectState`가 보낸 BSON 명령을 검사한다. 외부 MongoDB, Docker 또는 `LITMUS_TEST_MONGO_URI` 설정이 필요 없다. `mtest.New`는 `-short`에서 테스트를 건너뛰므로 일반 모드로 실행한다.

두 명령의 순서, 첫 번째 갱신의 필터·사용자 시각·배열 대상, 두 번째 갱신의 Owner 조건과 `is_removed` 값을 검증한다. 실제 MongoDB의 쿼리 평가, 트랜잭션 충돌, 브라우저에서의 최종 표시 여부는 이 검사만으로 확정할 수 없다. [수동 검증 절차](HANDLER.md)와 [이전 실험 기록](FOLLOW_UP.md)을 구분해 둔다.

## 단계별 Red / Green

각 단계의 테스트 파일을 직전 구현에 먼저 적용하고, 해당 단계 구현으로 교체해 같은 테스트를 다시 실행했다. 커밋에 포함된 두 파일이 검증한 단계별 파일과 일치하는지도 확인했다.

| 단계 | 직전 구현에 새 테스트를 적용한 결과 | 구현 후 결과 |
|---|---|---|
| [STEP 1](https://github.com/Coen90/litmus/commit/f19ab89391828bfc6fd4a451c441b469bb7956c3) | 활성화·비활성화 모두 `invitation`의 기대값은 `Accepted`였으나 실제 조건은 누락됐다. 2건 실패 | 2건 통과 |
| [STEP 2](https://github.com/Coen90/litmus/commit/a77ffc3080218f976b6e188c9eaa9ae775256d98) | 다른 활성 Owner를 제외하는 조건이 없어 비활성화 1건 실패. 재활성화와 기존 테스트 3건은 통과 | 4건 통과 |
| [STEP 3](https://github.com/Coen90/litmus/commit/3c5c6aecb6b7c0f49a479d11708fec94b19aaf6b) | 첫 번째 조회 조건이 두 경우 모두 `{"": null}`로 기록돼 2건 실패. 기존 4건 통과 | 6건 통과 |

STEP 3의 원래 표현인 `bson.D{{}}`는 빈 키와 `null` 값이 있는 문서로 직렬화됐다. `arrayFilters`는 배열에서 갱신할 원소를 지정할 뿐이다. 프로젝트 자체를 제한하려면 조회 조건에 `{"members.user_id": "target"}`가 필요하다. 이전 실제 DB 검증에서 관련 없는 문서에 `members`가 없을 때 배열 갱신 오류가 발생한 사례도 있었다.

| 테스트 함수 | 비활성화 | 재활성화 |
|---|---|---|
| `TestUpdateProjectStateRequiresAcceptedOwner` | 같은 멤버의 ID, Owner, Accepted 확인 | 동일 조건 확인 |
| `TestUpdateProjectStateChecksRemainingOwners` | 활성 Owner가 남아 있으면 제외하도록 `$not.$elemMatch`와 `$in: [null, 0]` 확인 | `$not` 조건이 없는지 확인 |
| `TestUpdateProjectStateLimitsMembershipUpdateToUserProjects` | 대상 ID로 프로젝트 범위 제한 | 동일 조건 확인 |

## 실행 절차

개발 브랜치의 저장소 루트에서 실행한다.

```sh
cd chaoscenter/authentication
go test -mod=readonly -count=1 -v ./pkg/project
go test -mod=readonly -count=1 ./...
go test -mod=readonly -race -shuffle=on -count=10 ./pkg/project
go build -mod=readonly ./...
gofmt -l pkg/project/repository.go pkg/project/repository_test.go
go vet -mod=readonly -composites=false ./pkg/project
go vet -mod=readonly ./...
```

## 최종 결과

| 검사 | 결과 |
|---|---|
| 프로젝트 패키지 | 상위 테스트 3개에서 하위 사례 6건 통과 |
| 인증 모듈 | 6개 패키지의 상위 테스트 35개, 하위 테스트를 포함해 99개 통과. 실패·건너뜀 0개 |
| 프로젝트 패키지 경쟁 검사 | 순서를 섞어 10회 반복 통과. Go 코드의 데이터 경쟁을 검사하며 실제 DB 동시 쓰기는 실행하지 않음 |
| Go 빌드, 포맷, `git diff --check` | 통과 |
| 프로젝트 패키지 `go vet -composites=false` | 통과 |
| 전체 `go vet ./...` | 기존 경고로 실패. 기준 169건에서 164건으로 감소. 파일별로 행·열을 제외한 메시지와 빈도를 비교해 새 경고 0건 확인 |

프로젝트 패키지의 BSON 필드명 생략 경고는 121건에서 116건으로 줄었다. 로컬 웹 Git 훅에서 Husky 초기화 파일, 문자열 파일 경로와 `main` 참조 관련 오류가 있었으므로 웹 검사를 통과한 것으로 집계하지 않았다. 기준 커밋과 비교해 웹 파일 변경이 없음을 별도로 확인했다.

[작업 요약](README.md) · [별도로 추적할 문제](FOLLOW_UP.md)
