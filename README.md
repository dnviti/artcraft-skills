# ArtCraft skills

[![skills.sh](https://skills.sh/b/dnviti/artcraft-skills)](https://skills.sh/b/dnviti/artcraft-skills)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Community [Agent Skills](https://agentskills.io) for the [ArtCraft creative apps](https://getartcraft.com/apps)
and [SolidCraft](https://github.com/tangency-labs/solidcraft), an independent parametric CAD app.
These skills teach an AI agent how to use the apps' MCP servers: which tools to call, in what order,
how to verify the result, and which gotchas to avoid.

> **Unofficial.** These are community skills for ArtCraft apps. They are written and maintained independently.
> ArtCraft is made by [storytold](https://github.com/storytold); names and logos belong to their owners.
> Community chat: [discord.gg/artcraft](https://discord.gg/artcraft).

The skills.sh badge above starts rendering after the first installs are recorded.

## Skills

| App / reference release | Skill | Purpose |
|---|---|---|
| [FigCraft 0.21.0](https://github.com/storytold/figcraft/releases/tag/v0.21.0) | [`figcraft-design`](skills/figcraft-design) | Design UI screens, design systems and prototypes, and turn designs into frontend code |
| [WordCraft 0.22.0](https://github.com/storytold/wordcraft/releases/tag/v0.22.0) | [`wordcraft-documents`](skills/wordcraft-documents) | Write and format letters, reports, CVs and contracts as .docx/.pdf |
| [DeckCraft 0.21.0](https://github.com/storytold/deckcraft/releases/tag/v0.21.0) | [`deckcraft-presentations`](skills/deckcraft-presentations) | Build and restyle slide decks (.deckcraft/.pptx/.pdf) |
| [GridCraft 0.20.0](https://github.com/storytold/gridcraft/releases/tag/v0.20.0) | [`gridcraft-spreadsheets`](skills/gridcraft-spreadsheets) | Build workbooks with formulas, tables, charts and validation |
| [PdfCraft 0.22.0](https://github.com/storytold/pdfcraft/releases/tag/v0.22.0) | [`pdfcraft-documents`](skills/pdfcraft-documents) | Edit, redact, fill, sign, OCR and make existing PDFs accessible |
| [PhotoCraft 0.25.0](https://github.com/storytold/photocraft/releases/tag/v0.25.0) | [`photocraft-images`](skills/photocraft-images) | Retouch and composite raster images with layers, masks and filters |
| [VectorCraft 0.27.0](https://github.com/storytold/vectorcraft/releases/tag/v0.27.0) | [`vectorcraft-illustration`](skills/vectorcraft-illustration) | Draw logos, icons and illustrations; export SVG/PDF/PNG |
| [SolidCraft 0.77.0](https://github.com/tangency-labs/solidcraft/releases/tag/v0.77.0) | [`solidcraft-cad`](skills/solidcraft-cad) | Model parametric 3D parts; export STEP/STL/3MF |
| [CadCraft 0.22.1](https://github.com/storytold/cadcraft/releases/tag/v0.22.1) | [`cadcraft-drawings`](skills/cadcraft-drawings) | Draft dimensioned 2D technical drawings; DXF/DWG; plot to PDF |
| [DesignCraft 0.23.0](https://github.com/storytold/designcraft/releases/tag/v0.23.0) | [`designcraft-layout`](skills/designcraft-layout) | Lay out magazines, books and brochures; print-ready PDF/X |
| [EffectCraft 0.27.0](https://github.com/storytold/effectcraft/releases/tag/v0.27.0) | [`effectcraft-motion`](skills/effectcraft-motion) | Build motion graphics, titles and composites; render MP4/ProRes/GIF |
| [AniCraft 0.4.0](https://github.com/storytold/anicraft/releases/tag/v0.4.0) | [`anicraft-animation`](skills/anicraft-animation) | Animate 2D vector artwork on a timeline with symbols and tweens |
| [FilmCraft 0.21.1](https://github.com/storytold/filmcraft/releases/tag/v0.21.1) | [`filmcraft-video`](skills/filmcraft-video) | Cut, grade and mix video; export video and EDL/XML/AAF/OTIO |
| [LightCraft 0.24.0](https://github.com/storytold/lightcraft/releases/tag/v0.24.0) | [`lightcraft-photos`](skills/lightcraft-photos) | Cull and organise photo libraries; develop raw files non-destructively |
| [MaterialCraft 0.5.0](https://github.com/storytold/materialcraft/releases/tag/v0.5.0) | [`materialcraft-materials`](skills/materialcraft-materials) | Build procedural materials as node graphs and export texture maps |
| [TextureCraft 0.7.4](https://github.com/storytold/texturecraft/releases/tag/v0.7.4) | [`texturecraft-painting`](skills/texturecraft-painting) | Paint and bake textures for a UV-mapped mesh |
| [SoundCraft 0.21.0](https://github.com/storytold/soundcraft/releases/tag/v0.21.0) | [`soundcraft-audio`](skills/soundcraft-audio) | Edit, mix and master audio and MIDI to a loudness target |
| [SoundCraft 0.21.0](https://github.com/storytold/soundcraft/releases/tag/v0.21.0) | [`soundcraft-tts`](skills/soundcraft-tts) | Text to speech (local Kokoro/Piper or ElevenLabs, Google, Polly), mastered in SoundCraft; needs `soundcraft-audio` |
| All apps | [`artcraft-router`](skills/artcraft-router) | Pick which skill(s) to load for multi-app or ambiguous requests, and load only those |
| WordCraft, VectorCraft, FigCraft, DeckCraft | [`artcraft-documentation`](skills/artcraft-documentation) | Produce documentation sets (as-built, runbooks, risks, open questions, architecture from code) with diagrams and tables, built in ArtCraft |

Each skill's `description` also states which sibling skill owns neighbouring jobs (for example UI mockups belong
to `figcraft-design`, not `vectorcraft-illustration`), so the agent routes work to the right app.

## Prerequisites

Tested on Linux (Fedora); binary paths may differ on other systems.

1. **Install the apps you want to use.** The [ArtCraft Launcher](https://getartcraft.com) lists installed
   and available versions, including [SolidCraft's independent releases](https://github.com/tangency-labs/solidcraft/releases).
2. **Choose one MCP connection.** If the launcher already provides an `ArtCraft` entry, use it; the agent
   does not need a registration for each app. In [Launcher 0.21.0](https://github.com/storytold/craft-launcher/releases/tag/v0.21.0),
   **Settings → AI agents** (*Let AI agents use Craft apps*) lets you enable access and add the entry to a
   supported client; the category is shown by default since this release
   ([#1804](https://github.com/storytold/craft-launcher/pull/1804)). If it is missing, the `AI-MCP` flag was
   turned off explicitly (`AI-MCP = false` in the launcher's `flags.toml`, or `CRAFT_FLAGS=-AI-MCP`). While
   access is on, apps such as WordCraft, VectorCraft and LightCraft connect their `mcp` server to the open
   window (WordCraft and VectorCraft deprecate their old `--connect` option). The agent should not change
   this setting for you.

   With the [launcher gateway](https://github.com/storytold/craft-ai-integrations/blob/d94a3593adcff504eaaad9e5aee4c84fd2f07a72/docs/CRAFT-AI-MCP.md),
   `craft_list_apps` lists available apps without starting them. Use `craft_find_tools` with the app ID,
   `craft_describe_tool` for its input schema, then `craft_call_tool` with the app, tool and arguments.

   **Alternative: a per-app MCP server**, for example when you want an explicitly headless session with
   access to just one directory. In Claude Code, check the CLI path (`command -v soundcraft-cli`) and use
   an existing project directory:

   ```bash
   claude mcp add --scope user soundcraft -- /usr/bin/soundcraft-cli mcp \
     --automation-read-root "$HOME/Projects" --automation-write-root "$HOME/Projects"
   ```

   Replace `$HOME/Projects` with the narrowest directory needed. Use the app's skill before adapting this
   command: headless and live-window modes do not necessarily share a permission model.

   - FigCraft also accepts `--headless` and separate read/write roots. Without `--headless`, the launcher's
     AI agents setting can direct it to a live window; inspect the session before editing.
   - Without `--headless`, `mcp` in recent AniCraft, CadCraft, DeckCraft, DesignCraft, EffectCraft, LightCraft,
     PhotoCraft, TextureCraft, VectorCraft and WordCraft releases can act on the app's open window when AI access
     is allowed there. Add `--headless` for a separate session. Not every CLI has the flag: check
     `<app>-cli mcp --help`, or `<app>-cli --help` where that is refused (LightCraft).
   - AniCraft, DesignCraft, FigCraft, PhotoCraft, TextureCraft and WordCraft exit at start unless both a read and
     a write root are given (window connections are the exception). EffectCraft 0.27.0 takes several write roots
     only with `--headless`.
   - [PhotoCraft 0.25.0](https://github.com/storytold/photocraft/blob/v0.25.0/docs/mcp.md) accepts ordered,
     repeatable **read** roots but only one **write** root. In explicit bridge mode configure roots on the
     desktop app, not the bridge client.
   - SolidCraft uses `--allow-path`, not the ArtCraft root flags. Never broaden permissions just to get an
     example working; request access to the intended folder.

   Restart Claude Code after changing MCP registrations.

## Install

Install with [skills.sh](https://skills.sh) (works with Claude Code and other agents that support the format):

```bash
# list the skills in this repo without installing anything
npx skills add dnviti/artcraft-skills --list

# install one skill, globally, for Claude Code
npx skills add dnviti/artcraft-skills --skill figcraft-design -a claude-code -g

# install all skills, globally, non-interactively
npx skills add dnviti/artcraft-skills --skill '*' -a claude-code -g -y
```

Run `npx skills add dnviti/artcraft-skills` without flags for the interactive picker.

### As a Claude Code plugin

This repo is also a Claude Code plugin marketplace with a single plugin that bundles the skills above:

```text
/plugin marketplace add dnviti/artcraft-skills
/plugin install artcraft-skills@artcraft-skills
```

Plugin skills are namespaced, for example `/artcraft-skills:figcraft-design`.

## Updates

```bash
npx skills check     # report installed skills that have changed upstream
npx skills update    # update them
```

Updates are content-based: the skills CLI compares your installed copy with the current `main` branch, so a
change merged to `main` is available to `npx skills update` immediately. Tagged releases and the
[CHANGELOG](CHANGELOG.md) (generated by release-please) give the human-readable history, and are what the
plugin marketplace version follows.

## How the skills behave: show and approve

Every skill ends in the same mandatory phase. The agent does the work, saves the file, opens it in the
desktop app and then **stops and asks you to accept it or describe changes**. Final exports (PDF, video, STEP,
print files and so on) wait for your explicit acceptance, and experiments are written to a temp directory and
removed. Skills also avoid recording from a microphone, never write over your originals or source media, and
never create passwords or signing identities on your behalf.

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the commit convention, the
release flow and how to run the validator (`node scripts/validate-skills.mjs`).

## License

[MIT](LICENSE) (c) 2026 Daniele Viti
