# ai-sdk.pro Container Worker

This repository contains the Cloudflare Container Worker deployed as `container`.

- Staging runtime: https://container.ai-sdk-pro.workers.dev/
- Cloudflare account: `81586cba2b970316c2e48877328f9e0d`
- Container class: `MyContainer`
- Container image: built from `Dockerfile`
- Main platform service binding: `container_sdk_pro` → service `container`, entrypoint `MyContainer`
- Git source: https://github.com/z-ey3eiei/ai-sdk.pro-tagname

## Build flow

Each push to `main` checks out the exact Git commit SHA, installs dependencies, type-checks and builds the container image with Wrangler, runs Vitest, then deploys the `container` Worker. Branch previews are not configured.

The GitHub Actions deployment step needs a repository secret named `CLOUDFLARE_API_TOKEN` with Worker and Container deployment permission in the Cloudflare account above. The account ID is pinned in `wrangler.jsonc` and the workflow.

## Local commands

- `npm ci`
- `npm run check`
- `npm test`
- `npm run deploy`
