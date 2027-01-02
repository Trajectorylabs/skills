---
name: compare-runs
description: Compare two or more Trajectory training runs or eval runs, their scores and prediction agreement. Use when someone asks whether a prompt or other change helped, which run or checkpoint is better, how consistent model answers are, or why two runs on the same benchmark diverged.
metadata:
  artemis-requires: none
  artemis-user-invocable: "true"
  artemis-argument-hint: "[run IDs or names]"
  artemis-summary: "Compare runs and see which did better"
---

# Compare runs

Every tool result carries the platform URL of each resource it names: link with those.
Read only. To explain a single run in depth, use the `explain-run` skill.

For project-wide comparisons, use the [full project inventory recipe](../analyze-spec/references/project-inventory.md)
when a sandbox is available. Finder results are bounded newest sets, not full project
inventories. Without a sandbox, use the paginated per-spec list tools and state which
specs were inspected. With a sandbox, read independent trajectory evidence together
using the [trajectory read recipe](../analyze-spec/references/trajectory-reads.md).

## 1. Check the runs are comparable

Read each run with `get_training_run` or `get_eval_run`, then
list what differs before comparing any number:

- Spec (`bench_id`). Different specs, or versions of one, are not comparable;
  say so and stop unless the person only wants a side-by-side.
- Base model, parent checkpoint (`parent_checkpoint_id`), and for eval runs the evaluated
  training run and `step`.
- Options: diff the recorded `options` field by field. Name each difference; it is the
  first candidate explanation. [references/config-diff.md](references/config-diff.md) says
  how to diff and which fields matter.
- For eval runs, `task_selection` and `total_rollouts`: different task sets or sample
  counts make means incomparable.
- Status: compare a running or failed run only up to its last completed step, and say so.

## 2. Compare training runs

1. `get_reward_history` for each run. Line them up by step, not by time.
   Report reward at the same steps (start, a few points in between, the last step both
   reached), and the step where they part ways. Pool windows with `reward_count` weights,
   not `trajectory_count`: excluded rollouts are in the total but not the reward mean.
   A point with no contributing rewards is not a zero-reward observation. If contributing
   counts are unavailable, report individual points or a labelled mean of step means.
2. `get_held_out_rewards` for each: compare only rounds with
   `round_completed` true and matching sample counts. Held-out reward decides which run
   generalizes better; training reward alone does not.
3. `get_step_summaries` around the divergence: differences in
   `no_signal_groups`, `used_groups`, `termination_reasons`, turns or tokens usually explain
   it better than the reward curve does.
4. Show one trajectory from each run on the same task (`task_id`) when it makes the
   difference concrete: `list_trajectories`, then `get_trajectory_steps`.

## 3. Compare eval runs

1. `get_eval_progress` for each: scored, failed and cancelled counts first. A run
   with many failed rollouts has a mean over fewer tasks.
2. Then the means: `final_reward_mean` for completed evals, otherwise
   `provisional_reward_mean`, labelled as provisional. Note that canonical eval means cap
   `TRUNCATION` rollouts at `0` (`min(reward, 0)`), so averaging raw `trajectory.reward` across
   truncated rollouts with positive raw scores will exceed the reported eval mean.
3. With a few dozen rollouts, a difference of a few points can be noise. Give the counts so
   the reader can judge, and do not call a small gap a win.
4. For a per-task view, list each run's trajectories with `list_trajectories` and
   match them on `task_id`: which tasks flipped from failing to passing, and back.
5. For answer or class agreement, read the actual submitted answers or parsed tool arguments
   with `get_trajectory_steps`, or an explicit grader record of the submitted answer.
   Equal rewards show equal scores, not equal predictions: two different wrong classes can both
   score zero. Do not infer a prediction from a reward component unless its recorded meaning
   establishes that it is the submitted answer rather than a target or another grading signal.
   Count matched tasks, pairs with both predictions observed, missing/unreadable predictions
   and actual agreements. Use the observed-pair count as the agreement denominator; a missing
   submission is not a class. If all predictions are unavailable, agreement is unknown.
   With repeated rollouts, establish a pairing rule before counting; do not silently overwrite
   duplicate task IDs. Name binary reward agreement as correctness or score agreement only.

### Prompt and spec changes

Matching task counts or labels alone does not verify identical images, expected answers or
grading. An image check on 8 of 113 pairs establishes only those 8 pairs; hidden labels remain
unverified. Record any changed grader behavior as another difference, even when it does not
change aggregate accuracy. Do not call a comparison prompt-only without evidence for the other
conditions. A single run per condition shows a score difference, not an isolated prompt effect;
use repeated matched runs to assess sampling variation. A small or inconclusive gap is not proof
of equal performance or no effect. Use observational wording in the first line, chart titles
and recommendations as well as the caveats: "accuracy fell eight points in this run", not
"the prompt cost eight points".

## 4. Answer

- First line: which run did better on what measure, by how much, with both links.
- Then the differences in setup that could explain it, observed data first.
- Call out anything that makes the comparison weak: different specs or task sets,
  incomplete rounds, unfinished runs, small samples.
- A table helps for three or more runs: one row per run, the same columns for each.
