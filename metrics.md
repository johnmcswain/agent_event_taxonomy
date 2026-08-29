# Metrics

Each metric names the events it is built from. If an event is missing, the metric is undefined, not zero.

## Activation

**Definition.** A user is activated when they have a turn with `turn.outcome.outcome = resolved` from a non-heuristic `source` within their first 7 days.

**Events.** `surface.message.received` (first-seen date per `user_id`), `turn.outcome`.

**Why this one.** "Sent a message" is a signup, not activation. The agent replied is not activation either; the agent replied *and the user's problem went away* is.

## Engagement

**Turns per active day**, split by `is_command` vs free text, and by `tool_call_count > 0`.

**Events.** `surface.message.received`, `turn.completed`.

**Why the split.** Turns that invoke tools are the ones a self-improving agent learns from. A user with high volume and zero tool calls is using it as a chat box.

## Retention

Weekly cohort retention on `surface.message.received`, with a second series conditioned on the prior week having at least one `resolved` outcome.

**Events.** `surface.message.received`, `turn.outcome`.

**Why two series.** The gap between them is the retention cost of unresolved turns. It is the number that tells you whether to invest in tool reliability or in onboarding.

## Reliability

- **Lost messages:** `surface.message.received` with no matching `turn.started` within 30 s.
- **Turn error rate:** `turn.completed.status != ok` over `turn.completed`.
- **Retry rate:** `model.call.retried` over `model.call.started`.
- **Tool error rate by tool:** `tool.call.completed.status != ok` grouped by `tool_name`.

## Approval and handoff latency

- **Approval wait:** `approval.decided.wait_ms` by `lock_name` and `decision`. This is operator time, not system time, and it is subtracted from `turn.completed.total_ms` before any latency SLO is computed.
- **Handoff cost:** `job.forwarded.handoff_ms` plus the receiving node's `turn.started.queue_ms`. If this is a meaningful share of render turns, the lock should live on the node that receives most `/render` traffic, which is a config change the data can justify.
- **Expired approvals:** `approval.decided.decision = expired` over `approval.requested`. A high rate means the prompt is arriving on the wrong bot or at the wrong time.

**Events.** `approval.requested`, `approval.decided`, `job.forwarded`, `turn.started`, `skill.matched`.

## Cost per completed task

**Definition.** For each turn, sum of `model.call.completed` (tokens, and `duration_ms` on `served_by_node_id`) plus `tool.call.completed.duration_ms` and `gpu_ms` on `target_node_id`, priced in Dollar-Hours by `dollar-hours`, divided by turns with `outcome = resolved`. Approval wait is excluded; it is operator time.

**Events.** `model.call.completed`, `model.call.retried`, `tool.call.completed`, `route.resolved`, `turn.outcome`, `approval.decided`.

**Why route.resolved matters.** Without it, a turn's cost lands on whichever node happened to log it. With it, cost attributes to a named route in config, which is the thing an operator can change. `model_was_resident = false` isolates cold-load cost so a `KEEP_ALIVE` policy can be evaluated as a line item rather than as noise.

## Clock skew

Nodes have different clocks. Durations are computed within a node (`duration_ms` is emitted, not derived). Cross-node latencies (`queue_ms`, `delivery_ms`, `handoff_ms`) are emitted by the receiving node using its own receipt time against the envelope `ts` of the upstream event, and are labeled as skew-affected in the warehouse. Do not compute cross-node deltas from raw `ts` values.
