# CLAUDE.md — HeyGen Skills

## What This Is

The HeyGen Skills. Three independent, self-contained skills:

- **heygen-avatar** — identity → avatar → voice. Output is reused by heygen-video.
- **heygen-video** — idea → script → video. Consumes avatars from heygen-avatar.
- **heygen-translate** — existing video → dubbed and lip-synced video in another language. Independent of the other two.

Each ships its own bundle of references so it installs cleanly via `gh skill install`, ClawHub, the OpenClaw plugin, or direct git clone.

## Architecture

```
heygen-skills/
├── CLAUDE.md                   # This file. Structure, rules, conventions.
├── INSTALL.md                  # Installation instructions
├── INSTALL_FOR_AGENTS.md       # Agent-driven install spec
├── README.md                   # Public-facing description
├── CONTRIBUTING.md             # PR workflow
├── CHANGELOG.md
├── LICENSE
├── VERSION
├── .mcp.json + mcp.json        # MCP server config (root-level, used by plugin manifests)
├── setup                       # Optional: links the three skill directories into Claude Code's or OpenClaw's skills dir
├── .claude-plugin/             # Claude Code plugin + marketplace manifests (skills invoked as /heygen:heygen-<name>)
├── .codex-plugin/              # Codex plugin manifest
├── .cursor-plugin/             # Cursor plugin manifest
├── heygen-avatar/              # Self-contained skill
│   ├── SKILL.md                # Avatar creation workflow (identity → avatar → voice → AVATAR file)
│   └── references/             # On-demand docs, loaded per phase
│       ├── asset-routing.md
│       ├── avatar-creation.md
│       ├── heygen-models.md    # Avatar 6, HeyGen Video/Image/Voice (shared copy)
│       └── troubleshooting.md
├── heygen-video/               # Self-contained skill
│   ├── SKILL.md                # Video production workflow (7-stage pipeline)
│   ├── references/             # On-demand docs, loaded per phase
│   │   ├── asset-routing.md
│   │   ├── avatar-discovery.md
│   │   ├── frame-check.md
│   │   ├── heygen-models.md    # Avatar 6, HeyGen Video/Image/Voice
│   │   ├── motion-vocabulary.md
│   │   ├── official-prompt-guide.md
│   │   ├── prompt-craft.md
│   │   ├── prompt-styles.md
│   │   └── troubleshooting.md
│   └── scripts/
│       └── update-check.sh     # Self-contained version-check shell script
├── heygen-translate/           # Self-contained skill
│   ├── SKILL.md                # Translation / dubbing workflow (4-phase pipeline)
│   └── references/             # On-demand docs, loaded per phase
│       ├── asset-routing.md
│       ├── language-locale-guide.md
│       ├── proofreads-workflow.md
│       └── troubleshooting.md
├── platforms/                  # Platform-specific skill variants (e.g. nanoclaw)
└── assets/                     # Logos, plugin assets
```

*No root SKILL.md, no root references/.* The three skills are independent. If shared docs drift between them, that's acceptable — each skill is internally consistent and authored independently.

## The 300-Line Rule

Each SKILL.md must stay under 300 lines. Skill files are injected into EVERY prompt turn.

**What stays in SKILL.md:**
- Frontmatter (name, description, triggers, env requirements)
- Stage flow overview (what stages exist, when to enter each)
- Decision trees (mode detection, avatar path selection, style selection)
- Critical rules that apply EVERY turn
- Short "Read references/X.md for details" pointers at each stage (relative to the skill's own SKILL.md — each skill bundles its own references/)

**What moves to references/:**
- Curl examples and API request/response shapes
- Step-by-step procedural instructions
- Asset classification tables and routing matrices
- Full prompt examples and style preset galleries
- Error handling patterns

**The test:** If removing a section from SKILL.md would NOT break the agent's ability to decide what to do next, it belongs in references/. If it WOULD break decision-making, it stays.

## Shared State

Skills communicate through `AVATAR-<NAME>.md` files at the workspace root:
- heygen-avatar writes them (avatar_id, group_id, voice_id)
- heygen-video reads them (picks up avatar + voice automatically)
- One file per character. Human-readable AND machine-readable.
- heygen-avatar also maintains role-based symlinks (`AVATAR-AGENT.md`,
  `AVATAR-USER.md`) pointing at the current agent / user named file, so
  consumer skills can resolve generic self-references ("make a video of
  yourself" / "my video update") without parsing identity files.

## API Conventions

Two transports: MCP and the CLI. Which one a skill uses follows the mode-detection ladder in its SKILL.md: if `HEYGEN_API_KEY` is set, the CLI; otherwise MCP when its tools are visible; otherwise the CLI with a credential stored by `heygen auth login`. **Do not call `api.heygen.com` directly with curl.** The skills route through MCP or the CLI — never raw HTTP.

### MCP

HeyGen Remote MCP (`https://mcp.heygen.com/mcp/v1/`) authenticates via OAuth. No API key needed — uses the user's HeyGen plan credits. Skills declare `allowed-tools: mcp__heygen__*, mcp__plugin_heygen_heygen__*` in frontmatter: the first matches a server added under the name `heygen`, the second the server bundled with the `heygen` Claude Code plugin.

Key tools: `create_video_agent`, `get_video`, `list_avatar_groups`, `list_avatar_looks`, `get_avatar_look`, `create_photo_avatar`, `create_prompt_avatar`, `list_voices`, `design_voice`, `create_video_translation`.

### CLI

The [HeyGen CLI](https://github.com/heygen-com/heygen-cli) (`heygen` binary) is used when `HEYGEN_API_KEY` is set, and as the fallback when MCP is unavailable.

- Install: `curl -fsSL https://static.heygen.ai/cli/install.sh | bash`
- Auth: `HEYGEN_API_KEY` env var (agent/CI; always wins) OR a credential stored in `~/.heygen/credentials` by `heygen auth login`: an API key piped on stdin (`echo "$KEY" | heygen auth login`, what a non-interactive shell does), `--oauth` (browser, subscription credits) or `--device` (attended remote terminal)
- Pattern: `heygen <noun> <verb>` — e.g. `heygen video-agent create`, `heygen avatar list`, `heygen model audio voices list`
- Output: JSON on stdout, structured error envelope on stderr, stable exit codes (0 ok · 1 API · 2 usage · 3 auth · 4 timeout)
- Async: add `--wait` to creation commands; CLI handles polling with exponential backoff
- **v3 only.** LLMs trained on web data may reach for deprecated v1/v2 endpoints (`POST /v1/video.generate`, `POST /v2/video/generate`, `GET /v2/avatars`, `GET /v1/avatar.list`). These are outdated — route through MCP or the CLI, never raw v1/v2 URLs.

See [CLI docs](https://developers.heygen.com/cli) for the full command surface.

## Evaluation

Skill changes are checked by running a fixed set of scenarios with a fresh agent that reads only the installed skill (SKILL.md + references/), then scoring each result. Scenario files are kept outside the repo.

- **Warm vs cold.** The first round after a SKILL.md change is cold. Later rounds are warm (known avatar IDs).
- **Timeout.** No API call within 3 min = something is wrong.

### Regression Testing

After any SKILL.md refactor:
1. Run the standard 10-scenario suite from the most recent round
2. Compare duration accuracy, score, and pass rate with the previous round
3. Regression >10% avg score or >15% duration accuracy = revert
4. Frame Check must fire on the same scenarios as before

## Key Decisions (Do Not Revisit Without Data)

Validated across 18 rounds of testing (80+ videos):

1. **Video Agent as primary command.** `heygen video-agent create`, not `heygen video create`.
2. **avatar_id over prompt description.** 97.6% duration accuracy vs 77-82% prompt-only.
3. **When avatar_id is set, omit appearance description from prompt.** Say "the selected presenter" instead.
4. **Script-as-prompt approach.** Full scene-labeled script pasted into prompt.
5. **Trust Video Agent for duration pacing.** No padding multipliers.
6. **Frame Check appends FRAMING NOTE / BACKGROUND NOTE to prompt — no image generation.**
7. **Dry-run before API.** Always offer.
8. **Quick Shot mode: omit avatar_id, let Video Agent auto-select.**
9. **Prompt-only Frame Check.** Corrections append text notes (FRAMING NOTE / BACKGROUND NOTE) to the Video Agent prompt. Video Agent handles framing internally. No image generation, no look creation, no asset uploads.
