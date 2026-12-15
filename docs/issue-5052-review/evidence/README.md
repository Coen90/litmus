# Local comparison for #5052

[Review and decisions](../README.md) · [Reviewed commits](../review-receipt.md) · [Invitation comparison](ui-owner-invite.md)

These files record the tests run on 2026-12-15 KST. Use clean, disposable copies of the exact commits. The extra tests live on the notes branch with a `.txt` suffix so they stay outside normal test discovery. A passing observation test confirms the reported behavior, including unexpected results. Rerun with updated expectations when testing a fix.

## Prepare the sources

Run from a clone with the fork available as `fork`. The archive commands export tracked files into a new temporary directory without switching branches. They require the two reviewed commits to be present locally.

```sh
git fetch fork
qa="$(mktemp -d)"
mkdir "$qa/master" "$qa/feature"
git archive 7a7a4ebb9e20ae443cde072ec069dc6ab8eb94aa | tar -x -C "$qa/master"
git archive 42833c6257d6f250dc181e8e0fc8a986b9054e1b | tar -x -C "$qa/feature"
git archive fork/codex/5052-notes docs/issue-5052-review/evidence | tar -x -C "$qa"
fixtures="$qa/docs/issue-5052-review/evidence"
```

## Authentication

Use a disposable local MongoDB replica set that supports transactions. Set and export `LITMUS_TEST_MONGO_URI` in your shell. Do not save its value in the repository. The [comparison test](compare5052_test.go.txt) creates databases with random names starting with `litmus_compare_` and drops those databases in cleanup. It uses synthetic users, the Gin handlers, services and repositories, and injects a user context in process.

Run the existing suite in the feature copy before adding any fixtures, then run the comparison on both versions in the same shell.

```sh
(
  set -eu
  : "${LITMUS_TEST_MONGO_URI:?Set a disposable MongoDB replica set URI first}"
  (cd "$qa/feature/chaoscenter/authentication" && go test -race -v -count=1 ./...)
  for rev in master feature; do
    auth="$qa/$rev/chaoscenter/authentication"
    cp "$fixtures/compare5052_test.go.txt" "$auth/api/handlers/rest/compare5052_test.go"
    (cd "$auth" && go test -count=1 -v -run '^TestCompare5052' ./api/handlers/rest)
  done
)
```

Compare the [original suite](auth-suite.log) and the [master](master-compare.log) and [feature](feature-compare.log) observations. The five additional membership integrity checks are summarized in the [review](../README.md). Their private fixtures and traces are separate from the comparison command above.

## Web

Follow the [project setup](../../../SETUP.md) for each archived web directory. Install the locked web dependencies and run the original Jest suite before copying any extra fixtures. The following commands copy the [invitation test](ui-owner-invite.test.tsx.txt) to both versions and the [direct-link test](ui-route-self-demote.test.tsx.txt) to the feature version, which has the new role editor.

```sh
(
  set -eu
  for rev in master feature; do
    web="$qa/$rev/chaoscenter/web"
    cp "$fixtures/ui-owner-invite.test.tsx.txt" "$web/src/ui-owner-invite.test.tsx"
    (cd "$web" && LITMUS_QA_VARIANT="$rev" ./node_modules/.bin/jest --runInBand --testResultsProcessor='' --runTestsByPath src/ui-owner-invite.test.tsx)
  done
  cd "$qa/feature/chaoscenter/web"
  cp "$fixtures/ui-route-self-demote.test.tsx.txt" src/ui-route-self-demote.test.tsx
  ./node_modules/.bin/jest --runInBand --testResultsProcessor='' --runTestsByPath src/ui-route-self-demote.test.tsx
)
```

Both tests use jsdom and mocked HTTP responses. The [route test log](ui-route-self-demote.log) also records UI library and unmount warnings. Temporary absolute paths were removed from the published logs. The checked-in client passed [Jest](web-suite.log), [TypeScript](tsc.log) and [ESLint](lint.log).

## Client generation

Use a separate clean disposable copy of each revision with the full `mkdocs` tree and installed web dependencies. The clean import replaces the authentication client directory. From `chaoscenter/web` run

```sh
./node_modules/.bin/oats import --config config/oats.config.ts --service auth --clean
./node_modules/.bin/tsc --noEmit
```

Each revision generated 31 files and failed type checking. The feature output also lost the new role hook and its export. See the [master](regen-master.log) and [feature](regen.log) outputs and the corresponding [master](regen-master-tsc.log) and [feature](regen-tsc.log) type errors.
