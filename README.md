# RoadProto Agent Runtime

This repository documents the local runtime directory used by RoadProto Agent.

The actual runtime files are local-only and must not be committed:

- `logs/backend/*.jsonl`
- `logs/roadproto/*.jsonl`
- `logs/roadproto/*.log`
- local settings, credentials, trace dumps, and temporary diagnostics

RoadProto Agent Backend writes logs here by default:

```text
F:\0_GPT_RoadProtoAgentRuntime\logs\backend
F:\0_GPT_RoadProtoAgentRuntime\logs\roadproto
```

Runtime logs may contain local paths, trace ids, user prompts, debugging details, and operational state. Keep them on the local machine unless a specific sanitized diagnostic sample is intentionally prepared for sharing.
