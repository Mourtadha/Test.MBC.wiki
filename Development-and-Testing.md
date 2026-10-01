# Development and Testing

## Requirements

- Node.js 22
- npm

Install dependencies and start the development server:

```sh
npm ci
npm run dev
```

The site is available at `http://localhost:3000`. Set `NEXT_PUBLIC_SITE_URL` before building when deploying to a different domain.

## Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Generate Next.js route types and run TypeScript checks |
| `npm run test` | Run Vitest unit tests |
| `npm run test:coverage` | Run unit tests and produce text, LCOV, and HTML coverage reports |
| `npm run build` | Create a production standalone build |
| `npm run test:e2e` | Run Playwright browser tests in headless Chromium |

Unit tests live in `tests/`. Coverage output is written to `coverage/`.

## End-to-end tests

Playwright tests live in `e2e/`. Install the Chromium browser and its operating-system dependencies, build the app, and run the tests:

```sh
npx playwright install --with-deps chromium
npm run build
npm run test:e2e
```

The Playwright web server prepares the standalone build's `public/` and `.next/static/` assets before starting it. Tests cover navigation from the home page to reservations and submitting a valid request with a preselected vehicle. Traces are retained when a test fails; the CI workflow also uploads the HTML report.