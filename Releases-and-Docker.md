# Releases and Docker

## GitHub releases

`release.yml` runs when a tag matching `v*` is pushed. It installs dependencies, builds the standalone Next.js app, packages the runtime files into `monacoblackcar-<tag>.tar.gz`, and creates a GitHub release with generated notes.

Example:

```sh
git tag v1.0.0
git push origin v1.0.0
```

After extracting the archive, run `node server.js` from its root. The server listens on port `3000` by default; `PORT` and `HOSTNAME` can be overridden.

## Docker image

The root `Dockerfile` uses a multi-stage Node.js 22 Alpine build and runs the standalone server as a non-root user on port `3000`.

The `Docker image` workflow is manual (`workflow_dispatch`). It always builds the image; the `publish` input defaults to `false`. Set it to `true` to publish to GitHub Container Registry (`ghcr.io`) with `sha-<commit>` and `latest` tags. The workflow requires package write permission to publish.