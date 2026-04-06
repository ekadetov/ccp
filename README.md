# ccp — Claude Code Plugins

Curated plugins and skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Available Skills

| Name | Type | Description |
|------|------|-------------|
| [excalidraw](skills/excalidraw/) | Skill | Generate architecture diagrams as `.excalidraw` files with PNG rendering and visual validation |

## Installation

```bash
# Test locally during development
claude --plugin-dir /path/to/ccp
```

Once installed, the excalidraw skill is available as `/ccp:excalidraw` and is also automatically invoked when you ask Claude to create diagrams.

## Skill: Excalidraw Diagram Generator

Generate architecture diagrams from any codebase as `.excalidraw` files, with built-in PNG rendering and visual validation loop.

After installing, just ask Claude Code:

```
"Generate an architecture diagram for this project"
"Create an excalidraw diagram of the system"
"Visualize this codebase as an excalidraw file"
```

### Features

- Diagrams that argue visually, not just display boxes
- Evidence artifacts: real code snippets, JSON payloads, actual API names
- Built-in render pipeline (Playwright + Chromium) for visual validation
- Color-coded components by semantic purpose
- Brand-customizable via `references/color-palette.md`
- Auto-installs Python dependencies on first session via SessionStart hook

### Prerequisites

- [uv](https://docs.astral.sh/uv/) — Python package manager (for rendering)
- Python 3.11+

Dependencies (playwright, chromium) are installed automatically on first session start.

### Manual Setup (if auto-install fails)

```bash
cd ${CLAUDE_PLUGIN_DATA}
cp ${CLAUDE_PLUGIN_ROOT}/skills/excalidraw/references/pyproject.toml .
uv sync
uv run playwright install chromium
```

## Credits

- Excalidraw skill based on [coleam00/excalidraw-diagram-skill](https://github.com/coleam00/excalidraw-diagram-skill)
- Plugin structure inspired by [ooiyeefei/ccc](https://github.com/ooiyeefei/ccc)

## License

MIT
