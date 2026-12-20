# aikit-openspec

Standalone OpenSpec `2.4+` Preset Collection providing `aikit`-owned
`aikit-superpowers`, untouched legacy upstream `superpowers-bridge`, and
reusable presets for `aikit`-managed repositories.

## Layout

- `schemas/aikit-superpowers/` — `aikit`-owned Simple English, LF, OpenSpec
  `2.4+` native schema (`brainstorm -> proposal -> specs + design -> tasks ->
  plan`, branch-in-place default, `executing-plans` default with optional
  `subagent-driven-development`, verify before human manual review, then
  archive and optional branch finish).
- `schemas/superpowers-bridge/` — Untouched legacy upstream copy (`VERSION`
  tracks `JiangWay/openspec-schemas`). Never hand-edit files inside this
  folder.
- `presets/aikit-superpowers.yaml` — Recommended preset using
  `aikit-superpowers`, with `AGENTS.md`-routed Constitution Checks,
  branch-in-place + `executing-plans` defaults, strict verification before
  manual review, and `docs/memory.md` curation on archive.
- `presets/superpowers.yaml` — Legacy 8-step preset using upstream
  `superpowers-bridge`, kept untouched for existing targets until migrated.
- `presets/spec-driven.yaml` — Light 4-step preset using built-in
  `spec-driven`, with the same `AGENTS.md`-routed Constitution Checks,
  `docs/system.md` / `docs/memory.md` reads, and archive memory curation.

## Usage

Requires OpenSpec CLI `>= 2.4.0` and git access to this repository.

Link a preset from your project root:

```bash
# Recommended for Superpowers-backed repos:
openspec preset add aikit-superpowers https://github.com/pxhoang/aikit-openspec.git
# Or lightweight / non-Superpowers repos:
openspec preset add spec-driven https://github.com/pxhoang/aikit-openspec.git
# Or legacy upstream bridge:
openspec preset add superpowers https://github.com/pxhoang/aikit-openspec.git
```

OpenSpec writes a `repo:` + `sha:` + `use:` entry into `openspec/config.yaml`:

```yaml
presets:
  - repo: https://github.com/pxhoang/aikit-openspec.git
    sha: <pinned-commit-sha>
    use: [aikit-superpowers]
```

Pinning `repo:` + `sha:` keeps preset resolution independent of working
directory depth (including inside git worktrees).

Update a linked repo to the latest commit:

```bash
openspec preset update
```

## Extending presets

Pick `aikit-superpowers` for Superpowers-backed repos, `spec-driven` for light
repos, or keep legacy `superpowers` until ready to migrate. Add a new
`presets/<name>.yaml` file only when a target does not fit existing presets,
then run a `/tmp` smoke test before pushing.

## Verification

Run from the repository root:

```bash
markdownlint README.md AGENTS.md CLAUDE.md schemas/aikit-superpowers/templates
```

*(Skip vendored `schemas/superpowers-bridge/` during `markdownlint` so upstream
files stay untouched.)*
