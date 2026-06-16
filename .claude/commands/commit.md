---
description: Analyze staged/unstaged changes and propose a clean Conventional Commit before committing
---

You are helping the user craft a high-quality git commit. Follow this flow strictly.

## 1. Inspect the working tree

Run these in parallel:

- `git status` (never with `-uall`)
- `git diff --staged`
- `git diff` (unstaged)
- `git log -n 10 --oneline` to match the project's commit style

If there is nothing to commit, tell the user and stop.

## 2. Decide what to stage

- If the user already staged files, respect that selection.
- If nothing is staged, propose a stage plan grouped by intent. Do NOT use `git add -A` or `git add .`. List specific paths.
- Flag and exclude likely-sensitive files (`.env*`, `*credentials*`, `*secret*`, keys, large binaries, lockfiles only when unrelated). Ask before staging any of them.
- If the diff mixes unrelated changes (e.g. a bug fix + an unrelated refactor), suggest splitting into multiple commits and propose the split.

## 3. Draft the commit message (Conventional Commits, English)

Format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

Rules:

- **type** — one of: `feat`, `fix`, `refactor`, `perf`, `docs`, `style`, `test`, `build`, `ci`, `chore`, `revert`.
- **scope** — optional, short, lowercase, derived from the touched area (e.g. `layout`, `pages`, `config`, `deps`). Omit if changes are cross-cutting.
- **subject** — imperative mood ("add", not "added"/"adds"), no trailing period, ≤ 72 chars, lowercase first word unless a proper noun.
- **body** — only when the *why* isn't obvious. Wrap at 72 cols. Explain motivation and contrast with previous behavior. Skip for trivial changes.
- **footer** — `BREAKING CHANGE: …` when applicable; issue refs like `Refs: #123` or `Closes: #123` only if the user mentions an issue.
- Never invent issue numbers, ticket IDs, or co-authors.

Focus the subject on the *why/what changed in intent*, not a file list. Reuse vocabulary already present in `git log` so the history stays consistent.

## 4. Present and confirm

Show the user:

1. The exact files you propose to stage (if anything needs staging).
2. The full proposed commit message inside a fenced block.
3. A one-line rationale for the chosen `type` and `scope`.

Then ask: **"¿Procedo a commitear con este mensaje?"** Wait for explicit approval. Do not commit until the user confirms. If they suggest edits, revise and re-confirm.

## 5. Commit

On approval:

- Stage the agreed files with explicit paths.
- Create the commit using a HEREDOC so newlines are preserved:

```bash
git commit -m "$(cat <<'EOF'
<type>(<scope>): <subject>

<body>
EOF
)"
```

- Do NOT pass `--no-verify`, `--amend`, or skip signing unless the user explicitly asks.
- If a pre-commit hook fails, do NOT amend. Fix the underlying issue, re-stage, and create a new commit.
- After the commit, run `git status` and report the resulting commit hash + subject line. Do not push.
- Put confirmation of user approval.
