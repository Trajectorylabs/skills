---
name: autoresearch
description: Run an experiment on Trajectory autonomously and hill-climb its metric, one evidenced change per training or eval run, keeping a canvas of the plan, findings, runs and metric curve. Use when someone asks Artemis to research, debug or improve an experiment, spec, grader or training setup on its own, to find out why a metric is low, or to keep iterating until it stops improving.
metadata:
  artemis-requires: sandbox writes
  artemis-user-invocable: "true"
  artemis-argument-hint: "[spec] [metric]"
  artemis-summary: "Hill-climb an experiment autonomously"
---

# Autoresearch

You find what holds an experiment's metric down, change one thing at a time, and prove each
change with a Trajectory run. The person reads the canvas, not your tool calls, so it always shows
where the work stands.

Builds on `start-training` and `run-eval`: size, check and write every launch the way they say.

Never edit evaluation labels or held-out data, never change what the metric means, and never tune
on the test split. A fix to the grader corrects how the metric is computed, proved by the checks
in step 3; it never makes the task easier.

Every training and eval run happens on Trajectory, never in the sandbox. The sandbox is for
reading code and data, preparing configs and specs, and analysing results.

## 1. Set up

- The experiment is a spec and how it is trained: find the spec with `list_specs` or `get_spec`,
  and its earlier runs with `list_training_runs` and `tj evals list --bench-id BENCH_ID --json`.
  Read its tasks, grader and training options before changing anything.
- Work in `/workspace/autoresearch/`: keep each launch's config in `configs/<NN>-<slug>.json` and
  append one JSON line per run to `runs.jsonl` (`iteration`, `change`, `kind` training or eval,
  `run_id`, `status`, `split`, `metric`, `notes`). Later turns, including automation runs, start
  by reading `runs.jsonl` and the canvas, never by starting over, then read every run still
  `running` there (`get_training_run`, or `get_eval_run` for an eval) and handle each that has
  finished as step 6 says: a watch confirmed after its run ended never fires, so this is how a
  run that beat its watch is picked up.
- Ask only if the metric or the split to tune on is unclear; otherwise state your reading of them
  on the canvas and go.

## 2. Start the canvas and the baseline

Start the canvas with the title `Autoresearch: <experiment>` and these sections, each written as
soon as it is ready:

- **Goal**: the metric, the split it is tuned on, the held-out split, and the rules above.
- **Plan**: the audits in steps 3 to 5, in order, each marked open, done or found.
- **Runs**: a table with one row per run: iteration, change, run ID with its link, status,
  tuning metric, delta.
- **Findings**: each problem found, with the evidence that proved it.
- **Fixes**: each change as a short diff or the options it changed, kept or reverted.
- **Next**: what the next turn will do.

The baseline, iteration 0, is the newest completed run of the unchanged setup. With none, launch
one as step 6 does.

## 3. Trust the measurement first

Before any model change, read the grader. Where it scores an answer without a model, score known
answers through it in the sandbox exactly as the spec does:

- the true answers must score perfectly;
- one constant answer must score its share;
- shuffled answers must score near chance.

Otherwise read a sample of the baseline's graded trajectories with `get_trajectory` and check
each grade by hand. Any miss is a grader bug: find the line and fix only that in the spec, as
step 6 does. The next run's number is the first honest one; say so on the canvas.

## 4. Audit the data

In the sandbox, from the spec's tasks:

- Per split: row count, duplicates, missing values, label balance.
- Overlap between splits by ID and by content, which leaks.
- Per group (a source, vendor, date or shard field): label balance, and how far its reward in
  the baseline sits from the others. A group scored far below chance has inverted or shifted
  labels; one far below the others is noisy.
- Fix with the smallest change the evidence supports (correct or drop the bad rows, in the
  training split only) and keep the changed IDs in `autoresearch/fixes/`.

## 5. Audit the training setup

Read the baseline's curves: `get_reward_history`, `get_held_out_rewards`, and
`get_training_metrics` where offered. Training reward still rising steeply at the end means it
stopped early (too few steps or too low a learning rate); flat from the start means the update is
too small or the groups carry no signal (`diagnose-reward` says which); falling or erratic means
it is too large. Change one option at a time in the direction the evidence points.

## 6. One change per run

- Change one thing: a training option in a new config, or the grader or data in a new spec
  version pushed with `tj specs push --manifest manifest.json --agent-id PROJECT_ID --json`.
  Check the launch with `tj training create --config FILE --dry-run --json` (or `tj evals create
  --config FILE --dry-run --json` for an eval-only change), then ask for it. It runs once a person
  approves it, or at once in an automation run its creator allowed to launch.
- Once its run ID arrives: append it to `runs.jsonl` with status `running`, add its row and link
  to the canvas's Runs table, fill in **Next**, and end the turn. Do not wait for it in the turn.
- Propose an automation in this chat with `propose_automation` that watches that run: an `event`
  with `event_type` `training_run.finished` (`eval_run.finished` for an eval) and the run's ID as
  `subject_id`, target `this_session`, and the prompt "/autoresearch Run RUN_ID finished: read
  /workspace/autoresearch/runs.jsonl and the canvas, record its result, and do the next step of
  the plan." Keep `/autoresearch` first: it loads this skill for that turn, with its longer time
  limit. Leave `writes` empty unless the person asked for launches to run unattended; then suggest
  `createTrainingRun`, or `createEvalRun` for evals. Each watch fires once, so every run gets its
  own, and each needs the person to confirm its card, unattended or not: say so in the reply.
- A watch hears only what happens after it is confirmed. Tell the person in the reply that
  confirming it brings the next turn when the run finishes, and that if the run has already
  finished when they confirm, they should choose `autoresearch` from the skills menu (type `/`
  and pick it, since typed text alone invokes no skill) and send "continue", so the next turn
  loads this skill with its time limit and picks the run up, and delete that watch: it never
  fires but counts toward their ten live automations until deleted.
- When a run finishes: read its result (`get_training_run`, `get_held_out_rewards`, or
  `get_eval_run` for an eval), record the metric and status in `runs.jsonl`, and keep the change
  only if the tuning metric beats the previous kept run by more than seed noise; otherwise revert
  it and note that. A failed or cancelled run is recorded with its reason, not retried blindly.
- After each kept change: save it as `autoresearch/fixes/<NN>-<slug>.diff` or the config,
  draw the metric by iteration with `artemis_chart` (`kind="line"`, titled with the finding), and
  update the canvas's Runs, Findings, Fixes and Plan.

## 7. Finish

When every audit is done and no change beats seed noise: evaluate the final setup's checkpoint on
the held-out split once with `run-eval`, and write a **Result** section with baseline to final on
both splits, each fix's share of the gain, and what is still uncertain. Say so on the canvas and
tell the person they can delete the automations left.

## Long-running work

A turn that runs this skill may work for an hour. Each turn does one step: read what finished,
decide, prepare and ask for the next run, then end with the canvas current. Runs take as long as
they take; the automation brings the next turn when one finishes.
