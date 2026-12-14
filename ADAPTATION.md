# Adaptation analysis: Claims Processing API

Second service for the Postman CSE exercise. The first service, the Payment
Refund API, lives in
[payment-refund-api-onboarding](https://github.com/KazChe/payment-refund-api-onboarding).
This document records what changed to onboard Claims, what stayed the same,
what the two real runs showed, and how the pattern transfers to the Claims
team's GitLab CI, which was designed but not executed.

## Summary

Onboarding Claims took one copy of the Payments workflow with six values
changed and two runs. The first run created the workspace, the spec in Spec
Hub, three collections, three environments, a mock and a monitor, and wrote
the generated files back to this repo. The second run, pointed at the mock,
reused everything and produced test results. Those results are not in
Postman. The action runs the collections with the Postman CLI inside the
GitHub job and attaches the JUnit output to the run as an artifact, under
"Artifacts" at the bottom of the run page.

The workflow is the same. The service knowledge is not. Auth, environment
URLs, spec quality and CI platform all differ, and every one of those
differences lands on the platform team, not on the workflow.

## The two services side by side

| | Payment Refund API | Claims Processing API |
|---|---|---|
| Spec size | 1259 lines, examples, patterns, required fields | 459 lines, no examples, few required fields |
| Operations | 6 | 7 |
| Servers in spec | 4 (prod, uat, qa, dev) | 3 (prod, staging, dev) |
| Security schemes | OAuth2 authorization code, JWT bearer | API key header (X-API-Key), OAuth2 client credentials |
| Health endpoint | inherits global security (spec omission) | `security: []` declared |
| Infrastructure (per brief) | Lambda behind API Gateway | mixed Lambda and ECS |
| CI (per brief) | GitHub Actions | GitLab CI |
| Runs to green | 4 (first failed on a GitHub permission) | 2 |

## What stayed identical

Everything structural. The diff between the two workflow files is seven
hunks, all values:

```
1c1      header comment naming the service
36,37    PROJECT_NAME and SPEC_PATH
73       default dev URL
75,78    the server list (four entries became three)
89,90    domain and environments-json
```

Unchanged and worth naming, because each is a place a per-service project
would normally drift:

- The action and its version, `postman-cs/postman-api-onboarding-action@v4.3.1`.
- The two secrets, `POSTMAN_API_KEY` and `POSTMAN_ACCESS_TOKEN`, and the job
  permissions `contents: write` and `actions: write`.
- The preflight step that checks the secrets, the spec path and the key's
  team before anything runs.
- `generate-ci-workflow: 'false'`, because the job token cannot write
  workflow files (see the Payments README for the run that proved it).
- The rerun behavior. Both repos carry `.postman/resources.yaml`, written by
  the action, and both second runs logged "Using existing workspace",
  "Updating existing spec", "Discovered existing mock" and "Discovered
  existing monitor". No IDs are pinned in either workflow.
- The run summary step, so every run ends with the workspace URL, mock URL
  and monitor ID in the GitHub job summary.

## What changed, and why each is per-service

| Value | Payments | Claims | Why it cannot be universal |
|---|---|---|---|
| `PROJECT_NAME` | payment-refund-api | claims-processing-api | names the workspace, collections, environments, mock and monitor |
| `SPEC_PATH` | specs/payment-refund-api-openapi.yaml | specs/claims-processing-api-openapi.yaml | the spec is the input |
| `domain` | payments | insurance | governance grouping |
| `environments-json` | dev, qa, uat, prod | dev, staging, prod | the action does not read `servers[]`; the stage list is service knowledge |
| environment URLs | four payments hosts | three claims hosts | same reason; the action leaves `baseUrl` empty unless told |
| header comment | | | documentation |

Nothing about auth changed in the workflow, which is the point of the next
section.

## What the runs showed

Both services were run once against their spec's dev host, which does not
exist, and once against the mock the action created.

| Run | Smoke | Contract | What the failures were |
|---|---|---|---|
| Payments, dev host | 18 of 18 failed | 13 of 208 failed | no response at all; no credentials |
| Payments, mock | 1 of 18 failed | 7 of 208 failed | 6 operations sent no credentials, including `/health`; the spec's own `full_refund` example (`amount: null`) failed the request schema |
| Claims, dev host | all failed | not inspected | no response at all |
| Claims, mock | 4 of 21 failed | 0 of 243 failed | mock returned a 409 and a 404 with empty bodies for two operations |

Two things in that table need explaining, because a reader will draw the
wrong conclusion from the raw counts.

### Claims contract is all green, and that is not good news

The generator picks the first security scheme in the spec and configures it
at collection level. For Claims that is the API key scheme, so every request
carries the header `X-API-Key: {{apiKey}}`. No environment defines `apiKey`,
so Postman sends the literal placeholder. The contract test "Request carries
credentials required by OpenAPI security" checks for presence, finds a
header, and passes.

For Payments the first scheme is OAuth2 authorization code. That flow needs a
browser, so no token is ever obtained and no `Authorization` header is sent.
The same presence test fails six times.

So the Payments failures and the Claims passes describe the same situation:
neither service has real credentials, because a spec cannot carry them. The
difference is only whether the placeholder happens to look like a header.
The operational lesson is that a green contract run proves the generated
assets are wired correctly. It does not prove the API is secured or
reachable. Credentials are service knowledge and have to be injected per
environment by the team that owns them.

### The thin spec produces more checks that say less

Claims produced 243 contract assertions to Payments' 208, with one more
operation. The number is higher because many checks are per declared
response. But the action warned at generation time that it could not do
much with them:

- `CONTRACT_RESPONSE_BODY_UNDOCUMENTED` for every 400, 404 and 409 on
  Claims. Those responses declare no content, so body presence, media type
  and shape are never validated.
- `CONTRACT_SECURITY_RESPONSES_INCOMPLETE` for every secured operation. No
  401 is documented, so the contract cannot assert what an unauthenticated
  call should return.
- No examples anywhere, so the mock has nothing specific to serve. For two
  operations it answered with a 409 and a 404 carrying empty bodies, which
  is where the four smoke failures came from.

Payments, by contrast, had enough in its spec for the generator to catch a
real defect (the example that contradicts its own schema). Rich specs make
the generated tests useful. Thin specs make them pass.

### The health endpoint

The Claims spec declares `security: []` on `/health`. The generated contract
honored it: six "carries credentials" tests for seven requests, with health
left out. Payments never exempted health and got the test on all six. The
generated smoke request for health carries no request-level auth override in
either repo, so both inherit the collection auth. Harmless for a liveness
check, but it means a spec omission flows straight into the generated
assets, and the only place to fix it is the spec.

## Auth: what the platform team has to provide

The workflow is identical, but the credential a run needs is not.

| Service | Scheme in spec | What CI needs | Who provides it |
|---|---|---|---|
| Payments, internal | JWT bearer | a short-lived token from the internal identity provider, minted in a CI step and placed in a secret-typed environment variable | platform team (IdP client) |
| Payments, partner | OAuth2 authorization code | cannot run headless; test with the JWT path and keep the OAuth scheme for documentation | n/a |
| Claims, internal | API key header | an `apiKey` value per environment as a secret-typed environment variable | platform team (gateway key) |
| Claims, partner | OAuth2 client credentials | a CI step that posts to the token URL with a client id and secret, then sets a bearer variable | platform team (IdP client) |
| Loan, service to service | mTLS (prose only, not expressible in OpenAPI 3.0) | client certificate and key; the action accepts `ssl-client-cert`, `ssl-client-key`, `ssl-client-passphrase`, `ssl-extra-ca-certs` as base64 PEM | platform team (certificate authority) |

The action supports injecting these through rich `environments-json`
entries, `collection-variables-json`, or `collection-scripts-json` for a
pre-request token exchange. None of that was exercised here, because no
credentials exist for example.com hosts.

## GitLab CI for the Claims team (design, not executed)

The brief states the Claims group runs GitLab CI and will not switch. The
GitHub action cannot run there, but the action is a thin wrapper around two
Node packages that Postman publishes for exactly this case, documented in the
action repository under `docs/non-github-ci.md`:

- `@postman-cs/onboarding-bootstrap`, command `postman-bootstrap`
- `@postman-cs/onboarding-repo-sync`, command `postman-repo-sync`

Flags mirror the action inputs in kebab-case. The packages auto-detect
GitLab, and workspace linking supports GitLab cloud and self-hosted URLs.

What a `.gitlab-ci.yml` would look like. This is a sketch derived from the
package documentation. It has not been run, and the flag names should be
confirmed against `postman-bootstrap --help` in a working session.

```yaml
stages: [onboard, test]

variables:
  PROJECT_NAME: claims-processing-api
  SPEC_PATH: specs/claims-processing-api-openapi.yaml

onboard:
  stage: onboard
  image: node:24
  rules:
    - changes: [specs/**, .gitlab-ci.yml]
    - if: $CI_PIPELINE_SOURCE == "web"
  script:
    - npm install -g @postman-cs/onboarding-bootstrap @postman-cs/onboarding-repo-sync
    - postman-bootstrap --project-name "$PROJECT_NAME" --spec-path "$SPEC_PATH"
        --domain insurance --result-json bootstrap.json
    - postman-repo-sync --project-name "$PROJECT_NAME" --spec-path "$SPEC_PATH"
        --environments-json '["dev","staging","prod"]'
        --env-runtime-urls-json "$ENV_URLS_JSON"
        --generate-ci-workflow false --repo-write-mode commit-and-push
  # POSTMAN_API_KEY and POSTMAN_ACCESS_TOKEN come from masked, protected CI/CD variables.
  # Write-back needs a project access token with write_repository, exposed as a variable
  # and used as the push credential (the packages document a GitLab push path).

smoke-and-contract:
  stage: test
  image: node:24
  needs: [onboard]
  script:
    - curl -fsSL https://dl-cli.pstmn.io/install/unix.sh | sh
    - postman login --with-api-key "$POSTMAN_API_KEY"
    - postman collection run "$(yq '.canonical.collections["../postman/collections/[Smoke] claims-processing-api"]' .postman/resources.yaml)"
        -e "$(yq '.canonical.environments["../postman/environments/claims-processing-api - dev.environment.yaml"]' .postman/resources.yaml)"
        --reporters cli,junit --reporter-junit-export smoke.xml
  artifacts:
    reports:
      junit: smoke.xml
```

What is different from the GitHub path, and why it matters:

- **No orchestrator.** On GitHub one `uses:` line sequences bootstrap, repo
  sync and the test run. On GitLab the pipeline sequences them by hand. More
  lines, same steps, and the order is now visible to the team.
- **No generated CI file.** `postman-repo-sync` would emit a GitHub workflow
  even on GitLab, so it is switched off and the test job is written in
  GitLab terms. That is a gap in the tooling worth feeding back to Postman.
- **Write-back credential.** GitLab's job token cannot push to the project.
  The team needs a project access token with `write_repository`, stored as a
  protected variable. This is the GitLab equivalent of the GitHub workflow
  permission that failed Payments run 1.
- **Runner image and egress.** A `node:24` image, or the self-contained Linux
  binaries the packages publish, and network access from runners to
  `api.getpostman.com` and `dl-cli.pstmn.io`. On a self-hosted GitLab behind
  a corporate proxy this is the most likely blocker and the first thing to
  test.
- **Secrets.** `POSTMAN_API_KEY` and `POSTMAN_ACCESS_TOKEN` as masked,
  protected CI/CD variables at group level, so every Claims project inherits
  them. The access token should come from a Postman service account, not a
  person's login session, since the session token expires.

How to get confident before walking into the Claims team's room: install the
two packages on a laptop, run `postman-bootstrap` against this repo's spec
with `--repo-write-mode none`, and confirm it produces the same workspace
shape the GitHub run did. That proves the toolchain independent of the CI
system in about fifteen minutes, with zero GitLab access. The pipeline file
is then a transcription, not an experiment.

## What the platform team must provide for Claims

- Real base URLs for dev, staging and prod. The spec's hosts are placeholders.
- An API key per environment, or an OAuth client for the client-credentials
  flow, delivered as secret-typed Postman environment variables.
- For the GitLab group: a project or group access token with
  `write_repository`, group-level CI/CD variables for the two Postman
  credentials, a Node 24 capable runner, and confirmed egress to Postman.
- A Postman service account whose token replaces the personal login token
  used in this exercise.
- Spec hygiene before onboarding, because the thin spec limits what the
  generated tests can assert: response schemas for 4xx responses, a
  documented 401, and at least one example per operation.

## What a working session looks like

Ninety minutes with the senior DevOps engineer and one Claims developer.

1. Fifteen minutes. Run the Payments workflow live, walk the workspace, show
   the rerun log. Establish what "onboarded" means.
2. Fifteen minutes. Open the Claims spec together and fix the three things
   the generator warned about. Commit.
3. Thirty minutes. Run `postman-bootstrap` from a laptop against the fixed
   spec. Confirm the workspace shape. Paste the pipeline sketch into a
   branch of the Claims repo with placeholders for the variables.
4. Twenty minutes. The DevOps engineer creates the access token and CI/CD
   variables while we watch, then triggers the pipeline. Debug whatever
   fails, which will most likely be egress or the push credential.
5. Ten minutes. Write down what was needed, who owns each piece, and which
   of the remaining 48 services share the Claims profile.

The output of the session is a green pipeline the team ran themselves and a
one-page list of per-service inputs, which is the onboarding form for the
next service.
