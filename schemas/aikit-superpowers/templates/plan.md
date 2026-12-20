# <!-- Feature Name --> Implementation Plan

> **For agentic workers:** Use `executing-plans` by default (or
> `subagent-driven-development` when explicitly specified) to implement this
> plan task-by-task. Steps use plain `- [ ]` / `- [x]` checkboxes.

**Goal:** <!-- One sentence describing what this builds -->

**Architecture:** <!-- 2-3 sentences about the approach -->

**Tech Stack:** <!-- Key technologies and libraries -->

**Spec:** <!-- Links to specs/, design.md, and tasks.md -->

## Global Constraints

- <!-- Project-wide rule or invariant copied verbatim from specs/design -->

## Review Focus

1. <!-- High-risk input class or failure mode to test and check in review -->

---

### Task 1: <!-- Component Name -->

**Files:**

- Create: `exact/path/to/file`
- Modify: `exact/path/to/existing`
- Test: `exact/path/to/test`

**Interfaces:**

- Consumes: <!-- Exact signatures from earlier tasks, or "None" -->
- Produces: <!-- Exact signatures later tasks rely on -->

- [ ] **Step 1: Write the failing test**
- [ ] **Step 2: Run test to verify it fails**
- [ ] **Step 3: Implement the minimal code**
- [ ] **Step 4: Run tests to verify they pass**
- [ ] **Step 5: Commit**

### Task 2: <!-- Verification Task -->

<!-- Keep every executable task inside a numbered Task heading for task-brief. -->

- [ ] **Step 1: Run verification or end-to-end checks and confirm clean teardown**
- [ ] **Step 2: Commit (if tests were added)**
