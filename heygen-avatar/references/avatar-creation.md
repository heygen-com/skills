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

**MCP:** `create_photo_avatar(name=<name>, file=<file_object>, avatar_group_id=<optional>)`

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

**MCP:** `create_digital_twin(name=<name>, file=<file_object>, avatar_group_id=<optional>)`

**CLI:**
```bash
heygen avatar create -d '{
  "type": "digital_twin",
  "name": "My Video Avatar",
  "file": {"type": "asset_id", "asset_id": "<uploaded_asset_id>"},
  "avatar_group_id": "<optional>"
}'
```

---

## File Input Formats

`file` accepts three forms:

```jsonc
// Public URL (no auth, no paywall)
{ "type": "url", "url": "https://example.com/headshot.jpg" }

// Pre-uploaded asset (from `heygen asset create --file <path>`)
{ "type": "asset_id", "asset_id": "<id>" }

// Inline base64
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
  video time via `list_avatar_looks(group_id=<id>)` rather than caching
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

Set the shape with `aspect_ratio`, not an orientation enum.

---

## Rendering the New Look

Poll `get_avatar_look(look_id=<id>)` / `heygen avatar looks get <look_id>`
until `status` leaves `processing`. A completed look returns
`preview_image_url` and `supported_api_engines`. Render with Avatar 6
(`heygen-avatar-6` or `heygen-avatar-6-turbo`) when that list includes it;
a request for an unlisted engine is refused (with `404` when the workspace
doesn't have Avatar 6 access yet). See
[`references/heygen-models.md`](heygen-models.md) for engines, motion
controls, resolution, and the Fast tier.

To place a real person's face in new outfits or settings from their photos,
HeyGen Image (`create_look_remix`) keeps the identity; turn a result into a
look with `create_photo_avatar` in the same `avatar_group_id`.

---

## Voice Selection (during avatar setup)

After the avatar look is created, pair it with a voice. Two paths:

### Path A — Voice Design (preferred)

Find matching voices via semantic search using the Voice section from
the AVATAR file. This searches HeyGen's full voice library. No new
voices are generated and no quota is consumed.

**Language matching:** The voice design prompt should specify the target
language from `user_language`. Example for Japanese: `"A calm, warm
female voice. Professional but approachable. Japanese speaker."` This
ensures semantic search returns voices in the correct language.

### Path B — Voice Browse (fallback)

For manual catalog browsing:

**MCP:** `list_voices(type=private)` then `list_voices(type=public, language=<lang>, gender=<gender>)`

**CLI:**
```bash
heygen voice list --type private --limit 20
heygen voice list --type public --engine starfish --language en --gender female --limit 20
```

**ALWAYS show a playable voice preview.** Each voice response includes
`preview_audio_url` — share it before committing.

**Handling missing/broken previews:** Some voices return bare `s3://`
paths or `null`. When this happens: note "(no preview available)" and
offer to generate a short TTS sample via `create_speech` (MCP) or
`heygen voice speech create --text "<sample>" --voice-id <id>
--input-type text --language en --locale en-US` (CLI).

### Path C — Clone the user's own voice (real-person avatars)

For a digital twin of the user, HeyGen Voice can clone their voice from one
recording of about a minute: MCP `clone_voice(name=<name>, audio=[{"type":
"asset_id", "asset_id": "<id>"}])`, then `get_voice` until `ACTIVE`; CLI
`heygen voice clone create --voice-name <name> -d '{"audio": {"type":
"asset_id", "asset_id": "<id>"}}'`. Only clone a voice the user
owns or has permission to use. Details →
[`references/heygen-models.md`](heygen-models.md).
