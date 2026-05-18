# Vault Skills — A Personal Knowledge System for Claude Code

A small, composable, pointer-based skill library for Claude Code, built around a personal knowledge vault. The interesting part is the **architecture**, not the catalog: a three-layer pattern that scales from one skill to a working personal knowledge system.

## The thesis

The best use of an LLM is as a coordinator over deterministic tools that it points at through narrow markdown interfaces.

Same architectural pattern recurs at three scales:

| Scale | Separation | The LLM's job | The tools' job |
|---|---|---|---|
| **Between models** | Language model ↔ constraint engine (energy-based / planner) ↔ formal verifier | Communicate, render intent | Score states against constraints; certify the score |
| **Within a skill** | Description ↔ instructions ↔ tools (scripts, APIs, references) | Trigger and orchestrate | Do the deterministic work |
| **Across a catalog** | Dispatcher skill ↔ shared handlers ↔ specific tools | Pick the right skill, follow its short playbook | One thing reliably, per tool |

The mistake at every scale is asking the fluent component to do the deterministic work. If you can use code instead of an LLM, you should.

## What's in this repo

```
vault-skills/
├── shared/                    # Dispatcher → handler → specific-tool library
│   ├── README.md              # Architecture + design principles + flag discipline
│   ├── content-extract.md     # Dispatcher: detect source type, route to handler
│   ├── video-extract.md       # Handler: YouTube / Rumble extraction via yt-dlp
│   ├── web-fetch.md           # Handler: article / web-page extraction
│   ├── web-research.md        # Handler: search methodology
│   ├── connectors.md          # External-channel decision framework
│   ├── mcp-servers.md         # When to graduate to MCP
│   └── scripts/
│       ├── clean-srt.js       # Deterministic SRT → flat-transcript conversion
│       └── yt-meta.js         # Deterministic yt-dlp info.json field extraction
└── skills/
    ├── vault-ingest/SKILL.md  # Dispatcher demo — ingest URL/video/file into a knowledge vault
    ├── vault-sync/SKILL.md    # Chained companion — updates index/tags/cross-links
    ├── vault-heartbeat/SKILL.md  # Audit pattern — periodic structural review
    └── debate-review/SKILL.md # Same shared pipeline, different output schema
```

## Why this layout

Three properties make the architecture compound:

1. **Skills are short.** SKILL.md is typically under 100 lines. The procedural detail lives in `shared/` files that multiple skills point at. Improving a shared file improves every skill that references it.
2. **Tools are saved, not regenerated.** `clean-srt.js` and `yt-meta.js` were originally inline Node code that Claude rewrote every YouTube ingest. Saved as scripts, they cost zero tokens to run and never drift between sessions.
3. **The catalog is composable.** `vault-ingest` calls `vault-sync` at the end. `debate-review` uses the same `content-extract` pipeline as `vault-ingest`. Each skill is atomic; the dispatchers compose them.

If you've seen [mattpocock/skills](https://github.com/mattpocock/skills), this is the same philosophy applied to a personal knowledge-management workflow instead of a TypeScript engineering workflow. Pocock's repo is the canonical demonstration at scale (68k stars in 90 days for a folder of markdown). This one is smaller and more vertical.

## Quick start

```bash
# Clone into your user-level Claude config
git clone https://github.com/<your-handle>/vault-skills.git ~/.claude/vault-skills
```

Then either:

- **Copy individual skills** you want into `~/.claude/skills/` and edit the placeholder paths (`<vault-root>` etc.) to point at your own directories.
- **Fork the whole repo** and adapt it as a starting point for your own skill library.

The pieces most worth stealing whatever your workflow:

- `shared/scripts/clean-srt.js` and `shared/scripts/yt-meta.js` — drop-in tools for any YouTube ingestion workflow
- The dispatcher/handler/specific-tool layout in `shared/`
- The invocation-flag discipline table in `shared/README.md`

## Design principles (TL;DR)

- **Description is the router.** It's the only line the agent sees when deciding to load the skill. Include verbatim trigger phrases.
- **Tools layer is where leverage lives.** Most people stop at instructions. Don't.
- **Composable, not custom.** Small focused skills > one monolith.
- **Code over tokens.** Same logic regenerated every session is the canary that a script should exist.
- **Pointers, not duplication.** Reference shared docs, project glossaries, ADRs. Don't re-explain.
- **Compound across sessions.** When a session reveals something a skill should know forever, update the skill.

The full table of design principles + the invocation-flag discipline lives in [`shared/README.md`](./shared/README.md).

## Acknowledgments

- [mattpocock/skills](https://github.com/mattpocock/skills) — the canonical demonstration of pointer-based skill engineering
- Anthropic's engineering team — public talks on skill structure (description / instructions / tools)
- The energy-based models research (Logical Intelligence's Aleph + Lean) — the three-layer architecture at the model scale

## License

MIT.
