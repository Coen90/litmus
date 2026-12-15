# Issue #5052 Pull Request Draft

[인수인계](issue-5052.md) · [구현 변경 사항](issue-5052-changes.md) · [최종 리뷰](issue-5052-review/README.md) · [후속 이슈 2건](issue-5052-review/follow-up-issues.md)

**2026-12-15 기준 초안** · `Coen90/litmus:codex/fix-5052-project-owner` → `litmuschaos/litmus:master`

검토한 커밋은 `42833c625`다. 제출 전 수정 사항과 새 검사 결과를 반영하고 체크리스트를 다시 확인한다. 문서 브랜치의 추가 검증 자료는 구현 커밋에 포함되지 않는다.

## PR Title

```text
fix(chaoscenter): allow project Owners to change roles, remove co-owners, and leave
```

## PR Body

```markdown
## Proposed changes

Addresses [#5052](https://github.com/litmuschaos/litmus/issues/5052) and follows the [proposed approach](https://github.com/litmuschaos/litmus/issues/5052#issuecomment-7688171782).

The current UI hides the action menu for every Owner. Even with two active Owners, neither can change the other’s role, remove them, or leave the project from Settings.

- Let Owners edit another Owner’s role, remove a co-owner, or change their own role to Editor, Executor, or Viewer.
- Add **Leave Project** to the current user’s row in **Project Setup → Members** and to **Settings → Overview → Your Projects**.
- Disable self-demotion and departure for the last active Owner and explain how to add another Owner. Pending invitations and deactivated members do not count.
- Use stored membership data for authorization and conditional MongoDB writes for removal, departure, and demotion. After self-demotion, update the local role and return to the dashboard.

## Types of changes

- [x] New feature
- [x] Bugfix
- [ ] Breaking change
- [ ] Documentation update

## Checklist

- [ ] I have read the [contributing guidelines](https://github.com/litmuschaos/litmus/blob/master/CONTRIBUTING.md).
- [x] All five commits include a DCO sign-off.
- [ ] All local checks and additional regression cases pass.
- [x] The implementation includes tests for Owner management and six concurrent membership scenarios.
- [ ] I have added any necessary documentation and UI screenshots.

## Dependency

No dependent PRs or database migrations.

## Special notes for your reviewer

**Draft.** The authentication module’s Go suite passed with the race detector and a local MongoDB replica set, including 90 iterations across six concurrency scenarios. All 145 web tests, TypeScript checks, and ESLint checks on the changed TypeScript files passed for the checked-in client. I also tested the two leave actions, co-owner removal, self-demotion to each lower role, and the last-Owner restrictions in the local UI.

Additional review checks, run separately from the committed tests, identified gaps to resolve before merge. The same five membership checks failed on the base and head commits.

- Keep an active Owner across membership and invitation updates, including duplicate records. Check permissions at write time and improve conflict reporting.
- Refresh **Your Projects** after accepting an Owner invitation. Keep the selected project and role in sync when opening a direct link. Make the last-Owner explanation available to keyboard users.
- Align the generated auth client with its API specification. Regenerating the client currently removes the role-update hook.

Two related behaviors also reproduce on `master` and can be tracked separately. Disabling a co-owner hides the project from the remaining Owner’s project list. Members who leave can still appear under **Pending members**.
```
