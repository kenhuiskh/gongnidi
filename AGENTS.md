# gongnidi

An agent skill that rewrites Cantonese into natural spoken Hong Kong Cantonese. There is no code, build step or test suite.

## Files

- `SKILL.md`: the skill itself, and the only source of truth for its rules.
- `README.md`: introduction, installation and usage, in spoken Cantonese.
- `CLAUDE.md`: imports this file. Edit `AGENTS.md` instead.

## Editing SKILL.md

- Keep it at the repo root, with `name: gongnidi`. Installers and the install folder name depend on both.
- `description` decides when the skill triggers. Keep the trigger phrases and the exclusion of written Chinese (書面語) unless asked to change them.
- Write rules in spoken Hong Kong Cantonese, with full-width punctuation in Chinese sentences.
- Prefer principles with one short example over banned-word lists. Merge into an existing rule before adding a new one.
- Keep it harness-neutral: no tool names or features that only one agent has.

## Editing README.md

- Keep it short. Apply `SKILL.md` to any Cantonese you write.
- Check install paths and commands against each tool's current docs or CLI before changing them.

## Before finishing

- Confirm the `SKILL.md` frontmatter is still valid YAML.
- For rule changes, try the skill on one passage that needs fixing and one that is already natural. The natural one should come back unchanged.
