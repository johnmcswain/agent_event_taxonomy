# Event taxonomy

One operator turn, end to end, including peer handoff and human approval. Nineteen events, four emitting roles.

## Envelope (every event)

| Field | Type | Notes |
| --- | --- | --- |
| `event` | string | Dotted name from the list below. |
| `ts` | RFC 3339 | Emitting node's clock, UTC. Clock skew across nodes is expected; see `metrics.md`. |
| `schema_version` | string | `"0.2.0"`. |
| `session_id` | string | Stable per surface conversation (Telegram chat, iMessage thread) and control-plane node. |
| `turn_id` | string | Minted by the surface adapter on message receipt. Carried by every downstream event, on every node, including a peer the job is forwarded to. |
| `user_id` | string | Hashed surface identity. Never the raw id. |
| `node_id` | string | Stable machine id (`hermes-a`, `hermes-b`, `studio`, `tg-adapter`). |
| `node_role` | enum | `surface`, `control_plane`, `gateway`, `inference`. |
| `parent_event_id` | string, optional | Links a completion to its start, a retry to its original, a decision to its request. |
| `event_id` | string | ULID. |

## Privacy classes

| Class | Meaning | Examples |
| --- | --- | --- |
| **P0 structural** | No user content, no content-derived values. Safe to retain indefinitely. | timings, counts, node ids, event names, lock owners |
| **P1 derived** | Computed from content but not recoverable to it. Retain with policy. | token counts, lengths, sha256 of text, matched skill name |
| **P2 content** | The content itself. **Not in this schema.** Requires explicit opt-in and a separate schema. | message text, prompts, tool arguments, model output, rendered images |

Everything below is P0 or P1.

## Events

### Surface (Telegram adapter, iMessage bridge)

**`surface.message.received`** (P1)
The operator sent something. The only event that proves a turn existed.
`channel` (`telegram`, `imessage`, `desktop_client`), `bot_id` (which control-plane bot identity received it), `message_len_chars`, `message_sha256`, `has_attachment`, `is_command`, `command` (optional, e.g. `ask`, `render`), `reply_to_turn_id` (optional).

**`surface.message.delivered`** (P0)
A reply reached the channel. `delivery_ms` from `surface.message.received`, `reply_kind` (`text`, `photo`, `approval_prompt`, `notification`), `reply_len_chars`, `chunk_count`.

**`surface.reaction.received`** (P1)
Operator reacted to a reply (emoji, edit, delete). `reaction_kind`, `target_turn_id`.

### Control plane (Hermes A / Hermes B)

**`turn.started`** (P0)
A control-plane node accepted the turn. `queue_ms` since `surface.message.received`. The gap between these two is where messages get lost.

**`skill.matched`** (P1)
Which skill or command handler claimed the turn. `skill_name` (`chat`, `creative-comfyui`, `triage`, ...), `has_side_effects` (bool). This is the fork between the fast path and the approval path.

**`lock.checked`** (P0)
For side-effectful skills: does this node own the lock? `lock_name` (`comfyui`, `imessage_bridge`), `owner_node_id`, `held_here` (bool).

**`job.forwarded`** (P0)
This node does not own the lock and handed the job to the peer that does. `from_node_id`, `to_node_id`, `lock_name`, `handoff_ms`. Emitted by the sender; the receiver emits `turn.started` with a `forwarded_from` field.

**`approval.requested`** (P0)
The owning node posted an approval prompt to the surface. `lock_name`, `prompt_turn_id` (the surface turn carrying the prompt).

**`approval.decided`** (P0)
The operator replied. `decision` (`approved`, `rejected`, `expired`), `wait_ms` since `approval.requested`. `parent_event_id` points at the request.

**`route.resolved`** (P0)
Which endpoint and model the static config resolved to. `route_name`, `gateway_id` (`litellm`), `target_node_id`, `model_id`, `thinking` (bool), `reason` (`static`, `fallback`, `override`). Routing here is declared, not chosen; this event exists so cost lands on the route, not on whichever node logged it.

**`memory.read`** / **`memory.write`** (P1)
`store` (`session`, `long_term`, `skills`), `hit` (read only), `item_count`, `bytes`.

**`tool.call.started`** / **`tool.call.completed`** (P1)
`tool_name`, `target_node_id` (where it ran; `studio` for ComfyUI), `args_sha256`, `args_len_bytes`; completion adds `duration_ms`, `status`, `error_class` (optional), `result_len_bytes`, `gpu_ms` (optional, for renders).

**`turn.completed`** (P0)
Final reply handed to the surface. `total_ms`, `approval_wait_ms` (0 if no approval), `tool_call_count`, `model_call_count`, `retry_count`, `status` (`ok`, `error`, `timeout`, `rejected`, `abandoned`).

**`turn.outcome`** (P1)
What happened afterward. `outcome` (`resolved`, `follow_up`, `abandoned`, `unknown`), `source` (`user_reaction`, `explicit_feedback`, `follow_up_silence`, `heuristic`), `window_s`. Emitted late, by design.

### Gateway and inference (LiteLLM, Ollama/MLX on the Studio)

**`model.call.started`** (P0)
Emitted at the gateway. `model_id`, `prompt_tokens_est`, `max_tokens`, `stream`, `thinking`.

**`model.call.completed`** (P1)
`model_id`, `served_by_node_id`, `prompt_tokens`, `completion_tokens` (from the OpenAI-compatible `usage` block), `ttft_ms`, `duration_ms`, `tokens_per_s`, `status`, `stop_reason`, `model_was_resident` (bool; false means a cold load was paid). **This is the cost event.** Wall time and node are the machine-hour input; tokens are the token input. Both feed `dollar-hours` directly.

**`model.call.retried`** (P0)
`attempt`, `parent_event_id`, `reason` (`timeout`, `error`, `empty`, `guard`). A retry is a full extra cost with zero extra operator value.

## Two sequences

**A. `/ask` on Hermes A, fast path**

```
surface.message.received     tg-adapter
turn.started                 hermes-a
skill.matched (chat)         hermes-a
memory.read                  hermes-a
route.resolved               hermes-a
model.call.started           litellm
model.call.completed         litellm
tool.call.started            hermes-a
tool.call.completed          hermes-a
model.call.started           litellm
model.call.retried           litellm
model.call.completed         litellm
memory.write                 hermes-a
turn.completed               hermes-a
surface.message.delivered    tg-adapter
turn.outcome                 hermes-a   (later)
```

**B. `/render` arrives at Hermes B, lock owned by Hermes A**

```
surface.message.received     tg-adapter (bot B)
turn.started                 hermes-b
skill.matched (comfyui)      hermes-b
lock.checked (held_here=false)  hermes-b
job.forwarded                hermes-b
turn.started (forwarded_from=hermes-b)  hermes-a
approval.requested           hermes-a
surface.message.delivered (approval_prompt)  tg-adapter
approval.decided             hermes-a
tool.call.started (comfyui, target=studio)   hermes-a
tool.call.completed          hermes-a
turn.completed               hermes-a
surface.message.delivered (photo)  tg-adapter
turn.outcome                 hermes-a   (later)
```

Both live in `examples/` and validate against the schema. They correspond to flows A and B in `diagrams/02_request_flows.svg`.
