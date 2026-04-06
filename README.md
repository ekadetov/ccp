# ccp — Claude Code Plugins

Custom plugins and skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Available

| Name | Type | Description | Install Command |
|------|------|-------------|-----------------|
| [excalidraw](skills/excalidraw/) | Skill | Generate architecture diagrams as `.excalidraw` files with PNG rendering and visual validation | `/plugin install ccp@ccp` |

## Installation

```bash
# Add this repo as a marketplace
/plugin marketplace add ekadetov/ccp

# Install the plugin
/plugin install ccp@ccp
```

## Skill: Excalidraw Diagram Generator

Generate architecture diagrams from any codebase as `.excalidraw` files, with built-in PNG rendering and visual validation loop.

After installing, just ask Claude Code:

```
"Generate an architecture diagram for this project"
"Create an excalidraw diagram of the system"
"Visualize this codebase as an excalidraw file"
"Export this diagram to PNG"
```

### Features

- Analyzes any codebase (Node.js, Python, Java, Go, etc.)
- Diagrams that argue visually, not just display boxes
- Evidence artifacts: real code snippets, JSON payloads, actual API names
- Built-in render pipeline (Playwright + Chromium) for visual validation
- Color-coded components by semantic purpose
- Brand-customizable via `references/color-palette.md`
- Auto-installs Python dependencies on first session

### Prerequisites

- [uv](https://docs.astral.sh/uv/) — Python package manager
- Python 3.11+

Dependencies (playwright, chromium) are installed automatically on first session start.

## Credits

- Excalidraw skill based on [coleam00/excalidraw-diagram-skill](https://github.com/coleam00/excalidraw-diagram-skill)
- Plugin structure inspired by [ooiyeefei/ccc](https://github.com/ooiyeefei/ccc)

## License

MIT
