# 계정 비활성화 문제를 화면에서 재현하는 방법

이 문서는 [STEP 1~3](README.md)의 수동 확인 절차다. 여기 적은 기대 결과와 [이번에 실행한 모의 단위 테스트 결과](VERIFICATION.md)를 구분한다. 이전 MongoDB 핸들러 예제와 초대 수락 결과는 [후속 작업](FOLLOW_UP.md)에 연결했다.

## 서버 실행과 재시작

새 로컬 환경을 구성할 때 저장소 루트에서 [scripts/start-dev.sh](https://github.com/Coen90/litmus/blob/3c5c6aecb6b7c0f49a479d11708fec94b19aaf6b/scripts/start-dev.sh)를 실행한다. 초기 실행 후 기본 프런트엔드는 [https://localhost:8185](https://localhost:8185)이고 개발용 자체 서명 인증서를 사용한다.

> **데이터 보존 주의** · 이 스크립트는 `m1`, `m2`, `m3` 컨테이너를 삭제하고 다시 만든다. 테스트 데이터를 유지하려면 전체 스크립트를 다시 실행하지 않는다.

| 서비스 | 포트 | 인증 저장소 코드만 수정한 경우 |
|---|---|---|
| Litmus API | REST 3000, gRPC 3030 | 재시작 필요 |
| GraphQL | 8080 | 계속 실행 |
| 프런트엔드 | 8185 | 새로고침 |
| 로컬 MongoDB | 27015~27017 | 계속 실행 |

Litmus API 터미널에서 기존 서버를 Ctrl+C로 종료한 후 저장소 루트에서 다음 명령을 실행한다. `.env.auth`의 `INFRA_COMPATIBLE_VERSIONS`에는 공백과 따옴표가 포함되므로 Bash가 배열 문자열을 명령으로 해석하지 않게 따로 읽는다.

```sh
bash -c '
set -e
set -a
source <(grep -v "^INFRA_COMPATIBLE_VERSIONS=" scripts/.env.auth)
INFRA_COMPATIBLE_VERSIONS=$(sed -n "s/^INFRA_COMPATIBLE_VERSIONS=//p" scripts/.env.auth)
set +a
cd chaoscenter/authentication/api
go run main.go
'
```

로그에서 `Listening and serving HTTP on :3000`과 `Listening and serving gRPC on :3030`을 확인한다. 인증서 경고를 피하려고 로컬 HTTP로 전환할 때만 기존 프런트엔드를 종료한다. 같은 포트에서 HTTP를 쓰려면 `chaoscenter/web`에서 `yarn dev --server-type http --host 127.0.0.1`을 실행해 [http://127.0.0.1:8185](http://127.0.0.1:8185)로 접속할 수 있다. 개발 서버가 `strings/types.ts` 또는 SCSS 타입 선언을 재생성할 수 있으므로 커밋 전 변경 파일을 확인한다.

## 계정과 데이터

관리자는 계정 활성화·비활성화를 담당한다. 일반 사용자 A는 프로젝트를 생성한 Owner이고 B는 상태를 변경할 사용자다. 마지막 활성 Owner 시나리오에는 A도 비활성화할 수 있도록 일반 계정을 사용한다. 필요하면 C를 Editor로 추가해 목록을 함께 확인한다. Portal Admin과 프로젝트 Owner는 권한 범위가 다르다.

기존에 잘못 숨겨진 데이터와 섞이지 않도록 새 프로젝트로 시작한다. 각 테스트 전에 A와 B를 활성화하고 프로젝트 하나를 비교용으로 별도 유지한다.

| 사례 | 사전 준비 | 관리자의 조작 | 기대 결과 |
|---|---|---|---|
| STEP 1 · 대기 | A가 B를 Owner로 초대하고 수락하지 않은 상태로 둔다. | B 비활성화 후 재활성화 | A의 Projects에 계속 표시된다. |
| STEP 1 · 거절·탈퇴 | 각각 B가 거절하거나 기존에 탈퇴한 멤버십을 준비한다. | B 비활성화 후 재활성화 | 두 경우 모두 기존 표시 상태가 유지된다. |
| STEP 2 · 공동 Owner | B가 초대를 수락해 A와 B가 모두 활성 Owner다. | B 비활성화 | A의 목록에서 프로젝트를 계속 열 수 있다. |
| STEP 2 · 마지막 Owner | 위 상황에서 B를 비활성화한 채 A만 활성 Owner로 둔다. | A 비활성화 후 B만 재활성화 | 일단 C에게도 숨겨지고 B를 다시 활성화하면 표시된다. |
| STEP 3 · 무관한 프로젝트 | A가 B를 초대한 적 없는 프로젝트 또는 B를 완전히 제거한 프로젝트를 준비한다. | B 비활성화 후 재활성화 | 무관한 프로젝트는 변경되지 않는다. 첫 번째 쿼리의 대상 범위는 단위 테스트에서도 확인한다. |

기준 UI에서는 Owner가 직접 나가거나 다른 Owner를 제거하기 어려울 수 있다. 이때는 미리 준비한 탈퇴 기록을 사용하고, STEP 3 대조군에는 B가 없는 프로젝트를 사용한다. 가장 간단한 재현은 대기 상태와 수락 상태의 프로젝트를 하나씩 만든 뒤 B를 한 번 비활성화하는 것이다.

## 결과를 읽는 법

- 관리자는 User Management에서 B를 비활성화한다. A로 로그인해 Projects 목록을 새로고침하고 해당 프로젝트의 이름과 ID를 확인한다. `POST /update/state`의 HTTP 200은 처리 성공만 나타낸다. `GET /list_projects` 결과와 대시보드 접근 여부로 표시 상태를 판단한다.
- 계정 B가 초대 대기 중이라면 STEP 1, 이미 초대를 수락했다면 STEP 2를 확인하는 상황이다. 12월 18일 STEP 1만 적용한 서버에서 프로젝트 생성 → 초대 → 수락 → 계정 비활성화 순으로 프로젝트가 사라졌다. 로그에서 수락 요청이 계정 비활성화보다 먼저 성공해 STEP 2로 분류했다.
- A가 비활성화된 후 B가 **처음으로 초대를 수락**하는 시나리오는 [B01과 STEP 4](FOLLOW_UP.md)이다. 이미 수락한 B의 **계정 재활성화**와 구분한다. 기존 데이터의 자동 일괄 복원도 이번 범위에서 제외한다.
