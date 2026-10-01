# Security and Dependencies

## CodeQL code scanning

The `CodeQL` workflow analyzes JavaScript and TypeScript using the `security-extended` query suite. It runs on pushes, pull requests, and weekly, and can be started manually. It requests `security-events: write` to upload results to GitHub code scanning.

CodeQL findings are reported as alerts; the analysis job does not automatically fail just because it finds a vulnerability. To block pull requests on findings, a repository administrator must enable code scanning and configure a ruleset requiring code-scanning results. Availability can depend on the repository's GitHub plan and visibility.

## Dependabot updates

`.github/dependabot.yml` checks npm packages, GitHub Actions, and the Docker base image weekly. It opens update pull requests; it does not enable Dependabot vulnerability alerts or security updates.

An administrator must enable Dependabot alerts and security updates in the repository's Security settings if those features are required. These alerts are separate from version update pull requests.

## Reporting a vulnerability

See the repository's `SECURITY.md` for the supported process for reporting security issues.