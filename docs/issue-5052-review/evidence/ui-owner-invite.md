# Settings Overview Owner invitation refresh comparison

| Scenario | master 7a7a4ebb9 | #5052 42833c625 |
|---|---|---|
| Owner invite arrives while Settings Overview is open | Pending invite appears. Accepting it leaves the owner list at one project. The invited project appears after remount. | Same behavior. |
| Owner invite is already pending when Settings Overview opens | The invited project is already listed, with one accepted member. Its cached entry still has one member after acceptance. A remount fetches the updated entry with both Owners. | The pending project is absent. The invited project first appears after the post-acceptance remount. |
| Editor invite | Accepting immediately updates Projects Joined. | Same behavior. |

Both suites passed all three assertions. In both Owner cases the owner-list request count stays at one after acceptance and reaches two on remount. The pending-invitations, joined-projects, and user-project summary requests refresh during acceptance. The corresponding success callback in `ProjectInvitations.tsx` is identical at the two commits.

The Jest and React Testing Library test renders the production Settings Overview Projects controller, its views, and the real React Query API hooks and fetcher in jsdom. A fetch mock supplies response fixtures that model the observed master and #5052 handler behavior. The warm test triggers the pending invitations query directly, matching the production poll result without waiting 10 seconds. This comparison uses simulated HTTP transport and a component remount. The separate handler comparison uses real MongoDB.

From each archived `chaoscenter/web` directory, run only the command for that revision. See the [fixture setup](README.md) first.

```sh
LITMUS_QA_VARIANT=master ./node_modules/.bin/jest --runInBand --testResultsProcessor='' --runTestsByPath src/ui-owner-invite.test.tsx
```

```sh
LITMUS_QA_VARIANT=feature ./node_modules/.bin/jest --runInBand --testResultsProcessor='' --runTestsByPath src/ui-owner-invite.test.tsx
```

See [test source](ui-owner-invite.test.tsx.txt), [master output](ui-master.log), and [#5052 output](ui-feature.log).
