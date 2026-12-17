## Proposed changes

Fixes #5106.

Disabling a co-owner could hide the project from everyone, even if the co-owner had never accepted the invitation or had already left.

- Update membership timestamps only in projects that contain the affected user.
- When an account is disabled or re-enabled, change visibility only for projects where that user is an accepted Owner.
- On deactivation, hide the project only if no active, accepted Owner remains after the timestamp update. Missing, null and zero deactivation timestamps count as active.
- Restore a hidden project when an active user accepts a pending Owner invitation. Accepting an Editor, Executor or Viewer invitation preserves the existing visibility.

Account changes use the existing transaction. Invitation acceptance records the join time and restores visibility in one MongoDB update using the role stored on the invitation. There are no API or schema changes.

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
go test -count=1 -v ./pkg/project
go test -count=1 ./...
go test -race -count=10 -shuffle=on ./pkg/project
go build ./...
```

All four checks passed locally, including 119 authentication tests and subtests. Six of the eight top-level project tests fail against `7a7a4ebb9`. In a separate handler test on MongoDB 4.2, one Owner shared three projects with a user whose memberships were pending, accepted and exited. Disabling that account hid all three projects on master. With this fix the Owner could still see all three.

In the browser, I disabled the only active Owner and accepted a pending Owner invitation from a second account. The new Owner and the existing Editor could both open the project dashboard after a refresh. The original Owner remained disabled.

Formatting passed. Module-wide `go vet ./...` still reports pre-existing diagnostics (169 on master, 147 on this branch, no new diagnostics).

## Dependency

None. The change is independent of #5790.

## Special notes for your reviewer

Please confirm the [last-Owner policy](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-6724761945). Disabling the last active, accepted Owner still hides the project from everyone, including Editors. Visibility returns when an existing Owner is re-enabled or an active user accepts an Owner invitation.

This change does not backfill previously hidden projects.
