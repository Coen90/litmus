## Proposed changes

Fixes #5106.

Disabling a user could hide a shared project from every remaining Owner. The account state update checked the user's Owner role even if the invitation was still pending or the user had already left.

- Update membership timestamps only in projects that contain the affected user.
- Change project visibility only if the affected user has an accepted Owner membership.
- On deactivation, hide the project only if no active, accepted Owner remains after the timestamp update. Missing, null and zero deactivation timestamps count as active.

Both writes use the existing account state transaction. There are no API or schema changes.

## Types of changes

- [ ] New feature
- [x] Bugfix
- [ ] Breaking change
- [ ] Documentation update

## Checklist

- [x] I have read the [contribution guidelines](https://github.com/litmuschaos/litmus/blob/master/CONTRIBUTING.md).
- [x] I have signed off my commit for DCO.
- [ ] Lint and unit tests pass locally with my changes.
- [x] I have added regression tests.
- [ ] I have added necessary documentation (if appropriate).

## Testing

From `chaoscenter/authentication`, set `LITMUS_TEST_MONGO_URI` to a disposable MongoDB instance. The repository tests use unique temporary databases and skip when this variable is unset.

```sh
go test -count=1 -v ./pkg/project -run TestUpdateProjectState
go test -count=1 ./...
go test -race -count=10 -shuffle=on ./pkg/project
go build ./...
```

All four checks passed locally. The regression tests fail on `7a7a4ebb9`. In a separate handler test using a MongoDB 4.2 replica set, disabling B reduced A's visible project count from three to zero on master. With this change, all three remained visible. B had a pending, accepted or exited Owner membership in each respective project.

Formatting passed. Module-wide `go vet ./...` still reports pre-existing diagnostics (169 on master, 159 on this branch, no new diagnostics).

## Dependency

None. The change is independent of #5790.

## Special notes for your reviewer

The [sole-Owner policy](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-6724761945) is still open. This PR preserves the current behavior for that case. Disabling the last active, accepted Owner hides the project. Re-enabling an accepted Owner makes it visible again. Please confirm that this is the intended behavior.

This change does not backfill previously hidden projects.
