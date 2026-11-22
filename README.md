# gh-workflows

Reusable GitHub Actions workflows shared by my repos. Callers keep the trigger (`on:`) and their own config files. The logic lives here.

| Workflow | Does | Caller trigger | Caller permissions |
| --- | --- | --- | --- |
| `node-ci.yml` | Format, lint, typecheck, build, test with npm, pnpm, yarn or bun | `pull_request` | default |
| `lint-pr-title.yml` | Checks that PR titles follow Conventional Commits | `pull_request` (`opened, edited, synchronize, labeled, unlabeled`) | `pull-requests: write` |
| `pr-labeler.yml` | Labels PRs from the caller's `.github/labeler.yml` | `pull_request_target` | `contents: read`, `pull-requests: write` |
| `pr-size-labeler.yml` | Labels PRs by size (`size/xs` ... `size/xl`) | `pull_request` | `contents: read`, `pull-requests: write`, `issues: write` |
| `dependabot-auto-merge.yml` | Auto-merges Dependabot minor and patch updates | `pull_request` | `contents: write`, `pull-requests: write` |
| `sync-labels.yml` | Syncs labels from the caller's `.github/labels.yml` | `push` to `main` on that file | `contents: read`, `issues: write` |
| `release-please.yml` | Release PRs and tags. Publishing stays in the caller | `push` to `main` | `contents: write`, `pull-requests: write` |
| `deploy.yml` | Builds the Dockerfile, pushes to GHCR, redeploys on Dokploy over Tailscale | `push` to `main` | `contents: read`, `packages: write`, `id-token: write` |

The `.github/actions/setup` composite action (Node, package manager, cache and install) can also be used directly in any job.

A called workflow can only narrow the permissions the caller grants, so the caller must grant the ones in the table.

## Versioning

Callers use `@v1`. After merging changes:

```sh
git tag -f v1 && git push -f origin v1
```

Breaking changes (renamed inputs, removed workflows) go to `v2`. `node-ci.yml` uses `setup@v1`, so `v1` has to point to a commit where both are compatible.

## Callers

The examples are the actual `santux` setup.

### Pull request

```yaml
name: Pull Request

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}

jobs:
  ci:
    uses: nicosantux/gh-workflows/.github/workflows/node-ci.yml@v1
    # Every input is optional. An empty *-script skips it:
    # with:
    #   package-manager: pnpm
    #   node-version-file: .nvmrc
    #   typecheck-script: ''
```

Check names become `<caller job> / <job name>`, so required status checks are `ci / Format`, `ci / Lint`, `ci / Build` and `ci / Test`.

### PR housekeeping

```yaml
name: PR checks

on:
  pull_request:
    types: [opened, edited, synchronize, labeled, unlabeled]

jobs:
  title:
    uses: nicosantux/gh-workflows/.github/workflows/lint-pr-title.yml@v1
    permissions:
      pull-requests: write
  size:
    if: github.event.action == 'opened' || github.event.action == 'synchronize'
    uses: nicosantux/gh-workflows/.github/workflows/pr-size-labeler.yml@v1
    permissions:
      contents: read
      pull-requests: write
      issues: write
  dependabot:
    if: github.event.action == 'opened' || github.event.action == 'synchronize'
    uses: nicosantux/gh-workflows/.github/workflows/dependabot-auto-merge.yml@v1
    permissions:
      contents: write
      pull-requests: write
```

```yaml
name: Pull Request Labeler

on: pull_request_target

jobs:
  labeler:
    uses: nicosantux/gh-workflows/.github/workflows/pr-labeler.yml@v1
    permissions:
      contents: read
      pull-requests: write
```

### Labels

```yaml
name: Sync labels

on:
  push:
    branches: [main]
    paths: [.github/labels.yml]

jobs:
  sync:
    uses: nicosantux/gh-workflows/.github/workflows/sync-labels.yml@v1
    permissions:
      contents: read
      issues: write
```

### Release and publish

npm trusted publishing checks the caller's workflow file name, so keep this file as `release-please.yml`.

```yaml
name: Release Please

on:
  push:
    branches: [main]

jobs:
  release:
    uses: nicosantux/gh-workflows/.github/workflows/release-please.yml@v1
    permissions:
      contents: write
      pull-requests: write

  publish:
    needs: release
    if: needs.release.outputs.releases-created == 'true'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@v7
      - uses: pnpm/action-setup@v6
      - uses: actions/setup-node@v7
        with:
          node-version-file: .node-version
          cache: pnpm
          registry-url: https://registry.npmjs.org
      - run: npm install -g npm@latest
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
      - run: npm publish --provenance
        working-directory: packages/eslint-config
        if: fromJSON(needs.release.outputs.release)['packages/eslint-config--release_created']
      - run: npm publish --provenance
        working-directory: packages/oxc-config
        if: fromJSON(needs.release.outputs.release)['packages/oxc-config--release_created']
      # last, so a published CLI never asks the registry for a config package that failed to publish
      - run: npm publish --provenance
        working-directory: packages/cli
        if: fromJSON(needs.release.outputs.release)['packages/cli--release_created']
```

### Deploy to Dokploy

Secrets `TS_CLIENT_ID`, `TS_AUDIENCE` and `DOKPLOY_API_KEY` go in the app repo. The `app-wizard.sh` script in `vps-configuration` sets them and writes this file.

Every GitHub Variable of the app repo is passed to `docker build` as `--build-arg`. Use them only for public build-time values (`VITE_*`, `NEXT_PUBLIC_*`, `PUBLIC_*`) and declare each one with `ARG` in the Dockerfile before the build step; undeclared ones are ignored. Runtime variables and secrets go in Dokploy > Environment.

```yaml
name: deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    uses: nicosantux/gh-workflows/.github/workflows/deploy.yml@v1
    with:
      vps-host: <vps-magicdns-name>
      application-id: <dokploy-application-id>
      vars: ${{ toJSON(vars) }}
    permissions:
      contents: read
      packages: write
      id-token: write
    secrets: inherit
```

## What stays in each repo

- `.github/dependabot.yml`: GitHub reads it only from the repo itself.
- `.github/labeler.yml`, `.github/labels.yml`, `release-please-config.json` and `.release-please-manifest.json`: they depend on each repo's layout. `labels.yml` must include the size labels and `autorelease: pending`, which these workflows use.
