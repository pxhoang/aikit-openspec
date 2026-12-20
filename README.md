# aikit-openspec

Standalone OpenSpec `2.4+` Preset Collection providing generic `aikit`-owned
`aikit-superpowers`, untouched legacy upstream `superpowers-bridge`, and thin
project-brain presets for `aikit`-managed repositories.

## Separation of Concerns

- **Schemas (`schemas/aikit-superpowers/`):** Pure, repo-agnostic OpenSpec
  `2.4+` + Superpowers mechanics (`design.md` required, LF line endings). Zero
  `aikit` doc paths or engineering rules.
- **Presets (`presets/aikit-superpowers.yaml`, `presets/spec-driven.yaml`):**
  Thin project-brain glue (`AGENTS.md` precedence, `docs/system.md`,
  `docs/memory.md`, `Constitution Check`, `AGENTS.md` rule pointers, and
  archive curation). Never repeat schema mechanics or copy engineering rules
  (such as `Simple English`, `.env.test`, or `test-e2e.md`) owned by `aiworks`.
- **Legacy (`schemas/superpowers-bridge/`, `presets/superpowers.yaml`):** Kept
  untouched for existing targets until migrated.

## Layout

- `schemas/aikit-superpowers/` — Generic OpenSpec `2.4+` + Superpowers schema
  (`brainstorm -> proposal -> specs + design -> tasks -> plan`, branch-in-place
  default, `executing-plans` default with optional
  `subagent-driven-development`, verify before human manual review, then
  archive and optional branch finish).
- `schemas/superpowers-bridge/` — Untouched legacy upstream copy (`VERSION`
  tracks `JiangWay/openspec-schemas`). Never hand-edit files inside this
  folder.
- `presets/aikit-superpowers.yaml` — Thin `aikit` project-brain preset using
  `aikit-superpowers`.
- `presets/spec-driven.yaml` — Thin `aikit` project-brain preset using built-in
  `spec-driven`.
- `presets/superpowers.yaml` — Legacy preset using upstream
  `superpowers-bridge`, kept untouched for existing targets until migrated.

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

## Verification

Run from the repository root:

```bash
markdownlint README.md AGENTS.md CLAUDE.md schemas/aikit-superpowers/templates
```

*(Skip vendored `schemas/superpowers-bridge/` during `markdownlint` so upstream
files stay untouched.)*
