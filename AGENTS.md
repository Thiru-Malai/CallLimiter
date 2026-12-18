# Agent workflow

This repository is an Android/Gradle application. Use the project-local skills in `.agents/skills/` for Codex, Cursor, and other agents that support the shared Agent Skills directory. Claude Code has compatibility copies in `.claude/skills/`.

## Installed review and development skills

- `deslop`: remove AI-generated cleanup and keep edits focused.
- `thermo-nuclear-code-quality-review`: perform unusually strict maintainability and abstraction reviews.
- `improve-codebase-architecture`: identify evidence-backed opportunities to deepen modules before proposing refactors.
- `grill-me`: interrogate requirements and expose missing decisions before implementation.
- `create-verification-skill`: create a project-local, repeatable verification workflow when a feature needs end-to-end evidence.
- `migrate-oxlint-config`: use only for JavaScript/TypeScript linting introduced into this repository; the current product is Gradle/Android.
- `impeccable`, `better-interface`, and `emil-design-eng`: use for Android UI design, interaction, accessibility, motion, and visual polish.

Apply the narrowest relevant skill to the task, and use the review skills before handing off non-trivial changes. Preserve the existing Gradle and Android toolchain unless the user explicitly requests a migration.
