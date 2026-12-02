Last updated: 2026-12-02 (gap-analysis batch 10 added: Heavy Metal Knitting World Championship, World Beard and Moustache Championships, World Dominoes Championship, World Hula Hoop Championship, Catan World Championship, Carcassonne World Championship, Mental Calculation World Championship, World Paper Airplane Championship, Punkin Chunkin, Cold Water Swimming Championships — 10 pages with license-verified Commons images; entries 1434 -> 1444, double build idempotent; AUDIT.md row 37).

## Project intent — where suggestions come from

The mission behind this collection: **celebrate the whole spectrum of human
competition** — global professionalism and local ritual, modern leagues and
ancient traditions — because a complete picture of world sport only emerges
when it shows what people actually play, everywhere. Unknown, traditional and
culturally rooted sports and competitions get **the same care and structure**
(often better pictures, deeper rule sections and more loving sources) as the
famous ones, and to keep everything **open**: the data, the content and the
code.

The site is deliberately a place of **discovery**. Suggestions are always
welcome — they should extend this mission: make the obscure findable (search,
tags, Random button, future related-entries/favorites work), make the famous
less overwhelming in the mix, and never let an entry slide into cruelty or
cheapness (see the ethics rules in `README.md`; flag anything borderline
instead of changing it unasked). When you work a session, judge ideas against
this intent, not only against technical niceness.

## Keep this file current — binding for every session

**Every session, regardless of which model runs it, MUST update this file as
part of its task** before committing and pushing:

- Implemented something? Add it to "Current feature state" and record the
  decision (what, why, commit hash) in the "Decision history" table.
- Removed/reverted something? Move the entry from "Current feature state" to
  "Decision history" with the reason.
- New idea discussed but not implemented? Add one line to "Backlog";
  implemented backlog items get deleted from there.
- Update the "Last updated" line at the top (date + one-clause summary).
- Prompt templates in "Session prompt templates" are reference material for
  the owner — sessions must NOT edit them.

If a change touches content work (the owner may run a content-model session
separately), only entries that also concern the site/tooling belong here;
content decisions themselves are documented in the commit message of the
content commit.

## Model responsibilities (who does what)

The owner runs different models in different sessions. Every session — no
matter the model — reads the repo first and follows these conventions:

| Session type | Model used by the owner | Scope |
| --- | --- | --- |
| Design | GLM 5.3 Flash | Site appearance/UX: `assets/`, page templates in `tools/generate_site.py` |
| Content | Mistral Large 4 | `content/*.md`, `data/` (descriptions/tags), facts, sources, images |
| Coding | DeepSeek V4.1 Flash | Point fixes in `tools/`, `assets/app.js`, build/QS details |
| Architecture | GLM 5.3 | Larger structural changes; plan first, wait for approval |

Handovers between session types happen through pushes to `main` plus the
entries in this file: the next session reads the current state from the repo
(this file, `README.md`, `CONTRIBUTING.md`) and the commit history.

## Current feature state (live on the site)

### Index (`index.html`)
- Live search, A–Z quick filter, YouTube search link per entry.
- Category tag chips: 19 tags (`data/descriptions.csv` column `tags`,
  passed through `sports.csv`), multi-select OR, combinable with search and
  A–Z filter; chips show per-category counts.
- 🎲 Random sport button: jumps to a random entry; respects active filters
  (falls back to all entries when the filter yields nothing visible).
- "Reset filters" control: clears search, A–Z selection and chips in one click.
- Share menu in the header (same position and behavior as on detail pages;
  share text is the site title, not duplicated).

### Detail pages (`sports/<slug>.html`)
- Exactly the five H2 sections (Basic Information, Rules, History, Sources,
  Important Links) with numbered color-matched badges (CSS counters, uses the
  section's own color via `currentColor` — no separate palette).
- Sticky section TOC that pins only after the user scrolls past it.
- Reading time ("≈ N min read") from the article word count (200 wpm).
- "Last reviewed: YYYY-MM-DD" in the footer, generated from the last commit
  that touched the content file (git log at build time; index footer shows
  the most recent date across all entries).
- Share menu: Mastodon (instance chooser) and Bluesky first, then X,
  WhatsApp, Signal (mobile app link `sgnl://`), Telegram, Facebook, LinkedIn,
  Email, plus Copy link. Server-rendered links (canonical URL + page title),
  Escape/outside-click close, hidden in print.
- Images: verified intrinsic dimensions (`data/image_sizes.csv` cache,
  fetched via the Commons API with proper User-Agent + backoff/retry) →
  width/height attributes, `loading="lazy"`, `decoding="async"`, no layout
  shift. Each image + its "Figure:" caption paragraph is paired into a
  `<figure class="img-pair">` at the image's original position; subtle
  shadow. Full-width single figures (the former two-up grid was removed by
  owner decision — see history below).
- Lightbox: clicking an article image opens it enlarged in a dark overlay,
  fitted to the window height (width proportional; Wikimedia sources
  upgraded to width=640), APA caption shown below; second click or Escape
  closes; body scroll frozen while open.
- OG/Twitter meta per page (first Commons photo as preview image) + canonical
  URLs; generic OG on the index.
- Site-wide favicon: ball emblem (`assets/img/favicon.svg` + 32 px PNG +
  180 px apple-touch PNG), regeneratable via `tools/make_favicon.py`.
- Skip link, aria-labeled theme toggle (with `aria-pressed`), print
  stylesheet (nav chrome hidden, black on white, no breaks inside
  sections/images).

## Design conventions (binding for site work)

- **One active session at a time.** The owner works sequentially across
  chats (design / content / coding models), never in parallel. If a push is
  rejected: pull, rebuild (`build_data.py` + `generate_site.py`), push again.
  Never force-push to main.
- **Atomic, revertible commits.** Every feature/fix/decided-removal is its
  own commit so `git revert <hash>` can undo it individually. History on
  main is never rewritten; corrections go forward.
- **Screenshot-safe components.** Anything scroll-positioned (progress bar,
  back-to-top, pinned TOC) must be invisible/at rest at scroll position 0 so
  full-page screenshots stay clean, and must be hidden in print styles.
- **Mobile matters.** All layout work must fit 412 px CSS width (Samsung
  A51 test device): tables wrap instead of scrolling, text is left-aligned
  on narrow screens, images can never overflow (`min-width: 0`, `max-width`
  guards), `text-size-adjust: 100%` prevents Firefox font boosting. Desktop
  styles stay untouched (changes live inside media queries).
- **Desktop look is stable.** Visual changes should not alter the established
  desktop appearance (colors, justified text on wide screens, section card
  design) unless the owner explicitly asks.

## Decision history (what and why)

| Decision | Commit | Note |
| --- | --- | --- |
| Random sport button | `419be31` | respects filters |
| "Last reviewed" footer dates | `58d1227` | generated from content commits |
| Tag chips + tags column | `be5ab0f` | 19 categories, all 798 entries tagged |
| Sticky TOC, favicon, OG meta, a11y/perf | `9785a79` | incl. `data/image_sizes.csv` |
| Group 1 quick wins (numbers, progress bar, back-to-top, copy anchors, reading time, stats line, reset) | `9473028`…`1d2aa40` | one commit each |
| Group 2 (share menu, in-page search, image grid, display font) | `631cbfe`…`0875782` | one commit each |
| Fixed image-loss regression in figure pairing | `9cbe3c4` | figures inserted in place + try/catch guards |
| In-page search REMOVED (owner: was too much) | `614dfb6` | browser search is enough |
| Full-width images, two-up grid REMOVED (owner prefers journalistic flow + readability) | `585cdbd` | figure pairing, shadows and lightbox kept |
| Lightbox added | `e958b31` | fits window height, APA caption in overlay |

## Backlog (discussed, not implemented — owner may pick anytime)

- "Related entries" box at the end of detail pages, derived from tag overlap.
- Category icons/emoji in the index.
- Favorites via `localStorage` (star per entry, "show favorites" filter).
- Lightbox keyboard operability (`tabindex` on images + Enter to open).
- Optional: re-enable a grid only for 3+ consecutive images (full-width for 2).
- All skeleton entries filled as of 2026-11-26 (batch 9 completed the last 19). Historical note: the skeletons (added 2026-11-25: athletics/swimming/gymnastics/cycling/skiing/skating/shooting disciplines, para sports, and other missing sports, plus Baiga and Audaryspak from the Kazakh equestrian games) with full content, images and sources; batches done so far: batch 1 (14 running events: 100m/200m/400m/800m/1500m/5000m/10000m, half marathon, marathon, ultramarathon, trail running, cross country, 4x100m/4x400m relays), batch 2 (15 pages: 100m/110m/400m hurdles, 20km/35km/50km race walk, high jump, pole vault, long jump, triple jump, shot put, discus throw, javelin throw, hammer throw, 3000m steeplechase — incl. the 2026 switch to half marathon/marathon race walk) and batch 3 (11 aquatics/water pages: freestyle, backstroke, breaststroke, butterfly and individual medley swimming, marathon swimming, cliff diving, water skiing, water-ski slalom, jet-ski racing, kayak cross) and batch 4 (11 gymnastics pages: artistic gymnastics, floor exercise, vault, uneven bars, balance beam, pommel horse, still rings, parallel bars, horizontal bar, cheerleading, dancesport) and batch 5 (15 cycling/winter pages: BMX freestyle park, mountain bike marathon (XCM), road cycling time trial, para-cycling, track cycling 1 km and 500 m time trial, individual pursuit, individual sprint, alpine skiing combined (2026 team combined), luge doubles, snowboard parallel slalom, synchronized skating, telemark skiing, para alpine skiing, para cross-country skiing) and batch 6 (4 shooting pages: 25m pistol, 50m pistol, 50m rifle prone, double trap — ISSF; 2026 World Championship in Doha, 2026 World Cup series, Paris 2024 results) and batch 7 (14 pages: para archery, para athletics, para biathlon, para judo, para powerlifting, para rowing, para shooting, para snowboard, para swimming, para taekwondo, para triathlon, plus grass skiing, ice dancing and wheelchair racing — IPC/World Archery/World Para Athletics/IBU/IBSA/WPPO/World Rowing/WSPS/FIS/World Taekwondo/World Triathlon/ISU; Milano Cortina 2026 Paralympics and Olympics, Paris 2024 Paralympics, 2025–2026 world championships) and batch 8 (15 pages: aikido, eskrima/arnis, makruk (SEA Games 2025 medal sport), valencian pilota, rackets, Choctaw stickball, baiga, audaryspak, boomerang throwing, mancala, minigolf, kickball, indoor cricket, american handball/wallball (2026 World Wallball Championships NYC), beach basketball/FIBA 3x3 (2026 World Cup Warsaw) — IAF/WEKAF/FPV/T&RA/WMF/WAKA/WICF/USHA/FIBA/IFBA/Oware Society/e-history.kz; 30 Commons images, image cache 1201) and batch 9 (19 pages: candlepin/duckpin bowling, demolition derby, free solo climbing, freestyle/guts frisbee, international rules football, laser tag, powerchair hockey, rallycross, rodeo (2025 NFR champions incl. Stetson Wright all-around and Kassie Mowry barrel racing), squash tennis, stock car racing (2026 NASCAR: Chase returned, Larson 3rd title), street fighter (EVO 2026 SF6: MenaRD), street skateboarding (Paris 2024 scoring; Nishiya/Yoshizawa/Leal), super smash bros (Supernova 2026: Sparg0), tekken (EVO 2026: Arslan Ash 8th title), tree climbing (ITCC 50th anniversary 2026), vert skateboarding (2026 Worlds Asunción: Khury; Hawk 900, Trew first female 900) — 40 Commons images, image cache 1241).
- Work through the related-sports groups in `data/related_groups.md` one by one to add cross-links in the texts (boules family, football codes, racket sports, athletics disciplines, para sports, ...).

| Share menu extended to the index header | `78d4913` | identical position/behavior as detail pages |
| Header stats line reduced to "last content update" | `6200a44` | owner request 2026-11-29: category/photo counts removed from the header |
| Header stats line REMOVED entirely | this commit | owner request 2026-11-29: redundant — index footer already shows "Last reviewed: <date>" (same value); .stats-line CSS rule removed too |
| Lure Coursing removed; standing do-not-add ban list in ETHICS-FLAGGED.md | this commit (2026-12-01) | owner decision 2026-12-01: ethics-flagged entry removed completely (list row, CSV row, content page, 14 inbound links); ban list prevents re-review of buzkashi/kok-boru/kokpar, ferret legging, greyhound racing, lure/live-hare coursing in future gap analyses; 1352 -> 1351 entries |
| Gap-analysis batch 1: 6 athletics discipline entries added | this commit (2026-12-01) | owner-approved candidate list B (athletics part): 3000m Run, Mixed 4x100m/4x400m Relays, Mixed Marathon Race Walk Relay, 10000m Race Walk, 2000m Steeplechase; 8 new Commons images, licenses API-verified; 1351 -> 1357 entries |
| Gap-analysis batch 2: 10 aquatics entries added | this commit (2026-12-01) | owner-approved candidate list B (aquatics/diving part); 11 new Commons images, licenses API-verified; 1357 -> 1367 entries |
| Gap-analysis batch 3: 9 strength/Highland entries added | this commit (2026-12-01) | owner-approved candidate list B (strongman + Highland part); slug convention for apostrophes applied (apollon-s-axle, farmer-s-walk); 9 new Commons images, licenses API-verified; 1367 -> 1376 entries |

## Session prompt templates

The repo (README, CONTRIBUTING, this file) carries the context — prompts only
need the task, preferences and scope. Pick the short template that fits:

### Content (Mistral Large 4)
```
Project: sports-and-competitions (main, push directly). First read README.md,
CONTRIBUTING.md and MAINTENANCE.md — they are binding.
Task: deepen content for <sport(s) or list positions N–M>, <specific wishes>.
Full standard workflow: verify facts, deepen all 5 H2 sections, APA-7 sources,
hotlinked images with captions/Figure Index, double build (798), commit
"Expand and deepen content for <sport(s)>", push, check Pages build.
```

### Design (GLM 5.3 Flash)
```
Project: sports-and-competitions (main, push directly). Read README.md +
MAINTENANCE.md first — design conventions (mobile 412px, screenshot-safe,
isolated revertible commits) are binding.
Task: <design change>. Ship as one isolated commit.
```

### Coding (DeepSeek V4.1 Flash)
```
Repo: sports-and-competitions. Files/behavior: <exact file or symptom>.
Task: <what should change>, definition of done: node --check, double build 798,
isolated commit, push, Pages check.
```

### Architecture (GLM 5.3)
```
Project context: see README.md + MAINTENANCE.md in the repo.
Goal: <target state>. Constraints: static GitHub Pages setup, single-session
workflow, reversible atomic steps.
First propose a plan with the concrete file changes; wait for approval
before editing.
```

## Build & QA quick reference

```
python3 tools/build_data.py && python3 tools/generate_site.py   # expect 798 entries
python3 tools/build_data.py && python3 tools/generate_site.py   # double build = idempotent check
node --check assets/app.js                                       # JS syntax gate
git push origin main
gh api repos/geekofix/sports-and-competitions/pages/builds/latest --jq '{status, commit}'

Gotcha: if the repo is ever switched to private, GitHub **auto-disables Pages** and switching back to public does NOT re-enable it (GET /pages returns 404, no builds). Re-enable manually: *Settings → Pages → Source: Deploy from a branch → Branch `main`, Folder `/ (root)` → Save*; a build is then queued automatically (can take a few minutes). Verify with the pages/builds/latest command above once it returns a build again.
```

Note: `generate_site.py` reads the image-dimension cache (offline from
`data/image_sizes.csv`) and refreshes it via the Commons API only when new
images appear — page builds after content additions may take a moment.
