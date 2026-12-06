# AI Authoring Kit

Use this folder when asking Claude or another AI coding agent to create a Som++ add-on.

1. Give the agent [`CLAUDE.md`](CLAUDE.md) as the required project instructions.
2. Attach [`QUICK_SPEC.md`](QUICK_SPEC.md) for a concise package and API contract.
3. For a JavaScript add-on, also attach [`../API_REFERENCE.md`](../API_REFERENCE.md) and [`../SECURITY.md`](../SECURITY.md).
4. For any ZIP or manifest questions, attach [`../FORMAT.md`](../FORMAT.md) and [`../addon.schema.json`](../addon.schema.json).
5. Ask for source files and an upload-ready ZIP, not just code pasted into chat.

The agent should use the least privileged API type, report permissions and stored data, validate the archive root structure, and say exactly which tests were run. This kit describes the current Som++ Test implementation and must be reconciled with the final 2.0.0 release build before publication.
