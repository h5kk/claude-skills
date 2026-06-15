# claude-skills — project instructions

A personal Claude Code **plugin marketplace** hosting Agent Skills (and, later, plugins / MCP servers). `.claude-plugin/marketplace.json` (repo root) lists every plugin; each plugin bundles one or more skills.

## Standing decision rule (read first)

When a decision here is **materially similar to one already made in this repo** — naming, which plugin a new skill belongs to, file placement, repo structure — **do not ask. Pick the best option by the conventions below and proceed, then state the choice in one line.** Ask the user only when the decision is genuinely novel/ambiguous, or when it is **destructive or outward-facing** (creating/renaming/deleting a public repo, force-push, publishing, deleting files). This rule was set by the owner explicitly.

## Conventions

- **Names are kebab-case, no spaces** (Anthropic requirement) — applies to the marketplace name, each plugin `name`, and skill directory names. Human-readable variants go in `displayName` / the skill's title line.
- **Layout:** skills live at `plugins/<plugin>/skills/<skill-name>/SKILL.md`. Only `plugin.json` goes inside a `.claude-plugin/` dir; never put `skills/`, `agents/`, `commands/`, or `hooks/` inside `.claude-plugin/`.
- **Group skills into thematic plugins** (e.g. `writing`), not one-plugin-per-skill. Add a new plugin only for a genuinely new theme; otherwise drop the skill into the closest existing plugin.
- **Marketplace registration:** every plugin needs an entry in `.claude-plugin/marketplace.json` (`name` + `source: ./plugins/<plugin>`). New plugin → add an entry.
- **Versioning:** bump the plugin's `plugin.json` `version` whenever you change it — users only receive updates when this field changes.

## SKILL.md authoring rules

- Frontmatter: `name` (kebab-case), `description`, optional `when_to_use`. **Combined `description` + `when_to_use` must stay under 1,536 characters** (Anthropic truncates the skill listing there). Put the key use case first; be specific; include natural trigger phrases so Claude auto-invokes reliably.
- Keep the body concise (**under 500 lines**, ideally far less): it stays in context every turn, so each line is a recurring token cost. State what to do, not why.
- Move large reference material to sibling files (`reference.md`, `examples.md`) and link them (progressive disclosure).
- Add `allowed-tools` only when the skill actually runs tools; omit it for pure-guidance skills.

## Adding a new skill (checklist)

1. Pick/confirm the thematic plugin (or create one per the conventions).
2. Create `plugins/<plugin>/skills/<kebab-name>/SKILL.md` with valid frontmatter.
3. If it's a new plugin: add `plugins/<plugin>/.claude-plugin/plugin.json` + a marketplace entry.
4. Bump the plugin `version`.
5. Update the root `README.md` contents table.

## Sources

Conventions follow Anthropic's official docs: plugins (https://code.claude.com/docs/en/plugins), plugins reference (https://code.claude.com/docs/en/plugins-reference), marketplaces (https://code.claude.com/docs/en/plugin-marketplaces), skills (https://code.claude.com/docs/en/skills).
