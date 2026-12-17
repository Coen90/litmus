# 계정 비활성화와 Owner 초대 수락 후 프로젝트 목록 비교

[검증 기록](VERIFICATION.md)의 단일 노드 복제 세트를 사용한다. 일반 MongoDB 단독 인스턴스에서는 서비스의 트랜잭션을 실행할 수 없다. 두 체크아웃 모두 같은 테스트와 DB 설정을 사용하되 실행할 때마다 별도의 임시 DB를 생성한다.

[두 브랜치를 가져온 뒤](README.md#다른-pc에서-이어서-작업하기) 개발 브랜치의 `chaoscenter/authentication`에서 실행한다. `LITMUS_TEST_MONGO_URI`는 위 검증 절차에서 설정한 값을 사용한다.

```sh
qa_dir=$(mktemp -d)
git show fork/codex/fix-5106-project-visibility-docs:docs/issue-5106/HANDLER.md > "$qa_dir/HANDLER.md"
awk '/^```go$/ {capture=1; next} /^```$/ {capture=0} capture' "$qa_dir/HANDLER.md" > "$qa_dir/handler_test.go"
go test -count=1 -v "$qa_dir/handler_test.go"
```

동일한 셸에서 원본 master의 `chaoscenter/authentication`으로 이동해 마지막 명령을 다시 실행하면 두 버전을 비교할 수 있다. 기준 커밋에서는 A의 목록에서 세 프로젝트가 모두 사라지고 B 재활성화 후 Pending과 Exited의 숨김 상태가 풀려 테스트가 실패한다.

## 테스트 코드

```go
package qa_test

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"net/http/httptest"
	"os"
	"slices"
	"strings"
	"testing"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/google/uuid"
	"github.com/litmuschaos/litmus/chaoscenter/authentication/api/handlers/rest"
	"github.com/litmuschaos/litmus/chaoscenter/authentication/pkg/entities"
	"github.com/litmuschaos/litmus/chaoscenter/authentication/pkg/project"
	"github.com/litmuschaos/litmus/chaoscenter/authentication/pkg/services"
	"github.com/litmuschaos/litmus/chaoscenter/authentication/pkg/user"
	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
	"go.mongodb.org/mongo-driver/mongo"
	"go.mongodb.org/mongo-driver/mongo/options"
)

func TestProjectVisibility(t *testing.T) {
	uri := os.Getenv("LITMUS_TEST_MONGO_URI")
	require.NotEmpty(t, uri, "set LITMUS_TEST_MONGO_URI to a MongoDB replica set")
	ctx, cancel := context.WithTimeout(t.Context(), 30*time.Second)
	defer cancel()
	client, err := mongo.Connect(ctx, options.Client().ApplyURI(uri))
	require.NoError(t, err)
	db := client.Database("litmus_5106_qa_" + uuid.NewString())
	t.Cleanup(func() {
		ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
		defer cancel()
		assert.NoError(t, db.Drop(ctx))
		assert.NoError(t, client.Disconnect(ctx))
	})
	users := db.Collection("user")
	projects := project.NewRepo(db.Collection("project"))
	service := services.NewService(user.NewRepo(users), projects, nil, nil, nil, nil, db)
	_, err = users.InsertMany(ctx, []any{
		entities.User{ID: "admin", Username: "admin", Role: entities.RoleAdmin},
		entities.User{ID: "a", Username: "a", Role: entities.RoleUser},
		entities.User{ID: "b", Username: "b", Role: entities.RoleUser},
	})
	require.NoError(t, err)
	for _, state := range []entities.Invitation{entities.PendingInvitation, entities.AcceptedInvitation, entities.ExitedProject} {
		require.NoError(t, projects.CreateProject(&entities.Project{
			ID: string(state), Members: []*entities.Member{
				{UserID: "a", Role: entities.RoleOwner, Invitation: entities.AcceptedInvitation},
				{UserID: "b", Role: entities.RoleOwner, Invitation: state},
			},
		}))
	}

	gin.SetMode(gin.TestMode)
	update := func(name string, disable bool) {
		t.Helper()
		w := httptest.NewRecorder()
		c, _ := gin.CreateTestContext(w)
		c.Set("uid", "admin")
		c.Set("username", "admin")
		c.Set("role", string(entities.RoleAdmin))
		body := fmt.Sprintf(`{"username":%q,"isDeactivate":%t}`, name, disable)
		c.Request = httptest.NewRequest(http.MethodPost, "/update/state", strings.NewReader(body))
		c.Request.Header.Set("Content-Type", "application/json")
		rest.UpdateUserState(service)(c)
		require.Equal(t, http.StatusOK, w.Code, w.Body.String())
		u, err := service.FindUserByUsername(name)
		require.NoError(t, err)
		require.Equal(t, disable, u.IsRemoved)
		require.Equal(t, disable, u.DeactivatedAt != nil)
		p, err := projects.GetProjectByProjectID("Accepted")
		require.NoError(t, err)
		index := slices.IndexFunc(p.Members, func(m *entities.Member) bool { return m.UserID == name })
		require.NotEqual(t, -1, index, "project %s is missing member %s", p.ID, name)
		var want int64
		if disable {
			want = *u.DeactivatedAt
		}
		require.Equal(t, &want, p.Members[index].DeactivatedAt)
		t.Logf("POST /update/state user=%s disable=%t HTTP %d", name, disable, w.Code)
	}
	list := func(name string, want ...string) {
		t.Helper()
		w := httptest.NewRecorder()
		c, _ := gin.CreateTestContext(w)
		c.Set("uid", name)
		c.Request = httptest.NewRequest(http.MethodGet, "/list_projects", nil)
		rest.GetProjectsByUserID(service)(c)
		require.Equal(t, http.StatusOK, w.Code)
		var result struct{ Data entities.ListProjectResponse }
		require.NoError(t, json.Unmarshal(w.Body.Bytes(), &result))
		var got []string
		for _, p := range result.Data.Projects {
			got = append(got, p.ID)
		}
		t.Logf("GET /list_projects user=%s HTTP %d projects=%v", name, w.Code, got)
		assert.ElementsMatch(t, want, got)
	}

	list("a", "Pending", "Accepted", "Exited")
	update("b", true)
	list("a", "Pending", "Accepted", "Exited")
	update("a", true)
	p, err := projects.GetProjectByProjectID("Accepted")
	require.NoError(t, err)
	require.True(t, p.IsRemoved)
	update("b", false)
	list("b", "Accepted")
	for _, id := range []string{"Pending", "Exited"} {
		p, err := projects.GetProjectByProjectID(id)
		require.NoError(t, err)
		assert.True(t, p.IsRemoved, id)
	}
	// B accepts an Owner invitation while A is still disabled.
	w := httptest.NewRecorder()
	c, _ := gin.CreateTestContext(w)
	c.Set("uid", "b")
	c.Request = httptest.NewRequest(http.MethodPost, "/accept_invitation", strings.NewReader(`{"projectID":"Pending","userID":"b"}`))
	c.Request.Header.Set("Content-Type", "application/json")
	rest.AcceptInvitation(service)(c)
	require.Equal(t, http.StatusOK, w.Code, w.Body.String())
	list("b", "Accepted", "Pending")
	p, err = projects.GetProjectByProjectID("Pending")
	require.NoError(t, err)
	require.False(t, p.IsRemoved)
	require.Equal(t, entities.AcceptedInvitation, p.Members[1].Invitation)
	require.NotNil(t, p.Members[0].DeactivatedAt)
	require.Positive(t, *p.Members[0].DeactivatedAt)

	update("a", false)
	list("a", "Pending", "Accepted", "Exited")
}
```
