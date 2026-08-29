# agent-event-taxonomy

**A product-event taxonomy for a self-hosted, multi-node agent: what to capture, where, and why.**

|                      |                                                                                                                                         |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Author**           | John McSwain <john.i.mcswain@gmail.com>                                                                                                 |
| **Version**          | 0.2.0                                                                                                                                   |
| **Format**           | Markdown, JSON Schema (draft 2020-12), JSONL examples. No runtime.                                                                       |
| **Complexity**       | **Level 2, design doc.** This is a specification and a worked example, not an SDK.                                                      |
| **License**          | MIT                                                                                                                                     |
| **Research lineage** | ArchROI. Token and machine-hour events defined here are the inputs the [`dollar-hours`](https://github.com/johnmcswain/dollar-hours) library consumes as Carry terms. |

---

## The setup this describes

I run [Hermes Agent](https://hermes-agent.nousresearch.com/) at home across three roles:

- **Control plane.** Two Mac mini M4s, Hermes A and Hermes B, each running the Hermes Agent desktop app. They are peers, not primary/standby: both schedule, and jobs with side effects are pinned to a single owner by config. Hermes A owns the iMessage bridge; the ComfyUI render skill may be pinned next.
- **Compute plane.** A Mac Studio M3 Ultra serving `gemma4:31b-mlx` through Ollama/MLX, fronted by LiteLLM as an OpenAI-compatible endpoint. The model stays resident (`KEEP_ALIVE=-1`) and "thinking" is off for triage-tier calls. ComfyUI runs on the same box for image work.
- **Surfaces.** Telegram, with one bot identity per control-plane node so the operator can tell who is speaking. Side-effectful jobs post an approval prompt and wait. Hermes Desktop on a laptop is a client of the control plane, not a scheduler.

![Topology: operator, Telegram layer, control plane, compute plane](./diagrams/01_topology.svg)

Request flows for the two example turns in `examples/` are in [`diagrams/02_request_flows.svg`](./diagrams/02_request_flows.svg).

Routing is static and declared in config; nothing picks a model at runtime. That makes routing *observable* rather than *decided*, which matters for the `route.resolved` event below.

It works. It is also a good example of why agent products are hard to measure: one operator turn can touch a Telegram bot, a scheduler, a peer scheduler holding a lock, a gateway, and a GPU box, and "did the operator get value" depends on stitching all of that back together.

## The question this repo answers

**If I owned product analytics for this system, what would I instrument, and what could I then say about activation, engagement, retention, and cost?**

Three documents:

| File | What it is |
| --- | --- |
| [`events.md`](./events.md) | The taxonomy. Nineteen events covering one operator turn end to end, including peer handoff and approval, with emitting node, required properties, and privacy class. |
| [`metrics.md`](./metrics.md) | What the events buy you. Activation, engagement, retention, and cost-per-completed-task, each traced back to the events that feed it. |
| [`diagrams/`](./diagrams) | Topology and sequence diagrams of the lab the taxonomy is written against. |
| [`schema/events.schema.json`](./schema/events.schema.json) | The envelope and per-event payloads as JSON Schema, so an emitter and a warehouse can disagree about a field at CI time rather than in a dashboard. |
| [`examples/`](./examples) | Two hand-written turns that validate against the schema: an inference request with a tool call and a retry, and a render job forwarded to the lock owner and approved over Telegram. |

## Design decisions worth defending

**One envelope, many payloads.** Every event shares `event`, `ts`, `session_id`, `turn_id`, `node_id`, `node_role`, and `schema_version`. The join keys are in the envelope because the whole problem is joining across nodes; a payload-only design makes the most important field optional.

**`turn_id` is minted at the surface, not the control plane.** The Telegram adapter assigns it on receipt and every downstream event carries it, including events on a peer the job was forwarded to. If the control plane minted it, a message that never reached the control plane would be invisible, and "messages that vanished" is a metric I want.

**Peer handoff is an event, not a footnote.** When Hermes B receives a job whose owner lock lives on Hermes A, `job.forwarded` records both node ids. Without it, B's queue time and A's execution time land in different rows with no join, and the operator's wait looks like two fast jobs instead of one slow one.

**Approval is part of the turn.** `approval.requested` and `approval.decided` carry the wait. Time spent waiting for a human is not latency the system can fix, but it is latency the operator experiences, and it must be separable from compute time for cost-per-task to mean anything.

**Content is never a property.** Message text, tool arguments, and model output are not in the schema. The schema carries lengths, token counts, content hashes for dedup, and classification labels. This is the privacy-conscious default; opting a deployment into content capture is a separate, explicit decision with its own schema.

**Cost is an event, not a derivation.** `model.call.completed` carries prompt tokens, completion tokens, wall time, and the serving node, taken from the OpenAI-compatible `usage` block LiteLLM returns rather than re-estimated. ComfyUI renders are tool calls with GPU wall time on the Studio. Machine-hours and tokens are what `dollar-hours` prices; if they are reconstructed later from logs they are wrong in exactly the ways nobody notices.

**Outcome is asked, not inferred, at first.** `turn.outcome` has an explicit `source` field: `user_reaction`, `explicit_feedback`, `follow_up_silence`, or `heuristic`. Inferring satisfaction from silence is fine as long as the number is labeled as inferred.

## What I know I don't know

- **I have not wired an emitter into Hermes Agent.** This is the taxonomy I would implement, not one I have implemented. The example file is hand-written to shape, not captured.
- **Hermes internals.** Hermes Agent is a compiled app configured through files and env, so this taxonomy assumes an emitter sits at the boundaries I can see: the Telegram adapter, the LiteLLM gateway, and skill entry points. Event boundaries would move once the code is instrumented from inside.
- **Sampling and volume.** At home the event volume is trivial. At product scale, `model.call.*` needs a sampling policy for token-level detail, and I have not designed one.
- **Identity.** `user_id` here is a hashed Telegram chat id. A real product needs a stable identity across CLI, desktop, mobile, and messaging bridges, and that is its own project.
- **Failover.** LiteLLM can front more than one inference endpoint. `route.resolved` has a `fallback` reason for that, but I have not exercised it.

## Related

- [`dollar-hours`](https://github.com/johnmcswain/dollar-hours): prices the tokens and machine-hours these events record.
- [`archroi_audit`](https://github.com/johnmcswain/archroi_audit): records what a decision was forecast to cost against what it actually cost.
