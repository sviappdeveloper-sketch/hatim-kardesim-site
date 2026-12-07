# Architecture — hatim-kardesim-site

> Owned by the architect (Claude). Implementers (Gemini / Jules) read this, but do not edit it.
> Detailed history and current state: `CLAUDE.md` (Turkish).

## Purpose
Legacy pages, to be archived once nothing links here.

## Platforms and technology
- Static HTML/CSS.

## Repository layout
- Root HTML pages, screenshots in `ios-ekran/` and `yukle/`, `kural-test/`.

## Data and backend
- None.

## Build and release
- Static hosting; merge to `main` publishes.

## Product requirements (must not regress)
- Existing URLs keep working until the owner archives the repo.

## Decisions
- Frozen: only fixes, no new features.

## Workflow: architect → implementer
1. The owner tells Claude what they want (in Turkish).
2. Claude updates this file if the design changes and opens small GitHub issues labelled `gemini-task` (in English).
3. The owner asks Jules / Gemini to implement an issue. The implementer works on a `gemini/...` branch and opens a pull request.
4. Claude reviews the PR against the issue, `AGENTS.md` and this file. The owner merges only after review.
5. Merging to `main` may start builds or store uploads (see "Build and release"); version bumps and releases are done deliberately, not inside feature PRs.
