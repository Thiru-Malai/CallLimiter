# Project agent skills

The primary engineering, review, verification, and UI skills requested for this project are installed locally in:

- `.agents/skills/` for Codex, Cursor, and agents using the shared Agent Skills directory.
- `.claude/skills/` for Claude Code compatibility.

The installed skill instructions are mirrored from these upstream sources:

| Skill | Source |
| --- | --- |
| `deslop` | [cursor/plugins](https://github.com/cursor/plugins/tree/main/cursor-team-kit/skills/deslop) |
| `thermo-nuclear-code-quality-review` | [cursor/plugins](https://github.com/cursor/plugins/tree/main/cursor-team-kit/skills/thermo-nuclear-code-quality-review) |
| `create-verification-skill` | [backnotprop/pstack](https://github.com/backnotprop/pstack/tree/main/skills/create-verification-skill) |
| `improve-codebase-architecture` | [paololeonardi/mattpocock-skills](https://github.com/paololeonardi/mattpocock-skills/tree/main/skills/engineering/improve-codebase-architecture) |
| `grill-me` | [paololeonardi/mattpocock-skills](https://github.com/paololeonardi/mattpocock-skills/tree/main/skills/productivity/grill-me) |
| `migrate-oxlint-config` | [cloudflare/oxlint-config](https://github.com/cloudflare/oxlint-config/tree/main/skills/migrate-oxlint-config) |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable/tree/main/.agents/skills/impeccable) |
| `better-interface` | [jakubkrehel/skills](https://github.com/jakubkrehel/skills/tree/main/skills/better-interface) |
| `emil-design-eng` | [emilkowalski/skills](https://github.com/emilkowalski/skills/tree/main/skills/emil-design-eng) |
| `git-integrity` | Project-local guardrail for Git object, index, commit, and push validation |

To refresh or reinstall them with the upstream skills CLI, run the relevant `npx skills add ...` command from the repository root and select the project scope. Keep the two local directories in parity when updating manually.
