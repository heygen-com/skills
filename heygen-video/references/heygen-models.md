# HeyGen Models: Avatar 6, Video, Image, Voice

HeyGen's own models, what each is for, and how to call them from MCP or the
CLI. Use this when a request is narrower than a Video Agent production: one
presenter reading a script, a short generated clip, a portrait in a new
scene, or a voice.

## Which one

| The user wants | Model | MCP | CLI |
|---|---|---|---|
| A presenter (avatar look or a photo) speaking an exact script or audio | **Avatar 6**: `heygen-avatar-6`, `heygen-avatar-6-turbo` | `create_video_from_avatar`, `create_video_from_image` (both default to Avatar 6 Turbo) | `heygen video create -d '{"type":"avatar", ... "engine":{"type":"heygen-avatar-6"}}'` |
| A short generated scene with its own sound, 5–30 s | **HeyGen Video 1**: `heygen-video-1` | `text_to_video`, `image_to_video`, `reference_to_video` | `heygen model videos create -d '{"model":"heygen-video-1","mode":"text_to_video", ...}'`, then `heygen model videos get <video_id>` |
| One person, same face, in a new outfit or setting | **HeyGen Image 1**: `heygen-image-1` | `create_look_remix`, then `get_look_remix` | `heygen model images create --model heygen-image-1 -d '{...}'`, then `heygen model images get <generation_id>` |
| Speech, a voice clone, or re-voicing a recording | **HeyGen Voice 1**: `heygen-voice-1`, `heygen-voice-1-turbo` | `create_speech`, `clone_voice`, `convert_speech`, `list_voices` | `heygen model audio tts create`, `heygen model audio voices create`, `heygen model audio sts create`, `heygen model audio voices list` |
| A produced video: several scenes, B-roll, motion graphics, over 30 s | Video Agent | `create_video_agent` | `heygen video-agent create` |

Video Agent stays the default for `heygen-video`. Reach for the models above
when the request is exactly that narrower thing.

`POST /v3/pricing/estimate` prices the `/v3/models/*` calls (HeyGen Video,
Image and Voice, and the Avatar 6 Model API), video translations, lipsyncs
and filler-word removals from their unchanged request body, without
charging. It does **not** price `POST /v3/videos`, so there is no estimate
for an Avatar 6 presenter render: don't quote one from memory.

---

## Avatar 6 (presenter videos)

Avatar 6 is HeyGen's newest avatar engine. It animates an avatar look or a
photo from a script and voice, or from audio, on `POST /v3/videos`.

| Engine | Use for |
|---|---|
| `heygen-avatar-6` | Highest quality. More credits. |
| `heygen-avatar-6-turbo` | Faster renders. The MCP default. |

**Check the look first.** `get_avatar_look(lookId=<id>)` (MCP) or
`heygen avatar looks get <look_id>` (CLI) returns `supported_api_engines`.
Request an engine only if it is listed there; otherwise the request is
refused (with `404` when the workspace doesn't have Avatar 6 access yet).
If neither Avatar 6 engine is listed, pick another look from the same
group or route the video through Video Agent.

**MCP:** leave `engine` unset for Avatar 6 Turbo. Pass
`engine={"type": "heygen-avatar-6"}` only when the user wants the higher
quality model.

```
create_video_from_avatar(
  avatarId=<look_id>, script=<exact script>, voiceId=<voice_id>,
  aspectRatio="16:9", resolution="1080p",
  motionPrompt="Calm, occasional open-hand gestures",
  motionExpressiveness="less",      # optional
  serviceTier="fast",               # optional, see below
)
```

**CLI:**
```bash
heygen video create -d '{
  "type": "avatar",
  "avatar_id": "<look_id>",
  "script": "<exact script>",
  "voice_id": "<voice_id>",
  "engine": {"type": "heygen-avatar-6", "motion_expressiveness": "less"},
  "resolution": "1080p",
  "aspect_ratio": "16:9",
  "motion_prompt": "Smile warmly and use small, open-handed gestures."
}' --wait
```

For a photo instead of a look, use `"type": "image"` with
`"image": {"type": "url" | "asset_id", ...}` (MCP `create_video_from_image`)
and set the Avatar 6 engine the same way.

| Field | Values |
|---|---|
| `engine.type` | `heygen-avatar-6` or `heygen-avatar-6-turbo` |
| `engine.motion_expressiveness` | `default`, or `less` for fewer, smaller gestures and calmer expressions. Does not turn motion off. The old top-level `expressiveness` field is not accepted for Avatar 6. |
| `engine.reference_look_id` | Optional. A consented digital-twin look in the same group whose footage drives the motion. Not for image videos. |
| `motion_prompt` | Plain-language gestures, expression and posture. Overrides `motion_expressiveness` where they overlap. |
| `resolution` | `1080p` (default) or `2k`. `720p` and `4k` are not available on Avatar 6. Exception: on a Free plan signed in through MCP or CLI OAuth, Avatar 6 renders at 720p. |
| `aspect_ratio` | `16:9` (default), `9:16`, `1:1`, `4:5`, `5:4`, or `auto` (follows the source) |
| `service_tier` | `default`, or `fast` for faster rendering at 2× the price. Avatar 6 only, 1080p or 2K. |

**Fast tier.** `"service_tier": "fast"` doubles the cost, so use it only when
the user asks for speed or agrees to the price. It speeds up the avatar render
only: queueing, speech generation and final processing still take their usual
time. Turbo and Fast combine.

| `aspect_ratio` | `1080p` | `2k` |
|---|---|---|
| `16:9` | 1920 × 1080 | 2560 × 1440 |
| `9:16` | 1080 × 1920 | 1440 × 2560 |
| `1:1` | 1080 × 1080 | 1440 × 1440 |
| `4:5` | 1080 × 1350 | 1440 × 1800 |
| `5:4` | 1350 × 1080 | 1800 × 1440 |

Poll `get_video` / `heygen video get <video_id>` until `completed`; read
`video_url` (a signed link: fetch again for a fresh one) or `failure_message`.

Avatar 6 is also a raw model on `POST /v3/models/avatars`: a reference image
or video plus speech audio, no avatar or voice setup. Video references of
real people need Enterprise access and consent.

---

## HeyGen Video 1 (generated clips)

A general video model: give it a prompt and it generates subject, setting,
light and sound together, 5–30 seconds, with no avatar or separate speech
pass. Modes:

| Mode | Input | MCP |
|---|---|---|
| `text_to_video` | A prompt | `text_to_video` |
| `image_to_video` | A prompt and one image, used as the literal first frame | `image_to_video` |
| `reference_to_video` | A prompt plus up to 9 images, 3 videos and 3 audio clips | `reference_to_video` |

- `duration`: whole seconds 5–30, or `auto` (estimated from the quoted
  dialogue in the prompt; capped at 15 s over MCP). Set an explicit
  duration for 16–30 s. `ultraquality` or `disabled` prompt enhancement caps
  at 15 s.
- `resolution`: `768p` (default), `480p`, `1080p` or `2k`. 1080p and 2K cost
  more than 768p. For `text_to_video` and `reference_to_video` they render in
  `16:9` or `9:16`; `image_to_video` follows the image's proportions at every
  resolution.
- `prompt_enhancement`: `turbo`, `quality` (default), `ultraquality`, or
  `disabled` to keep a long prompt word for word.
- `seed`: set it to iterate one clause at a time; same seed and prompt give
  the same file.
- In `reference_to_video`, address references by list order: `<Picture 1>`,
  `<Video 1>`, `<Audio 1>`. Reference videos share a 15-second budget.

**Prompting it.** Long, specific prompts win. Name the camera, lens and
aperture rather than "cinematic". Ask for texture, then forbid the fix:
`no retouching, no beauty filter`. Add `no logos, brand names, printed words
or badges anywhere in frame`. Keep on-screen lettering to a short phrase,
spelled exactly. Prefer a still camera and a subject that wears or holds the
object; close hand work degrades fastest. Describe the sound, and say
`no music` when you don't want a bed.

After an MCP create returns `video_id`, call `show_video` once; don't poll
`get_model_video` from the conversation.

To put the user's own avatar look into a HeyGen Video shot, use Cinematic
Avatar (`create_video_from_cinematic_avatar`), only when the user asks for it.

---

## HeyGen Image 1 (identity-preserving portraits)

Keeps one person's face and follows a prompt, a scene reference, or both.
Useful for a new look of an existing avatar (new outfit, new setting) from
real photos of the person.

**MCP:** `create_look_remix(identityImages=[...1–5 photos of one person],
prompt=<scene>, referenceImages=[<one scene image>], aspectRatio="3:4",
numImages=1)`, then poll `get_look_remix(generationId)` about every 30 s.
**CLI:** `heygen model images create --model heygen-image-1 -d '{"identity_images": [...], "reference_images": [...]}'`, then `heygen model images get <generation_id>`.

- At least one of `prompt` (up to 16,000 characters) and one
  `reference_images` entry. The reference must contain exactly one person.
- `aspect_ratio`: `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`,
  `16:9`; omit to follow the reference. Outputs are up to 3840 × 2160 PNGs.
- `num_images` 1–5; `seed` gives the first image, later ones use seed + 1…
- Failure codes: `no_face_detected` and `multiple_faces_detected` name the
  image to replace.
- Only generate people the user has the right to use: themselves, a
  consenting colleague, or a HeyGen public avatar.

To turn a result into an avatar look, pass its image to `create_photo_avatar`
with the character's `avatar_group_id`.

---

## HeyGen Voice 1 (speech and voice clones)

| Model | Voices | Notes |
|---|---|---|
| `heygen-voice-1` | Public, instant and professional | Standard |
| `heygen-voice-1-turbo` | Public and instant | Lower latency |
| `heygen-voice-1-turbo-free` | Public and instant | 3 free generations per standard API workspace; shared capacity |

Over MCP, omit `model` on `create_speech`: the server picks it for the plan.

**Find a voice.** `list_voices(type=public, language=..., gender=...)` or
`heygen model audio voices list --type public ...`. Take voice IDs from these lists: HeyGen Voice refuses IDs from the legacy catalog (the deprecated `heygen voice list`). Every `ACTIVE` voice has a
`preview_audio_url`: play it before committing.

**Clone a voice** (the user's own, or one they have permission to use):

| | Instant | Professional |
|---|---|---|
| Input | One recording, ideally about 1 minute | 1–10 recordings, 20+ minutes in total |
| Ready | Usually within seconds | After training; poll until `ACTIVE` |
| Controls | `expressiveness_boost`, audio tags like `[laughs]`, `[whispers]` | `seed`, `speed`, `pitch_shift`, `<break time="0.5s"/>` |
| MCP | `clone_voice(name, audio=[...])`, then `get_voice` | `create_professional_voice(name, language, audio=[...])`, then `get_voice` |
| CLI | `heygen model audio voices create -d '{"mode": "instant", "name": "<name>", "audio": [{"type": "asset_id", "asset_id": "<id>"}]}'` | `heygen model audio voices create -d '{"mode": "professional", "name": "<name>", "language": "en", "audio": [...]}'` |

**Re-voice a recording** in an instant voice, same words and timing:
`convert_speech(voiceId, audio)` / `heygen model audio sts create --voice-id <id> -d '{"audio": ...}'` (up to 300 s).

**In a video.** The same `voice_id` works on `POST /v3/videos`. Over MCP, call
`get_video_voice_capabilities` first and send
`voice_settings.engine_settings.engine_type = "heygen_voice"` when that row
lists it.
