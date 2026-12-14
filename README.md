# Claims Processing API onboarding

Second service for the Postman Customer Success Engineer exercise. The
workflow is a copy of the one in
[payment-refund-api-onboarding](https://github.com/KazChe/payment-refund-api-onboarding)
with six per-service values changed. That repository's README explains how the
pattern works, how to run it, what the platform team must provide, and how AI
was used. This README covers only what is specific to Claims.

[ADAPTATION.md](ADAPTATION.md) is the analysis the exercise asks for: what
changed, what stayed the same, what the two runs showed, auth per service, and
the GitLab CI design for the Claims team.

## What is in this repository

| Path | Written by | What it is |
|---|---|---|
| `specs/claims-processing-api-openapi.yaml` | customer (unchanged) | the input |
| `.github/workflows/onboard.yml` | me | the workflow; differs from Payments in seven hunks, all values |
| `ADAPTATION.md` | me | the adaptation analysis |
| `.postman/resources.yaml` | the action | state file, drives reruns |
| `.postman/*.json`, `.postman/workflows.yaml` | the action | operation ledger and artifact manifest from the first clean run |
| `postman/collections/` | the action | baseline, smoke and contract collections as Collection v3 YAML |
| `postman/environments/` | the action | dev, staging, prod |
| `postman/exports/` | me, via the Postman API | Collection v2.1 JSON exports of the three collections |

## Runs

| Run | Trigger | Result |
|---|---|---|
| [1](https://github.com/KazChe/claims-processing-api-onboarding/actions/runs/49033622900) | push | success on the first try; workspace, spec, 3 collections, 3 environments, mock and monitor created, state file committed |
| [2](https://github.com/KazChe/claims-processing-api-onboarding/actions/runs/49033866608) | dispatch, dev URL = mock | success; reuse confirmed; smoke 4 of 21 failed, contract 0 of 243 failed |

The all-green contract result is explained in ADAPTATION.md. It is a
placeholder-header artifact, not evidence the API is secured.

## Rerun

```
gh workflow run onboard.yml
gh workflow run onboard.yml -f dev_base_url=https://347b5ef0-91e6-4596-9c16-1b6195b24c57.mock.pstmn.io
```

Prerequisites, secrets and repository settings are the same as for Payments.

## Workspace

Postman workspace `claims-processing-api`, ID `15795493-78a0-42cb-97f6-cb65652dc8f8`,
on team `cse-exercise`. Verified through the Postman API: collections 3,
environments 3, specs 1, mocks 1, monitors 1.
