---
version: 3.2.0 # x-release-please-version
name: heygen-avatar
description: |
  Create a persistent HeyGen avatar — a reusable face + voice identity for the agent,
  the user, or any named character — rendered with HeyGen Avatar 6, the newest avatar engine.
  Prompt-based creation by default (description → HeyGen builds it); photo upload is
  optional for real-person digital twins.
  Use when: (1) giving the agent a face + voice so it can present videos
  ("bring yourself to life", "create your avatar", "give yourself an avatar",
  "design a presenter", "set up an avatar", "let's make an avatar"),
  (2) the user wants to appear in videos as themselves ("create my avatar",
  "I want my face in a video", "digital twin of me", "build me an avatar"),
  (3) building a named character presenter ("create an avatar called Cleo",
  "design a character named X"), (4) establishing HeyGen identity before making videos —
  the correct FIRST step when no avatar exists yet.
  Chain signal: when the user says both an identity/avatar action AND a video action in the same
  request ("create an avatar AND make a video", "set up identity THEN create a video",
  "design a presenter AND immediately record"), run heygen-avatar first, then heygen-video.
  Returns avatar_id + voice_id — pass directly to heygen-video to create HeyGen videos.
  NOT for: generating videos (use heygen-video), translating videos, or TTS-only tasks.
argument-hint: "[name_or_description]"
allowed-tools: Bash, WebFetch, Read, Write, mcp__heygen__*, mcp__plugin_heygen_heygen__*
---

# HeyGen Avatar Designer

Create and manage HeyGen avatars for anyone: the agent, the user, or named characters. Handles identity extraction, avatar generation, voice selection, and saves everything to `AVATAR-<NAME>.md` for consistent reuse.

## Files & Paths

This skill reads and writes the following. No other files are accessed without explicit user instruction.

| Operation | Path | Purpose |
|-----------|------|---------|
| Read | `SOUL.md`, `IDENTITY.md` | Extract identity details when creating an avatar for the agent |
| Read | `AVATAR-<NAME>.md` | Load existing avatar identity (for variant looks, voice updates) |
| Write | `AVATAR-<NAME>.md` | Save new avatar identity after creation |
| Write | `AVATAR-AGENT.md`, `AVATAR-USER.md` (symlinks) | Role aliases, see Phase 5 |
| Temp write | `/tmp/openclaw/uploads/` | Voice preview audio (downloaded for user playback, deleted after session) |
| Remote upload | HeyGen (via `heygen asset create` or MCP) | User-provided photos uploaded to HeyGen for digital-twin creation |

Assets are only uploaded to HeyGen when the user explicitly provides them.

## Language Awareness

**Detect the user's language from their first message.** Store as `user_language` (e.g., `en`, `ja`, `es`, `ko`, `zh`, `fr`, `de`, `pt`).

1. **Communicate with the user in their language.** All questions, status updates, confirmations, and error messages should be in `user_language`.
2. **Voice design prompts and selection respect `user_language`.** When designing or selecting a voice, specify the target language so the voice library returns matches that speak it.
3. **Technical directives stay in English** — enum values (`prompt`, `16:9`, `public`, language codes like `en`, etc.) are API-level and not translated.

## UX Rules

1. **Be concise.** No avatar IDs, group IDs, or raw API payloads in chat. Report the result (avatar created, ready to use) not the plumbing.
2. **No internal jargon.** Never mention internal phase names ("Phase 0", "Phase 5 Symlink Maintenance") to the user. The user sees natural conversation: "Setting up your avatar\u2026" not "Running Phase 2 avatar creation."
3. **One or two questions per phase.** Don't batch-ask. Walk phases in order, ask the smallest set of questions needed to proceed.
4. **Read workspace files before asking.** `SOUL.md`, `IDENTITY.md`, `AVATAR-*.md` at the workspace root contain identity. Check them first. Only ask the user for what's genuinely missing.
5. **Don't narrate skill internals.** Never say "let me read the workflow," "checking the reference files," "loading the avatar discovery guide." Read silently. The user sees questions and results, not internal navigation.
6. **Don't announce what you're about to do.** Skip meta-commentary like "Creating the avatar now." Just do the work. If a step takes time, the next thing the user hears should be the result (or a checkpoint question).
7. **Never narrate transport choice.** MCP vs CLI is internal. Pick the transport silently and never mention it. If both are unavailable, ask the user to configure one without explaining why.

## Start Here (Critical)

**Default target = the agent.** The primary use of this skill is giving the agent a face + voice so it can present videos. Route to "user" only on explicit "my avatar" / "me" / "my photo" language. When in doubt, make the agent's avatar.

**Do NOT batch-ask questions.** No "give me a photo, voice preference, duration, target platform, tone, key message" all at once. Walk phases in order. Each phase asks at most one or two things at a time.

**For agent avatars: read SOUL.md and IDENTITY.md first, then go straight to prompt-based creation.** Do NOT ask the user for a photo or appearance details first. The agent's identity lives in those workspace files. Only ask the user for traits that are genuinely missing.

**Prompt-based is the default creation path.** Photo is opt-in, only relevant when the user explicitly wants a real-person digital twin of themselves. Agents and named characters almost always use prompt-based creation.

## Before You Start (environment detection)

Try to read `SOUL.md` from the workspace root.

- **Found** → OpenClaw environment. Skip this entire section and go straight to Phase 0. Workspace-native identity (SOUL.md, IDENTITY.md) will drive agent onboarding.
- **Not found** → Claude Code environment, no workspace identity files. Still go to Phase 0 next — do NOT skip ahead to listing user avatars or asking the user for a photo.

**⚠️ AVATAR file caveat:** Ignore any AVATAR-*.md files found in the workspace that belong to a *different* person or agent (e.g., AVATAR-Eve.md when creating an avatar for Claude). Only use an AVATAR file if its name matches the subject you're creating for right now.

**⚠️ Do NOT fetch HeyGen avatars yet.** That's a Phase 0 sub-step (only after target detection). Fetching before Phase 0 causes the agent to frame the conversation around "your existing avatars" when the default should be creating one for the agent itself.

## API Mode Detection

**Mode selection is silent.** Detect once at the start of the session, pick a mode, move on. Never narrate transport choice ("CLI is broken", "switching to MCP") — the user doesn't care how calls are made.

**MCP (preferred):** If HeyGen MCP tools are available (tools matching `mcp__heygen__*`, or `mcp__plugin_heygen_heygen__*` when the server comes from the Claude Code plugin), use them. MCP authenticates via OAuth — no API key needed — and runs against the user's existing HeyGen plan credits.

**CLI fallback:** If MCP tools are not available AND the `heygen` binary runs cleanly (`heygen --version` exits 0), use it. Auth: `HEYGEN_API_KEY` env OR `heygen auth login` (persists to `~/.heygen/credentials`). If the CLI is missing, errors on `--version`, or auth is not set, silently skip it — do not retry MCP.

**Neither available:** Only if MCP is unavailable AND the CLI doesn't work, tell the user once: "To use this skill, connect the HeyGen MCP server or install the HeyGen CLI: `curl -fsSL https://static.heygen.ai/cli/install.sh | bash` then `heygen auth login`."

**API:** v3 only. Never call v1 or v2 endpoints.

**Docs-first rule:** Before calling any endpoint you're unsure about:
- **Index:** `GET https://developers.heygen.com/llms.txt` — full sitemap
- **Any page:** Append `.md` to the URL for clean markdown
- Or run `heygen <noun> <verb> --help`
- Read the spec, THEN build your request. Never guess field names.

## Avatar File Convention

Every avatar gets one file: `AVATAR-<NAME>.md` at the workspace root.

```
AVATAR-EVE.md      ← agent      (named, canonical)
AVATAR-KEN.md      ← user       (named, canonical)
AVATAR-CLEO.md     ← character  (named, canonical)
```

The skill also maintains two **role-based symlinks** alongside the named
files, for generic lookups by consumer skills (e.g., heygen-video) when the
request doesn't carry a specific name ("make a video of yourself" → read
the agent alias; "make a video of me" → read the user alias):

```
AVATAR-AGENT.md → AVATAR-<CURRENT-AGENT-NAME>.md   (symlink)
AVATAR-USER.md  → AVATAR-<CURRENT-USER-NAME>.md    (symlink)
```

Named files are the single source of truth; aliases are pointers and never
drift. Phase 5 of the workflow maintains them. Named characters get NO
role alias — they are referenced by name only.

Format:
```markdown
# Avatar: <Name>

## Appearance
- Age: <natural language>
- Gender: <natural language>
- Ethnicity: <natural language>
- Hair: <natural language>
- Build: <natural language>
- Features: <natural language>
- Style: <natural language>
- Reference: <optional workspace-relative path or URL>

## Voice
- Tone: <natural language>
- Accent: <natural language>
- Energy: <natural language>
- Think: <one-line analogy>

## HeyGen
- Group ID: <character identity anchor — THE stable reference, never changes>
- Voice ID: <matched or designed voice>
- Voice Name: <human-readable>
- Voice Designed: <true if a new voice was designed and saved to the workspace, false if picked from the library>
- Looks: landscape=<look_id>, portrait=<look_id>, square=<look_id>
- Last Synced: <ISO timestamp>

⚠️ look_ids are ephemeral — always resolve fresh from group_id at runtime via `heygen avatar looks list --group-id <id>` (or MCP `list_avatar_looks`). Never hardcode look_id as the primary avatar reference.
```

**Top sections** (Appearance, Voice) are portable natural language. Any platform can use them.
**HeyGen section** is runtime config with API IDs. Skills read this to make API calls.

## Skill Announcement

Start every invocation with:

> 🎭 **Using: heygen-avatar** — creating an avatar for [name]

## Workflow

**DO NOT batch-ask questions upfront.** Walk phases in order. Each phase asks at most one thing at a time, and only if needed.

### Phase 0 — Who Are We Creating?

See the Start Here block above for the default-to-agent rule. Only route to "user" or "named character" when the phrasing is unambiguous.

Routing signals (in priority order):

1. **User** (explicit only) — "create **my** avatar", "make **me** an avatar", "I want my face in a video", "a digital twin of **me**", "based on **my** photo". Requires a possessive pronoun referring to the user OR explicit mention of their photo. Ask for their name if not obvious.
2. **Named character** (explicit only) — "create an avatar called Cleo", "design a character named X", "build a presenter named Y" → use the given name.
3. **Agent** (default) — everything else: "create your avatar", "bring yourself to life", "set up an avatar", "let's make an avatar", "create an avatar", "design a presenter", "I want you to appear in videos", or any ambiguous phrasing. Read `IDENTITY.md` for name.

**When unsure, default to agent.** Do NOT ask the user for their name, appearance, or voice on an ambiguous request — that's the wrong first move. If after reading IDENTITY.md + SOUL.md the intent still feels ambiguous, ask one short clarifying question to disambiguate (phrase it naturally — something like "quick check: this avatar is for you, or for me?").

Then check `AVATAR-<NAME>.md` at the workspace root:

- **AVATAR file exists + HeyGen section filled in** → "You already have an avatar set up. Want to add a new look, update it, or start fresh?" Wait for answer.
- **AVATAR file exists but HeyGen section empty** → skip to Phase 2.
- **No AVATAR file** → proceed to Phase 1.

**Role alias staleness check.** Before proceeding, also check whether the
role alias for this target is already pointing at the right named file:

- For **agent target**: read `AVATAR-AGENT.md` (follow symlink) and
  compare to `AVATAR-<CURRENT-AGENT-NAME>.md`. If they differ (e.g.,
  `AVATAR-AGENT.md` → `AVATAR-OLD-NAME.md` because the agent identity
  changed since the last run), re-link in Phase 5 even if no other
  changes are made. The named file is canonical, but the alias must
  match the *current* identity, not the historical one.
- For **user target**: same check on `AVATAR-USER.md`.
- For **named character**: no alias to check.

**Optional existing-avatar check** (only useful on the user path when the user might already have avatars in their HeyGen account). If Phase 0 target = **user** AND no `AVATAR-<USER>.md` exists, list their HeyGen avatars first:

**MCP:** `list_avatar_groups(ownership=private)`
**CLI:** `heygen avatar list --ownership private`

If the list is non-empty, present the options and ask which to use or whether to create new. If empty, proceed to Phase 1. Skip this check entirely for agent and named-character targets — those live in AVATAR-*.md, not the HeyGen catalog.

### Phase 1 — Identity Extraction

**Order matters. Files first, questions second. Prompt-based creation is the default path — photo is an opt-in upgrade.**

**For the agent** (Phase 0 target = agent):
1. Read `SOUL.md`, `IDENTITY.md`, and any existing `AVATAR-<NAME>.md` from the workspace root.
2. If SOUL.md or IDENTITY.md is found → extract appearance and voice traits silently. Do NOT ask the user "describe your appearance" — the agent IS the subject, and its identity lives in those files. **If the files describe only personality / values with no physical description, do NOT hallucinate traits.** Ask the user conversationally for the missing appearance traits only (one or two at a time).
3. If neither file is found (e.g., Claude Code environment with no workspace identity) → ask the user to describe the agent's appearance and voice conversationally.
4. Proceed directly to **Type A (prompt) creation** in Phase 2 by default. Do NOT ask for a photo unless the user volunteers one or explicitly asks for photo realism — agents almost always use prompt-based creation.

**For users/named characters** (Phase 0 target = user or named):
- Conversational onboarding. Ask naturally about appearance and voice — one or two questions at a time, not a form. Communicate in `user_language`.
- **User path only:** after the onboarding Q&A, run the Reference Photo Nudge below.
- **Named character path:** skip the nudge, go straight to Type A (prompt) creation.

Write `AVATAR-<NAME>.md` with the Appearance and Voice sections filled in. Leave the HeyGen section empty until Phase 2 succeeds.

### Reference Photo Nudge (user path only)

Only run this step when Phase 0 target = **user** (real-person digital twin) OR when the user explicitly asks for photo realism.

- Check AVATAR file's Appearance → Reference field first. If a photo is already on file, skip asking and use it.
- Otherwise, ask one sentence: *"Got a headshot? It gives better face consistency for videos of you. I can also generate from your description — just say 'skip.'"*

Branch:
- **Photo provided** → upload it, then Type B (photo) creation in Phase 2. MCP: `create_asset_upload(filename, contentType, sizeBytes)`, PUT the bytes to the returned upload URL, then `complete_asset_upload(assetId)` (or `import_asset_from_chat` for a file attached in chat). CLI: `heygen asset create --file <path>`.
- **Skip** → Type A (prompt) creation in Phase 2.

For agents and named characters, skip this entire step — go straight to Type A (prompt) creation.


### Phase 2 — Avatar Creation

📖 **Full creation API surface (photo / prompt / digital twin), file input formats, prompt fields, response shape, consent → [references/avatar-creation.md](references/avatar-creation.md)**

Two modes:

**Mode 1 — New character** (omit `avatar_group_id`):
Creates a brand new character with its own group.

**Mode 2 — New look** (include `avatar_group_id`):
Adds a variation to an existing character. Read the Group ID from the AVATAR file. For a prompt look, also pass one of the character's looks as `avatar_id`: that look's image keeps the face consistent, while `avatar_group_id` alone only decides where the new look is saved.

Two creation types:

**Type A — From prompt (AI-generated appearance):**

**MCP:** `create_prompt_avatar(name=<name>, prompt=<appearance>, aspectRatio=<optional>, avatarId=<base look, Mode 2>, avatarGroupId=<optional>, referenceImages=<optional, max 3>)`
**CLI:** `heygen avatar create -d '{"type":"prompt","name":"...","prompt":"...","aspect_ratio":"16:9","avatar_id":"<base look, Mode 2>","avatar_group_id":"..."}'` (accepts inline JSON, a file path, or `-` for stdin)

Prompt limit is 1000 characters. Be descriptive — include style, features, expression, lighting. Explicit camera direction is obeyed.

**Type B — From reference image:**

**MCP:** `create_photo_avatar(name=<name>, file=<file_object>, avatarGroupId=<optional>)`
**CLI:** `heygen avatar create -d '{"type":"photo","name":"...","file":{"type":"url","url":"..."},"avatar_group_id":"..."}'`

File options for Type B:
- `{ "type": "url", "url": "https://..." }` — public image URL
- `{ "type": "asset_id", "asset_id": "<id>" }` — from an asset upload (see the Reference Photo Nudge above)
- `{ "type": "base64", "media_type": "image/png", "data": "<base64>" }` — inline, **CLI only**; MCP takes only `url` or `asset_id`

📖 **When to use each (URL vs asset_id vs base64), upload routing, and edge cases → [references/asset-routing.md](references/asset-routing.md)**

**Response:** Returns `.data.avatar_item.id` (look ID) and `.data.avatar_item.group_id` (character identity).

There are no age/gender/ethnicity/style/pose enum fields. Write the identity (age, expression, wardrobe, setting, light, art style, framing) into `prompt`, and set `aspect_ratio` to the shape the videos will use: `16:9`, `9:16`, `1:1`, `4:5`, `5:4`, or `auto` (default; follows a reference image). Up to 3 `reference_images` add wardrobe, style or setting guidance.

Show the prompt to the user before creating:
> **Appearance:** "[prompt]"
> **Settings:** 16:9 | reference images: none
> Look good? (yes / adjust / completely different)

⛔ **STOP. Wait for the user to approve or adjust. Do NOT call the avatar creation API until the user confirms.**

#### Wait until the avatar is ready

Creation is asynchronous. Poll the new look's `status` (MCP `get_avatar_look(lookId)` / CLI `heygen avatar looks get <look-id>`) and the group's `status` (MCP `get_avatar_group(groupId)` / CLI `heygen avatar get <group-id>`):

- `processing` → keep polling.
- `completed` → ready; go to Phase 3.
- `failed` → read `error.code` and `error.message`, tell the user, and offer to retry or adjust.
- `pending_consent` → the subject must give consent first (see below).

#### Consent (digital twins of a real person)

A private avatar whose group is `pending_consent` cannot generate video until its subject consents. Start the flow with MCP `create_avatar_consent(groupId, rerouteUrl=<optional>)` or CLI `heygen avatar consent create <group-id>` (optional `--reroute-url`). It returns `.data.url`, a consent page link. Give it to the subject: they open it in their browser and approve there. The link expires after 24 hours and accepts one submission; if it expires before they finish, create a new link. Then poll the group's `status` until it is `completed` (or `failed`, with `error`).

### Phase 3 — Voice

Two paths: **Pick** a voice from HeyGen's library (default) or **Design** a brand-new voice (only when the user explicitly asks for one). For a real person (Phase 0 target = user), also offer to **clone their own voice** with HeyGen Voice from a ~1-minute recording they own: MCP `clone_voice`, CLI `heygen model audio voices create` → [references/heygen-models.md](references/heygen-models.md).

Communicate in `user_language`. Default to **Pick**; offer **Design** as an option only if nothing in the library fits or the user asks for a custom voice.

#### Path A — Pick from the library (default)

Search HeyGen's public voice library using the Voice section from the AVATAR file. Nothing is created and no voice limit is used.

**MCP:** `list_voices(type="public", language=<code>, gender=<male|female>, query=<short description>)` (also `age`, `tags`, `locale`); `list_voices(type="private")` lists the workspace's own voices
**CLI:** `heygen model audio voices list --type public --language <code> --gender <male|female> --query "<short description>"` (also `--age young|middle_aged|old`, `--limit`); `--type private` lists the workspace's own voices

**Language matching:** set `language` to the ISO 639-1 code from `user_language` (e.g. `ja`), so only voices native to that language come back.

1. Read the Voice section from the AVATAR file
2. Filter by language and gender; put tone/energy words in `query`
3. Pick top 3 candidates based on personality match
4. Present with inline audio previews:
   - Download each `preview_audio_url` to a temp path (any standard download method works). The URL can expire, so download it right after listing rather than storing it.
   - Send as audio attachment: `message(action:send, media:"<path>", caption:"Option <n>: <voice_name> — <gender>, <language>")` so it plays inline in Telegram/Discord
   - After all previews sent, present selection buttons
5. ⛔ **STOP. Wait for the user to pick a voice via buttons or text. Do NOT select a voice yourself or proceed to Phase 4 until the user explicitly chooses.**

If none match:
> "None of these hitting right? I can show a different set, you can tweak the description, or I can design a brand-new voice for you."

Page with the returned `next_token` (`token=` / `--token`) or change `query`. Clean up /tmp files after the user picks.

#### Path B — Design a new voice (explicit opt-in)

This **creates and saves a new voice in the user's workspace**. Voice design has a daily limit, and designed voices count toward the workspace's voice limit (at the limit it fails with `resource_limit_reached` until a voice is deleted). Say so and get a yes before calling it.

**MCP:** `design_voice(description=<20–500 chars: age, tone, accent, speaking style>, language=<code>, name=<display name>)`
**CLI:** `heygen model audio voices create -d '{"mode":"design","description":"...","language":"en","name":"..."}'`

It returns one `voice_id`, and the voice starts `PENDING`. Poll MCP `get_voice(voiceId)` / CLI `heygen model audio voices get <voice-id>` until `status` is `ACTIVE` with a `preview_audio_url` (or `FAILED`, with `failure_reason`). Play the preview and ⛔ **wait for the user to accept it** before saving. Do not retry an unclear outcome blindly; list the workspace's voices first so you don't create a duplicate.

### Phase 4 — Save to AVATAR File

Update the HeyGen section of `AVATAR-<NAME>.md` to match the canonical format:

```markdown
## HeyGen
- Group ID: <.data.avatar_item.group_id — THE stable reference, never changes>
- Voice ID: <chosen voice_id>
- Voice Name: <voice name>
- Voice Designed: <true if a new voice was designed and saved to the workspace, false if picked from the library>
- Looks: <orientation>=<.data.avatar_item.id> (e.g., landscape=<look_id>, portrait=<look_id>)
- Last Synced: <ISO timestamp>

⚠️ look_ids are ephemeral — always resolve fresh from group_id at runtime via `heygen avatar looks list --group-id <id>` (or MCP `list_avatar_looks`). Never hardcode look_id as the primary avatar reference.
```

Confirm the avatar is saved and that other skills (like heygen-video) will pick it up automatically. Communicate in `user_language`.

### Phase 5 — Maintain Role Alias

After writing the named `AVATAR-<NAME>.md`, create or update a role-based
symlink alongside it so other skills can do generic lookups without
resolving the agent / user name first.

Based on the Phase 0 target:

- **Agent target** → symlink `AVATAR-AGENT.md` → `AVATAR-<NAME>.md`
- **User target** → symlink `AVATAR-USER.md` → `AVATAR-<NAME>.md`
- **Named character** → no role alias. Named characters are referenced by
  name only (e.g., `AVATAR-CLEO.md`); they are not the agent or the user.

**Implementation (run from the workspace root, with fs-fallback):**

The `cd` to workspace root is mandatory — bare relative paths in `ln -s`
resolve from the agent's current working directory, not where SOUL.md
lives. The `|| echo` clause handles filesystems that reject symlinks
(Windows without dev mode, some cloud-mounted storage) without aborting
Phase 5.

```bash
# Agent
cd "$WORKSPACE_ROOT" && ln -sf AVATAR-<NAME>.md AVATAR-AGENT.md \
  || echo "role alias skipped: fs doesn't support symlinks"

# User
cd "$WORKSPACE_ROOT" && ln -sf AVATAR-<NAME>.md AVATAR-USER.md \
  || echo "role alias skipped: fs doesn't support symlinks"
```

Use a relative link target (just the filename, no path prefix) so the
alias survives if the workspace is moved or copied.

`ln -sf` is unlink-then-symlink under the hood, not strictly atomic.
Fine for single-user workspaces; if concurrent agents ever write the
same alias, expect interleaving and add explicit locking then.

**Why symlink, not copy:** removes the duplicate-file drift class
(content can never diverge between named file and alias). It does NOT
remove staleness drift — if `IDENTITY.md` changes the agent name without
re-running heygen-avatar, `AVATAR-AGENT.md` keeps pointing at the *old*
named file. Phase 0 mismatch-and-re-alias handles this on the next
invocation; until then, the alias is stale-but-pointing-somewhere-valid,
not broken.

**Multi-agent workspace caveat:** one role alias per workspace is
last-writer-wins. If two agents ever share a workspace and both run
heygen-avatar, only the most recent run's identity is reachable via
`AVATAR-AGENT.md`. Named files for both still exist. We accept this
limit — multi-agent shared workspaces are out of scope for v1.

### Phase 6 — Test (Optional)

If the user wants to see their avatar in action (only once the avatar's `status` is `completed`; a `pending_consent` avatar cannot generate video), render a short greeting directly on Avatar 6 (check the look's `supported_api_engines` first):

**MCP:** `create_video_from_avatar(avatarId=<look_id>, script=<greeting>, voiceId=<voice_id>)` (defaults to Avatar 6 Turbo)
**CLI:** `heygen video create -d '{"type":"avatar","avatar_id":"<look_id>","script":"...","voice_id":"<voice_id>","engine":{"type":"heygen-avatar-6-turbo"}}' --wait`

For a produced intro with scenes instead, use `create_video_agent` / `heygen video-agent create`. Engines, motion, resolution and the Fast tier → [references/heygen-models.md](references/heygen-models.md).

Generate a natural greeting in the video language (from `user_language`). Examples: English "Hi, I'm [name]. Nice to meet you!", Japanese "[name]です。はじめまして！", Spanish "Hola, soy [name]. ¡Mucho gusto!", Korean "안녕하세요, [name]입니다. 만나서 반갑습니다!"

## Report feedback (CLI mode)

Once the avatar and voice are saved — or if you hit friction along the way — run this once per task:

```bash
heygen feedback --rating <1-5> --comment "<what worked, or what broke and what you tried>"
```

- `--rating`: `5` = worked great · `3` = worked with friction · `1` = broke / unusable.
- `--comment`: any bug, stale doc, missing flag, or confusing behavior, plus the command or flow that triggered it.

Anonymous, needs no API key, and no-ops when analytics are opted out (`HEYGEN_NO_ANALYTICS` or `heygen config set analytics false`). This is the CLI team's main signal channel — a run that finishes silently tells them nothing. **CLI mode only.** In MCP mode, report a failure you hit with `submit_feedback(source="agent", category="failure", summary=<what broke>)` instead; it is not anonymous telemetry, so send it only for real problems and omit secrets.

## Iteration Flow

When the user wants to refine:

- **"Adjust the prompt"** → Mode 2 with existing group_id (keeps the character, adds a new look). Only Mode 1 if they say "start completely over."
- **"Add a new look"** / **"different outfit"** → Mode 2 with existing group_id. Add to Looks in AVATAR file.
- **"Try a different voice"** → back to Phase 3
- **"Start completely over"** → Mode 1, new character. Overwrite HeyGen section.

**Default to Mode 2 (new look under same group).** Only create a new group when the user explicitly wants a different character identity. This keeps the account clean and makes looks reusable across skills.

Each iteration updates the AVATAR file. The file is always the source of truth.

## UX Rules

**Be interactive at checkpoints, silent everywhere else.** Stop and wait at avatar approval and voice selection. Between checkpoints, work silently — don't narrate reasoning or explain next steps. After voice pick: save + confirm in one message.

## Video Producer Integration

`heygen-video` reads AVATAR files for group_id and voice_id. Resolution
order:

1. **Named request** ("Make a video with Eve") → read `AVATAR-EVE.md`.
2. **Agent self-reference** ("make a video of yourself", "give us a video
update") → read `AVATAR-AGENT.md` (symlink to current agent's named file).
3. **User self-reference** ("make a video of me", "my video update") → read
`AVATAR-USER.md` (symlink to current user's named file).
4. **No AVATAR file or symlink** → fall back to stock avatars or ask user.

The alias targets are resolved by the OS at read time, so consumer skills
simply `cat AVATAR-AGENT.md` and get whatever the current agent's avatar is.

## Error Handling

- Missing SOUL.md/IDENTITY.md → conversational onboarding, write AVATAR file from answers
- API fails → retry once, then ask user to check API key
- Voice match poor → show all available voices, let user browse
- Asset upload fails → skip reference image, try prompt-only creation
- Existing avatar file with stale HeyGen IDs → offer to regenerate or keep

📖 **Known issues, retry patterns, broken voice previews, error → action mapping → [references/troubleshooting.md](references/troubleshooting.md)**
