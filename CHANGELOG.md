# Changelog

Newest first.

- 2026-12-28 — Re-synced vendored `antislop` 39f240b (v4.1.4) → 52d3fb0 (v4.1.10): `antislop-human` and
  `antislop-layoutmobile` tighten their accessibility and reflow checks, and `antislop-pixel` reuses browser
  sessions and reference measurements, with more script fixes. `anthropic` c82f95b → 719bc4d: `claude-api`
  covers Claude Opus 5.6, Claude Sonnet 5.6, async tools and new SDK guides; the other four Anthropic skills are
  unchanged. 28 skills total.

- 2026-12-21 — Re-synced vendored `antislop` 823aa67 (v4.1.1) → 39f240b (v4.1.4), all seven skills:
  `antislop-code` flags changelog and excuse comments, `antislop-pixel`'s scripts get a round of bug fixes
  (scroll coverage, colour parsing, empty inputs), and the contrast MCP server answers bad requests instead of
  stopping. `windows-agent-shell` 50b2873 → 118c17b: rules reworded with the dated observations moved to the
  receipts. 28 skills total.

- 2026-12-18 — Vendored `antislop-pixel`, upstream's seventh antislop skill, at the same pin as the other six
  (823aa67, v4.1.1). It rebuilds a page 1:1 from a screenshot, live link or screen recording, or extracts a
  measured `design.md` that `antislop-ui` can use. It needs free local tools only (Python with Playwright,
  Pillow, NumPy, SciPy; optional ffmpeg and Tesseract), no API keys or paid services, so it runs in Claude
  Code rather than the Claude app. Marketplace 1.6.3 → 1.7.0. 28 skills total.

- 2026-12-14 — Re-synced three vendored collections. `superpowers` 22f0b46 (v7.0.2) → 522986d (v7.1.0):
  brainstorming asks fewer questions, small fixes go quicker, worktree cleanup is safer, and
  subagent-driven-development adds a branch guard. The narrowed `using-superpowers` description (Claude Code
  coding sessions only) was re-applied after the copy. `antislop` aff9f88 (v4.1.0) → 823aa67 (v4.1.1):
  `antislop-ui` adds "Nested Boxes" and "Placebo Controls" patterns. `windows-agent-shell` e7d9e7e → 50b2873:
  stopping a background gate script now kills the whole process tree. 27 skills total.

- 2026-12-07 — Re-synced vendored `antislop` 6437589 (v4.0.1) → aff9f88 (v4.1.0): the core `antislop` skill
  now loads only for UI, web, copy or code-comment work (not backend, data or infra tasks), and the Delivery
  Gate allows a compact scoped report for small edits. Upstream added a seventh skill, `antislop-pixel`
  (rebuild a page from a screenshot or link); it is not vendored here. `anthropic` ca45fc4 → c82f95b:
  `claude-api` updated for Claude Fable 5.2, API version 2026-10-21 and new SDK guides; the other four
  Anthropic skills are unchanged. 27 skills total.

- 2026-11-30 — Weekly tidy: marketplace descriptions no longer mention the removed `code-cowork-handoff`. 27 skills total.

- 2026-11-30 — Re-synced vendored `antislop` 7f6a03d (v3.2.32) → 6437589 (v4.0.1): `antislop-copywriting`
  adds 23 patterns (chatbot openers, teaser reveals, mic-drop closers, knowledge-cutoff disclaimers and
  more), `antislop-human` documents a `check_contrast` MCP tool, and the depth skills' descriptions now say
  "Load with the core". 27 skills total.

- 2026-11-25 — Added `vendored/phuryn-product-engineering/windows-agent-shell` (Paweł Huryn, MIT, upstream e7d9e7e) as the new `windows-agent-shell` plugin: Windows shell traps for coding agents. 27 skills total.

- 2026-11-25 — Removed `mine/code-cowork-handoff` (Cowork is now part of the Claude app). Narrowed `using-superpowers` description to Claude Code coding sessions so it stops loading before every chat reply. 26 skills total.

- 2026-11-23 — Re-synced vendored `antislop` 941b153 (v3.2.25) → 7f6a03d (v3.2.32): `antislop-copywriting`
  adds three patterns (temporal runway clichés, theatrical takeaways, title case in list items),
  `antislop-ui` adds a "Scaffold Sidebar" pattern, `antislop-human`'s contrast MCP server rejects malformed
  hex colours, and `allowed-tools` lists are now comma-separated. 27 skills total.

- 2026-11-08 — `mine/vibe-design-loop`: runs Impeccable's rule-based slop detector (CLI only, no hook,
  no live mode) before each critic round, and asks the critic for a ranked critique plus a P0-P3 audit,
  borrowed from Impeccable's `critique` and `audit` commands (pbakaus/impeccable, Apache 2.0). 27 skills total.

- 2026-11-02 — Re-synced three vendored collections to upstream. `obra-superpowers` b36e082 (v6.3.0) →
  22f0b46 (v7.0.2): brainstorming rebuilt (fewer questions, asks why first, a builder check replaces the
  spec reviewer), `executing-plans` now runs inline in the current session, new SDD/plan helper scripts,
  and `systematic-debugging` no longer ships its pressure-test prompts. `anthropic` f379e5a → ca45fc4:
  `claude-api`, `frontend-design` and `mcp-builder` updated. `antislop` 11dc5c1 (v3.2.7) → 941b153
  (v3.2.25): core, UI, copywriting and accessibility skills updated, with new reference files. Same 14
  superpowers skills as before (upstream's new `diagnosing-superpowers` not pulled). 27 skills total.

- 2026-09-25 — Added `mine/vibe-design-loop`. 27 skills total.
- 2026-09-25 — Added `mine/code-cowork-handoff`, the first first-party skill here. New
  `riley-coding-skills` plugin for `mine/`. 26 skills total.
- 2026-09-13 — Added `vendored/miqdadbadjuber-antislop` (6, MIT), a filter that stops AI coding agents
  from shipping generic UI, copy, and code comments, plus a mandatory delivery gate. New `antislop`
  plugin. 25 skills total.
- 2026-08-23 — Created from the split of Riley-Claude-Skills into three domain repos. Holds the
  coding/engineering bucket, all vendored for now: `obra-superpowers` (14, MIT) and the engineering
  Anthropic skills (mcp-builder, webapp-testing, web-artifacts-builder, frontend-design, claude-api;
  5, Apache 2.0). `mine/` is empty, reserved for first-party coding skills. 19 skills total.
