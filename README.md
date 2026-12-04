# Muneris Tools

Public catalog and documentation hosting: https://tools.muneris.cloud/

## Provider-owned content, generic site

The site must not know any specific tool's commands, release process, package manager,
platform, or response format. Providers own that information. This repository only
transports, validates, renders and hosts their public bundles.

`site/tools/<slug>/` holds one provider bundle. The build discovers every folder with
`tool.json`; no product-specific conditionals or tests belong in the renderer.
Never hand-edit generated `site/_site/`.

### Bundle contract

- `tool.json`: name, icon, description, features, runtime, license, order, and optional
  `agentGuidance`. The provider chooses their values.
- `README.md`: overview; other top-level Markdown documents become tabs. Frontmatter
  `title` and `order` specify their labels/order. Providers choose which files exist.
- `CHANGELOG.md`: provider-authored history; versions need not follow a site-specific format.
- `release.json`: optional release information. Its presence marks a released tool.
- `screenshots/`: optional reviewed public images. Filenames set gallery order/captions.

The site publishes these files verbatim and generates a navigation index at `llms.txt`.
Provider guidance is carried into that index without inferring commands or behavior.
Links within provider documentation must already point to their intended destination.

### Installation actions

Providers supply display-ready actions in `release.json`:

```json
{
  "version": "provider-version",
  "date": "2026-10-06",
  "actions": [
    { "type": "command", "label": "Install", "text": "provider-owned installation command" },
    { "type": "link", "label": "Project page", "url": "https://example.com/project" }
  ]
}
```

The renderer displays command text; it never executes it. Link actions optionally
set `download: true` and `description`. Labels, commands, package/version choices,
URLs and download behavior belong to the provider. Links must be credential-free
HTTPS; unknown action kinds or malformed data fail validation. An explicit empty
`actions` array displays no installation action.

For existing providers only, a legacy `release.json.url` without an `actions` array
is rendered as a download, with `tool.json.asset` as its caption. This is a generic
compatibility adapter, not an executable/package-manager detector. Providers should
supply actions when adopting the current contract.

Icons: `printer`, `terminal`, `kds`, `sync`, `gauge`, `key`.
Markdown frontmatter example:

```markdown
---
title: Commands
order: 2
---

# Commands
```

## Publishing a provider bundle

Each provider publishes its own bundle. Its release pipeline commits the bundle to
`site/tools/<slug>/` on `main`; that push triggers `.github/workflows/pages.yml`, which
tests, builds and deploys the site. There is no polling, registration file or pull
request in this repository.

The provider decides when to publish, which release to describe and what docs and
actions to include. It must commit only its own slug folder, and only reviewed public
content: never credentials, runtime state, logs, private references or customer data.
Review screenshots and their metadata before publishing.

The pipeline needs a credential with write access to this repository's contents. A push
made with a workflow's default `GITHUB_TOKEN` does not trigger the Pages build, so use
a personal access token, deploy key or GitHub App token.

The build validates every bundle and fails on malformed data, so a bad bundle blocks
the deploy rather than reaching the site.

## Local checks

```sh
cd site
npm ci
npm test
npm run build
```

The generated site is `site/_site/index.html`. Tests use synthetic provider contracts,
not assumptions about specific catalog products.
