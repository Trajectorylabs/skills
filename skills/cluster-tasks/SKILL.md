---
name: cluster-tasks
description: Group a finalized dataset's tasks into named families on a map, and publish them to the dataset's page.
metadata:
  artemis-requires: sandbox
  artemis-user-invocable: "true"
  artemis-argument-hint: "dataset ID"
  artemis-summary: "Cluster a dataset's tasks into named groups"
---

# Cluster a dataset's tasks

The result is a catalogue a person reads in a minute: families, with every task in one of them and
at one point on a map. Families can split into subclusters, but most datasets need none (step 3).
Below, a group is a subcluster, or a family without any. Tasks belong together
when an agent needs the same skills, tools and success criterion to do them. What separates tasks
differs by dataset, so look first and design the clustering for this one. The steps below are the
default; change any of them when the dataset calls for it.

A dataset keeps the clustering it has. When a tool says it already has one, do no more work and
tell the user it is on the dataset's page, unless the user asked in their own message for a new
clustering or a different one; only then pass `replace: true` to both tools. When the user says how
to group the tasks, that is your axis: follow it, and say so if the data cannot support it.

## 1. Find where the task lives

List the dataset's trajectories and read 10-20 spread across it, or all of a smaller one:

```python
from trajectory import Client

with Client() as client:
    ids = [member.trajectory_id for member in client.datasets.members.list(DATASET_ID)]
    steps = list(client.trajectories.steps.list(ids[0], limit=50))
    messages = steps[-1].messages  # each step holds the conversation so far
```

Read many at once with at most eight workers. Save what you read to files and print only what
could hold the task: each message's role and length, and the start and end of the long ones. Work
out what tells one task from another: the first request, later user turns, the system prompt, an
attached document, the last line of a long message, the tools called or their arguments, how the
session ends. Later requests are sometimes stored nowhere but in the agent's restatement of them.
Note what every trajectory shares, so the summaries leave it out.

Then choose the axis the families follow. When all tasks share a domain, the kind of work usually
separates them better than the topic, and when they share a kind of work, the topic does; when a
task could sit on two axes, pick one for families and
use the other for slots, and say which in the rules. When every task is one
template filled with different values, the values are the task: parse them with code and group by
rules on them, and use the summaries only for the map.

## 2. Summarise and embed every task

Write an instruction for a small model that reads one task and answers in one or two plain
sentences: what the task is along your axis, in general terms and with none of the shared setup.
Leave out names, ids and numbers unless they are what tells tasks apart. Call
`summarize_dataset_tasks` with it. Trajectories that were asked the same thing are one task. It
writes `clustering/tasks-*.jsonl`, 250 tasks a file, each line with `task` (its number),
`dataset_id`, `trajectory_id` (one of the task's), `trajectory_count`, `reward_mean` (null when
ungraded), `summary` and `embedding`. A dataset's task numbers are the same on every run, and
each run replaces those files.

By default the small model sees only the first 1,024 characters of the system message, of each user
message and of the last reply, and the names of the tools called. When step 1 put the task elsewhere
(the end of a long message, tool arguments, a document), read those trajectories in the sandbox and
write the text that carries the task as `{"trajectory_id": "...", "text": "..."}` lines in `.jsonl`
files of a folder of their own, outside `clustering/`. Pass any one of those files as `texts_file`:
the tool reads every file of its folder. A line replaces the whole default view of its trajectory's
task, system message included, and a task with no line keeps that view. Give the text that states
the task, never the agent's answer to it, in at most 12,000 characters. Tasks the tool counts as
`tasks_without_text` have nothing stored to summarise, so they need a line each.

Read the returned samples and a few dozen more from the files. If they say the same thing,
describe the setup, or miss your axis, rewrite the instruction and run it again. A summary can be
wrong or a refusal; trust the trajectory over it. One that reads `(no summary)` means the model
returned nothing and its embedding says nothing: read that task and place it by hand.

## 3. Build the catalogue

Write your own code; scikit-learn is installed. Under about 300 tasks, read every summary, a page at
a time, and group them yourself. Above that, k-means the embeddings into groups of 10-20 tasks,
print a few summaries of each to a file, read it in pages, decide the catalogue's groups, place each
of these in one, then move each task whose embedding is nearer another group's centre.

- Up to 12 families, every task in exactly one. Most datasets read best with 3 or more; a few
  tasks, or tasks of one kind, need fewer. A task with two asks goes where its harder ask goes.
- Use no subclusters by default: each family holds its tasks itself. When only a few families would
  split, or they would split into 1-3 subclusters, make those kinds families of their own or leave
  them as slots. Use subclusters, up to 6 in a family, only for a reason you can state: the user
  asked for them, or most families hold several distinct kinds and a flat list would pass 12 or hide
  how they relate.
- Each has a 2-4 word name for what its tasks are about and a rule a task satisfies to belong. A
  subcluster, or a family without any, lists its slots: what varies between its tasks, such as
  "region" or "file type".
- Names set siblings apart. No catch-alls ("multi-step", "miscellaneous", "other"), and no
  subcluster of one or two tasks unless they truly stand alone.

## 4. Check it

For each group read the five summaries farthest from its centre against its rule; they are
where the misfits are. Open the trajectory when a summary is vague. Move what does not fit, split
a group that holds two things, merge two that say the same thing, and check again whatever
changed. Look twice at a family holding over 40% of the tasks.

## 5. Map and publish

Give every task an x and y so that groups sit together and related ones sit near each other:
pull each embedding a quarter of the way toward its group's mean, then run t-SNE with cosine
distance, a perplexity near the size of a typical family (at most a third of the tasks, and never
over 100, which is as much as the sandbox's memory takes on a large dataset) and an early
exaggeration of 4. They should read as loose clouds that fill the map; if they collapse into dots
in an empty map, pull less or raise the perplexity. With fewer than about ten tasks, lay them out by
hand. Give every task a headline too: the one line, at most 120 characters, a person reads to tell
it from its neighbours. Take it from whatever sets the task apart, its summary or the request's own
words, and keep the names and numbers a summary leaves out. Write `clustering/clustering.json` and
call `publish_dataset_clustering`:

```json
{"dataset_id": "...", "families": [{"name": "...", "rule": "...", "slots": ["..."], "tasks": [0, 5, 9]}],
 "points": {"0": [1.2, -3.4]}, "headlines": {"0": "..."}}
```

A family with subclusters has `"leaves"`, a list of objects with those same four keys, in place of
`"slots"` and `"tasks"`.

Fix whatever it refuses. Then tell the user the families with their sizes and mean rewards, the
groups that score unusually low or high (or that the rewards do not differ), the axis you
chose and why, and what the summaries could not see. The catalogue now shows on the dataset's
page and in this chat.
