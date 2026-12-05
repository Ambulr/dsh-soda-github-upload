# dsh-soda-github-upload

**English** | [中文](README.zh.md)

A **skill package**: the "push a local repository to GitHub" workflow, written as a handbook a model can follow — including the pitfalls met in practice.

It ships no tools and listens to no events — the Host-side `apply()` is empty. Everything lives in `skills/dsh-soda-github-upload/SKILL.md`.

## The problem it solves

"Push to GitHub" looks like one `git push`, and every time it gets stuck in the same few places:

- password auth ended in 2021, so a `git push` password always fails — you need a PAT through the credential manager
- how to create a repository through the API when there is no `gh` CLI, and where the token comes from (**never hard-code it**)
- **writing Chinese through the API turns into a string of question marks** — not fonts, not cache; reading it back from the API shows the question marks
- **Chinese file names in `git ls-files` are octal-escaped**, so building paths from that output silently skips files (in practice it missed 10 files and still reported "clean")
- what to check before pushing: secrets / private data / large files / unexpected bulk deletions
- why to open the repository page after pushing: a missing table separator or a broken relative link is invisible to `git diff` and to local checks

## Contents

```
skills/dsh-soda-github-upload/SKILL.md   8 sections: auth / pushing an existing repo / creating a repo through the API / pre-push checks / naming conventions / labelling third-party projects / pitfalls / after finishing
```

## Install

```bash
dsh plugin --profile <profile> add dsh-soda-github-upload
```

Or copy `skills/dsh-soda-github-upload/` straight into `~/.dsh/skills/` (skills are hot-reloaded; no restart needed).

> A skill directory must be exactly `<root>/<name>/SKILL.md`, one level deep, and the frontmatter `name` must equal the directory name — otherwise the whole skill is silently dropped.

## Notes

Accounts and paths in the text are placeholders such as `<your-account>`; replace them with your own. The experience and pitfalls come from actually publishing several DSH plugins, not from copying conclusions elsewhere.

## Other projects by the author

- [dsh-soda-authoring](https://github.com/Ambulr/dsh-soda-authoring) — a handbook for writing DSH skills and plugins (what to write)
- [dsh-soda-download-radar](https://github.com/Ambulr/dsh-soda-download-radar) — a download radar for DSH (progress pill + slow-speed alert)
- [dsh-soda-todo-nag](https://github.com/Ambulr/dsh-soda-todo-nag) — a todo-discipline guard for DSH
- [soda-memory-seed](https://github.com/Ambulr/soda-memory-seed) — a memory framework for AI agents
- [soda-persona-seed](https://github.com/Ambulr/soda-persona-seed) — a base persona + starter memory for DSH

## License

MIT
