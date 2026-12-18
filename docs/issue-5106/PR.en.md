## Proposed changes

Fixes #5106.

Disabling a user could hide a shared project from its remaining Owners. The visibility update matched the Owner role even when the user had a pending invitation or had already left.

- Limit membership timestamp updates to projects containing the affected user.
- Change project visibility only when that same user is an Owner who accepted the invitation.
- After deactivation, hide the project only if no active, accepted Owner remains. A missing, null or zero deactivation timestamp counts as active. Re-enabling an accepted Owner restores visibility.

The fix keeps the existing transaction and two writes. It changes only `UpdateProjectState` and its tests. It leaves invitation acceptance, the API and the schema unchanged.

## Types of changes

- [ ] New feature
- [x] Bugfix
- [ ] Breaking change
- [ ] Documentation update

## Checklist

- [x] I have read the [contribution guidelines](https://github.com/litmuschaos/litmus/blob/master/CONTRIBUTING.md).
- [x] I have signed off my commits for DCO.
- [ ] Lint and unit tests pass locally with my changes.
- [x] I have added regression tests.
- [ ] I have added necessary documentation (if appropriate).

## Testing

From `chaoscenter/authentication`, I ran the following checks.

```sh
go test -mod=readonly -count=1 -v ./pkg/project
go test -mod=readonly -count=1 ./...
go test -mod=readonly -race -shuffle=on -count=10 ./pkg/project
go build -mod=readonly ./...
```

All six new subtests passed. They use the MongoDB driver's mock deployment to inspect the filters and write order without a live database. The authentication suite passed with 99 tests including subtests, and the repeated race check and build passed. The mock tests do not exercise MongoDB's query execution or transaction conflicts.

Formatting passed. Module-wide `go vet ./...` still reports existing diagnostics (169 on the base commit, 164 on this branch, no new diagnostics).

## Dependency

None. This change is independent of #5790.

## Special notes for your reviewer

Please confirm the [last-Owner policy](https://github.com/litmuschaos/litmus/issues/5106#issuecomment-6724761945). Disabling the last active, accepted Owner still hides the project from all members, including Editors. Re-enabling an accepted Owner makes it visible again.

Restoring visibility when a new Owner accepts an invitation and preventing duplicate acceptances are separate follow-up work. This fix does not backfill previously hidden projects.
