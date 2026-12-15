# Follow-up issue drafts for LitmusChaos

Both behaviors were reproduced on upstream `master` at `7a7a4ebb9` and on the #5052 branch at `42833c625`. These drafts have not been posted.

## 1. Disabling a co-owner hides the project from other active Owners

### What happened?

When an administrator disables an account that shares ownership of a project, the project disappears from the other Owner’s **Projects** page. Re-enabling the account restores the project. The project is marked as removed even though an active Owner remains.

### How to reproduce

1. As admin A, create a project and invite user B as an Owner.
2. Have B accept the invitation. Confirm A and B are active Owners.
3. As A, open **Settings → User Management** and disable B.
4. Check A’s **Projects** page, then enable B again and check the same page.

### Expected behavior

A should retain access while A is an active Owner. The account status of a former Owner should not affect the project.

### Additional observations

The same behavior occurs after B voluntarily leaves through the existing leave handler. Removing B via member removal first prevents it. Disabling an Editor does not reproduce it. On `master`, the Settings owner list can still show the removed project even when **Projects** hides it.

[Relevant code in UpdateProjectState](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/pkg/project/repository.go#L343-L388)

---

## 2. Members who leave a project still appear under Pending members

### What happened?

A member who voluntarily leaves a project is listed as a pending invitation. The remaining Owner sees **Resend** and **Remove**, but **Remove** returns HTTP 400 and the row remains.

### How to reproduce on master

1. As Owner A, invite user B as an Editor and have B accept.
2. As B, open **Settings → Overview → Projects Joined** and choose **Leave Project**.
3. As A, open **Project Setup → Members → Pending members**.
4. Check the row for B and choose **Remove**.

### Expected behavior

A former member should no longer count as active or pending. Owners should be able to send a fresh invitation.

### Additional observations

The member list endpoint returns an `Exited` row for `not_accepted`. The removal handler accepts only `Pending` and `Accepted`. We verified the API behavior with both Editor and Owner memberships. The Editor example uses a leave action available in the existing UI.

[Member query](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/pkg/project/repository.go#L513-L532) · [Removal handler](https://github.com/litmuschaos/litmus/blob/7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa/chaoscenter/authentication/api/handlers/rest/project_handler.go#L813-L838)
