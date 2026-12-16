# Repository Guidelines for Agents

## Git & Branching Rules

- **Do NOT touch the `main` branch.** Never commit to, push to, rebase, reset, force-push, or directly modify `main`.
- **Always work on a separate branch.** For any new mini-project, feature, experiment, or change, create a new branch (e.g., `git checkout -b <branch-name>`) or switch to an existing non-`main` branch before making edits.
- **Branch naming:** Use lowercase kebab-case without spaces (e.g., `deep-learning`, `web-scraper`, `cli-tools`).
- **Pushing changes:** Only push to your working branch (`git push -u origin <branch-name>`). Do not merge branches into `main` unless explicitly requested by the user.
- **Verify current branch first:** Before committing or pushing, always check `git branch --show-current` to confirm you are not on `main`.
