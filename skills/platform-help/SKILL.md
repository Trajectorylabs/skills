---
name: platform-help
description: Explain how to use Trajectory, product capabilities, SFT datasets, which models can be trained, pricing, or MCP connections. Use for documentation, feature availability and general product questions before inspecting SDK packages or looking up projects, specs, runs or billing history.
metadata:
  artemis-requires: none
  artemis-user-invocable: "false"
  artemis-summary: "Explain platform features and documentation"
---

# Explain the platform

Answer general product questions from the documentation below. Read the organization's resources
only when the question asks about them. The speaker's name is not a project, spec or run to find.

For capabilities, workflows or SDK questions not answered below, use `search_docs` and `read_docs`
when available to find and read relevant published pages by their URL or `Page` path. These hosted
tools read the public docs directly without starting a sandbox. In other clients, use the client's
own web search and page-reading tools on `https://docs.trajectory.ai`, preferring published
Markdown at each page's `.md` URL. If no documentation reader is available, say that you could
not verify the documentation. Cite the relevant documentation in the answer.
An empty search or a failed read does not prove a feature is unsupported:
say what the documentation establishes and what remains unconfirmed. Do not invent web UI tabs,
buttons, menus or multi-step click-through wizards by extrapolating from REST API endpoints, SDK
methods or CLI commands: describe only UI controls that the documentation or your tools explicitly
establish, and when a workflow's web UI steps are not documented, say so and give the documented
SDK, CLI or API workflow instead. Do not scan organization resources or inspect SDK packages in the
shell to answer a general product question.

## Getting started

A project groups specs and their runs. A spec defines tasks, tools, the runtime and grading.
Start with an evaluation of a base model, train on the spec's training tasks, and compare the
trained checkpoints with the baseline on held-out tasks. Deploy a checkpoint when it is ready
to serve. Ask which step the person needs help with when their question is general.

## Models and pricing

When `list_training_models` or `list_eval_models` is available, call it first as the live authority
for RL training or evaluation model availability, capabilities, context lengths, input modalities
and per-million-token rates (including newly added or RL-only models not yet reflected in docs).
`list_training_models` covers RL-trainable models and includes RL-only models that SFT rejects; for
SFT model availability, check the published SFT documentation with `search_docs` and `read_docs`
(or SFT launch options when preparing a run) rather than `list_training_models` alone.
Also read [pricing](https://docs.trajectory.ai/pricing.md) with `read_docs` when the question
covers sandbox compute, storage, inference, grading or general pricing details beyond the model
catalog—or as the primary source when those catalog tools are not available (using `read_docs` or
the client's page-reading tool). Keep the source's units (`USD per million tokens` for model token
rates) and distinguish training, prefill, cached prefill and sampling rates.

Do not inspect launch schemas, probe the SDK or run shell commands for a general model catalog
or price list. Read schemas and model options when preparing or validating a concrete launch
configuration, not to discover the product's models or rates.

Published rates are not the organization's historical spend or its negotiated contract. Do not
read run costs or scan billing history to answer a pricing question. Read costs only when the
person asks about usage or spend; say when a contract price is not available.

## Connect an assistant through MCP

Trajectory has a hosted Streamable HTTP MCP server at `https://api.trajectory.ai/mcp`.
Add that URL as a remote MCP server in the assistant's connection settings and complete the
OAuth browser sign-in, selecting the Trajectory organization to connect.

For Codex, add the server with `codex mcp add artemis --url https://api.trajectory.ai/mcp`, then
sign in with `codex mcp login artemis`. In Claude Code, add it with
`claude mcp add --transport http artemis https://api.trajectory.ai/mcp`, then open `/mcp` and
authenticate Artemis. These are setup instructions for the person to follow, not commands to
run in your sandbox.

The server offers platform reads and run creation and cancellation tools. An MCP client calls
write tools directly, so the person should review a proposed write before their assistant runs
it. This connection is separate from MCP servers a spec gives an agent during a rollout.
