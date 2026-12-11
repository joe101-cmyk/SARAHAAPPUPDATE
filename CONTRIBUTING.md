# Contributing

Thanks for helping. Keep changes focused and follow the repository's conventions.

## Workflow

1. Create a branch: `feature/<slug>`, `fix/<slug>`, `refactor/<slug>`,
   `docs/<slug>`, or `hotfix/<slug>`.
2. Make the change and verify it locally (build/test/manual checks).
3. Commit with Conventional Commits: `feat:`, `fix:`, `docs:`, `refactor:`,
   `test:`, `chore:`, `perf:`, `ci:`.
4. Open a PR against `main` with a summary, testing notes, and a related issue
   when one exists.

## Checklist before opening a PR

- [ ] Build/tests pass (or checks documented as not applicable)
- [ ] No secrets, `.env` files, build artifacts, or dependencies committed
- [ ] Docs/README updated for user-facing changes
- [ ] Branch based on the latest `main`

## Code style

Match the existing style. Keep functions small, validate input, and avoid
commenting out code. Delete dead code instead.
