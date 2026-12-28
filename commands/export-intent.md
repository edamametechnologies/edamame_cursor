---
name: export-intent
description: Force an immediate behavioral model export from recent Cursor transcripts to EDAMAME Security.
---

# Export Intent Now

Trigger an immediate behavioral model refresh from recent Cursor transcripts.

## Steps

1. Use the `edamame_cursor_control_center_refresh_now` MCP tool to:
   - Read recent Cursor session transcripts
   - Assemble a raw reasoning session payload
   - Forward it to EDAMAME via `upsert_behavioral_model_from_raw_sessions`
   - Return an updated status snapshot

2. After the export, verify the model was accepted by checking that the control center shows a recent "last intent export" timestamp. The model's own status (whether EDAMAME has one, and how recent it is) is shown in the EDAMAME app, not over MCP.

3. If the export fails, check:
   - Is the EDAMAME MCP endpoint reachable?
   - Is the divergence engine enabled?
   - Are there recent Cursor transcripts to export?
