# Phloem-AI PR Test

A GitHub Action that builds your web app on every pull request, tests the running app with the Phloem agent (v0.1.7), and posts the report as a PR comment.

## Requirements

- A web app that can build and run on an `ubuntu-latest` runner
- A Phloem auth token from https://phloem-ai.netlify.app

## Setup

1. In your repository, open **Settings > Secrets and variables > Actions > New repository secret**. Name it `PHLOEM_PAT` and paste your token.
2. Create `.github/workflows/phloem.yml`:

```yaml
name: Phloem
on: pull_request

permissions:
  contents: read
  pull-requests: write

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v6
      - uses: phloem-ai/phloem-action@main
        with:
          start-command: npm start
          auth-token: ${{ secrets.PHLOEM_PAT }}
```

3. Adjust the commands and URL for your app, commit, and open a pull request.

## How it works

The action builds the pull request on the GitHub runner, starts it there and points Phloem at that local URL. No deployed preview is needed. Phloem tests the app as a whole; it does not yet limit testing to the changed paths.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `start-command` | Yes | | Starts your app |
| `build-command` | No | `npm ci && npm run build` | Installs dependencies and builds |
| `url` | No | `http://localhost:3000` | Where the app is served |
| `auth-token` | No | empty | Phloem token. Without it, testing is skipped |

## Examples

Vite app:

```yaml
        with:
          build-command: npm ci && npm run build
          start-command: npm run preview -- --port 3000 --strictPort
          auth-token: ${{ secrets.PHLOEM_PAT }}
```

If your app needs environment variables or a database, set them up in your workflow before the Phloem step. Use test data only.

## Results

The report appears as a PR comment and in the job summary. Comments are cut off at 60,000 bytes. The bot updates its previous comment, which may be one from another workflow that also uses `github-actions[bot]`.

## Fork pull requests

By default, forks don't receive your secrets and get a read-only token. The app is built, but AI testing and the PR comment are skipped. Do not switch to `pull_request_target` to work around this.

## Privacy and security

Phloem sends prompts and page observations to its hosted backend. Don't use production credentials or confidential data. Anyone who can push a branch to your repository can potentially access the token.

## Troubleshooting

| Problem | Check |
|---|---|
| App never becomes ready | `start-command` and `url`; see the app log in the job output |
| Testing skipped | The `PHLOEM_PAT` secret exists and is passed as `auth-token` |
| Comment fails with a permission error | `pull-requests: write` is in the workflow |
| Chromium fails to launch | The install log; system libraries may be missing |
