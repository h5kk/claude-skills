# claude-skills

A personal [Claude Code](https://code.claude.com) **plugin marketplace** for Agent Skills (and, later, plugins / MCP servers).

Skills are bundled into thematic **plugins**; the repo's `.claude-plugin/marketplace.json` makes them installable on any machine in two commands.

## Install

In Claude Code:

```shell
/plugin marketplace add h5kk/claude-skills
/plugin install writing@claude-skills
/reload-plugins
```

Now the `writing` plugin's skills are available (e.g. `/writing:llm-tldr`), and Claude can auto-invoke them when relevant.

Update later with `/plugin marketplace update claude-skills`.

> ⚠️ Plugins run with your user privileges. Only add marketplaces and install plugins you trust.

## Contents

| Plugin | Skills | What it does |
|--------|--------|--------------|
| `writing` | `llm-tldr` | Skills that shape how Claude writes — output style, summarization, tone. `llm-tldr` summarizes in a dense, **lossless**, data-driven TLDR style: bottom-line-first, importance-ordered bullets, every decisive number/status/caveat kept, ending in actionable next steps. |

## Repo layout

```
claude-skills/
├── .claude-plugin/
│   └── marketplace.json          # lists every plugin in this marketplace
├── plugins/
│   └── writing/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           └── llm-tldr/
│               └── SKILL.md
├── CLAUDE.md                     # conventions + contribution rules
├── README.md
└── LICENSE
```

## Adding a skill

See [CLAUDE.md](CLAUDE.md). In short: drop it in a thematic plugin at `plugins/<plugin>/skills/<kebab-name>/SKILL.md`, add the plugin to `marketplace.json` if it's new, bump the plugin `version`, and update the contents table above.

## License

[MIT](LICENSE).
