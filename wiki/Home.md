<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v6.1.0/dist/crests/fluxon-ridge-512.png" alt="Fluxon Ridge crest" width="96">

# Fluxon Ridge Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  DATA["data/ + 02_substance/<br/>Claims Register"] --> WEB["Colorado-Startups/website<br/>@cs/region"]
  WEB --> LIVE["fluxon-ridge.coloradostartups.org<br/>+ /mcp"]
  LIVE --> PAGES["GitHub Pages<br/>/map/ + Quality"]
  LIVE --> SS["Colorado-Startups/satellite-sling<br/>Project #72"]
```

[![Map of Fluxon Ridge](https://coloradostartups.org/maps/fluxon-ridge.svg)](https://colorado-startups.github.io/fluxon-ridge/map/)

## Live KPIs

| Metric | Value | Source |
| --- | --- | --- |
| Live domain | [`fluxon-ridge.coloradostartups.org`](https://fluxon-ridge.coloradostartups.org) (`HTTP/2 200`, `/mcp`) | Cloudflare Worker (`spacepeak`) |
| Corridor | Mesa Ridge and Austin Bluffs (Colorado Springs and Fountain) | [`README.md`](https://github.com/Colorado-Startups/fluxon-ridge#readme) |
| GitHub Pages | [`colorado-startups.github.io/fluxon-ridge`](https://colorado-startups.github.io/fluxon-ridge/) | `.github/workflows/pages.yml` |
| Joint moonshot | [`Colorado-Startups/satellite-sling`](https://github.com/Colorado-Startups/satellite-sling) ([Project #72](https://github.com/orgs/Colorado-Startups/projects/72), [Pages](https://colorado-startups.github.io/satellite-sling/)) | Live open-source repo |
| Brand & Hero Agents | [`brand@v6.1.0`](https://github.com/Colorado-Startups/brand/releases/tag/v6.1.0) (Decisions 147, 152, and 153); `#001970` Navy floor | [Brand guide](https://colorado-startups.github.io/brand/) |
| Project tracking | [Project #11](https://github.com/orgs/Colorado-Startups/projects/11) · [Issues](https://github.com/Colorado-Startups/fluxon-ridge/issues) · [Discussions](https://github.com/Colorado-Startups/fluxon-ridge/discussions) | Live trackers |

## How to edit this wiki

| Step | Detail |
| --- | --- |
| Source | Edit Markdown under [`wiki/`](https://github.com/Colorado-Startups/fluxon-ridge/tree/main/wiki) via pull request |
| Publish | [`.github/workflows/wiki.yml`](https://github.com/Colorado-Startups/fluxon-ridge/blob/main/.github/workflows/wiki.yml) mirrors `wiki/` on merge to `main` |
| Direct edits | Restricted to collaborators; PRs keep pages versioned and linted |

## Canonical docs

- [`README.md`](https://github.com/Colorado-Startups/fluxon-ridge#readme)
- [`docs/START-HERE.md`](https://github.com/Colorado-Startups/fluxon-ridge/blob/main/docs/START-HERE.md)
- [`00_project_system/MASTER_PLAN.md`](https://github.com/Colorado-Startups/fluxon-ridge/blob/main/00_project_system/MASTER_PLAN.md)
- [`02_substance/claims_register.md`](https://github.com/Colorado-Startups/fluxon-ridge/blob/main/02_substance/claims_register.md)
- [`CONTRIBUTING.md`](https://github.com/Colorado-Startups/fluxon-ridge/blob/main/CONTRIBUTING.md)
