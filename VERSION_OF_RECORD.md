# VERSION_OF_RECORD.md — the single answer to "which version is this?"

**Added 2026-09-30 (add-only).** This file exists because the repo carried five
different version tags at once with no stated relationship between them, and
because the law count in the title did not match the law count in the file.
Where this file and any heading disagree, this file wins until the author
strikes it.

---

## The two axes — they were never the same number

The repo mixed two independent version lines into one heading, which is why
"v2.1" and "v5.1" appeared to contradict each other. They do not. They count
different things.

| Axis | Version of record | What it counts |
|---|---|---|
| **Guide edition** | **v3.3** | The shape of this repository — docs 01-13, templates, examples, the scoreboard. Bumps when the *guide* changes. |
| **Law revision** | **v5.7** | The F-, N-, X- and Y-series. Bumps when a *law* is struck, replaced or fused. |

So the correct full citation is:

> **Guide edition v3.3, law revision v5.7.**

Every "Evolution Chain Fix" tag in the repo refers to the **law** axis, not the
guide axis. The chain ran v5.0 → v5.1 (evolution chain, no terminal) → v5.2
(different name per grade) → v5.4 (footwork fusion) → v5.5 (N-series, register measured off the source)
→ v5.6 (X-series, manga versus anime) → v5.7 (Y-series, working from a checked source). There is no v5.3 on record.

### Historical tag inventory — measured 2026-09-30

| Tag | Occurrences | Status |
|---|---|---|
| `v5.1` | 171 | Superseded by v5.2 then v5.4. Content is still correct; only the tag is old. |
| `v2.1` | 86 | Current on the guide axis **at that historical checkpoint**, not the current table above. |
| `v5.4` | 39 | Current on the law axis **at that historical checkpoint**, not the current table above. |
| `v5.2` | 19 | Superseded by v5.4. |
| `v5.0` | 16 | Superseded. Still correct as a historical label for the perfect rebuild. |
| `v0.7.0` | 15 | Not this repo — Grey Wolf's own serial version. Leave alone. |
| `v2.0`, `v4.0`, `v1.0` | 6, 2, 1 | Historical. `v2.0` appears in "What v2.1 Adds Over v2.0", which is correct usage. |

The zip `how-to-write-fanfiction-v2.5-footwork-fusion-clean.zip` carries a
`v2.5` tag that appears nowhere else in the tree. It is a build label, not a
law revision. Left as-is; do not cite it as a version.

**No heading was mass-rewritten.** Retagging 171 occurrences of `v5.1` would
bury every real diff under cosmetic churn. The rule at that historical checkpoint was: new content
cites **law revision v5.4**; existing content is left until it is touched for a
real reason, and retagged then.

---

Current citations use the version table at the top of this file. Historical inventories and amendment receipts below are preserved; they are not a freshly measured current total.

## The law inventory, measured 2026-09-30

The title of `docs/01_the_laws.md` said **"25 laws"** and the README said
**"F0-F22"**. Both were stale. Measured from the compressed pin block plus a
full grep of the repo:

```
F-series in the pin (docs/01):  F0, F2-F20, F22                    = 21
F-series recorded elsewhere  :  F23, F26                           =  2
P-series                     :  P12 (MCU camera law)               =  1
Structural laws              :  StoryOS, Control Centre, Soul
                               Library, Dual-Track, Foundation-Stage,
                               Ship Law, Clean-and-clear            =  7
                                                                    ----
                                    ENTRIES OF RECORD                = 31
```

**Was:** "25 laws" / "F0-F22". **Now:** 31 entries of record, F-series running
F0-F26. **Reason:** the count had not been re-measured since F23 and F26 were
added to the templates and docs but never to the pin.

### 2026-10-25 — the N-series, and a re-measure at 36

**Law revision v5.4 → v5.5. Guide edition v3.0 → v3.1. Entries of record 31 → 36.**

Five laws were added, from one serial and two rejections in a single day:

```
N1  no simile in narration                 = 1
N2  no interiority in narration            = 1
N3  dialogue share is a band (45-70%)      = 1
N4  short lines, 60-word cap that never moves = 1
N5  announced, never narrated              = 1
                                             ---
                          ENTRIES OF RECORD  = 36
```

**Why a new letter.** The numbers are receipts, and the F-series numbers are spoken for. The N-series
is a different axis of the same constitution: **the F-series governs a character's ledger; the N-series
governs the camera.** Each carries its own check in `tools/camera_gate.py` (selftest 9/9).

**What moved, and what did not.** The **F-series did not move** — no F law was struck, fused or
renumbered. What moved is the **Clean-and-Clear amendment**: its 14–18 band is now labelled for what it
always was, a **house** register measured over this workshop's own shelf, and it is **fandom-conditional**
from v5.5. **The 60-word cap did not move.**


### Later the same day — the X-series, 36 → 42

**Law revision v5.5 → v5.6. Guide edition v3.1 → v3.2. Entries of record 36 → 42.**

Six laws, one serial, one correction — *"you take manga okay but i also show, i mean by it anime style is."*

```
X1  sound leads the cut                     = 1
X2  the hold                                = 1
X3  the narrowing, not the cut              = 1
X4  breath in the line                      = 1
X5  episode architecture                    = 1
X6  the moving source expands               = 1
                                              ---
                           ENTRIES OF RECORD  = 42
```

**Why a third letter.** N asks *what may a sentence contain*; X asks *what were you looking at when you
wrote it*. They fail independently: a chapter can be perfectly camera-clean and still be a manga when the
card claims an episode. **Six laws, one doc ([`12`](docs/12_manga_and_anime.md)), and not one of them
machine-checkable above a heuristic — this is a judgement the card enforces, not a script.**


### Numbers never assigned

`F1`, `F21`, `F24`, `F25`, `F27+` — **zero occurrences anywhere in the repo.**
They are gaps, not lost laws. Do not fill them by renumbering: the numbers are
receipts, and a renumbered law loses the mistake that paid for it. New laws take
the next free number above F26.

### The two that were recorded but never pinned

Both already existed in the tree. They were **consolidated into
`docs/01_the_laws.md` verbatim**, not rewritten — AGENTS.md rule 4, author
rulings are never paraphrased into something better.

- **F23** — Evolution Chain Fix, `v5.1`. Present in `docs/05_glossary.md`
  (which correctly says "Locks F0-F23"), `docs/08_advanced_perfect_edition.md`,
  `docs/10_storyos_and_control_centre.md`. Absent from the pin. Same content
  family as F14/F18.
- **F26** — the footwork fusion complaint. Present in
  `SYSTEM_SPEC_TEMPLATE.md`, `STATUS_PANEL_TEMPLATE.md`,
  `SKILLS_CANON_TEMPLATE.md`, and in the Footwork Fusion Law section of
  `docs/01_the_laws.md` itself — cited as "User complaint (F26)" by a law that
  did not appear in its own numbered list.

---

## Still open — needs the author, not an agent

1. **Which version axis wins in headings?** This file proposes citing both
   (`v2.1 / law v5.4`). If the author would rather collapse to one number, say
   which and every heading gets retagged in one pass.
2. **Should `F1` and `F21` stay empty forever?** Recommended: yes, marked
   reserved-never-assigned so no future agent "finds" a gap and fills it.
3. **The Control Centre schema gap** (separate repo, filed as `note#32`):
   `PROJECT_STATUSES` in `schema.py` defines nine values, but
   `projects_registry.json` holds three outside that list — `blocked`,
   `complete`, `dropped`. Either add them with selftest cases or correct the
   three projects onto defined values. Both change a rule.

---

*Receipt: measured 2026-09-30 by grep and by parsing the compressed pin block
programmatically, not by reading the title and believing it.*

---

## Update — 2026-10-13: the deep pass (guide edition v3.0)

**Ordered by the author:** *"A work on how to write fan fiction, repo, very deeply and seriously."* The pass touched every file for a real reason — which is exactly the retag condition this file was waiting for. The full record is [`DEEP-PASS-2026-10-13.md`](DEEP-PASS-2026-10-13.md); this section updates the version system itself.

**The axes at this 2026-10-13 checkpoint:** **Guide edition v3.0 · Law revision v5.4.** The guide axis moved because the guide changed (every doc rebuilt for readability; the front door rebuilt; duplicated blocks removed). The law axis did **not** move — no law was added, struck, or renamed; the inventory re-verified at **31 entries of record** (F0–F26 with F1/F21 reserved, P12, seven structural).

**Open item 1 is settled in practice.** *"Which version axis wins in headings?"* — neither, as proposed: every doc now carries exactly one metadata line (`Guide vX · Law revision vY`) and the H1 headings no longer carry tag chains at all. If the author would rather collapse to one number, say so and the one-line retags are trivial.

**The retag policy is superseded by the pass.** The old rule — *leave `v5.1` until a file is touched for a real reason* — was correct while files sat still, and the deep pass is the real reason. The retag was done once, completely:

| Tag | Before (2026-09-30 census) | After the deep pass (2026-10-13) |
|---|---|---|
| `v5.1` | 171 occurrences | **only** the verbatim pin receipt in `docs/01` Appendix A, plus this file's history and the deep-pass diagnosis |
| `v5.2` | 19 occurrences | this file's history and the diagnosis only |
| `v5.4` | 39 occurrences | 119 — the citation for all rebuilt content |
| `v2.1` | 86 occurrences | this file's history and the retired-chain line in `README`/diagnosis only |
| `v3.0` | (did not exist) | the guide edition, cited on every doc |

**The retired tag chain — preserved verbatim, once, here** (it is history now, not a heading):

> *v2.1 Advanced Perfect Edition — Evolution Chain Fix — There is no such thing as 100% MASTERED terminal — Low 1-100% → Mid → High instant evolution — everything good completely from 12 repos selected and merged.*

**Still open — needs the author, not an agent:**

1. **Should `F1` and `F21` stay empty forever?** Recommendation unchanged: yes, marked reserved — the deep pass preserved the gaps.
2. **The Control Centre schema gap** (separate repo, `note#32`): `PROJECT_STATUSES` defines nine values; the registry holds three outside the list. Both fixes change a rule — the author rules.
3. **The templates' full readable rebuild** — metadata retagged now; the body-text rebuild is the queued next pass of this work (recorded in the deep-pass note so it cannot be forgotten).

**Guide edition history:** v2.0 Advanced Perfect → v2.1 Evolution Chain Fix → **v3.0 (the deep pass)**.

*Receipt: every count above re-measured by grep across the tree immediately before the push that carried this section — not remembered, and not typed from the previous census.*
