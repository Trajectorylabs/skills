# Continue from a checkpoint

Choose the API for the requested training algorithm. Check the source run's
`options.algorithm` for compatibility. For a continuation of the same run, use its
algorithm. Reuse verified settings on follow-ups. If the checkpoint belongs to a
different run, read that run. Fetch progress only when the answer depends on it.

Answer restore questions from the run and this reference. If the checkpoint is unknown,
explain the options conditionally. Public docs cannot tell you which checkpoints a run
saved or what state they contain.

Before recommending a particular checkpoint or preparing a launch, verify that it is
committed and belongs to the source run. A cancelled run stays cancelled. A new run
names the checkpoint as `parent_checkpoint_id`.

## SFT: start a new budget from the weights

An RL or SFT checkpoint can supply weights. Before recommending a specific launch,
verify the parent's `base_model_slug` appears in the `models` list returned by
`GET /api/v1/train_sft/options`. The RL catalog includes models that cannot run SFT.
Verify the dataset is finalized with both `train_count > 0` and `test_count > 0`
(held-out examples).

Check the checkpoint's backend. Public SFT currently uses Tinker. Even a weights-only
restore requires matching backends. A TCLI checkpoint fails this check because supplying
its ID cannot switch SFT to TCLI. A Fireworks LoRA checkpoint is rejected because
Fireworks SFT is disabled.

SFT inherits the parent's training mode. Check `options.full_parameter` on the source
run. A full-parameter parent requires full-parameter access for the organization and
a model that supports that mode. The SFT catalog alone cannot verify these conditions.
Do not send `full_parameter` in the SFT request.

If a check fails, explain the blocker. If the backend or other evidence is unknown,
keep the advice conditional and say what remains to check.

Explain how the user can call `POST /api/v1/train_sft` with `parent_checkpoint_id`,
the matching `base_model_slug` and the eligible `dataset_id`.
Artemis cannot submit this request for approval. The parent supplies weights only.
The optimizer, learning-rate schedule, global step and dataset position reset. Set
`options.num_steps=25` for 25 new optimizer updates from step zero, even if the parent
stopped at step 57 of 100. Omitting `num_steps` estimates one pass over the new run's
training dataset; it does not continue the parent's remaining target.

The public SFT API rejects `load_weights_only`, `load_optimizer`, `load_scheduler` and
`load_dataset`, even when false. Do not send these RL controls or promise full-state or
selective restoration for a new SFT run. Recorded SFT options include fields such as
`algorithm` and `dataset_id` that are not accepted inside the launch request's `options`;
do not replay the recorded object wholesale.

## RL: check what can be restored

The training CLI's `--dry-run` validates the local request schema. It cannot check the
checkpoint or confirm that a run can launch.

Both continuation and forks require a matching model, backend and training mode.

To start RL from an SFT checkpoint, fork with `load_weights_only=true` and leave
`load_dataset` false or omitted. Full continuation requires the same algorithm. The
SFT dataset cursor cannot transfer to an RL spec's rollout and batch collector.
Set `num_steps` to the new RL update budget.

For full continuation or a fork with `load_dataset=true`, copy the source run's dataset,
rollout orchestrator and batch collector settings into the launch request. Restoring
the data position requires these settings to match, including nondefault filters.
For example, `train_on_truncation` and `train_on_error` change which rollouts the
batch collector accepts. To change either filter, fork with `load_weights_only=true`
and leave `load_dataset` off. This starts a new step budget and resets the data position.

On a full continuation, preserve the saved settings even for a legacy checkpoint with
`density_aware_training=true` and `train_on_truncation=false`. A fork rejects that
combination and cannot restore that checkpoint's dataset position. To turn off truncation
training on a fork, also set `density_aware_training=false`.

Keep the source `temperature` to reproduce its sampling behavior. Changing `temperature`
alone does not require resetting the data position. RL training separately requires
`top_p=1` and `top_k=-1` regardless of the checkpoint.

## RL: continue the saved state

- Leave `load_weights_only` false or omitted. Leave `load_optimizer`, `load_scheduler` and
  `load_dataset` false or omitted too: full continuation already restores the optimizer,
  learning-rate schedule, global step and dataset position. Setting those selective flags
  true with `load_weights_only=false` is invalid.
- Preserve the algorithm. Explain that full continuation restores both the global step
  and the saved total target. Keep `num_steps` at the original total. Changing it cannot
  extend the saved target.
- When calculating remaining updates, tell the user which numbers are verified. Public
  checkpoint metadata shows the global `step_index` but omits the saved target. Treat the
  configured total as an assumption. If the saved target is 100 and the global step is 57,
  43 updates remain. Progress `completed_steps` can count only work local to a continued run.

## RL: start a new budget from the weights

Set `load_weights_only=true` to reset the global step to zero and use `num_steps` for the
new run's update budget. The optimizer, schedule and dataset position reset by default.
Only in this mode can you selectively restore more state. For each flag you recommend,
explain what must be saved and what must match, even if the user expects a match.

- `load_optimizer=true` requires saved optimizer state. To keep Adam moments with a
  new `learning_rate`, leave `load_scheduler` false or omitted.
- `load_scheduler=true` restores the parent's learning rate and schedule horizon with
  its parent-step offset. A new update budget does not stretch the saved schedule.
  Omit `learning_rate`, `lr_warmup_steps`, `lr_hold_steps` and `lr_min_ratio` or match
  their saved values. A mismatch returns 422. To change any of them, leave
  `load_scheduler` false or omitted.
- `load_dataset=true` requires a saved data position. Spell out the compatibility check:
  the dataset, rollout orchestrator and batch collector settings must match the parent's.

Explain which state resets and which carries over before asking for launch approval.

## State what the evidence proves

Public checkpoint metadata gives the checkpoint ID, source run, global step, model and
whether it is deployable. It does not expose the saved optimizer, scheduler, dataset
position or global target. Recorded run options can suggest the expected target, but
do not invent private checkpoint fields or claim that deployable weights prove full-state
restorability. State any target assumption and let continuation validation establish
compatibility; do not guess between two meanings of `num_steps`.

For RL, rollout summaries group attempts by policy step. A cohort with zero `used_groups` does not
prove that a particular optimizer update used no data, or that no harmful update reached
the checkpoint. Treat the latest committed checkpoint as a recovery candidate, distinguish
credit exhaustion from model failure, and preserve uncertainty about its quality.
