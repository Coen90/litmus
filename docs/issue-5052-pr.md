# Issue #5052 Pull Request Draft

- **Target**: `Coen90/litmus:codex/fix-5052-project-owner` → `litmuschaos/litmus:master`
- **Related Docs**: [초기 분석 문서](./issue-5052.md) · [상세 변경 사항 정리](./issue-5052-changes.md)

## PR Title

```text
feat(chaoscenter): allow owner role management and leaving projects while protecting the last active owner
```

## PR Body

````markdown
## Proposed changes

Fixes #5052 (aligning with the agreed policy in https://github.com/litmuschaos/litmus/issues/5052#issuecomment-7688171782).

### Summary

Enforces a single invariant across ChaosCenter Auth API, MongoDB repository mutations, and Web UI: **a project must always retain at least one active accepted Owner** (`role == "Owner"`, `invitation == "Accepted"`, and `deactivated_at` absent, `nil`, or `0`).

#### Backend (`chaoscenter/authentication`)

```diff
 LeaveProject / RemoveInvitation / UpdateMemberRole
-  trust request body role / blanket-ban self role edit / unguarded UpdateOne
+  ValidateProjectAccess (reuses single GetProjects lookup)
+  pre-check active accepted owner invariant (excludes Pending & deactivated_at > 0)
+  atomic MongoDB UpdateOne ($elemMatch + $or: target not active owner OR another active owner exists)
+  if MatchedCount == 0 -> classifyMembershipMutationFailure (ErrLastProjectOwner | ErrProjectMemberNotFound | ErrProjectNotFound)
```

- **`pkg/validations/rbac_validator.go`**: Extracted `ValidateProjectAccess` returning `*entities.Project` (wrapped by `RbacValidator`, zero extra DB queries).
- **`api/handlers/rest/project_handler.go`**:
  - `LeaveProject`: Removed client-trusted `member.Role` pre-check; rejects leaving if the caller is the last active accepted Owner.
  - `UpdateMemberRole`: Allows Owner self-demotion and editing other Owners while rejecting demotion of the last active accepted Owner; validates `UserID`, `Accepted` status, and treats same-role updates as no-op.
  - `RemoveInvitation`: Migrated to `ValidateProjectAccess` + `findProjectMember` (also fixes `200` on missing member) and blocks removing the last active accepted Owner.
- **`pkg/project/repository.go` & `pkg/utils/errors.go`**:
  - Added atomic single-document MongoDB `UpdateOne` guards in `RemoveInvitation`, `UpdateInvite` (`ExitedProject`), and `UpdateMemberRole` with `ErrLastProjectOwner` (`400`) and `ErrProjectMemberNotFound` (`400`).
  - Aligned `GetProjectOwners` and `GetOwnerProjects` with active accepted Owner semantics (`is_removed: false`, `invitation: Accepted`, `deactivated_at: {$not: {$gt: 0}}`).
  - Converted BSON literals in touched functions to keyed `{Key, Value}` fields in a dedicated commit for `go vet` compliance.

#### Frontend (`chaoscenter/web`)

```diff
 <ActiveMembersTable>
-  if (data.role === 'Owner') return <></>
+  show 3-dot menu for all active members (including Owners)
+  self row:  Edit Role + Leave Project
+  other row: Edit Role + Remove Member
+  if isLastOwner -> disable actions with <DarkPopover> lastOwnerRestriction tooltip

 <UpdateMemberRoleController> (new, POST /auth/update_member_role)
+  self-demotion -> update localStorage & AppStore projectRole -> redirect to Dashboard
+  <SideNav> reads projectRole from AppStore so Project Setup updates immediately without reload

 <UserCreatedProjects> (Settings -> Overview -> Your Projects)
+  add Leave Project action (disabled with <DarkPopover> tooltip when active accepted owners <= 1)
```

### Evidence

- **Before:**
  - `LeaveProject` allowed the sole Owner to leave when `role` was omitted in the request payload or when another invited Owner was still `Pending` (`200 OK` instead of `400`).
  - `UpdateMemberRole` unconditionally rejected `uid == member.UserID` and did not protect the last active Owner against demotion or concurrent races.
  - `RemoveInvitation` could remove the last active Owner and returned `200 OK` for missing members.
  - ChaosCenter Web hid the action menu on all `Owner` rows and had no `Edit Role` modal or `Leave Project` option under `Your Projects`.
- **After:**
  - **Backend unit tests** (`cd chaoscenter/authentication && go test -race -count=1 ./...`): PASS across all packages, including new `TestLeaveProject`, `TestUpdateMemberRole`, `TestRemoveInvitation`, and existing `#5600` regression tests.
  - **MongoDB concurrency tests** (`LITMUS_TEST_MONGO_URI=... go test -v -race -count=1 ./pkg/project`): PASS (`2.185s`) across `TestRepository_GetProjectOwnersAndGetOwnerProjects`, `TestRepository_AtomicLastOwnerGuard`, and 6 concurrent race scenarios (mutual removal, concurrent leave, concurrent demotion, leave + demotion, leave + removal, 3-owner simultaneous leave × 15 iterations each = 90 races). Auto-skips when `LITMUS_TEST_MONGO_URI` is unset so standard CI runs without MongoDB.
  - **Backend formatting & vet**: `gofmt -d` clean; `go vet -composites=true` has zero warnings in all touched functions.
  - **Frontend static checks & unit tests**: `tsc --noEmit`, `eslint`, `prettier`, `yamlStringsCheck.js`, and `jest --maxWorkers=2` (**35/35 suites, 145/145 tests**) all PASS.
  - **Live E2E verification (`scripts/start-dev.sh`)**: Verified sole/pending Owner lock + tooltip contrast, editing other Owners and lower roles, Owner self-demotion with immediate Dashboard redirect and `SideNav` sync, removing another Owner, and leaving projects from both `Project Setup → Members` and `Settings → Overview → Your Projects`.

## Types of changes

What types of changes does your code introduce to Litmus? Put an `x` in the boxes that apply
- [x] New feature (non-breaking change which adds functionality)
- [x] Bugfix (non-breaking change which fixes an issue)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation Update (if none of the other choices applies)

## Checklist

Put an `x` in the boxes that apply. You can also fill these out after creating the PR. If you're unsure about any of them, don't hesitate to ask. We're here to help! This is simply a reminder of what we are going to look for before merging your code.
- [ ] I have read the [CONTRIBUTING](https://github.com/litmuschaos/litmus/blob/master/CONTRIBUTING.md) doc
- [x] I have signed the commit for DCO to be passed.
- [x] Lint and unit tests pass locally with my changes
- [x] I have added tests that prove my fix is effective or that my feature works (if appropriate)
- [ ] I have added necessary documentation (if appropriate)

## Dependency
- None.

## Special notes for your reviewer:

### Merge Danger

**Door:** Two-way

No database schema migrations or irreversible data transformations are introduced; all server guards and UI actions can be reverted cleanly.

**Blast Radius:** Medium

Touches ChaosCenter authentication REST handlers (`LeaveProject`, `RemoveInvitation`, `UpdateMemberRole`), MongoDB project membership queries (`GetOwnerProjects`, `GetProjectOwners`, guarded `UpdateOne` calls), and ChaosCenter Web member/project management views (`ActiveMembersTable`, `UserCreatedProjects`, `SideNav`).

### Commit Structure
Commits are split cleanly by concern for easier review:
1. `fix(chaoscenter): enforce last active owner check in LeaveProject`
2. `fix(chaoscenter): allow owner self-demotion while protecting the last owner`
3. `fix(chaoscenter): enforce atomic last-owner protection for concurrent membership updates`
4. `feat(chaoscenter): add UI support for owner role management and leaving projects`
5. `chore(chaoscenter): use keyed BSON struct literals for go vet compliance`
````
