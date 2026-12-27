# Elgaidi Labs Commit Message Rules

Generate commit messages following the Elgaidi Labs org-wide Conventional Commits standard:

- Use Conventional Commits: `<type>(<scope>): <imperative summary>` (or `<type>: <imperative summary>` when no narrow scope applies; optional `!` before `:` for breaking changes).
- Allowed types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `perf`, `ci`, `build`, `style`, `security`, `revert`.
- Use lowercase for `<type>`, `<scope>`, and the start of `<imperative summary>` after `: `.
- Keep the subject line at or under 72 characters.
- Never end the subject line with a period (`.`).
- Never include AI attribution lines or footers anywhere in the message (`Co-Authored-By:`, `Assisted-By:`, `Generated-By:` naming an AI model or vendor, `Claude-Session:`, or `Generated with ...`).
- For trivial, single-concern obvious changes (e.g., typo, single-line tweak, or test fixture update), keep the message to the subject line only.
- For multi-part, behavioral, security, money, schema, or infrastructure changes, add one blank line after the subject followed by concise `- ` bullets proportional to the distinct changes made (no artificial cap — add as many bullets as needed for large changes, without padding). Each bullet should explain what changed at a component/behavioral level and why, not restate a raw file list.
- If the repository requires trailers for gated docs (such as `Task-Exempt: <doc path>: <reason>`), include them in the final trailer block with a non-empty reason (one line per gated doc).

## Good examples

- `test(scripts): add unit tests for deny-unsafe-git rules`
- `fix(mobile): tighten order status polling retry backoff`
- `chore(vscode): sync org Conventional Commits instructions`

```text
feat(git-hook): enforce Conventional Commits and sync org instructions

- Require `<type>(<scope>): <summary>` in commit-msg-check across ventures
- Emit `.github/commit-message-instructions.md` from agent-kit compiler
- Align SETUP.md and working-tree docs with the org-wide standard
```

## Bad examples

- `Add unit tests for deny-unsafe-git rules` (missing `<type>(<scope>):` prefix)
- `feat(api): add order filter.` (ends with a period)
- `Co-Authored-By: GitHub Copilot <noreply@github.com>` (forbidden AI attribution line)
