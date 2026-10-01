# CI and Automation

All workflows are stored in `.github/workflows/`.

## Continuous integration

`ci.yml` runs on pushes and pull requests. Its quality job installs dependencies with `npm ci`, runs ESLint and TypeScript checks, restores the Next.js build cache, and builds the production app. A separate coverage job runs Vitest and uploads the `coverage/` directory as the `coverage-report` artifact.

The workflows use Node.js 22 and `actions/setup-node`'s npm cache. The quality and release builds also cache `.next/cache`, keyed by the operating system and `package-lock.json`.

## Browser tests

`e2e.yml` listens for completion of the `CI` workflow. It runs only after CI succeeds for a pull request, checks out the pull request commit, builds the app, installs Chromium, and runs Playwright. It is a separate workflow, so its duration does not delay the main CI result. Its GitHub token is read-only and checkout credentials are not persisted.

## CodeQL

`codeql.yml` analyzes JavaScript and TypeScript with the `security-extended` query suite on pushes, pull requests, and a weekly schedule. It can also be started manually. Findings are published to GitHub code scanning; see [Security and dependencies](Security-and-Dependencies.md) for repository settings and limitations.