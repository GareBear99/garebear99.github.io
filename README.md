# garebear99.github.io — root site (ready-to-push package)

**Status: prepared locally, NOT pushed. Gary creates the repo and approves the push.**

## Why this exists

AdSense (checked live in Gary's account, 2026-11-03) lists exactly one site:
`garebear99.github.io`, approval status **"Requires review"**, ads.txt **"Not found"**,
last updated Sep 24, 2026. The site was never approved because it was never
connected: the domain currently 404s (no `garebear99.github.io` repo exists),
so there is no AdSense code on it and no `ads.txt` at the domain root.

The ADMENSION repo already has a correct `ads.txt` — but it sits at
`garebear99.github.io/ADMENSION/ads.txt`, and AdSense only checks the domain
root (`garebear99.github.io/ads.txt`). That is the whole "Not found".

This package fixes both halves of "connect your site to AdSense":

1. **`ads.txt`** — `google.com, pub-5584590642779290, DIRECT, f08c47fec0942fa0`
   (publisher ID verified in the account; the `f08c47fec0942fa0` seller token is
   the standard AdSense value).
2. **`index.html`** — a real, minimal landing page for the root domain, with the
   AdSense Auto ads code (`ca-pub-5584590642779290`) installed and links to the
   ADMENSION portal, VALLIS, and the TizWildin HUB. Auto ads is ON for the site,
   so no slot IDs are needed. This page is the continuity root: it links into
   the portal, and to VALLIS at its own standalone site — the content volume
   that got the site accepted in the first place stays live.

## How to publish (Gary's step)

1. On GitHub, create a new public repo named **`garebear99.github.io`**
   (the name must match the account exactly — that is what makes it the user site).
2. Push these files to its `main` branch.
3. GitHub Pages serves user sites automatically from `main` — no extra Pages
   setting is needed (verify at Settings → Pages if unsure).
4. Confirm live: `https://garebear99.github.io/ads.txt` returns the line above,
   and `https://garebear99.github.io/` loads this page.
5. In AdSense → Sites, the site should then show ads.txt "Found" and the code
   detected. **Then** Gary requests/resubmits the review (separate approval —
   do not submit from here).

## What this does NOT do

- No slot IDs: zero ad units exist in the AdSense account, so there are no slot
  IDs to put anywhere. The manual placements in ADMENSION (`SLOT_IDS`) stay
  empty by design until Gary creates ad units; Auto ads serves in the meantime.
- No business-model change: this package is a landing page and an ads.txt, nothing more.
- Nothing here touches the ADMENSION, VALLIS, or HUB repos.

## Files

| File | Purpose |
|---|---|
| `ads.txt` | AdSense seller authorisation, domain root |
| `index.html` | Root landing page + Auto ads code + portal links |
| `router.html` | Project router — searchable/filterable directory of all 204 public repos (132 originals, 72 forks), built from the live GitHub API 2026-11-03; "Live site" links only where `garebear99.github.io/<repo>/` returned HTTP 200 live (24 repos); everything else links to its GitHub repo page only. Deep links: `?go=<slug>` or `#/<slug>` |
| `harvest-paper.pdf` | Harvest — Trading System Mathematics, 15-page PDF. Faithful render of Harvest `docs/MATHEMATICS.md` (last updated Dec 17, 2024); claims reproduced as written, no corrections. Also linked from the Harvest entry in the router |
| `<slug>/index.html` (18) | Meta-refresh redirect stubs for the flagships (FreeEQ8, ARC-Neuron-LLMBuilder, ADMENSION, RAG-Command-Center, Therum_JUCE-Plugin, XyloCore, TizWildinEntertainmentHUB, RiftAscent, Harvest) plus BrokeBot, Charm, DecaGrid, One-Shot-Multi-Shot, EdgeStack_Currency, LuciferAI_Local, lucid-terminal, Neolution, Portfolio — each points at the verified live site if one exists, otherwise at the GitHub repo page |
| `_build/projects.json` | Router data (names, descriptions, stars, groups, live-site flags) for regeneration; not linked from the site |
| `.nojekyll` | Tells GitHub Pages to serve the site as-is (no Jekyll processing) |
| `README.md` | This file |

## Notes on the router (2026-11-03)

- Gary's note that "the repos do NOT have GitHub Pages sites" turned out to be wrong for 24 of them: a live check of all 204 `garebear99.github.io/<repo>/` URLs on 2026-11-03 returned HTTP 200 for 24 repos (ADMENSION, ARC-Neuron-LLMBuilder, Blades-of-Chaos-Dossier, Charm, Cyborg-Muscle-Self-Healing, DecaGrid, EdgeStack_Currency, FreeEQ8, Hacksmith-Suit-Guide, Harvest, Instrudio, Neolution, RAG-Command-Center, RiftAscent, Robotic-Hands-Cyberverse, Robotics-Master-Controller, TRON-Physics-Engine, ThingsHappening, TizWildinEntertainmentHUB, VALLIS_Liquidity, ai-desk-meter, bottin, infinity-snip3, neovectr-snip3), each spot-checked to serve real project content. The other 180 link to GitHub only. If a repo gains a Pages site later, re-run the check and update `_build/projects.json` + `router.html`.
- BrokeBot and One-Shot-Multi-Shot have a Pages URL set as their GitHub homepage but return 404 at the repo root, so they are repo-only in the router. RAG-Command-Center's GitHub homepage field has a typo (`RG-Command-Center`); its live site is at the correctly-spelled `/RAG-Command-Center/` URL, verified 200.
- The Harvest repo itself is untouched — the PDF lives only here in root-site/.
