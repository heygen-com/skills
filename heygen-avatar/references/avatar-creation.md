# Avatar Creation API Surface

This guide expands `heygen-avatar` Phase 2 (avatar creation) and Phase 3
(voice selection) with the full API surface, field mappings, and file
input formats. The SKILL.md gives the high-level workflow; this file is
the reference when you need exact arguments, edge cases, or alternative
creation paths.

For *avatar discovery* (finding an existing avatar at video time), see
[`heygen-video/references/avatar-discovery.md`](https://github.com/heygen-com/skills/blob/master/heygen-video/references/avatar-discovery.md).

---

## Avatar Creation: Three Types

`heygen-avatar` Phase 2 supports three creation types. Pick based on what
the user provides:

| User input | Type | API |
|---|---|---|
| A photo of a real person | `photo` | `create_photo_avatar` |
| A description of an appearance | `prompt` | `create_prompt_avatar` |
| A short video recording of a real person | `digital_twin` | `create_digital_twin` |

All three accept an optional `avatar_group_id`:
- **Omit it** to create a new character (new group).
- **Include it** to add a new look (variation) to an existing character.

Always use Mode 2 (with `avatar_group_id`) when the avatar already exists
and you're creating a variant (different outfit, orientation fix, bg
change). For prompt looks, pass an existing look as `avatar_id` too, so the
face stays consistent. Only use Mode 1 (new character) for genuinely new
identities.

### Photo avatar (from user's photo)

**MCP:** `create_photo_avatar(name=<name>, file=<file_object>, avatarGroupId=<optional>)`

**CLI:**
```bash
heygen avatar create -d '{
  "type": "photo",
  "name": "My Avatar",
  "file": {"type": "url", "url": "https://example.com/headshot.jpg"},
  "avatar_group_id": "<optional>"
}'
```

Photo requirements:
- JPEG or PNG
- Min 512x512
- Clear front-facing face
- Good lighting

### AI-generated avatar (from text prompt)

**MCP:** `create_prompt_avatar(name=<name>, prompt=<appearance>, aspectRatio=<optional>, avatarId=<optional>, avatarGroupId=<optional>, referenceImages=<optional>)`

**CLI:**
```bash
heygen avatar create -d '{
  "type": "prompt",
  "name": "Tech Presenter",
  "prompt": "Woman in her early 30s, confident smile, navy blazer, modern workspace, soft window light",
  "aspect_ratio": "16:9"
}'
```

| Field | Notes |
|---|---|
| `prompt` | Required. Up to 1000 characters. Be descriptive: age, expression, wardrobe, setting, light. |
| `reference_images` | Optional. Up to 3 images (`url`, `asset_id`, or `base64`) for wardrobe, style, or setting guidance. |
| `avatar_id` | Optional. An existing look whose image conditions the generation, so the person stays recognizable while the prompt changes the outfit or setting. Use it for every new look of an existing character. |
| `avatar_group_id` | Optional. Only decides where the result is saved; it no longer conditions the generation. With `avatar_id`, the look must belong to this group. |
| `aspect_ratio` | Optional. `16:9`, `9:16`, `1:1`, `4:5`, `5:4`, or `auto` (default; matches a reference image). |

| `avatar_id` | `avatar_group_id` | Visual reference | Saved to |
|---|---|---|---|
| absent | absent | the prompt alone | a new character |
| absent | set | the prompt alone | that character |
| set | absent | the referenced look's image | the referenced look's character |
| set | set | the referenced look's image | `avatar_group_id` (the look must belong to it) |

Prompt avatars are fully synthetic, so no consent step applies. An unknown
`avatar_id` returns `404` (`avatar_not_found`); one with no usable image, or
outside the given group, returns `400`.

### Video avatar / digital twin (from a short recording)

**MCP:** `create_digital_twin(name=<name>, file=<file_object>, avatarGroupId=<optional>)`

**CLI:**
```bash
heygen avatar create -d '{
  "type": "digital_twin",
  "name": "My Video Avatar",
  "file": {"type": "asset_id", "asset_id": "<uploaded_asset_id>"},
  "avatar_group_id": "<optional>"
}'
```

A digital twin must be consented to by its subject before it can generate
video. See Readiness and Consent below.

---

## File Input Formats

`file` accepts three forms on the CLI/API. MCP tools take only the first
two (`url` or `asset_id`):

```jsonc
// Public URL (no auth, no paywall)
{ "type": "url", "url": "https://example.com/headshot.jpg" }

// Pre-uploaded asset (CLI `heygen asset create --file <path>`; MCP
// `create_asset_upload` → PUT → `complete_asset_upload`)
{ "type": "asset_id", "asset_id": "<id>" }

// Inline base64 (CLI/API only)
{ "type": "base64", "data": "<base64>", "media_type": "image/png" }
```

For when each is appropriate, see
[`references/asset-routing.md`](asset-routing.md).

---

## Response Shape

All three types return:
```jsonc
{
  "data": {
    "avatar_item": {
      "id": "<look_id>",         // ephemeral — the specific look
      "group_id": "<group_id>"   // stable — the character identity
    },
    "avatar_group": { /* ... */ }
  }
}
```

- `id` is the **look_id** — what you pass downstream as `avatar_id` to
  `create_video_agent` for video generation.
- `group_id` is the **character identity** — stable across looks. Save
  this in the AVATAR-<NAME>.md file. Always resolve fresh look_ids at
  video time via `list_avatar_looks(groupId=<id>)` rather than caching
  a specific look_id.

---

## Identity Fields → Prompt

Prompt avatars have no age, gender, ethnicity, style, orientation or pose
enum fields. Write those attributes into `prompt` as plain description:
age, expression, wardrobe, setting, light, art style, and framing. Explicit
camera direction ("turned three-quarters toward camera left") is obeyed, and
texture words ("natural matte skin, visible pores, no retouching") pull
toward realism. Details you leave out get invented, including text on badges
and props, so check the generated image before writing a script around it.

Set the shape with `aspect_ratio`, not an orientation enum. Run
`heygen avatar create --request-schema` for the full request shape.

---

## Readiness and Consent

Creation is asynchronous. Each look and group carries a `status`:
`processing` | `pending_consent` | `failed` | `completed`, plus
`error: {code, message}` when it failed. Poll the look
(`get_avatar_look(lookId)` / `heygen avatar looks get <look-id>`) and the
group (`get_avatar_group(groupId)` / `heygen avatar get <group-id>`) until
`completed`, or stop on `failed` and report `error.message`.

A private avatar cannot generate video until its subject consents. When
the group is `pending_consent` (a digital twin of a real person), call
`create_avatar_consent(groupId, rerouteUrl=<optional>)` or
`heygen avatar consent create <group-id> [--reroute-url <url>]`. The
response's `.data.url` is a consent page: send it to the subject, who
opens it in a browser and approves there. The link expires after 24 hours
and accepts one submission; an expired link cannot be revived, so create a
new one. `rerouteUrl` / `--reroute-url` is where the subject is sent
afterwards (default: HeyGen's consent completion page). Then poll the
group until `completed`.

---

## Rendering the New Look

A completed look returns `preview_image_url` and `supported_api_engines`.
Render with Avatar 6 (`heygen-avatar-6` or `heygen-avatar-6-turbo`) when
that list includes it; a request for an unlisted engine is refused (with
`404` when the workspace doesn't have Avatar 6 access yet). See
[`references/heygen-models.md`](heygen-models.md) for engines, motion
controls, resolution, and the Fast tier.

To place a real person's face in new outfits or settings from their photos,
HeyGen Image (`create_look_remix`) keeps the identity; turn a result into a
look with `create_photo_avatar` in the same `avatar_group_id`.

---

## Voice Selection (during avatar setup)

After the avatar look is created, pair it with a voice. Two paths:

### Path A — Pick from the library (default)

Search HeyGen's public voice library using the Voice section from the
AVATAR file. Nothing is created and no voice limit is used.

**Language matching:** set `language` to the ISO 639-1 code from
`user_language` (e.g. `ja`); it matches voices whose native language it
is. Put tone and energy words in `query`, e.g. `"calm warm narrator"`.

**MCP:** `list_voices(type="public", language=<code>, gender=<male|female>, query=<text>)` (also `age`, `tags`, `locale`, `limit`, `token`); `list_voices(type="private")` for the workspace's own voices

**CLI:**
```bash
heygen model audio voices list --type private --limit 20
heygen model audio voices list --type public --language en --gender female --query "calm warm narrator" --limit 20
```

`--age` takes `young`, `middle_aged` or `old`. A public page returns at
most 50 voices; page with `--token <next_token>`.

### Path B — Design a new voice (explicit opt-in)

Only when the user asks for a custom voice or nothing in the library fits.
This **creates and saves a new voice in the workspace**: design has a daily
limit, and designed voices count toward the workspace's voice limit
(`resource_limit_reached` at the limit). Tell the user before doing it.

**MCP:** `design_voice(description=<20–500 chars>, language=<code>, name=<display name>)`

**CLI:**
```bash
heygen model audio voices create -d '{"mode":"design","description":"A calm, warm female voice. Professional but approachable.","language":"ja","name":"Calm Narrator"}'
```

It returns a `voice_id` that starts `PENDING`. Poll `get_voice(voiceId)` /
`heygen model audio voices get <voice-id>` until `status` is `ACTIVE`
(ready, with `preview_audio_url`) or `FAILED` (see `failure_reason`).

**ALWAYS show a playable voice preview.** Voices include
`preview_audio_url` — share it before committing. The URL can expire;
re-read the voice rather than storing it.

**Handling missing previews:** `preview_audio_url` is `null` until a voice
is `ACTIVE`, and can be absent when no clip exists. When an `ACTIVE` voice
has none: note "(no preview available)" and offer to generate a short TTS
sample via `create_speech(voiceId=<id>, text=<sample>)` (MCP) or
`heygen model audio tts create --text "<sample>" --voice-id <id>
--language en` (CLI; `--language` is an ISO 639-1 code, regional tags such
as `en-US` are rejected).

### Path C — Clone the user's own voice (real-person avatars)

For a digital twin of the user, HeyGen Voice can clone their voice from one
recording of about a minute: MCP `clone_voice(name=<name>, audio=[{"type":
"asset_id", "asset_id": "<id>"}])`; CLI `heygen model audio voices create -d
'{"mode": "instant", "name": "<name>", "audio": [{"type": "asset_id",
"asset_id": "<id>"}]}'`. Then poll `get_voice` / `heygen model audio voices
get <voice-id>` until `ACTIVE`. Only clone a voice the user owns or has
permission to use. Details → [`references/heygen-models.md`](heygen-models.md).
