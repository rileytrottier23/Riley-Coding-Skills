# Riley Coding Skills

Coding and engineering Claude skills — TDD, debugging, planning, code review, MCP building, and
frontend/webapp tooling. Versioned here rather than left in a chat history. Part of a three-repo skills
library alongside [riley-pm-skills](https://github.com/rileytrottier23/Riley-PM-Skills) and
[riley-thinking-skills](https://github.com/rileytrottier23/riley-thinking-skills).

Each skill is a folder containing a `SKILL.md`: an instruction set Claude loads when the skill's
description matches what you are asking for. They work in Claude Projects, Claude Code, and Cowork.

**This repo is also a plugin marketplace** — 28 skills installable in one step. See [Install](#install).

## Layout: `mine/` vs `vendored/`

- **[`mine/`](./mine)** — skills I wrote. MIT ([LICENSE](./LICENSE)).
- **[`vendored/`](./vendored)** — skills by other people, pinned to an upstream commit and kept under
  their original license. Nothing in here is my work; each folder credits its author.

## Install

```
/plugin marketplace add rileytrottier23/Riley-Coding-Skills
/plugin install superpowers@riley-coding-skills
```

**Claude desktop app / Cowork:** Customize → Plugins → Personal plugins → **+** → Add marketplace →
Add from a repository → `rileytrottier23/Riley-Coding-Skills`

Five plugins, install whichever you want:

| Plugin | Skills | What's in it |
|---|---|---|
| `riley-coding-skills` | 1 | My own coding skills — a vibe-design critique loop (MIT) |
| `superpowers` | 14 | Jesse Vincent's coding-agent methodology — TDD, debugging, planning, code review, git worktrees (MIT) |
| `anthropic-coding-skills` | 5 | Anthropic's engineering skills — MCP building, webapp testing, web artifacts, frontend design, Claude API (Apache 2.0) |
| `antislop` | 7 | Miqdad Badjuber's filter for generic AI output — UI, copy, code comments, accessibility, mobile layout, a delivery gate, plus pixel-accurate rebuilds from a reference (MIT) |
| `windows-agent-shell` | 1 | Paweł Huryn's Windows shell traps for coding agents — paths, quoting, encoding, CRLF, auto mode (MIT) |

> The `superpowers` plugin is named exactly `superpowers` on purpose: its skills cross-reference each
> other as `superpowers:<skill>`, and that only resolves when the installed plugin carries that name.

## My skills (`mine/`)

| Skill | What it does |
|---|---|
| [vibe-design-loop](./mine/vibe-design-loop) | Pushes AI-generated UI past the generic look with a seeded-variety, fresh-context-critic, and subtractive-polish loop. |

## Vendored skills (`vendored/`)

| Collection | Author | Skills | License |
|---|---|---|---|
| [obra-superpowers](./vendored/obra-superpowers) | [Jesse Vincent](https://github.com/obra/superpowers) | 14 | MIT |
| [anthropic](./vendored/anthropic) | [Anthropic](https://github.com/anthropics/skills) | 5 | Apache 2.0 |
| [miqdadbadjuber-antislop](./vendored/miqdadbadjuber-antislop) | [Miqdad Badjuber](https://github.com/miqdadbadjuber/anti-slop) | 7 | MIT |
| [phuryn-product-engineering](./vendored/phuryn-product-engineering) | [Paweł Huryn](https://github.com/phuryn/product-engineering) | 1 | MIT |

Each vendored folder is a pinned snapshot, not a live mirror. Updating means a fresh vendor commit
against a newer upstream SHA — never an edit in place — so the diff always shows what changed upstream.

## Using them without the marketplace

Every skill is still a plain folder. Copy the whole directory into your `skills/` directory for Claude
Code, or zip it and upload it under Customize → Skills. Claude triggers it from the description in its
frontmatter — you don't need to invoke it by name.

## License

MIT — see [LICENSE](./LICENSE). Applies to [`mine/`](./mine) only. [`vendored/`](./vendored) keeps each
upstream author's own license (`obra-superpowers` MIT, `anthropic` Apache 2.0, `miqdadbadjuber-antislop`
MIT, `phuryn-product-engineering` MIT), which governs.
