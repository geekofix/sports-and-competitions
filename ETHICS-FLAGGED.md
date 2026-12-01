# Ethics-flagged entries (resolved — removed)

Flagged on 2026-11-23 while deepening the list. Per the ethics policy in [README.md](README.md) ("What is included — and what is not") and the project rule "report first, do not change unilaterally", these entries were documented here and reported in [GitHub issue #1](https://github.com/geekofix/sports-and-competitions/issues/1) for a decision by the repository owner.

**Owner decision (2026-11-23):** rows 163, 319, 386, 441 and related row 791 may be removed once all 803 entries have been processed; row 248 stays in the collection.

**Executed (2026-11-24):** all 803 entries had been processed, so the five flagged rows (163, 319, 386, 441, 791) were removed from `data/sports_list.md` and `data/descriptions.csv`, their `content/<slug>.md` pages deleted, and inbound internal links removed. The list was renumbered in one pass, so `index.html` row numbers and `data/sports.csv` line numbers stay identical (row N = CSV line N+1 = list line N+2). The collection now has 798 entries; row 248 (`finnish-sauna-olympics`) stays per the owner decision.

| List row | CSV line | Slug | Entry | Concern | README rule violated |
|---|---|---|---|---|---|
| 163 | 164 | `corgi-racing` | Corgi Racing | Novelty race in which spectators bet on the winning dog — animal used as a game of chance | "Novelty betting formats that use animals as a game of chance" |
| 248 | 249 | `finnish-sauna-olympics` | Finnish Sauna Olympics (World Sauna Championships, Heinola 1999–2010) | Extreme-heat endurance contest at 110 °C that ended after a finalist died in 2010 — fundamental ethical/moral problem | "Competitions that carry fundamental ethical or moral problems" |
| 319 | 320 | `hen-racing` | Hen Racing | Hens raced on short tracks at fairs, luck rather than trained performance decides — animal as a game of chance | "Novelty betting formats that use animals as a game of chance" |
| 386 | 387 | `kudu-dung-spitting` | Kudu Dung-spitting | Animal product (kudu dung) as the contest object of a novelty competition | Novelty formats built on animals / animal products |
| 441 | 442 | `mud-cow-racing` | Mud Cow Racing (pacu jawi) | Animal harm central to the spectacle (bulls' tails bitten/pulled, animals dragged through mud); persistent, well-documented animal-welfare controversy | "Events built on animal cruelty or with persistent, well-documented animal-welfare controversies" |
| 791 | 792 | `world-hen-racing-championships` | World Hen Racing Championships | Same hen-racing format as row 319 (related) | Same as row 319 |

Recognized, regulated sports with trained animals and professional standards (e.g., equestrianism, harness racing) remain in scope per the README and are not flagged.

## Standing do-not-add list (ban list)

Binding for every future session and gap analysis: the following names and their
variants must **never be added** as entries — check this list before proposing
anything new, so these cases are not re-reviewed every time. Report new
borderline candidates in a GitHub issue instead of adding them.

| Name (variants) | Concern | README rule violated | Status |
|---|---|---|---|
| Buzkashi (buzkasi, kok-boru, kokpar, kopkar, uloq, goat polo) | Game object is a headless goat or calf carcass; animal is killed for the sport | "Animal fighting and baiting" / events built on animal cruelty | banned — never add |
| Ferret legging | Ferrets kept in trousers for endurance contest; animal distress is the point | Fundamental ethical/moral problem | banned — never add |
| Greyhound racing (sighthound racing on a mechanical lure track) | Persistent, well-documented animal-welfare controversies (injuries, doping, culling of non-racing dogs) | "Events built on animal cruelty or with persistent, well-documented animal-welfare controversies" | banned — never add |
| Lure coursing (mechanical-lure sighthound field trials) | Flagged 2026-11-30 for owner review; removed from the collection 2026-12-01 (owner decision) — see below | Borderline welfare criticisms of the coursing format; live-hare coursing is already illegal in the UK | **removed 2026-12-01** — do not re-add |
| Live hare coursing / jackrabbit coursing | Live animal is chased, caught and killed by dogs | Animal cruelty — illegal in UK (Hunting Act 2004) and most of Europe | banned — never add |

## Removal 2026-12-01 — Lure Coursing (owner decision)

Flagged on 2026-11-30 during the gap-analysis review (candidate list said
"Lure Coursing is already in the list — flag for owner review") and reported in
the GitHub issue tracker. **Owner decision (2026-12-01):** remove the entry
completely.

**Executed (2026-12-01):** former row 725 removed from `data/sports_list.md`, the
`lure-coursing` row removed from `data/descriptions.csv` (CRLF preserved),
`content/lure-coursing.md` deleted, and all inbound internal links
(`[Lure Coursing](lure-coursing.html)` in 14 dog-sport pages) removed. The list
was renumbered in one pass, so `index.html` row numbers and `data/sports.csv`
line numbers stay identical. The collection now has 1351 entries; double build
idempotent.
