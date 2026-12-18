# aikit-openspec

Standalone OpenSpec `2.4+` Preset Collection packaging untouched upstream
`superpowers-bridge` and reusable presets for `aikit`-managed repositories.

## Layout

- `schemas/superpowers-bridge/` — Untouched upstream copy (`VERSION` tracks the
  upstream release from `JiangWay/openspec-schemas`). Never hand-edit files
  inside this folder; update by diffing against a new upstream release.
- `presets/superpowers.yaml` — Full 8-step preset using `superpowers-bridge`,
  with non-Claude skill-name mapping, `AGENTS.md`-routed Constitution Checks,
  `docs/memory.md` promotion overrides for `retrospective`, and archive memory
  pruning.
- `presets/spec-driven.yaml` — Light 4-step preset using built-in
  `spec-driven`, with the same `AGENTS.md`-routed Constitution Checks,
  `docs/system.md` / `docs/memory.md` reads, and archive memory curation.

## Usage

Requires OpenSpec CLI `>= 2.4.0` and git access to this repository.

Link a preset from your project root:

```bash
openspec preset add superpowers https://github.com/pxhoang/aikit-openspec.git
# or for lightweight / non-subagent repos:
openspec preset add spec-driven https://github.com/pxhoang/aikit-openspec.git
```

OpenSpec writes a `repo:` + `sha:` + `use:` entry into `openspec/config.yaml`:

```yaml
presets:
  - repo: https://github.com/pxhoang/aikit-openspec.git
    sha: <pinned-commit-sha>
    use: [superpowers]
```

Pinning `repo:` + `sha:` keeps preset resolution independent of working
directory depth (including inside git worktrees).

Update a linked repo to the latest commit:

```bash
openspec preset update
```

## Extending presets

Pick `superpowers` for full TDD/subagent code repos or `spec-driven` for light
or non-subagent repos. Add a new `presets/<name>.yaml` file only when a target
does not fit either preset, then run a `/tmp` smoke test before pushing.

## Verification

Run from the repository root:

```bash
markdownlint README.md AGENTS.md CLAUDE.md
```

*(Skip vendored `schemas/superpowers-bridge/` during `markdownlint` so upstream
files stay untouched.)*
