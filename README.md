# Fluxon Ridge

<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v6.1.0/dist/crests/fluxon-ridge-512.png" alt="Fluxon Ridge crest" width="72">

| | |
| --- | --- |
| What | [fluxon-ridge.coloradostartups.org](https://fluxon-ridge.coloradostartups.org) and its speculative thesis: the Satellite Sling, an electromagnetic mass driver bored through a Colorado peak to cut cost-to-orbit |
| Site | [fluxon-ridge.coloradostartups.org](https://fluxon-ridge.coloradostartups.org), built from `main` |
| Live | Since 2026-11-28, on Paul's word |
| Where it stands | The [project board](https://github.com/orgs/Colorado-Startups/projects/11) (start at Next) and [Wiki](https://github.com/Colorado-Startups/fluxon-ridge/wiki) |
| Joint project | [Satellite Sling](https://github.com/Colorado-Startups/satellite-sling) ([Project Board #72](https://github.com/orgs/Colorado-Startups/projects/72)): standalone open-source launch blueprint |
| Start | [docs/START-HERE.md](docs/START-HERE.md), then [CONTRIBUTING.md](CONTRIBUTING.md) |
| Contribute | Corrections, sources, organisations, questions and tooling welcome via [Discussions](https://github.com/Colorado-Startups/fluxon-ridge/discussions) under the [Code of Conduct](CODE_OF_CONDUCT.md) |
| Whose | Southern Colorado region, built jointly by [Colorado Startups](https://coloradostartups.org) and [Colorado Compute](https://coloradoai.us). Siblings: Photon Mountain, Plasma Prairie, Neuron Basin, Graviton Upland, Therma Mesa, Zeolite Plateau. [Brand guide (`v6.1.0`)](https://colorado-startups.github.io/brand/) |
| Hero Agents | Keepers and Colympus teammates on `fluxon-ridge.coloradostartups.org` are Hero Agents powered by AI and run by Colorado Startups, with human review (Brand Decisions 147, 152, and 153, [`brand@v6.1.0`](https://github.com/Colorado-Startups/brand/releases/tag/v6.1.0)). Coding-agent governance docs stay separate. |

**A speculative venture thesis, not an engineering proposal.** The physics is sound. The engineering is 2040s-hard. Every fact about a specific mountain in this repository is a starting point for real diligence, not a verified site assessment.

```mermaid
flowchart LR
  D["data/ and 02_substance/"] --> A["Colorado-Startups/website<br/>@cs/region build"]
  A --> S["fluxon-ridge.coloradostartups.org<br/>Workers static assets + /mcp"]
```

| Read next | For |
| --- | --- |
| [docs/DATA.md](docs/DATA.md) | Where data lives |
| [docs/CHECKS.md](docs/CHECKS.md) | What the checks do |
| [docs/RULES.md](docs/RULES.md) | The two files to understand |
| [docs/QUALITY.md](docs/QUALITY.md) | The Quality and Process pages |

[![Map of the Fluxon Ridge region around Colorado Springs and Fountain](https://coloradostartups.org/maps/fluxon-ridge.svg)](https://colorado-startups.github.io/fluxon-ridge/map/)

The region, not a launch site. Click for the live map.

## Folder map

| Folder | Holds |
| --- | --- |
| `00_project_system/` | MASTER_PLAN.md: Paul's dated decisions |
| `01_doctrine/` | voice.md and its parts. How this project writes, and what the linters enforce |
| `02_substance/` | The concept brief, and claims_register.md |
| `03_deliverables/` | The map (map/), the three infographics |
| `04_tools/` | The rules file, the checkers, the map and card-picture builders |
| `website` | Live [`fluxon-ridge.coloradostartups.org`](https://fluxon-ridge.coloradostartups.org) Astro build and `/mcp` Worker live in [`Colorado-Startups/website`](https://github.com/Colorado-Startups/website) |
| `data/` | Regional organisation YAML records (`data/orgs/`) and launch estimates |
| `docs/` | Topic docs and board-card pictures (`docs/cards/cards.json`, `04_tools/space_peak_cards.py`) |
| `LICENSES/` | The CC0 and 0BSD license texts |
| `local/` | Operational files. Gitignored; the reviewer reads every path in the diff |
| `.claude/` | Three skills, one agent, settings |
| `.github/` | CI, templates, CODEOWNERS, rulesets |
| `quality/` | Bastion Quality and Process page configs |

## License

| Part | By | Terms |
| --- | --- | --- |
| Everything Colorado Startups wrote here | Colorado Startups | Public domain under [CC0 1.0](LICENSE). Use it for anything, no credit needed |
| The code, `04_tools/` and `.github/workflows/` | Colorado Startups | Also [0BSD](LICENSES/0BSD.txt), whichever you prefer |
| Original hero painting source | Edited from a source photo by Thomson200 in `Colorado-Startups/website` | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Display font, Aileron | [Dot Colon](https://www.dotcolon.net/fonts/aileron/) | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| Body font, Atkinson Hyperlegible | [Braille Institute](https://www.brailleinstitute.org/freefont/) | [SIL OFL 1.1](https://github.com/google/fonts/blob/main/ofl/atkinsonhyperlegible/OFL.txt) |
| `CODE_OF_CONDUCT.md` | Adapted from the [Contributor Covenant 3.0](https://www.contributor-covenant.org/version/3/0/) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| The basemap tiles in `03_deliverables/map/index.html`, loaded at view time | [OpenFreeMap](https://openfreemap.org/) ([OpenMapTiles](https://openmaptiles.org/), [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright)), and its terrain from [Mapterhorn](https://mapterhorn.com/attribution) | The map displays their credit |
| The map's stored data | USGS GNIS points and US Census road lines | CC0 |

Both fonts are bundled with `fluxon-ridge.coloradostartups.org` in `Colorado-Startups/website`.
