# Agent Tools

Standalone tools, Claude Code and OpenCode plugins, and Pi resources maintained by Winds AI.

## Claude Code plugins

Claude Code plugins are grouped under [`claude-plugins`](claude-plugins). Each plugin has its own manifests, runtime, and tests.

| Plugin | Path | Purpose |
| --- | --- | --- |
| U-voice | [`claude-plugins/u-voice`](claude-plugins/u-voice) | Voice mode in the existing Claude Code thread, with terminal captions and `/v` and `/m` controls |

See the [U-voice README](claude-plugins/u-voice/README.md) for requirements and installation.

## OpenCode plugins

OpenCode plugins are grouped under [`opencode-plugins`](opencode-plugins). Each one is a local OpenCode 2.x plugin directory to link into `~/.config/opencode/plugins/`.

| Plugin | Path | Purpose |
| --- | --- | --- |
| U-voice | [`opencode-plugins/u-voice`](opencode-plugins/u-voice) | Voice mode in the open OpenCode session, with captions, steering while it works, and `/v` and `/m` controls |

See the [U-voice for OpenCode README](opencode-plugins/u-voice/README.md) for requirements and installation.

## Pi extensions

All Pi extension packages are grouped under [`pi/pi-extensions`](pi/pi-extensions). Each extension has its own `package.json` and is installed independently. This repository does not use a build step or publish an npm package.

Pi treats a git source as the repository root, so clone the repository and pass the individual extension directory to `pi install`:

```bash
git clone https://github.com/Winds-AI/agent-tools.git
cd agent-tools
pi install ./pi/pi-extensions/pi-browser-comment
```

For `pi-exa-web`, Pi installs its declared `dotenv` runtime dependency when installing that extension directory.

| Extension | Path |
| --- | --- |
| Browser Comment | `pi/pi-extensions/pi-browser-comment` |
| Codex Web Search | `pi/pi-extensions/pi-codex-web-search` |
| Exa Web | `pi/pi-extensions/pi-exa-web` |
| Model Favorites | `pi/pi-extensions/pi-model-favorites` |
| Pi Speed | `pi/pi-extensions/pi-speed` |
| User Message Navigation | `pi/pi-extensions/pi-user-message-navigation` |
| Raw Probe | `pi/pi-extensions/raw-probe` |

[`pi/pi-extensions/pi-model-providers`](pi/pi-extensions/pi-model-providers) contains provider/model data for copying into Pi's `models.json`; it is intentionally data-only because Pi packages do not auto-load custom model catalogs.

The other top-level directories contain standalone agent utilities and are not Pi extensions.

| Tool | Path | Purpose |
| --- | --- | --- |
| Codex Ears | `codex-ears` | Audio transcription via the ChatGPT transcribe endpoint |
| Codex Eyes | `codex-eyes` | Image analysis via Codex (GPT-5.6 Luna) |
| Codex Image | `codex-image` | Image generation and editing (text, or images + text, to image) via Codex |
| Gemini Eyes | `gemini-eyes` | Image analysis via Antigravity (Gemini 3.8 Flash) |
| Gemini Video | `gemini-video` | Directed video analysis via OpenRouter (Gemini 3.8 Flash, agentic) |
| Pi Session MD | `pi-session-md` | Convert pi session JSONL files to markdown |
| T3 Themes | `t3-themes` | Seven space themes for T3 Code, with their sources and build kit |
