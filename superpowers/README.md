# superpowers

`superpowers` is a Cursor plugin that enforces skill-first, verification-heavy workflows for coding agents.

## Included Components

- `rules/skill-first-workflow.mdc`: Persistent guardrail that prioritizes explicit workflows and verification.
- `skills/using-superpowers/SKILL.md`: Lightweight process skill for loading relevant skills before execution.
- `commands/setup-superpowers.md`: Manual command to apply the plugin workflow to a session.

## Install (local)

1. Keep this repository on disk.
2. In Cursor, add this folder as a local plugin source:
   - `/workspace/superpowers`

## Usage

- Automatic behavior comes from `rules/`.
- Invoke command explicitly with:
  - `/superpowers:setup-superpowers`

