# Known Issues & Troubleshooting

## Weird Pauses / Unnatural Silence in Videos

**Symptom:** Video has awkward pauses or breaks between sentences. Narrator stops speaking but video continues with dead air before next line.

**Root Cause:** When Video Agent receives a script shorter than the target duration, it treats the script as verbatim speech and inserts silence/breaks to stretch it to the exact requested duration. It won't ad-lib or expand — it just pads with dead air.

**Fix:** Add this directive to EVERY prompt:
> "This script is a concept and theme to convey — not a verbatim transcript. You have full creative freedom to expand, elaborate, add examples, and fill the duration naturally. Do not pad with silence or pauses."

This tells Video Agent it can expand the script naturally instead of treating it as a fixed speech transcript. From the Video Agent team: "If you tell it it's not a script to be strictly followed but concept or theme or give it green light to expand the script it will do well."

**Status:** Skill-side fix (prompt directive). HeyGen is also tuning the default behavior but the explicit directive is the reliable workaround.

---

## Duration Variance (Expected Behavior)

Video Agent controls final video timing internally. Duration accuracy ranges from 79-174% of target across testing. This is NOT a bug.

**Mitigation:** Variable padding multipliers (Script):
- ≤30s target: 1.6x padding
- 31-119s target: 1.4x padding
- ≥120s target: 1.3x padding

With explicit `avatar_id`: ~97% duration accuracy average.
Without `avatar_id`: ~80% accuracy average.

---

## Frame Check: Video Agent Not Applying Framing

If the Video Agent ignores the FRAMING NOTE or BACKGROUND NOTE and produces black bars, letterboxing, or mismatched framing:

1. **Ensure the note is appended at the END of the prompt**, after all other content (script, style block, etc.). Video Agent processes instructions sequentially and late-prompt directives have the strongest effect.
2. **Check that the correction note was actually appended.** Log the final prompt text and verify the FRAMING NOTE / BACKGROUND NOTE block is present.
3. **photo_avatar does NOT need BACKGROUND NOTE.** Video Agent generates avatar + environment together for photo_avatars. Only append framing notes for orientation mismatches. Background notes are for studio_avatars with transparent/empty backgrounds only.

---

## Stock Avatar Auto-Selection Unreliable

When no `avatar_id` is provided, Video Agent uses narrator tags (`{{@narrator_l0ug91}}`) that sometimes fail to resolve during render.

**Fix:** Always use explicit `avatar_id` from discovery. The only exception is Quick Shot mode where the user explicitly wants speed over reliability.

---

## HTML URLs in files[] Rejected

Video Agent rejects `text/html` content type in the `files[]` array. Web pages (blogs, docs sites, articles) must be handled via Path A (contextualize) only.

**What works in files[]:** Direct file URLs (PDFs, images, videos) — but prefer download→upload→asset_id since CDN/WAF often blocks HeyGen's servers.

---

## Avatar Not Ready for Video Generation

**Symptom:** Video generation fails or produces errors immediately after creating a new avatar. The avatar exists in the HeyGen dashboard but videos referencing it fail.

**Root Cause:** Avatar creation is asynchronous. `heygen avatar create` (and the `create_photo_avatar` / `create_prompt_avatar` / `create_digital_twin` MCP tools) return immediately, but the avatar is still being processed, or is waiting for its subject's consent. If you submit a video request before it is ready, it fails.

**Detection:** Read `status` on the look (`heygen avatar looks get <look-id>` / MCP `get_avatar_look`, or `heygen avatar looks list --group-id <group_id>` / MCP `list_avatar_looks`) and on the group (`heygen avatar get <group-id>` / MCP `get_avatar_group`):
- `processing` → not ready yet, keep polling
- `completed` → ready
- `failed` → read `error.code` / `error.message`; do not keep polling
- `pending_consent` → the subject must consent first: `heygen avatar consent create <group-id>` / MCP `create_avatar_consent`, then send them the returned `.data.url` (expires after 24 hours, one submission)

**Fix:** Poll every 10 seconds after creation until `status` is `completed` (or `failed`). Typical: 30-90s for photo avatars, 1-3 min for prompt avatars. Timeout at 5 min; a `pending_consent` avatar waits on a person, so don't time it out, tell the user what they need to do.

**The heygen-avatar skill handles this automatically.** If you bypass the skill, you must implement this polling yourself.

---

## Interactive Sessions Reliability

Interactive sessions (created with `--mode chat` and iterated via `heygen video-agent send`) have known issues:
- Sessions can stay in `thinking` or `generating` for a long time
- `reviewing` state may never be reached
- Follow-up messages fail with timing errors
- Stop command may not trigger video generation

**Recommendation:** Use one-shot mode (the default `--mode generate`) for production. A chat session that has stopped for the user's reply is `waiting_for_input`; wait on that session status, not on its video. Interactive sessions documented for future use once HeyGen stabilizes the API.

---

## Error Code → Action

Stable CLI exit codes tell you what to do without parsing messages:

| Exit | Class | Action |
|------|-------|--------|
| `0` | ok | Continue |
| `1` | API / network | Retry with backoff. If persistent, inspect the structured stderr error envelope and re-run with the relevant `--help`, or contact HeyGen support. |
| `2` | usage | You passed a bad flag. Run `--help` on the command, fix the args, retry. |
| `3` | auth / not permitted | On a 401 (not authenticated): re-auth with `heygen auth login` or set `HEYGEN_API_KEY`, then verify with `heygen auth status`. On a 403 (authenticated but not permitted): re-authenticating will not help; check the plan, permissions or workspace (see `.error.hint`). |
| `4` | timeout under `--wait` | Operation still running server-side. stdout contains the last successfully-polled resource (or may be empty if nothing completed yet); a video resource identifies itself as `.data.id`. Prefer the timeout error's `.error.hint` on stderr, which gives the exact resume command (e.g. `heygen video-agent get <id>` or `heygen video get <id>`). Do NOT re-submit. |

Common API-error hints (surfaced in stderr envelope `{error:{code,message,hint}}`):

- `402` / insufficient credits → tell the user their HeyGen plan is out of credits.
- `403` / forbidden (exit `3`) → the caller is authenticated but not permitted: e.g. the resource is not owned by the caller (wrong `group_id`, private avatar), or the plan doesn't allow it. Don't re-auth.
- `404` / not found → ID is stale. Re-fetch via `heygen avatar list`, `heygen video-agent get`, etc.

---

## Polling Cadence

When `--wait` isn't an option (e.g., you want to return control to the user between polls), use a back-off schedule rather than a fixed interval:

| Age of job | Poll interval |
|------------|---------------|
| 0–2 min | every 10s |
| 2–5 min | every 30s |
| 5–10 min | every 60s |
| > 10 min | surface "taking longer than usual" once, keep polling at 60s, give up at 15 min |

If a job is stuck at the same status for >5 min, that's a signal to surface a status update or check the dashboard.

**Prefer `--wait`** on creation commands. It handles the polling internally and returns the final resource, or exits `4` on timeout with the exact resume command in the error's `.error.hint`.

---

## Direct Video vs Video Agent — Which Endpoint?

Two ways to generate a video. Different pricing (check HeyGen's pricing page), different trade-offs.

| | **Direct Video** | **Video Agent** |
|---|-------------------|-----------------|
| Command / Tool | `heygen video create` / `create_video_from_avatar` | `heygen video-agent create` / `create_video_agent` |
| Input | Script or audio + avatar + voice (run `heygen video create --request-schema` for the full shape) | Prompt + optional avatar/voice/style |
| Control | You author the script and every setting | Video Agent plans scenes, pacing, motion |
| When to use | Deterministic multi-scene videos, tight control, bulk generation | Creative intros, messages, "make a video about X" requests |

The default in this skill is **Video Agent** — it's what `heygen-video` is built around. Drop to Direct Video only for batch or highly scripted workflows where Agent's autonomy is overhead.

Don't quote per-second rates from memory; `POST /v3/pricing/estimate` does not price `POST /v3/videos`, so point the user to the pricing page. Engine fields, motion controls and the Fast tier → [heygen-models.md](heygen-models.md).
