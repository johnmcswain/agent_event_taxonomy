# Changelog

## 0.2.0

- Taxonomy rewritten against the actual lab topology: two peer control planes with owner locks, LiteLLM gateway in front of Ollama/MLX on a Mac Studio, one Telegram bot per node.
- New events: `skill.matched`, `lock.checked`, `job.forwarded`, `approval.requested`, `approval.decided`.
- `route.decided` renamed `route.resolved`; routing is static config, so the event records what resolved rather than what was chosen.
- `model.call.*` moved to the gateway role; token counts come from the OpenAI-compatible `usage` block. Added `thinking`, `served_by_node_id`, `model_was_resident`.
- `turn.completed` gains `approval_wait_ms`; `tool.call.completed` gains `target_node_id` and `gpu_ms` for renders.
- Two example turns: fast-path `/ask` with a retry, and `/render` forwarded to the lock owner and approved over Telegram.
- Metrics: approval and handoff latency section; cost-per-task excludes operator wait and isolates cold loads.

## 0.1.0

- Initial taxonomy: 14 events across surface, control plane, and inference roles.
