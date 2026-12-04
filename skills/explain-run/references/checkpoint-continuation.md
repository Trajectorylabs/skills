# Continue from a checkpoint

Read the original run, its progress and a committed checkpoint belonging to that run.
A cancelled run is not restarted in place: a new run names its `parent_checkpoint_id`.
Read `options.algorithm` before choosing a restore mode: SFT and RL expose different APIs.

## SFT: start a new budget from the weights

When `options.algorithm` is `sft`, create a new SFT run with `parent_checkpoint_id`, the
matching `base_model_slug` and a finalized `dataset_id`. The parent supplies weights only.
The optimizer, learning-rate schedule, global step and dataset position reset. Set
`options.num_steps=25` for 25 new optimizer updates from step zero, even if the parent
stopped at step 57 of 100. Omitting `num_steps` estimates one pass over the new run's
training dataset; it does not continue the parent's remaining target.

The public SFT API rejects `load_weights_only`, `load_optimizer`, `load_scheduler` and
`load_dataset`, even when false. Do not send these RL controls or promise full-state or
selective restoration for a new SFT run. Recorded SFT options include fields such as
`algorithm` and `dataset_id` that are not accepted inside the launch request's `options`;
do not replay the recorded object wholesale.

## RL: continue the saved state

- Leave `load_weights_only` false or omitted. Leave `load_optimizer`, `load_scheduler` and
  `load_dataset` false or omitted too: full continuation already restores the optimizer,
  learning-rate schedule, global step and dataset position. Setting those selective flags
  true with `load_weights_only=false` is invalid.
- Continuation preserves the parent's saved global training target. A checkpoint at global
  step 57 with a saved target of 100 has 43 updates remaining. Do not pass 43 as an additional
  budget, or promise that changing `num_steps` extends a full continuation beyond its saved
  target. Preserve the model, backend, training mode, algorithm and dataset/collection
  configuration, including batch settings.
- A checkpoint's `step_index` is global. Progress `completed_steps` can count work local to
  a continued run; do not substitute it for the checkpoint's global step.

## RL: start a new budget from the weights

Set `load_weights_only=true` to reset the global step to zero and use `num_steps` for the
new run's update budget. The optimizer, schedule and dataset position reset by default.
Only in this mode may `load_optimizer`, `load_scheduler` or `load_dataset` selectively
restore more state. Loading the optimizer can retain its running averages while using a
new learning rate; loading the scheduler also restores the parent's learning rate and
schedule horizon with its parent-step offset, so a new update budget does not stretch that
schedule. Loading the dataset position requires matching dataset and batch settings.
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
