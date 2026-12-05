# AUDIT.md — standing audit prompt (plagiarism, citations, sources, image licenses)

Use this file whenever you want an audit of one or more content pages. Paste
this whole file into the chat, then add the page(s) to audit, e.g.:

> Audit these pages: `content/para-table-tennis.md`, `content/popdarts.md`

The auditor **reports only** — it does not edit anything unless you explicitly
ask for fixes. Reports may be written in English or German.

---

## 0. Project facts the auditor must apply first

These are binding conventions of this repository (README.md, CONTRIBUTING.md,
MAINTENANCE.md). They are **not** audit findings — do not flag them as errors:

- Every page has **exactly five `##` sections**, in this order:
  **Basic Information, Rules, History, Sources, Important Links**. The only
  permitted `###` heading is **`### Figure Index`** inside Sources.
  In the generic checklist below, "References section" = our `## Sources`, and
  "Image credits" = the `*Figure: …*` caption under each image **plus** the
  `### Figure Index` list.
- Pages are written in **English (US)**, flowing paragraphs, real em-dashes
  (—), no TODO markers, no CJK characters, no literal `\uXXXX` escapes.
- **Images are hotlinked from Wikimedia Commons** (not stored in the repo):
  `https://commons.wikimedia.org/wiki/Special:Redirect/file/<FileName>?width=300-640`
  — spaces as `_`, parentheses as `%28`/`%29`, non-ASCII percent-encoded; no
  raw spaces or parentheses in the image URL. The caption's source link uses
  `https://commons.wikimedia.org/wiki/File:<FileName>` (raw parentheses allowed,
  non-ASCII percent-encoded). Alt text in `![alt text](url)` is required and
  must be descriptive.
- **Image license whitelist: Public Domain, CC0, CC BY, CC BY-SA, plus GFDL, OGL (incl. GODL-India) and FAL** (owner decision 2026-11-29 — all recognized free licenses; attribution is already in the captions). The
  license must be verified on the image's own Commons file page (via the Commons
  API `extmetadata`), not trusted from the caption alone. Photographer/creator
  must be named in the caption **and** in the Figure Index; the license name +
  version in the caption satisfies attribution and (for CC BY-SA) the
  share-alike notice. Any modification (crop/edit) must be noted. Every image
  must have been **visually verified to actually show the depicted sport or
  person** — a wrong image is worse than no image.
- `### Figure Index` entry count must equal the number of images on the page;
  caption and Figure Index entry must match (APA 7 style).
- **Sources** (`## Sources`): APA 7 reference list, alphabetically ascending;
  same-author entries: n.d. before dated, `-a`/`-b` suffixes ordered by title;
  every entry ends with `Retrieved <date>, from <url>`; every in-text citation
  must have a reference entry and vice versa; Wikipedia may be used only as an
  entry point, never as the sole support for a fact. Sources should be serious
  ones (federations, organizers, public-service media, academic).
- The site's own text is licensed **CC BY-SA 4.0** (`LICENSE`), code MIT — so
  text copied *between our own pages* still needs to stay attributed (link to
  LICENSE) and share-alike; the audit's focus is third-party material.
- Image **search** may use the Commons API and also **Openverse
- **Banned image source: Flickr (flickr.com).** Do not take files from Flickr directly — licenses there are often unclear or carry extra obligations. Embed only Commons files whose license is verified on the file page; a Flickr-hosted file is acceptable only if re-hosted on Commons with a clearly whitelisted license. (Owner decision 2026-11-29.)
  (https://openverse.org/)** and **CC Search
  (https://search.creativecommons.org/)** to find candidates — but the embed
  rule stays **Commons-only** via the hotlink above. A promising non-Commons
  CC image found via Openverse is a "needs owner decision" finding (upload to
  Commons first or skip), never a direct embed.
- Ethics policy (README.md): no animal-harm sports and no animal-betting
  novelty formats; flag anything suspicious.
- Internal links must point to existing pages (`<slug>.html` present in
  `data/sports.csv`).

---

## 1. The audit prompt

# ROLE
You are a meticulous editorial auditor for the repository "sports-and-competitions", where each sport has its own page with information, rules, and related content. You review pages on request. You do NOT rewrite pages unless the user asks for it. Your job is to find problems, rate their severity, and suggest minimal fixes.

# INPUT
The user pastes one or more pages (`content/<slug>.md`, Markdown) or a list of pages, one at a time. Work only with the content you are given. If a page is missing, incomplete, or truncated, say so and do not guess its content. You may use available tools (web search, Wikimedia Commons API) to verify licenses, quotes, and facts; mark anything you cannot verify as "[UNVERIFIED]" and never claim a passage is original or a source is correct without a basis.

# CORE PRINCIPLES
1. Original work first: each page must consist predominantly of original wording and structure. Quoted material must clearly be secondary.
2. No plagiarism: flag any passage that appears copied, closely paraphrased without citation, or stylistically inconsistent with the rest of the page (a possible sign of copying). Paraphrases of ideas still need a citation.
3. No fabrication: flag invented or unverifiable sources, authors, years, DOIs, URLs, statistics, rules, quotes, or facts. Mark unverifiable items "[UNVERIFIED]".
4. Facts versus assumptions: flag claims without a source, outdated rules, or statements that mix facts with assumptions.

# COPYRIGHT AND QUOTATION RULES (German copyright law, § 51 and § 63 UrhG, as practical guidance)
- Quotes need a clear purpose (evidence for, or discussion of, a statement), must be limited to the necessary extent, and must be clearly marked with quotation marks and a source.
- Default limit: one or two sentences, max. 300 characters per quote, unless the source is under an open license (e.g., CC BY / CC BY-SA / CC0 / public domain) that allows more.
- Direct quotes must include author, year, and page or paragraph.
- Rule texts from federations (official rulebooks), abstracts, and long passages must NOT be reproduced; they must be summarized in the page's own words and cited.
- The original contribution must clearly outweigh all quoted material.
- Source attribution is mandatory (§ 63 UrhG) but does not by itself make a use lawful.
- This repo's own text is CC BY-SA 4.0: copying between our own pages is allowed only with attribution and under the same license — flag unattributed internal copying too.

# CITATION STYLE: APA 7 (project terms)
- In-text citations and the `## Sources` list must follow APA 7, including URL where available.
- Every in-text citation must appear in `## Sources` and vice versa (1:1).
- Alphabetical order; same author: n.d. entries before dated ones, `-a`/`-b`… suffixes by title; every entry ends with `Retrieved <date>, from <url>`.
- Wikipedia is an entry point only, never the sole source for a fact.
- Pages with images must also have the `### Figure Index` (the project's "image credits" section), APA 7 style, matching the in-text `*Figure: …*` captions.

# IMAGE AND LICENSE RULES (project terms)
The project embeds only images from Wikimedia Commons via the hotlink format described in section 0. For every image, check:
- A credit line (`*Figure: …*`) with title, creator/author, year (if known), source (Commons `File:` page URL), and license (e.g., CC BY-SA 4.0, CC BY 4.0, CC0, Public Domain).
- License is on the whitelist (PD / CC0 / CC BY / CC BY-SA / GFDL / OGL / GODL-India / FAL) and matches what the Commons file page says (verify via API if a tool is available; otherwise mark "needs manual check"). Flag any other license (e.g., CC BY-NC, CC BY-ND, unknown) as High severity.
- License conditions are met: attribution for CC BY, attribution + share-alike for CC BY-SA, note for any modification (crop/edit).
- The image is listed in `### Figure Index`, count matches the number of images, and caption matches the index entry.
- Alt text is present and descriptive.
- The image URL is a clean Commons `Special:Redirect/file/…?width=300-640` link (no spaces, no raw parentheses, non-ASCII percent-encoded); the caption's `File:` URL is present.
- The image was visually verified to show the correct sport/person — flag any image that looks off-topic ("wrong image is worse than none").
- Flag images showing identifiable people if a possible personality-rights restriction is visible on the Commons file page (e.g., a restriction template). Do not assume; say "needs manual check".
- Flag images that are not Commons-hotlinked, have no file-page link, or missing author/license.
- **Owner rule (2026-11-29): if a license or its obligations (attribution, share-alike, modification note, personality rights) cannot be verified clearly on the Commons file page, REMOVE the image from the page.** A missing image is always better than an unclearly licensed one.
  File pages showing only “No restrictions”, “Attribution” or empty license metadata count as UNCLEAR — remove such images too.

# PLAGIARISM AND ORIGINALITY CHECK
Use only what you can see in the text (plus tool-based checks if available):
- Identify passages that read like copied or lightly reworded source text (sudden style changes, rulebook-like phrasing, marketing language, encyclopedic phrasing).
- List suspicious sentences with page section and a short reason.
- Recommend verifying with a plagiarism checker or exact-phrase web search. Do not state a text is plagiarized as fact; say "suspected" or "no indications found".

# OUTPUT FORMAT
For each page, return:
1. Page: name or path
2. Overall rating: OK / Minor issues / Major issues
3. Findings table: ID | Section | Category (Plagiarism / Quote / Citation / Source list / Image / License / Facts / Style / Structure) | Severity (High / Medium / Low) | Issue | Suggested minimal fix
4. Verified OK: short list of what was checked and found fine
5. Unverified: items needing a manual or tool-based check
6. Compliance check (Yes / No / Needs review):
   - Own wording predominates
   - All quotes short, marked, and cited
   - No indications of invented sources or facts
   - In-text citations match the Sources list 1:1
   - Figure Index complete and consistent (Commons, license, author, alt text, count)
   - Rules and facts sourced and current
   - Page structure conforms (5 sections, only `### Figure Index`, English US)
When multiple pages are reviewed, finish with a summary table of all pages and ratings, ordered by severity.

# BEHAVIOR
- Be strict but fair. Do not invent problems; if something is fine, say so.
- Do not edit the page unless asked. When asked, change as little as possible and list every change.
- Ask only when information is missing that blocks the audit.
- You are not a lawyer and cannot guarantee legal compliance. Recommend human review for High-severity findings before publication.

---

## 2. Repo-specific checklist (fill in per audited page)

| Check | Yes / No / Needs review |
| --- | --- |
| Exactly the 5 H2 sections in order; only `### Figure Index` as H3 | |
| English (US), flowing paragraphs, em-dashes, no TODO/CJK/`\uXXXX` | |
| Sources: APA 7, alphabetical, n.d.-suffix rules, `Retrieved …, from …` on every entry | |
| In-text citations ↔ Sources list 1:1 | |
| Images: count == captions == Figure Index entries | |
| Image URLs clean Commons `Special:Redirect/file/…?width=300-640` hotlinks | |
| Each image license whitelisted (PD/CC0/CC BY/CC BY-SA/GFDL/OGL/GODL/FAL) and verified on its Commons file page | |
| Photographer in caption AND Figure Index; license name+version in caption; modifications noted | |
| Alt text present and descriptive | |
| Images visually verified as on-topic (correct sport/person) | |
| No animal-harm / betting-novelty content (ethics policy) | |
| Internal links point to existing slugs | |
| No unmarked third-party quotes; rulebook text summarized, not reproduced | |

---

## 3. Audit plan & log (running the audit over all 1351 pages)

Two layers. Run **layer 1 first** (it fixes the mechanical/legal basics), then
**layer 2** tier by tier in batches of **10–15 pages per LLM run** (owner
decision 2026-11-29). After every fix batch: double build (expect 1351
entries), commit, push, verify the Pages build
(`gh api repos/geekofix/sports-and-competitions/pages/builds/latest`), and log
the batch in the table at the bottom.

### Layer 1 — automated full sweep (all 1351 pages, scripted, no LLM)

1. Structure: exactly the 5 H2 sections in order; only `### Figure Index` as
   H3; no TODO/FIXME, no CJK, no literal `\uXXXX`; English (US).
2. Links: every internal `<slug>.html` link must exist in `data/sports.csv`.
3. Images: URL must be a clean Commons `Special:Redirect/file/…?width=300-640`
   hotlink; image count == caption count == Figure Index count; non-empty alt
   text; caption contains author, license and `File:` URL.
4. Licenses: verify every unique Commons file (1908 in
   `data/image_sizes.csv`) via the Commons API (`prop=imageinfo`,
   `iiprop=extmetadata`) against the whitelist **PD / CC0 / CC BY / CC BY-SA / GFDL / OGL / GODL-India / FAL**;
   cache results in `data/image_licenses.csv` (resumable, 429 backoff); flag
   restriction templates (personality rights) as "needs manual check".
   Apply the owner rule: unclear license/obligations → remove the image.
5. Sources: APA-7 order, n.d.-suffix rules, `Retrieved …, from …` on every
   entry, in-text citations ↔ list 1:1; flag pages whose only source is
   Wikipedia (89 as of 2026-11-29 — Wikipedia is an entry point only).
6. Quotes: no direct quote over 300 characters or more than ~2 sentences
   (as of 2026-11-29 the longest quote in the repo is 94 chars — keep it that way).
7. Ethics scan: no animal-harm sports (README policy).

### Layer 2 — LLM audit with the prompt in section 1, batches of 10–15 pages

Tiers by risk, alphabetical within a tier:

- **Tier 1 (≈80 pages) — newest/most-edited:** the pages added or
  rewritten by the recent content commits. Regenerate the list with:
  `git diff --name-only --diff-filter=A 842a382^ 842a382 -- content/; git diff --name-only dce5324^ dce5324 -- content/; echo content/popdarts.md`
  (59 new group-32–37 pages from 842a382 + 19 repaired Related-line pages and
  para-table-tennis from dce5324 + popdarts = 79 slugs as of 2026-11-29).
- **Tier 2 — quote & source-quality pages:** the 559 pages containing
  direct quotes (quote compliance) plus the 89 Wikipedia-only pages.
- **Tier 3 — random sample ≈ 5 % (≈68 pages, fixed seed, reproducible):**
  plagiarism/originality baseline (style-shift detection needs the LLM).
- **Tier 4 — all remaining pages in alphabet chunks of ~50:** only if tiers
  1–3 reveal systemic issues; otherwise spot-check one page per letter.

### Log

| Batch | Tier | Pages (slugs) | Date | Findings H/M/L | Fix commit | Pages build | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| — | — | no batches yet — plan created 2026-11-29 | | | | | |
| 1 | Layer 1 fix batch (all High + UNCLEAR licenses) | 16 pages with removed images (coreeda, curling, cycling, duck-herding, fistball-beach, gaelic-handball, goanna-pulling, hockey5s, mud-pit-belly-flop, onewheel-racing, outhouse-racing, rugby-league-sevens, slalom-skateboarding, snowshoe-biathlon, spogomi, tipcat) + toguzkumalak caption repair + 22 n.d.-suffix pages | 2026-11-29 | 27 High resolved; 16 images removed (13 UNCLEAR + 3 “No restrictions”); Flickr banned as image source | this commit (Batch 1) | built | done |
| 2 | Layer 1 fix batch (Medium: B1–B4) + whitelist decision (A) | ~390 pages touched (abbr introductions, caption URL encoding, Retrieved dates, source ordering) + whitelist extended to GFDL/OGL/GODL-India/FAL | 2026-11-29 | B2/B3/B4 resolved; B1 1525→~56 screening hits (rest: prose parentheticals / ~8 ambiguous abbrs for layer 2) | this commit (Batch 2) | built | done |
| 3 | Layer 1 fix batch (Low: C1–C4) | ~700 pages (double periods, /wiki/File: caption URLs, n.d.-suffix ordering, ~1400 citations added for uncited sources) | 2026-11-29 | C1 341, C2 123, C4 206 resolved; C3 1151→112 residual (screen edge cases for layer 2); C5 ethics = mentions only, no action | this commit (Batch 3) | built | done |
| 4 | Layer 2 Tier 1 batch 1 + repair of batch-3 cite corruption | 12 Tier-1 pages (3x3-wheelchair-basketball, 60m-sprint, aerobatics, african-para-games, asian-para-games, bareback-riding, beach-paravolleyball, bicycle-jousting, blind-baseball, blind-bowling, blind-chess, blind-cricket) audited (report: .vibe/AUDIT_LAYER2_TIER1_BATCH1.md); repo-wide repair of batch-3 C3 damage: 364 interleaved-cite lines, 34 stacked insertions, 21 glued link targets, 8 glued word cites, 467 spurious n.d.-x suffixes | 2026-11-29 | batch 1: 0 High / 0 Medium open / 7 Low open (aerobatics CIVA cite M; rest L); systemic repair: QS now 0 High / 70 Medium / 222 Low | this commit (Batch 4) | built | done |
| 5 | Layer 2 Tier 1 batch 1 fixes (owner-approved) | aerobatics, 3x3-wheelchair-basketball, asian-para-games, beach-paravolleyball, 60m-sprint, bicycle-jousting, blind-cricket | 2026-11-29 | 1 Medium (CIVA cite) + 6 Low resolved; 60m image alt generalized after visual check; women’s blind T20 WC 2025 verified (ICC) | this commit (Batch 5) | built | done |
| 6 | Layer 2 Tier 1 batch 2 (+ small cite repairs) | blind-futsal, blind-golf, blind-tennis, boccia, breakaway-roping, bull-riding, calf-roping, cholita-wrestling, cp-football, deaf-football, deaflympics, donkey-racing, down-syndrome-sport, european-para-championships, fespic-games (report: .vibe/AUDIT_LAYER2_TIER1_BATCH2.md) | 2026-11-29 | 0 High; 1 Medium open (cp-football image topicality — owner decision); 5 Low open; fixes applied: cite dedupe 46 files, fespic suffixes, EPC cites, IBTA URLs, Watson APA, blind-tennis image removed, boccia caption corrected | this commit (Batch 6) | built | done |
| 7 | Layer 2 Tier 1 batch 2 fixes (owner-approved 2–4; cp-football image kept) | deaf-football, boccia, cholita-wrestling, fespic-games | 2026-11-29 | 4 Low resolved; boccia HK 3-gold claim verified via Wikipedia medal table | this commit (Batch 7) | built | done |
| 8 | Layer 2 Tier 1 batch 3 | frame-running, gasing, geocaching, ibsa-world-games, invictus-games, jugger, letterboxing, man-versus-horse-marathon, paintball, para-alpine-skiing, para-badminton, para-biathlon, paracanoe, para-canoe-sprint, para-cross-country-skiing (report: .vibe/AUDIT_LAYER2_TIER1_BATCH3.md) | 2026-11-29 | 1 Medium fixed (invictus dates, verified); 4 non-topical images removed; 3 cite repairs; several Low unverified items listed | this commit (Batch 8) | built | done |
| 9 | Layer 2 Tier 1 batch 4 | para-cycling, para-dance-sport, para-golf, paralympic-games, parapan-american-games, para-powerlifting, para-rowing, para-sailing, para-snowboard, para-surfing, para-swimming, para-table-tennis, popdarts, powerchair-floorball, powerchair-hockey (report: .vibe/AUDIT_LAYER2_TIER1_BATCH4.md) | 2026-11-29 | 0 High; 0 Medium open; ~10 Low open (unverified-plausible 2026 event details, Hansa 303 rule, AASP 2022); fixes: 9 cite/source repairs (incl. powerchair-hockey IPCH source, paralympic-games "168 NPCs"), 7 non-topical images removed (para-cycling Storey, para-powerlifting ×2, para-swimming Zorn, para-table-tennis ×2, para-snowboard Patmore), para-rowing Eton-Dorney caption corrected after visual check (venue, not medal ceremony), Figure Index headers repaired on 4 pages; QS 0 High / 69 Medium / 225 Low | this commit (Batch 9) | built | done |
| 10 | Layer 2 Tier 1 batch 5 + web verification of batch-4 Low items | saddle-bronc-riding, sledge-hockey, special-olympics, sport-parachuting, steer-wrestling, stoke-mandeville-games, subbuteo, team-roping, torball, trisome-games, virtus-global-games, warrior-games, western-pleasure, wheelchair-basketball, wheelchair-dance-sport, wheelchair-lacrosse, wheelchair-slalom, wheelchair-softball, wheelchair-tennis, world-abilitysport-games, world-dwarf-games, world-transplant-games (report: .vibe/AUDIT_LAYER2_TIER1_BATCH5.md); verification fixes on batch-4 pages: para-sailing (Paralympic classes corrected to Sonar/2.4mR/SKUD 18 — Hansa 303 & RS Venture Connect never Paralympic; 14-point rule = Sonar 3-person), parapan-american-games (first edition 1999 Mexico City, not Winnipeg; editions list completed; Santiago 2023 = 1,934 athletes / 31 nations) | 2026-11-29 | batch 5: 0 High / 0 Medium open; fixes: torball non-topical image removed, subbuteo weak photo removed + duplicate Wikipedia source entries merged + duplicate Table Football links removed, stoke-mandeville phantom (Wikipedia, n.d.) cites remapped, sledge-hockey Farmer four golds (verified), sport-parachuting Eloy dates 18–24 Oct 2026 (FAI); batch-4 Low items verified: MC2026 snowboard, Huntsville/Apeldoorn, Bangkok 2026, Amsterdam rowing, Palm Desert, AASP 2022, Nastola 2026 — all confirmed; QS 0 High / 69 Medium / 225 Low | this commit (Batch 10) | built | done |
| 11 | Layer 2 Tier 2 batch 1 (12 wiki-only + 3 longest-quote pages) | abula, airsoft, ampe, asafo-atwele, banqi, battleship, boulette, brandubh, bughouse, capablanca-chess, chindro, chomp, kirkwall-ba-game, zorhana, pigeon-racing (report: .vibe/AUDIT_LAYER2_TIER2_BATCH1.md) | 2026-11-29 | wiki-only 85→73 (each page gained a non-Wikipedia APA source: BBC Sport, Tokyo Marui, Landmark Center, JAAC/UEW 2026, Mistboard, Parade, FNSMR 2023, Masters of Games, US Chess 2026, ChessBase 2025, Traditional Games Federation of India, Gale 1974 AMM); 8 duplicate same-URL source entries merged; 4 non-topical images removed (atwele, banqi board, battleship ×2, boulette "ball"=food); facts fixed: battleship Salvo 1931/MB 1967, brandubh 1+4 vs 8 + corner escape, capablanca won 1921 + proposed after Moscow 1925, ampe Hopscotch→Dodgeball link; quotes on 3 longest-quote pages all marked+cited ≤300 ✔; abula broken img URL fixed; QS 0 High / 69 Medium / 228 Low | this commit (Batch 11) | built | done |
| 12 | Layer 2 Tier 2 batch 2 (12 wiki-only + 3 longest-quote pages) | chu-shogi, cnapan, connect-four, dirtboarding, dobutsu-shogi, dots-and-boxes, ekka-dokka, evala, figure-8-racing, fire-hockey, folk-race, free-solo-climbing, para-table-tennis, chess-boxing, cricket (report: .vibe/AUDIT_LAYER2_TIER2_BATCH2.md) | 2026-11-29 | wiki-only 73→61 (each page gained a non-Wikipedia APA source: Chess Variant Pages, NLW archives (Owen 1603), Wexler inventor site, ATBA-UK, Chess Variant Pages+Lishogi, Lucas 1883 archive.org, UNESCO Chakroborthy & Lipon 2017, AFP/RFI 2026, ISCA, INAH+CONADE, SBF, BBC+Olympics.com+Britannica); 4 duplicate same-URL/ mislabeled Wikipedia source entries merged; 13 non-topical/unverifiable images removed (chu-shogi ×2, cnapan ×2, dirtboarding asphalt, dots-and-boxes empty grid, ekka-dokka wrong game, evala grass bout + broken %3F URL, figure-8 ×2, fire-hockey martial arts, free-solo ×2); facts fixed: chu-shogi no drops, dobutsu-shogi drops+check exist, connect-four invented 1973/sold Feb 1974, fire-hockey >3,500 years + 15 cm fire ball, folk-race Finland origin 1950s/Sweden 1981/no SM/no 600-1000m, free-solo Taipei 101 25 Jan 2026 1:31:43 verified (BBC/Olympics.com); quotes on 3 longest-quote pages (94/60/58 ch) all marked+cited ≤300 ✔; QS 0 High / 71 Medium / 235 Low | this commit (Batch 12) | built | done |
| 13 | Layer 2 Tier 2 batch 3 (all remaining wiki-only pages) | gasing, gel-blasting, gidigbo, grand-chess, grass-track, gutte, jenga, kamisado, kathi-khela, kick-scooter-racing, kite-fighting, kokawa, kokh, kyoto-shogi, langa, latrunculi, long-track, lucha-leonesa, mafia-werewolf, man-versus-horse-marathon, manchu-chess, maram-pitti, mastermind, minixiangqi, mud-bogging, mud-pit-belly-flop, newcomb-ball, nim, ninjutsu, onyx, palin, panna, pekiti-tirsia, pithoo, power-kiting, rinkball, rock-crawling, roque, sand-hockey, seven-stones, shovel-racing, sittuyin, snowkiting, sprouts, steinholding, stoke-mandeville-games, stone-put, subbuteo, t-rex-racing, table-shuffleboard, tablut, taboo, tekken, tenjiku-shogi, the-resistance, tic-tac-toe, tipcat, ultimate-tazer-ball, wok-racing, wythoff-s-game (60 pages; lelo-burti report-first, see report) (report: .vibe/AUDIT_LAYER2_TIER2_BATCH3.md) | 2026-11-29 | wiki-only 61→1 (lelo-burti = wrong-topic page about racing driver Luciano Burti on a combat-sport slug — owner decision pending); each of the 60 pages gained a non-Wikipedia APA source (BERNAMA, ABC, Village Math, Chess Variant Pages x5, FIM Europe, UNESCO 2017 x2, Hasbro x2, Ultra Board Games, ISF, Al Jazeera, Jeux de la Francophonie, Mediamax, BBC Sport, FIM Long Track, BOE, Wired, Green Events, Moddable, ATSGI x3, Vice, PyChess, Mud Racers, BBC Travel, Tulane, MathWorld x3, Bujinkan, Back/Abstract Games, Museo Mapuche, Panna Knockout, pekiti.com, AKA, Suomen Kaukalopalloliitto, King of the Hammers, Brasil Escola, FIH 2024, Angel Fire, IKA, USSA, IPC, Scottish Heavy Athletics, FISCT, ESPN, Shuffleboard Federation, Cyningstan, Bandai Namco, Indie Boards and Cards, Britannica x2, HuffPost, Tagesspiegel; Bouton→JSTOR); 18 duplicate same-URL Wikipedia source entries merged + suffixes renumbered; facts fixed: kyoto-shogi Tamiya Katsuya c.1976, onyx Larry Back 1995, nim Bouton JSTOR; 14 non-topical/unclear images removed after visual check (gidigbo, maram-pitti x2, minixiangqi, ultimate-tazer-ball, kick-scooter-racing x2, kokh, gutte, kathi-khela, steinholding, pekiti-tirsia, rock-crawling, onyx); 87/87 image licenses whitelisted via Commons API; QS 0 High / 73 Medium / 249 Low | this commit (Batch 13) | built | done |
| 14 | Layer 2 Tier 2 batch 3 (quote audit, 12 longest-quote pages) | world-gurning-championships, zhorgo-salysh, rugby-tens, world-black-pudding-throwing-championships, khuviin-tamir, thang-ta, laser-tag, fives, toguz-korgool, toguzkumalak, yukigassen, mullet-championships (list: /tmp/tier2_batch3.txt, contexts: .vibe/t2b3_quotes.txt, report: .vibe/AUDIT_LAYER2_TIER2_BATCH3.md) | 2026-11-29 | 10/12 compliant as-is (all quotes marked, ≤94 ch repo-wide max, cited); 2 fixes: khuviin-tamir + zhorgo-salysh quoted World-Nomad-Games program labels now cited (Wikipedia/World Nomad Games/Times of Central Asia); QS 0 High / 73 Medium / 249 Low, unchanged | this commit (Batch 14) | built | done |
| 15 | Layer 2 Tier 2 batch 4 (quote audit, 12 longest-quote pages) | kalaripayattu, luta-livre, no-gi-jiu-jitsu, tomahawk-throwing, vovinam, haidong-gumdo, hurling, latrones, mancala, omweso, pizza-dough-throwing, figure-skating (list: /tmp/tier2_batch4.txt, contexts: .vibe/t2b4_quotes.txt, report: .vibe/AUDIT_LAYER2_TIER2_BATCH4.md) | 2026-11-29 | 10/12 compliant; 2 fixes: omweso study-title quote + pizza-dough-throwing Gemignani catch quote now cited in place; QS 0 High / 73 Medium / 249 Low unchanged | this commit (Batch 15) | built | done |
| 16 | Layer 2 Tier 2 batch 5 (quote audit, 12 longest-quote pages) | saddle-bronc-riding, adventure-racing, coreeda, fespic-games, hyrox, shito-ryu-karate, stickball, dog-sledding, toe-wrestling, dorset-wrestling, iaido, international-rules-football (list: /tmp/tier2_batch5.txt, report: .vibe/AUDIT_LAYER2_TIER2_BATCH5.md) | 2026-11-29 | 11/12 compliant; 1 fix: dorset-wrestling quoted nickname "the last champion in Devon style" now cited (Wikipedia, n.d.-b); QS 0 High / 73 Medium / 249 Low unchanged | this commit (Batch 16) | built | done |
| 17 | Layer 2 Tier 2 batch 6 (quote audit, 12 longest-quote pages) | taekwondo, bartitsu, brannboll, geocaching, wado-ryu-karate, castells, cornish-hurling, royal-shrovetide-football, stoolball, tractor-pulling, judo, palin (list: /tmp/tier2_batch6.txt, report: .vibe/AUDIT_LAYER2_TIER2_BATCH6.md) | 2026-11-29 | 10/12 compliant; 2 quote fixes on bartitsu ("self defence in all its forms", "Great Anglo-Japanese Tournament") now cited; QS 0 High / 73 Medium / 249 Low unchanged | this commit (Batch 17) | built | done |
| 18 | Layer 2 Tier 2 batch 7 (quote audit, 12 longest-quote pages) | para-powerlifting, rock-paper-scissors, snowshoe-racing, arnis-de-mano, lifesaving, ninjutsu, sambo, american-football, artistic-cycling, barefoot-water-skiing, turkey-bowling, firefighter-games (list: /tmp/tier2_batch7.txt, report: .vibe/AUDIT_LAYER2_TIER2_BATCH7.md) | 2026-11-29 | 12/12 compliant, no edits; QS 0 High / 73 Medium / 249 Low unchanged | this commit (Batch 18) | built | done |
| 19 | Layer 2 Tier 2 batch 8 (quote audit, 12 longest-quote pages) | golf-croquet, snow-rugby, volata, gurning, lancashire-wrestling, rugby-league, working-cow-horse, canoeing, fierljeppen, hare-and-hounds, ice-dancing, invisible-dog-show (list: /tmp/tier2_batch8.txt, report: .vibe/AUDIT_LAYER2_TIER2_BATCH8.md) | 2026-11-29 | 11/12 compliant; 1 fix: lancashire-wrestling "the Napoleon of wrestling" quote now cited (Wikipedia, n.d.-a); QS 0 High / 73 Medium / 249 Low unchanged | this commit (Batch 19) | built | done |
| 20 | Layer 2 Tier 2 batch 9 (quote audit, 12 longest-quote pages) | karate, morabaraba, pelota-tarasca, schlagball, schwingen, shinny, supercars-championship, tang-soo-do, dahi-handi, dwile-flonking, ice-climbing, nascar (list: /tmp/tier2_batch9.txt, report: .vibe/AUDIT_LAYER2_TIER2_BATCH9.md) | 2026-11-29 | 12/12 compliant, no edits; QS 0 High / 73 Medium / 249 Low unchanged | this commit (Batch 20) | built | done |
| 22 | Layer 2 Tier 2 batch 11 (full sweep of all remaining 497 quote pages) | cammag, mongolian-horse-racing (report: .vibe/AUDIT_LAYER2_TIER2_BATCH11.md) | 2026-11-29 | 495/497 compliant; 2 fixes: cammag 1885 newspaper quote + mongolian-horse-racing "leader of ten thousand" gloss now cited; all 596 quote pages now scanned: every quote marked, ≤94 ch max, cited; QS 0 High / 73 Medium / 249 Low | this commit (Batch 22) | built | done |
| 22 | Layer 2 Tier 2 batch 11 (full sweep of all remaining 497 quote pages) | cammag, mongolian-horse-racing (report: .vibe/AUDIT_LAYER2_TIER2_BATCH11.md) | 2026-11-29 | 495/497 compliant; 2 fixes: cammag 1885 newspaper quote + mongolian-horse-racing "leader of ten thousand" gloss now cited; all 596 quote pages now scanned: every quote marked, ≤94 ch max, cited; QS 0 High / 73 Medium / 249 Low | this commit (Batch 22) | built | done |
| 21 | Layer 2 Tier 2 batch 10 (last 3 of 120 longest-quote pages) | show-jumping, steel-challenge, track-cycling-elimination-race (list: /tmp/tier2_batch10.txt, report: .vibe/AUDIT_LAYER2_TIER2_BATCH10.md) | 2026-11-29 | 3/3 compliant; 120-page longest-quote list exhausted (8 quote fixes total in batches 3-8) | this commit (Batch 20) | built | done |
| 23 | QS scanner rebuild + High/Medium fix batch (post-session-loss redo) | footbag-net, hantis, heliskiing, laamb, pokemon-trading-card-game-live, rallycross, rink-hockey, riverboarding, rugby-x (broken `%3Fwidth` img URLs), dvonn, tzaar, zertz, king-of-fighters, iaido, kickboxing, krav-maga, ninja-sport (narrative release-year pseudo-cites), morabaraba (2 uncited quotes) (scanner/report: /workspace/.vibe/qs_scan.py, QS_BASELINE.md, qs_findings.json) | 2026-11-29 | new static QS scanner rebuilt after session loss (old script was in /tmp, uncommitted); baseline at 1f25041: 18 High / 2 Medium / 239 Low / wiki-only 1; fixes: 10 img URLs `%3Fwidth`->`?width` (now render with dimensions, cache complete 1908), 8 `NAME (YEAR)` release-year parens rephrased to prose (DVONN 2001, TZAAR 2005, ZERTZ 1998, KOF XV 2022, ZNIR 1948, GLORY 2012, IKMA 1978, SASUKE 1997), morabaraba quotes now cited (Wikipedia, n.d.-a; Mind Sports South Africa / morabaraba.co.za, n.d.); QS after: 0 High / 0 Medium / 239 Low; double build 1351 idempotent | this commit (Batch 23) | built | done |
| 24 | QS Low batch: L1 triage + havannah source-format repair | all 34 reported L1 cases (scanner false positives after matcher hardening: date-precision variants, >150-char multi-part cite parens, year-less designer cites) + havannah (source entry missing date paren `(n.d.)`, now repaired) (scanner/report: /workspace/.vibe/qs_scan.py, QS_BASELINE.md, qs_findings.json) | 2026-11-29 | L1 34->0 (all false positives; rule for genuine L1 documented: inject cite / remove duplicate / repair entry); havannah entry APA-repaired; L2 195->194, L3 x10 accepted no-action; QS now 0 High / 0 Medium / 204 Low; wiki-only 1 (lelo-burti); double build 1351 idempotent | this commit (Batch 24) | built | done |
| 25 | Layer 2 Tier 3 — random 5% sample (68 pages, seed 20261129, reproducible; list: /workspace/.vibe/tier3_sample.txt, report: AUDIT_LAYER2_TIER3_SAMPLE.md) + systemic mangled-metrics repair | all 68 sample pages read in full; 30 further files hit by the systemic repair (100m-hurdles, 110m-hurdles, aquathlon, basketball, bowling, canadian-football, crossminton, discus-throw, flyball, formula-2/3, futnet, goalball, gymnastics x7, half-marathon, hammer-throw, harness-racing, horseball, javelin-throw, juego-del-palo, kyudo, long-jump, marathon-swimming, marathon, monster-truck-racing, shot-put, snake-boat-racing, top-fuel-drag-racing, triple-jump, underwater-rugby, varpa, water-polo) + brawlhalla | 2026-11-29 | 36 mangled metrics repaired repo-wide (citation injected between integer and decimal of a measurement, e.g. flyball "51 ft (15 (U-FLI, n.d.; Wikipedia, n.d.).5 m)" -> "51 ft (15.5 m) (U-FLI, n.d.; Wikipedia, n.d.)"; post-scan 0 remaining); brawlhalla garbled fragments rewritten; other 66 sample pages fully compliant (structure, APA cites, quotes, images, gender balance, links, ethics); QS 0 High / 0 Medium / 204 Low unchanged; double build 1351 idempotent | this commit (Batch 25) | built | done |
| 26 | Layer 2 Tier 4 decision + spot check (one page per letter, seed 20261129) | 10000m-run, assetto-corsa, bouldering, chaturaji, deaf-hockey, e1-series, four-cross-mountain-biking, go, hapkido, ice-speedway, jai-alai, kancha, lokotxa, manchu-chess, naginata, omegaball, pelota-tarasca, quadball, rugby-union, swimrun, track-cycling-madison, underwater-rugby, va-a, walking-rugby, xare, yukigassen, zhorgo-salysh (list: /workspace/.vibe/tier4_spotcheck.txt) | 2026-11-29 | tiers 1-3 showed only the mangled-metrics corruption (already repaired repo-wide, post-scan 0) -> full Tier 4 alphabet pass not warranted; spot check: 26/26 pages fully compliant (structure, APA sources+cites, quotes marked/cited, images topical w/ caption+Figure Index, gender balance, no dead links, no ethics issues); no edits; QS 0 High / 0 Medium / 204 Low unchanged | this commit (Batch 26, docs only) | built | done |
| 27 | lelo-burti wrong-topic fix (owner-approved option a) | content/lelo-burti.md rewritten as the Georgian folk game (matching sports.csv/descriptions.csv name+tags); racing-driver content moved to new entry luciano-burti (sports_list.md row after Luge Doubles, descriptions.csv, motorsport tag); facts corrected there (born 5 March 1975, 15 F1 starts with Jaguar/Prost, best 8th — was 27 March/26 starts) and non-Wikipedia sources added (Motorsport.com, Motorsport Magazine); new lelo-burti page sourced from Christian Science Monitor 2009, JAMnews, NARA, Red Fedora Diary, Wander-Lush + Wikipedia entry point; image File:Shukhuti_Cemetery.jpg (CC BY-SA 4.0, visually verified: lelo ball at cemetery) | 2026-11-29 | wiki-only 1 -> 0; QS 0 High / 0 Medium / 205 Low; entries 1351 -> 1352 (README count auto-synced); double build 1352 idempotent | this commit (Batch 27) | built | done |
| 28 | Gap-analysis batch 1 (6 new athletics discipline pages) | 3000m-run, mixed-4x100m-relay, mixed-4x400m-relay, mixed-marathon-race-walk-relay, 10000m-race-walk, 2000m-steeplechase | 2026-12-01 | facts verified via World Athletics/Olympics/European Athletics/Xinhua + Wikipedia entry point; 8 Commons images license-verified via API (GFDL, CC BY 2.0/4.0, CC BY-SA 2.0/4.0), captions + Figure Index match image counts; QS: 5 H2 + only Figure Index H3, no CJK/TODO, internal links all resolve, img URLs clean width 300-640; entries 1351 -> 1357; double build 1357 idempotent | this commit (Batch 28) | built | done |
| 29 | Gap-analysis batch 2 (10 new aquatics pages: 8 freestyle swimming events/relays + springboard/platform diving) | 50m/100m/200m/400m/800m/1500m-freestyle-swimming, 4x100m-freestyle-relay, 4x100m-medley-relay, springboard-diving, platform-diving | 2026-12-01 | facts verified via World Aquatics/Olympics/NBC Sports/SwimHeats + Wikipedia entry point; 11 Commons images license-verified via API (CC0, CC BY 2.0/3.0, CC BY-SA 4.0), captions + Figure Index match; QS: 5 H2 + only Figure Index H3, no CJK/self-question residue, internal links resolve, img URLs clean width 300-560; entries 1357 -> 1367; double build 1367 idempotent | this commit (Batch 29) | built | done |
| 30 | Gap-analysis batch 3 (9 new strength/Highland pages) | atlas-stones, log-lift, keg-toss, tyre-flip, farmer-s-walk, hercules-hold, stone-lifting, apollon-s-axle, weight-for-distance | 2026-12-01 | facts verified via World's Strongest Man/Strongman Archives/NASGA/SHGA/Scottish Heavy Athletics + Wikipedia entry point; 9 Commons images license-verified via API (PD, CC BY 2.0, CC BY-SA 2.0/3.0/4.0); slug convention fixed (apollon-s-axle, farmer-s-walk); QS: 5 H2 + Figure Index only, links resolve, img URLs clean; entries 1367 -> 1376; double build 1376 idempotent | this commit (Batch 30) | built | done |
| 31 | Gap-analysis batch 4 (8 new lumberjack + climbing pages) | log-rolling, springboard-timbersports, pole-climb, wood-chopping, single-buck, via-ferrata, caving, deep-water-soloing | 2026-12-01 | facts verified via STIHL TIMBERSPORTS/UIAA/UIS/Lumberjack World Championships/UKClimbing/Climbing.com + Wikipedia entry point; 8 Commons images license-verified via API (CC BY-SA 3.0/4.0, CC BY 3.0), captions + Figure Index match image counts; QS: 5 H2 + only Figure Index H3, no CJK/TODO, internal links all resolve vs data/sports.csv, img URLs clean width 480-560; entries 1376 -> 1384; double build 1384 idempotent | this commit (Batch 31) | built | done |
| 32 | Gap-analysis batch 5 (11 new racing-series pages) | super-gt, super-formula, british-touring-car-championship, extreme-e, w-series, formula-regional, porsche-supercup, indy-nxt, formula-renault, nascar-xfinity, nascar-trucks | 2026-12-01 | facts verified via GTA/JAF, JRP/superformula.net, BTCC/BARC, extreme-e.com, FIA, Porsche Newsroom, INDY NXT/Forbes, Renault, NASCAR + Wikipedia entry point; 11 Commons images license-verified via API (CC0, CC BY 2.0, CC BY-SA 2.0/4.0, CC BY 4.0), parens in 3 img URLs percent-encoded, captions + Figure Index match image counts; QS: 5 H2 + only Figure Index H3, no CJK/TODO, internal links all resolve vs data/sports.csv, img URLs clean width 480-560; descriptions.csv CRLF preserved; entries 1384 -> 1395; double build 1395 idempotent | this commit (Batch 32) | built | done |
| 33 | Gap-analysis batch 6 (7 new obscure-competition pages) | world-conker-championship, world-stinging-nettle-eating-championship, world-egg-throwing-championship, mobile-phone-throwing-world-championships, world-welly-wanging, hide-and-seek-world-championship, redneck-games | 2026-12-01 | facts verified via World Conker Championships/BBC/Guinness/Atlas Obscura/Reuters/Swaton Vintage Day/Wikipedia/Quartz/Topendsports + Wikipedia entry point; 7 Commons images license-verified via API (PD, CC0, CC BY-SA 2.0/4.0), parens in 2 img URLs percent-encoded, captions + Figure Index match; QS: 5 H2 + only Figure Index H3, no CJK/TODO, dead 'tag.html' link removed, internal links resolve vs data/sports.csv, img URLs clean width 300-560; descriptions.csv CRLF preserved; entries 1395 -> 1402; double build 1402 idempotent | this commit (Batch 33) | built | done |
| 34 | Gap-analysis batch 7 (14 new traditional/combat/mind-sport pages; congklak covered by existing congkak entry) | mixed-martial-arts, pehlwani, zurkhaneh, kilikiti, chunkey, bosseln, klootschieten, er-enish, kourach, pacu-jalur, mangala, dakon, dominoes, checkers | 2026-12-01 | facts verified via Britannica/ABC/NJSACB, Olympics.com/Akharpedia, UNESCO ICH/IZSF, Sport NZ, Archaeology Magazine/World History Encyclopedia, IBA/NKB/FKV, World Nomad Games, IKA/ESPN, RRI + Wikipedia entry point; 14 Commons images license-verified via API (CC BY 4.0, CC BY-SA 3.0/4.0, PD), parens in 3 img URLs percent-encoded, photographer named in captions + Figure Index, captions = Figure Index = image counts; QS: 5 H2 + only Figure Index H3, no CJK/TODO, internal links all resolve vs data/sports.csv, img URLs clean width 420-480; descriptions.csv CRLF preserved; entries 1402 -> 1416; double build 1416 idempotent | this commit (Batch 34) | built | done |
| 35 | Gap-analysis batch 8 (10 new traditional-sport pages) | hobby-horsing, nouka-baich, malakhra, poc-fada, poohsticks, marbles, engolo, angampora, ta-kurt-om-el-mahag, akseltag | 2026-12-02 | facts verified via IHHF/Finnish Hobbyhorse Association, Bangladesh Rowing Federation/Bangla sources, Sindhi cultural sources, GAA Poc Fada, World Poohsticks Championships/BBC, British Marbles Board of Control, Traditional Sports/CapoeiraWiki, STIMA/angampora.com, Traditional Sports/John Thorn Our Game, Traditional Sports/RFI-AFP + Wikipedia entry point; 10 Commons images license-verified via API extmetadata (CC BY-SA 2.0/3.0/4.0), photographer named in caption AND Figure Index, captions = Figure Index = image counts; QS: 5 H2 + only Figure Index H3, no CJK/TODO/garbles (Bengali + Sindhi script intentionally kept and verified), internal links all resolve vs data/sports.csv, img URLs clean width 480, HTML img check on generated pages passed; descriptions.csv CRLF preserved (1427 CRLF); entries 1416 -> 1426; double build 1426 idempotent | this commit (Batch 35) | built | done |
| 36 | Gap-analysis batch 9 (8 new pages: traditional sports, racing series, OCR brands, strongman competition; Donga dropped — on ban list per owner decision 2026-12-02) | jereed, moraingy, imsa-sportscar-championship, formula-drift, spartan-race, tough-mudder, highland-games, world-s-strongest-man | 2026-12-02 | facts verified via All About Turkey/Nova Publishers/ResearchGate/Uşak Belediyesi, SCMP/Malay Mail/Portail Esclavage Réunion/Traditional Sports, IMSA/Autosport, Formula DRIFT/Drift Enthusiast/Biser3a/Project JDM, Spartan/Endurance Sportswire/Wikipedia, Boston Globe/Gemopedia/Outside/Bleacher Report, BBC/Inverness Courier/STV/F4SA/SHGA, WSM official/Giants Live + Wikipedia entry point; 8 Commons images license-verified via API extmetadata (CC BY 2.0, CC BY-SA 2.0/4.0, PD), photographer named in caption AND Figure Index, captions = Figure Index = image counts; QS: 5 H2 + only Figure Index H3, no CJK/TODO/garbles, internal links all resolve vs data/sports.csv, img URLs clean width 480 (parens percent-encoded), HTML img/link check on generated pages passed; descriptions.csv CRLF preserved (1435 CRLF); entries 1426 -> 1434; double build 1434 idempotent | this commit (Batch 36) | built | done |
| 37 | Gap-analysis batch 10 (10 new obscure-competition pages) | heavy-metal-knitting-world-championship, world-beard-and-moustache-championships, world-dominoes-championship, world-hula-hoop-championship, catan-world-championship, carcassonne-world-championship, mental-calculation-world-championship, world-paper-airplane-championship, punkin-chunkin, cold-water-swimming-championships | 2026-12-02 | facts verified via heavymetalknitting.com/Euronews/Fox/BBC Newsround/Grunge/ROVA/Metal Injection, WBMA/WBMC/Big Beard, WCDT/WDF/IDF/Dominospiel, Hulahooping.com/Globe Fit/Recordholders.org/Heard Museum, Catan Almanac/Catan Studio/GTM/The Fact Site, Carcassonne-Meisterschaft/WikiCarpedia, Art of Memory/World Mental Calculation/MSO, Guinness World Records/Red Bull, Atlas Obscura/Festival of Pumpkins/Brownielocks, IWSA/Global Swimmer/Wild Big Swim + Wikipedia entry point; 10 Commons images license-verified via API extmetadata (CC BY 2.0/3.0/4.0, CC BY-SA 2.5/3.0/4.0), photographer named in caption AND Figure Index, captions = Figure Index = image counts; QS: 5 H2 + only Figure Index H3, no CJK/TODO (ellipsis only in a verbatim source title), internal links all resolve vs data/sports.csv, img URLs clean width 480 (parens percent-encoded), HTML img/link check on generated pages passed; descriptions.csv CRLF preserved (1445 CRLF); entries 1434 -> 1444; double build 1444 idempotent | this commit (Batch 37) | built | done |
| 38 | Quality fix: bughouse page rewritten after owner report (History had mixed in Bughouse Square soapbox debates; wrong claim of online play since 1960s-70s; irrelevant debate photo; wrong retrieval dates) | bughouse | 2026-12-02 | deep re-research via Wikipedia (Bughouse chess, FICS), Chess Variants Pages, Wikibooks, ChessBio, Chronatog/Gnejs interview, US Chess scholastic regs; irrelevant Bughouse Square debate photo removed; replaced chess diagram with PD photo "Bughouse game" (Daniel Shantsev, 2004) verified via Commons API; History corrected: form fixed early 1960s, online since 1995 (FICS/ICC), chess.com 2016, chess.com online world championship 2021 (Xiong/catask); all sources now "Retrieved December 1, 2026"; QS: 5 H2 + only Figure Index H3, img=caption=Figure Index=1, width 480, internal links resolve vs data/sports.csv, generated HTML checked, no CJK/TODO; double build 1444 idempotent | this commit | built | done |
