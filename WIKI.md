# explainer-video wiki

## Protocol

Every AI working in this repo follows these steps before any task.

1. Read this whole wiki first.
2. Verify it against `git log` and the open PRs (`gh pr list --repo mdipresreyes-lab/explainer-video`). Fix every disagreement before you start. The repo wins over the wiki.
3. Update this wiki before ending any session that changed code, config or state.
4. Sign and date-stamp every entry with agent name, machine, date and why. Format: `[2026-12-24, Claude Code on M5] Changed X because Y`. For a recorded fact, the why is its source.
5. Keep this file under 200 lines. Shorten old Session log entries first.
6. Never delete a locked decision or a dead end without Manny's word. Mark it SUPERSEDED, sign the mark, and leave the entry in place.
7. Mark anything you could not verify UNVERIFIED. Never put secrets, tokens, passwords or personal data in this file.

This repo is public. Write only what may be public here.

## What this is

[2026-12-24, Claude Code on M5] Section written from `README.md`, `AGENTS.md`, `docs/ARCHITECTURE.md`, `docs/CONTRIBUTING.md`, `docs/CHANGELOG.md`, `package.json` and the last 30 commits at 54a75ec, because this wiki is new.

- **Purpose:** a skill and toolkit that lets a coding agent build explainer videos in code (Three.js, WebGL, Canvas) and render them to 1080p MP4. It ships 132 style templates.
- **Fork of:** `doorlessai/explainer-video` (MIT). `main` follows the original. Manny's own work is on the branch `mdr-setup`.
- **Runs at:** the user's computer. Nothing here is hosted. The gallery at https://doorlessai.github.io/explainer-video/ belongs to the original project.
- **Deployed by:** nothing. There are no GitHub Actions workflows, and GitHub Pages is off in this fork.
- **Depends on:** Node with `playwright-core` and `three`, a local Chrome, FFmpeg, and Python for voice and sound (`core/audio/`).
- **Depended on by:** no other repo of this account checks it out or imports it (searched 2026-12-24).
- **Check before committing:** `node core/render/readcheck.mjs <style-or-html> --aspect both`, then `npm test`.
- **Read next:** `skills/explainer-video/SKILL.md` for the workflow, `docs/ARCHITECTURE.md` for the engine, `styles/INDEX.md` for the styles.

## Locked decisions

- [2026-12-24, Claude Code on M5] A scene depends only on the time `t`. Never use `Math.random()` or `Date.now()`. Source: `AGENTS.md`, guardrail 1.
- [2026-12-24, Claude Code on M5] Every scene works in 16:9 and 9:16. Source: `AGENTS.md`, guardrail 2.
- [2026-12-24, Claude Code on M5] Run the readcheck and `npm test` after changing the runtime or a style. Source: `AGENTS.md`, guardrail 3.
- [2026-12-24, Claude Code on M5] 2026-12-20: Manny's branch leaves out the sponsor and affiliate instructions in `skills/explainer-video/SKILL.md`. Source: commit 42813d7 on `mdr-setup`.

## Current state

- [2026-12-24, Claude Code on M5] `main` was the original's 54a75ec (2026-12-20) before this wiki, one commit behind the original on 2026-12-24.
- [2026-12-24, Claude Code on M5] The branch `mdr-setup` has three commits from 2026-12-20: a `requirements.txt` for the Python packages, a 9:16 test scene in `mdr-test/`, and the sponsor text removed. No pull request is open for it. Whether it will be merged into `main`: UNVERIFIED.
- [2026-12-24, Claude Code on M5] Issues are turned off in this fork, and no pull requests are open.

## Dead ends

- [2026-12-24, Claude Code on M5] None recorded in the docs or commit messages.

## Gotchas

- [2026-12-24, Claude Code on M5] `main` still has the sponsor sections in `skills/explainer-video/SKILL.md`. Use the version on `mdr-setup` if the agent should not follow them. Source: commit 42813d7.
- [2026-12-24, Claude Code on M5] `main` has no `requirements.txt`, so the Python packages for `core/audio/` are not listed there. The list is on `mdr-setup`. Source: commit ab02094.
- [2026-12-24, Claude Code on M5] `main` now carries this wiki on top of the original. When you sync with the original, merge. Never choose "Discard commits", because that deletes the wiki. If `AGENTS.md` conflicts, keep the original's text and the wiki rule.
- [2026-12-24, Claude Code on M5] `gh pr create` in a fork can target the original project. Always pass `--repo mdipresreyes-lab/explainer-video`.

## Session log

- [2026-12-24, Claude Code on M5] Created this wiki and `CLAUDE.md`, and added the wiki rule to `AGENTS.md`, because every AI working here needs the same context. No code changed.
