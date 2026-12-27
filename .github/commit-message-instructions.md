# Elgaidi Labs Commit Message Rules

Generate commit messages following the Elgaidi Labs org-wide Conventional Commits standard:

- Use Conventional Commits: `<type>(<scope>): <imperative summary>` (or `<type>: <imperative summary>` when no narrow scope applies; optional `!` before `:` for breaking changes).
- Allowed types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `perf`, `ci`, `build`, `style`, `security`, `revert`.
- Use lowercase for `<type>`, `<scope>`, and the start of `<imperative summary>` after `: `.
- Keep the subject line at or under 72 characters.
- Never end the subject line with a period (`.`).
- Never include AI attribution lines or footers anywhere in the message (`Co-Authored-By:`, `Assisted-By:`, `Generated-By:` naming an AI model or vendor, `Claude-Session:`, or `Generated with ...`).
- Leave the body empty unless extra context is needed; if included, separate it from the subject with one blank line and explain why concisely.
- If the repository requires trailers for gated docs (such as `Task-Exempt: <doc path>: <reason>`), include them in the final trailer block with a non-empty reason (one line per gated doc).

## Good examples

- `test(scripts): add unit tests for deny-unsafe-git rules`
- `fix(mobile): tighten order status polling retry backoff`
- `chore(vscode): sync org Conventional Commits instructions`

## Bad examples

- `Add unit tests for deny-unsafe-git rules` (missing `<type>(<scope>):` prefix)
- `feat(api): add order filter.` (ends with a period)
- `Co-Authored-By: GitHub Copilot <noreply@github.com>` (forbidden AI attribution line)
