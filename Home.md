# Project Overview

[![CI](https://github.com/Mourtadha/Test.MBC/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Mourtadha/Test.MBC/actions/workflows/ci.yml)
[![CodeQL](https://github.com/Mourtadha/Test.MBC/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/Mourtadha/Test.MBC/actions/workflows/codeql.yml)
[![Playwright E2E](https://github.com/Mourtadha/Test.MBC/actions/workflows/e2e.yml/badge.svg?event=workflow_run)](https://github.com/Mourtadha/Test.MBC/actions/workflows/e2e.yml)
[![Docker image](https://github.com/Mourtadha/Test.MBC/actions/workflows/docker.yml/badge.svg?event=workflow_dispatch)](https://github.com/Mourtadha/Test.MBC/actions/workflows/docker.yml)
[![Release](https://github.com/Mourtadha/Test.MBC/actions/workflows/release.yml/badge.svg?event=push)](https://github.com/Mourtadha/Test.MBC/actions/workflows/release.yml)

Monaco Black Cars is a French-language website for a private chauffeur service in Monaco and the French Riviera. The application is built with Next.js App Router, React, TypeScript, and Tailwind CSS.

## Main features

- Company, chauffeur, service, and pricing information.
- Vehicle fleet pages, including a page for each vehicle.
- A reservation request form with optional vehicle preselection through the `vehicleId` query parameter.
- Contact links, structured metadata, a sitemap, and a robots file.

The reservation form currently provides client-side confirmation only. It does not send the request to a backend service.

## Application routes

| Route | Purpose |
| --- | --- |
| `/` | Home page |
| `/a-propos` | Company information |
| `/chauffeur` | Chauffeur information |
| `/contact` | Contact details |
| `/reservation` | Reservation request form |
| `/services` | Service descriptions |
| `/tarifs` | Pricing information |
| `/vehicules` | Vehicle fleet |
| `/vehicules/[slug]` | Vehicle details |
| `/privacy` | Privacy policy |
| `/terms` | Terms of use |
| `/robots.txt` | Crawler rules |
| `/sitemap.xml` | Search-engine sitemap |

## Source layout

- `app/` contains routes, the root layout, and global styles.
- `components/` contains shared UI components.
- `lib/content.ts`, `lib/site.ts`, and `lib/vehicles.ts` contain site content and data.
- `public/` contains static assets.
- `docs/wiki/` contains the English project documentation.

## Further reading

- [Development and testing](Development.md)
- [CI and automation](Automation.md)
- [Releases and Docker](Release-and-Docker.md)
- [Security and dependencies](Security-and-Dependencies.md)