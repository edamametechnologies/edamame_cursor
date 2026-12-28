---
name: divergence-monitor
description: Monitor and diagnose behavioral divergence between Cursor intent and observed system activity. Use when the user asks about divergence verdicts, behavioral model status, or wants to debug why EDAMAME flagged an alert.
---

# Divergence Monitor Skill

## When to Use

- User asks "why did I get a divergence alert?"
- User wants to check the current divergence verdict (CLEAN or DIVERGENCE)
- User asks about the behavioral model or what EDAMAME thinks Cursor is doing
- User wants to force-refresh the behavioral model from recent transcripts
- User asks about the divergence engine status or history

## Instructions

1. Start by calling `edamame_cursor_control_center` to get the full status snapshot including:
   - Pairing and endpoint health
   - Divergence engine running state
   - Latest divergence verdict
2. For deeper diagnosis, use these EDAMAME MCP tools:
   - `get_divergence_verdict` for the current verdict with details
   - `get_divergence_history` for recent verdict timeline
   - `get_divergence_engine_status` for engine configuration and health
3. If the verdict is `DIVERGENCE`, explain what the engine observed versus what the model predicted. Check which sessions or processes caused the mismatch.
4. The behavioral model's status (whether EDAMAME has a model for this agent, and how recent it is) is not served over MCP: the EDAMAME app shows it. If the app shows no model or an old one, use `edamame_cursor_control_center_refresh_now` to push current transcripts.

## Important

- Verdicts are authoritative from EDAMAME only. Never fabricate or cache verdicts locally.
- Over MCP the verdict is `CLEAN` or `DIVERGENCE`. `CLEAN` means no divergence reported, not that the behavior was graded. Whether the engine could grade (no model, a stale model) is not served over MCP; the EDAMAME app shows it.
- The behavioral model is generated server-side by EDAMAME's LLM provider from raw transcripts this package sends. The package itself does not run LLM inference.
- Multiple agent contributors (Cursor, OpenClaw, etc.) may be merged into one model. The Cursor slice is identified by `agent_type=cursor`.
