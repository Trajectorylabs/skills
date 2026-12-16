---
name: build-environment
description: Build a synthetic RL environment from a finalized dataset of real agent traces, then report its status, release gates and tool fidelity honestly, hand over its files, and publish it as a spec on request. Use when someone wants to turn traces or a dataset into an environment or benchmark, asks how faithful a built environment is, or wants an environment build cancelled or published.
metadata:
  artemis-requires: sandbox writes
  artemis-user-invocable: "true"
  artemis-argument-hint: "[dataset]"
  artemis-summary: "Build an RL environment from your traces"
---

# Build an environment

Builds on the `trajectory` skill: connect, find IDs and link resources the way it says.

An environment build reads a finalized dataset's train-split traces and reconstructs tasks,
tools and a grader from them. It spends up to its budget on model calls ($300 by default,
at most $1,000). Publishing turns the draft into a spec and starts one evaluation run, which
spends credits too. Start or publish nothing without the person's yes to a stated plan.

Environment builds are in preview. An organization without it gets 403 `beta_not_enabled`:
say so and stop. Read builds with a script, never with `tj` (it has no command for them):

```python
import os, httpx2

api = httpx2.Client(
    base_url=os.environ["TRAJECTORY_BASE_URL"] + "/api/v1/env-builds",
    headers={
        "X-API-Key": os.environ["TRAJECTORY_API_KEY"],
        "Trajectory-Beta": "env-builds-2026-12-02",
    },
)
response = api.get(f"/{build_id}")
response.raise_for_status()
build = response.json()
```

Never print, echo or save the key or these headers. Read the key from the environment inside
the script, as above.

## 1. Check the dataset

- The dataset: its ID (`dset_...`) given, or `client.datasets.list(agent_id=PROJECT_ID,
  status="finalized")` and ask which one. `client.datasets.retrieve(DATASET_ID)` must show
  `status` `finalized` and a `train_count` above zero.
- Only the train split is read. Read `client.datasets.members.list(DATASET_ID)`: a member's
  `source_type` says where it came from (`training_run` or `eval_run`). A build fails if any
  train member is a rollout of a benchmark's test-split task, so a test set never leaks into
  the environment. Never suggest moving eval or test-benchmark traces into train to get
  around it.
- Tool fidelity is measured on traces the build holds out from the train split. A small
  train split gives a wide interval. Say how many train traces there are.

If no finalized dataset fits, you cannot make one: dataset writes are not changes you can
request. The person makes it on the platform or with the SDK:

1. `client.datasets.create(name=..., agent_id=PROJECT_ID)` makes a draft.
2. `client.datasets.add_trajectories(DRAFT_ID, training_run_ids=[...], filter={"type":
   "no_errors"})` adds training runs' attempts to train. Eval runs go to test.
   `client.datasets.copy(DRAFT_ID, source_dataset_id=...)` copies a finalized dataset with
   its splits. Wait for the operation (`client.datasets.operations.retrieve`).
3. To move members between splits in the draft:
   `POST /api/v1/datasets/DRAFT_ID/members/split` with `{"trajectory_ids": [...], "split":
   "train"}`. Move nothing from an evaluation of a benchmark's test tasks into train.
4. `client.datasets.finalize(DRAFT_ID)`.

Production traces cannot be added to a dataset. If that is all they have, say plainly
that they cannot build from them.

## 2. Confirm

State the plan in one message and wait for an explicit yes:

- the dataset's name, ID and train count;
- the budget, which caps the build's model spend (calls already in flight can pass it a
  little);
- that the build runs for a while and this session is told when it ends.

An organization runs at most 3 builds at once. A yes covers this build only.

## 3. Start

Request `startEnvBuild` with `request_write` and the body
`{"dataset_id": "DATASET_ID", "budget_usd": 300}`. Once approved, its `response` is the
build: call `show_env_build` with its `build_id` when available so the chat shows a live
status card, and give its `build_id` and status (`queued`).

## 4. Wait

Do not wait in a loop: a turn has a time limit, and the build does not need you. When the
build ends, this session gets a message from "Environment build" naming the build and its
status. Then read it as in step 5. If asked before then, read `GET /BUILD_ID` once:
`queued` and `running` are still going.

## 5. Read the outcome

Read `GET /BUILD_ID`. If `has_artifacts` is true, read `GET /BUILD_ID/artifacts` for the files
it saved, and download `manifest.json`, `report.json` and `report.md` with
`GET /BUILD_ID/artifacts/PATH`. A failed build saves its manifest, and its report when it got
that far; if `has_artifacts` is false, skip the artifact routes and report its status and spend.

- `failed` or `interrupted`: quote the manifest's `reason`, and give `spent_usd` against the
  budget. Offer to retry the build in place with `retryEnvBuild` (same `build_id`, resumes from
  completed stages; pass a higher `budget_usd` only if the prior budget was spent).
- `cancelled`: say what it spent, and offer to retry it in place with `retryEnvBuild`.
- `draft_ready`: report these, with their numbers.
  - Release gates: each gate in the manifest's `release.gates` with its result (`null`
    means not checked), the names in `release.failed`, and `release.publishable`.
  - Confidence: `report.json`'s `confidence.score`, 0 to 100. It is a weighted mean of the
    measured parts in `confidence.components` only. Name any part that is `null` (not
    measured), and give `confidence.grader_basis`.
  - Tool fidelity, from `tool_fidelity`: an LLM judge scored a sample of replayed tool calls
    on whether the environment's reply carries the same main content as the real one. Give
    `fidelity`, its `fidelity_ci95`, and the `calls_judged` out of the `calls_available`.
    `mode` `full` replays each trace from state rebuilt from that same task, so it is partly
    in-sample and reads high. `prefix` is out of sample. Give `exact`, `error_agreement` and
    `false_error_rate` too, and name the worst tools in `per_tool`. `n_live` calls went to
    live tools and were not judged. If `fidelity` is null, say it was not measured.
    `fidelity.html` shows each judged pair, real reply beside the environment's.
  - Validation: `validate.pass` and the checks that failed.
  - Spend: `report.json`'s `spend_usd` against the budget.
  - Before handing over the draft, read `GET /BUILD_ID/artifacts/spec/stage/manifest.json`
    in the script. Check its `tasks` for references to the organization secret
    `OPENROUTER_API_KEY`. Look for `{"secret_ref": "OPENROUTER_API_KEY"}` in `env_vars`
    values, or the literal `${secret:OPENROUTER_API_KEY}` in values of `env_vars`,
    `env_resources.env`, `graders[].config.env` or `graders[].grader.config.env`.
    Have the script return only whether it found a reference. Give the notice below only
    when it did, regardless of model names or mentions in the report.

When the draft references the key, explain at handoff that the organization needs it to run
the draft's OpenRouter model calls (for example, to grade task outcomes in the smoke eval).
If they haven't configured it yet, direct them to **Settings → Organization secrets → Add
secret** to save it as `OPENROUTER_API_KEY` before publishing this draft. A reference alone
does not tell you whether it is configured. Never ask for the value in chat or display it.

Link **Organization secrets** at `<platform-origin>/<organization_key>/settings#organization-secrets`.
Use the origin and org key from a platform link returned for this organization. Otherwise
get the key from `client.organizations.retrieve_current()["organization_key"]` and use the
platform origin for this API environment as in the `trajectory` skill
(`https://platform.trajectory.ai` for production). If either is unknown, give the Settings
navigation above.

## 6. Hand over the files

Download from `GET /BUILD_ID/artifacts/PATH` and save under `/workspace/out/` so the person
gets them: `report.md`, `explorer.html` (the tasks and tools to browse) and, when the list has
them, `fidelity.html` and `fidelity.json`. Do not copy the `spec/` folder: it holds thousands of
files. Say how many `spec/` files the list has, and give the routes so they can fetch the
rest themselves with their API key and the `Trajectory-Beta` header:

- `GET /api/v1/env-builds/BUILD_ID/artifacts` lists every saved file;
- `GET /api/v1/env-builds/BUILD_ID/artifacts/PATH` downloads one, such as
  `spec/stage/manifest.json` (the environment's spec manifest).

Never call the environment faithful or ready beyond what these numbers say. They do not show
that training on it improves the real task. Only a training run evaluated on real tasks shows
that.

## 7. Cancel

Only when asked, for a `queued` or `running` build: request `cancelEnvBuild` with the build
ID as `target_id`. Accepted means the cancel is under way. The build reads `cancelled` once
it has stopped, and this session is told. What it already spent stays spent.

## 8. Publish

Only when asked, for a `draft_ready` build:

- If `release.publishable` is false, the publish is refused. Say which gates failed, and
  stop. Never set `override_failed_gates`; it is for Trajectory staff only.
- The person names the project (`project_id`). They also name `smoke_eval_model`, the base
  model of the one evaluation it starts; use the model their traces came from unless they
  say otherwise. `name` is optional.
- Request `publishEnvBuild` with the build ID as `target_id` and the body
  `{"project_id": "...", "smoke_eval_model": "..."}`. Once approved, call `show_env_build`
  with the build ID when available so the live card tracks publishing through completion.
- If publish returns 409 listing organization secrets that are not configured, name only
  the secrets it lists. Give the Organization secrets link or navigation above, and ask the
  person to add them there and retry publishing the same build ID. The draft is saved.
- The build reads `publishing`, then `published` with the spec in `bench_id`. If it returns
  to `draft_ready` with a `publish_error`, quote it. This session is not told when a publish
  ends: read the build when asked.

## Done when

The build has ended and the person has its status, its spend against the budget and, for a
draft, each release gate's result, the confidence score with its unmeasured parts, tool
fidelity with its interval, mode and worst tools, the report files saved for them, and the
artifact routes for the rest. A published build has its `bench_id` and the link to the spec,
with an offer to run `run-eval` or `start-training` on it.
