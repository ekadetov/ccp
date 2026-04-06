# CCP — Claude Code Plugins

A Claude Code plugin containing productivity skills for AI-assisted development.

## Available Skills

### `/ccp:excalidraw-diagram`

Generate Excalidraw diagrams from natural language descriptions. Creates diagrams that **argue visually** — not just boxes and arrows.

- **Evidence artifacts**: Real code snippets and JSON payloads in diagrams
- **Visual validation**: Built-in Playwright render pipeline for quality checks
- **Brand-customizable**: Edit `color-palette.md` to match your brand

Ported from [coleam00/excalidraw-diagram-skill](https://github.com/coleam00/excalidraw-diagram-skill).

## Installation

### Local development

```bash
claude --plugin-dir /path/to/ccp
```

### First-time setup (render pipeline)

The excalidraw skill includes a PNG render pipeline for visual validation. Set it up with:

```bash
cd /path/to/ccp/skills/excalidraw-diagram/references
uv sync
uv run playwright install chromium
```

Or just ask Claude: *"Set up the Excalidraw diagram skill renderer."*

**Requirements**: Python 3.11+, [uv](https://docs.astral.sh/uv/)

## Usage

Once installed, ask Claude to create a diagram:

> "Create an Excalidraw diagram showing how our API gateway routes requests to microservices"

The skill handles concept mapping, layout, JSON generation, rendering, and visual validation.

### Customize colors

Edit `skills/excalidraw-diagram/references/color-palette.md` to match your brand palette.

## Plugin Structure

```
ccp/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest
├── skills/
│   └── excalidraw-diagram/      # Excalidraw diagram skill
│       ├── SKILL.md
│       └── references/          # Templates, renderer, color palette
├── .gitignore
└── README.md
```

## Adding More Skills

To add a new skill:

1. Create a directory under `skills/`: `skills/my-new-skill/`
2. Add a `SKILL.md` with frontmatter (`name`, `description`)
3. Add any reference files in `skills/my-new-skill/references/`
4. Update this README
5. Bump the version in `.claude-plugin/plugin.json`

The skill will be available as `/ccp:my-new-skill`.

## License

MIT
