# AGENTS.md

## Repository

Learning-Project is a collection of Chinese-language Markdown tutorials. All content lives under `markdown/`.

**No build system, no package manager, no test framework, no linter, no CI.** Only `.md` files — nothing to compile, install, or run.

## Git state

No commits yet. The index has 5 staged files, 2 of which (`Markdown` and `Markdown 基础.md`) have been deleted from the working tree. Resolve this before the first commit:

```sh
git rm --cached markdown/Markdown "markdown/Markdown 基础.md"
```

Active tutorial files:
- `markdown/README.md` — comprehensive Markdown syntax reference
- `markdown/markdown-all-in-one教程.md` — VS Code Markdown All in One plugin guide
- `markdown/一种写作的新方法.md` — why and how to write with Markdown

## Working with the repo

- Edit `.md` files directly — no generation or build step.
- Preview rendered Markdown with any standard viewer (VS Code, GitHub, etc.).
