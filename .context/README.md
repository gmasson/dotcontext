# Context Folder Template

Context layer template for AI assistants.

**Important:** this folder is intentionally named `.context/` in the repository.
When copying to a real project, rename this folder manually to your IDE/assistant convention.

**For humans:** this file explains governance, permissions, and structure.
**For the AI:** read `index.toml` first — it dictates what to load in each situation.

`index.toml` is the primary operational contract.
`AGENT.md` (after IDE-specific rename) is a compatibility entrypoint and must not contradict `index.toml`.

## Structure

```text
.context/ (rename manually for your IDE)
├── README.md          ← This file (governance and permissions)
├── index.toml         ← AI router: what to read/write per task
├── project.toml       ← Identity, stack, URLs, design tokens
├── rules.md           ← Non-negotiable technical standards
├── soul.md            ← AI behavior and restrictions
├── .contextignore     ← Files the AI should not read
├── memory/
│   ├── progress.md    ← What has been built and current state
│   ├── issues.md      ← Bugs, workarounds, fragile areas
│   └── decisions.md   ← Architecture Decision Records (ADR)
├── specs/
│   └── *.md           ← Feature specifications
└── skills/
    └── *.md           ← Reusable task guides
```

## Permissions

| File | Read | AI Write |
|------|:----:|:--------:|
| `index.toml` | ✅ | ❌ |
| `project.toml` | ✅ | ❌ |
| `rules.md` | ✅ | ❌ |
| `soul.md` | ✅ | ❌ |
| `.contextignore` | ✅ | ❌ |
| `memory/progress.md` | ✅ | ✅ |
| `memory/issues.md` | ✅ | ✅ |
| `memory/decisions.md` | ✅ | ✅ Append only |
| `specs/*.md` | ✅ | ✅ |
| `skills/*.md` | ✅ | ❌ |

## Loading by Layer

### Layer 0 — Always (every interaction)

Load: `index.toml` + `project.toml` + `rules.md` + `soul.md`

### Layer 1 — On Demand (by task type)

| Task | Load |
|------|------|
| Code / Implement | `memory/progress.md` + relevant `specs/` + `skills/` |
| Debug / Fix | `memory/issues.md` + `memory/progress.md` |
| Plan / Architect | `memory/decisions.md` + `memory/progress.md` + `specs/` |
| Review / Audit | `memory/issues.md` + `rules.md` + relevant `specs/` |
| New Feature (spec) | `memory/progress.md` + `memory/decisions.md` |
| Create Skill | `rules.md` + existing `skills/` |

### Layer 2 — Maintenance

| Task | Action |
|------|--------|
| Context pruning | All `memory/` — summarize entries older than 30 days |
| Release | `memory/progress.md` + `memory/issues.md` — consolidate state |

## Governance Rules

1. **Never modify read-only files** without explicit human instruction.
2. **Update `memory/progress.md`** after completing any task.
3. **Log bugs** in `memory/issues.md` when discovered during any task.
4. **Add decisions** to `memory/decisions.md` for architectural-level choices.
5. **Follow `rules.md`** without exception — overrides AI's general knowledge.
6. **Respect `soul.md`** for tone, format, and delivery restrictions.
7. **Never access** files listed in `.contextignore`.
8. **Specs are the source of truth** — implementation must respect spec contracts.
9. **Prune context** when any memory file exceeds ~300 lines.
10. **Name specs** with a domain prefix (e.g., `auth-login.md`, `payment-checkout.md`).

## Rename Flow (Required)

1. Copy this folder and `AGENT.md` to your project.
2. Rename this folder to your IDE convention.
3. Rename `AGENT.md` to your IDE instruction filename.
4. Update `.context/` path prefixes in `index.toml` to your renamed folder.
5. Keep the internal file structure unchanged.