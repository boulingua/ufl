> **19. Dezember 2026 · [Aktueller Stand](HANDOVER.md)**
> 20 Kurse, 240 Einheiten und 240 Prüfungsübungen sind als offene Übungsfassung verfügbar. Ältere Bestandszahlen und Installationshinweise unten dokumentieren frühere Entwicklungsstände. Für den Build gilt die [aktuelle Anleitung](README.md).

> **Implementation update — 30 October 2026.** A runnable development site and
> `curriculum.yml` now exist. The current framework version is 1.2.0. Use the
> shared `kit` commands and `README.md` for setup; `pagegen`, `slidegen`,
> `sheetgen` and `audiogen` are archived predecessors. Older status counts,
> installation commands and `conformance.yml` names below are historical.
> The language-specific teaching plan remains pending; a building shell does
> not satisfy its learner-release milestones. See `REFINEMENT.md`.

<!-- status-audit-2026-09-09 -->
> ## Status audit — 2026-09-09
>
> **This repository is still a scaffold:** 5 tracked files, no Hugo shell yet, no `content/` pages, no build output committed.
> The build plan below stands and is not superseded. This box records what the platform
> now requires that the plan predates, and what the first moves are.
>
> **Declared scope (from this plan):** CEFR Level 0 (script onboarding) to B1. Target conformance: core (A1–B1). B2/C1 are declared gaps.
>
> ### Platform requirements added since this plan was written
>
> - **`conformance.yml` at the repo root is mandatory** to declare any conformance level.
>   The framework (`curriculum` v1.1.0) defines `core` (A1–B1), `full` (A1–C1) and
>   `complete` (Pre-A1–C2). **No course in the organisation has this file yet** — not even
>   `efl`, which has the descriptor IDs in place. Absence of the manifest, not absence of
>   content, is what currently blocks every conformance claim in the suite.
> - **Descriptor IDs take the form `A1.REC.overall-oral-comprehension.01`.** Every
>   `implements_id` must resolve against `curriculum/levels/`; `conformance_audit.py
>   resolve` is the gate.
> - **Shortcodes, CSS tokens and layout chrome come from the shared `kit` Hugo module.**
>   A course repo holding its own copies is drift.
> - **CI is shared** and lives in `boulingua/.github`: `course-build.yml`,
>   `kit-drift.yml`, `link-check.yml`, `materials-latex.yml`, `org-audit.yml`.
> - **`[taxonomies]` is declared in no course `hugo.toml` today** — including the three
>   mature ones. Declare it here from the start rather than inheriting the omission.
>
> ### First moves, in this order
>
> 1. **Instantiate from `pagegen`.** Copy the template's `hugo.toml`, `go.mod` and CI entry point; do not copy layouts, shortcodes or CSS — those arrive from the shared `kit` module, and a local copy is drift that `kit-drift.yml` will flag.
> 2. **Write `conformance.yml` before the first unit.** Declare `framework: boulingua-curriculum`, `framework_version: 1.1.0`, the target from the scope above, and `conformance_status: in-progress`. Authoring units before the manifest exists is how `daf`, `efl` and `fle` each ended up with descriptor IDs in front matter that no machine can audit.
> 3. **Author unit 01 as a complete vertical slice** — page bundle, exam sibling bundle, slide deck, worksheet, audio and descriptor IDs — and only then scale out. One finished unit settles every convention question the remaining units would otherwise re-open.
>
> ### Where this sits in the suite
>
> Sequencing across all 18 courses, and the reasoning behind the order, live in
> [`boulingua/.github/ROADMAP.md`](https://github.com/boulingua/.github/blob/main/ROADMAP.md).
> The reference implementation to copy from is **`efl`** (180 unit bundles + 180 exam
> bundles, `unitNN-slug` naming, `page_type` and a `curriculum:` block on every unit).

---
# UFL — Ukrainian course roadmap

Build plan for the boulingua **Ukrainian as a Foreign Language** course (`ufl`,
signature accent `#C723A1`). This repo is currently a scaffold (LICENSE, README,
brand icons) marked *coming soon*. This document is the actionable path to a
complete course — content **and** website — built on the `kit` platform, mapped
to the boulingua `curriculum` framework, and compliant with the VG Wort standard.

---

## 1. Overview

**What it is.** A free, openly-licensed Ukrainian course for German
*Gesamtschule* learners and independent adult learners, following the boulingua
five-step unit model (Activate → Input → Practise → Apply → Reflect), with
committed slide decks, printable worksheets, native-voice audio, and exams as
first-class deliverables.

**Target learners.** German-L1 (and other L1) adults and secondary pupils, many
with a concrete real-world motive — displacement since 2022, family ties,
volunteering, or work with Ukrainian speakers. Assume **no prior Cyrillic**.

**Realistic CEFR scope.** A dedicated **Level 0 (script onboarding)** →
**A1 → A2 → B1**. Target conformance **`core` (A1–B1)**. B2/C1 are declared
gaps for a later stretch, not promised up front (§4).

**Defining challenges (language-specific):**

1. **Cyrillic from zero.** Ukrainian uses a 33-letter Cyrillic alphabet. Learners
   cannot read the target language on day one — reading itself is a prerequisite
   skill, not an assumed one. This forces a Level 0 stage and shapes every early
   unit (transliteration scaffolding, sound-spelling drills).
2. **The Ukrainian-specific letters `ґ і ї є`.** These distinguish Ukrainian from
   Russian Cyrillic and are a frequent failure point for fonts, keyboards, TTS,
   and learners coming via Russian. `і`/`и`, `е`/`є`, `г`/`ґ` contrasts, and the
   apostrophe (`'`) must be taught, rendered, and pronounced correctly everywhere.
3. **Rich inflection.** Seven cases, three genders, aspectual verb pairs, and a
   vocative case make even A1 grammar heavier than in Germanic/Romance courses —
   the curriculum mapping and appendix tables must carry more weight.
4. **TTS/voice correctness.** Native-voice audio must use a genuinely Ukrainian
   Piper voice (not a Russian fallback), or the `ґ/ї/є` and stress patterns will
   be wrong. Availability is no longer the constraint — five `uk_UA` voices are
   published, four of them licence-clear and one of them carrying three speakers
   (§2). What still has to be checked before audio phases start is pronunciation
   quality (§2, §6).
5. **Strong, time-sensitive demand.** Interest in Ukrainian is high right now.
   That argues for shipping a usable MVP (Level 0 + A1) early rather than
   withholding until the full A1–B1 course is complete (§8).

---

## 2. Language & localisation decisions

Each decision below is a recommendation, not an open question.

- **Script / writing system.** Ukrainian Cyrillic only, in NFC-normalised UTF-8.
  **Decision:** every glossed target-language token in early units carries a
  Latin **transliteration** (ISO 9 / national system) plus an IPA hint, phased
  out through A1. Handwriting (cursive Cyrillic differs markedly from print) is
  taught in Level 0 as an optional worksheet track, not required for progression.
- **Variant / standard.** **Decision:** Standard literary Ukrainian
  (Наддніпрянський-based standard, 2019 orthography — «Український правопис»
  2019). No dialect coverage; note surzhyk and regional variation as
  intercultural asides only.
- **Directionality.** LTR — **no RTL work** (unlike the `afl` Arabic course).
- **Web fonts / script coverage.** hugo-coder's stack must render full Ukrainian
  Cyrillic **including `ґ і ї є` and the apostrophe**. **Decision:** verify the
  theme's system-font stack shows these four letters correctly across
  Windows/macOS/Linux/Android; if any glyph falls back or boxes, raise it against the kit's font manifest: F3
  ships a Cyrillic subset of full upstream Source Sans 3, and Ukrainian's four
  letters are part of that subset's acceptance. There is no course-side font or CSS
  to touch — a course repo has neither `static/fonts/` nor `assets/css/`. Do **not** edit the accent system (driven by
  `data/accents.yaml`, `code = ufl`, already defined).
- **Keyboard / input guidance.** Ship a short "typing Ukrainian" note in
  *get-started* (Ukrainian keyboard layout, the `ґ`/apostrophe positions,
  phonetic input options) — learners must be able to type answers.
- **Native voice / Piper TTS.** **Decision:** use a genuine Ukrainian Piper
  voice — and upstream is far better stocked than this section previously
  assumed. rhasspy/piper-voices publishes **five** `uk_UA` voices, four of them
  licence-clear: **`uk_UA-ukrainian_tts-medium`** (**CC0**) as primary, with
  `uk_UA-tetiana-high`, `uk_UA-mykyta-high` and `uk_UA-oleksa-high` (all
  **Apache-2.0**, all *high* tier) as the fallback ladder. Two consequences.
  First, **dialogue alternation is already solved**: `ukrainian_tts` carries
  **three speakers in one model**, selected through `speaker_id_map`, so
  alternating turns come from the primary voice alone — no second model, and no
  pitch/speed workaround. Second, `uk_UA-lada-x_low` is the weakest voice in the
  catalogue (`x_low` tier) and is not a candidate; the Apache-2.0 high-tier
  voices are the real fallback. **Action — before Phase A2 audio:** add the row
  to `kit/audio/voices.yml` — the single source of truth for voice IDs — rather
  than hand-editing a download script; IDs are read from that file and are never
  hand-typed, because a transliterated ID is how a 404 gets written
  into a build — then download and spot-check `ґ ї є`, the apostrophe, and word
  stress on real sentences. Strip U+0301 before synthesis; keep `ґ ї є` and the
  U+02BC/U+2019 apostrophe. **Never** substitute a Russian voice.
- **Level-0 script onboarding stage.** **Decision:** a real, first-class course
  section `content/level-0/` (script onboarding) shipped **before** A1 — see §5.

---

## 3. Instantiation from the kit

Stand up the buildable site by building this repo *around* the kit and changing
only the marked values (per `kit/README.md`). Nothing shared is copied.
Concretely:

1. **Create the repo around the kit.** `ufl` holds a short `hugo.toml` (baseURL,
   title, languageCode, `[params]`, menus) whose `[module]` block carries

   ```toml
   [module]
     [[module.imports]]
       path = "github.com/boulingua/kit"
   ```

   plus a `go.mod`/`go.sum` requiring `github.com/boulingua/kit` at the pinned
   tag (`v1.0.0`), `boulingua.yml` (the per-course config the gate battery
   reads), the twelve-line `.github/workflows/deploy.yml` calling the org's
   reusable workflow, an empty `content/` skeleton with an empty
   `data/vgwort.yaml`, and the legal pages. Keep the existing `ufl/README.md`,
   `LICENSE`, and `brand/`. Do **not** copy `layouts/`, `assets/`, `i18n/`,
   `archetypes/`, `scripts/` or the gates, nor the kit's `data/` — this repo
   keeps only its own `vgwort.yaml` there. They must never appear in this repo,
   because they are the drift surface and a file that is not here cannot fork.
   Hugo resolves the layout side from the module; CI checks the kit out at the
   pinned tag so `scripts/` and the gate battery are on disk before Hugo runs.
   Never track `public/`.
2. **Vendor `_materials/`.** Run `kit materials sync` — it assembles the kit's
   `latex/`, `fonts/` and `brand/icons/` into the flat tree the LaTeX build
   expects — and commit it. This is the one vendored surface, because XeLaTeX
   cannot read a Hugo module; every file is verified against the digests in
   `kit.lock`, so a hand-edit fails the build rather than forking silently.
   (Earlier drafts said to copy `_materials/` from the template — `pagegen`
   never had one to copy.)
3. **Edit `hugo.toml`** (only the marked keys):
   - `baseURL = "https://boulingua.github.io/ufl/"`
   - `title = "Ukrainian — S. Le Boulanger"`
   - `languageCode = "uk"`, `defaultContentLanguage = "uk"`
   - `[params].navTitle = "Українська"` (or "Ukrainian"), `description`,
     `keywords = "Ukrainian,Ukrainian language,Cyrillic,CEFR,curriculum,OER"`
   - `params.code = "ufl"` (selects the `#C723A1` accent from the kit's
     `data/accents.yaml`). Setting it is not optional: the kit ships the neutral
     graphite `template` accent, so an unconfigured course looks obviously wrong
     instead of looking like DaF.
   - `[[params.social]].url = "https://github.com/boulingua/ufl"`
   - `[params.plausible].domain = "boulingua.github.io/ufl"` (kept **last**, per
     the TOML sub-table trap warning)
   - `[[menu.main]]` sections mirroring `content/`: **Level 0**, **A1**, **A2**,
     **B1**, **Materials** (Slide decks / Worksheets), **About**, **Legal**.
4. **Brand.** The kit's `data/accents.yaml` already carries `ufl` (`#C723A1` /
   hover `#A01C82` / dark `#E77ECE` / dark_hover `#EFA9DE`) — confirm, do not
   edit, and keep no `accents.yaml` in this repo; it arrives with the module.
   Regenerate the pentagon + favicons with the kit's `brand/make_icon.py`
   (writes into this repo's `static/` / `brand/`). The existing
   `brand/icon.svg|png` are already on-hue.
5. **Legal.** Fill the ⟨…⟩ placeholders in `impressum.md`, `datenschutz.md`,
   `haftungsausschluss.md`. In `datenschutz.md` keep the VG Wort METIS disclosure.
   Once filled, remove `|| true` from the legal-placeholder gate.
6. **First green build.** `hugo --minify --gc` locally; fix any theme glyph/menu
   issues; push to `main`; confirm `.github/workflows/deploy.yml` builds with
   `--panicOnWarning`, runs the gate battery and deploys to **GitHub Pages**.
   This is the "empty but live" milestone — the site builds and serves before any
   content lands.

---

## 4. Curriculum conformance target

**Declared target: `core` (A1–B1).** This is the honest, reachable target for a
free Ukrainian OER; B2/C1 are declared as `no-coverage` gaps, not silently
omitted (per `curriculum/docs/conformance.md` — declaring a gap is correct, not a
defect). Level 0 is pedagogical onboarding and maps to `preA1` descriptors where
they exist.

**Scope declaration (required, machine-readable).** Publish a
`conformance.yml` in this repo (mirroring `curriculum/examples/de-a1/`) that
names `framework: boulingua-curriculum`, `framework_version`, `language: uk`,
`declared_conformance: core`, and — per in-scope scale — the levels covered vs.
`no-official-descriptor`. The registry has **88 scales, 79 in-scope**
(`SIGN` excluded). For `core` we must touch **every in-scope scale that has an
A1/A2/B1 descriptor**; a scale the CV leaves empty at a level is satisfied by
recording `no-official-descriptor` — a *silently* missing scale is the only
conformance failure.

**Implement vs. declare-empty:**

- **Implement fully** the high-frequency activity scales that carry A1–B1
  descriptors: `REC.*` (oral/reading comprehension, orientation, instructions),
  `PROD.*` (oral/written production, sustained monologue), `INT.*` (conversation,
  information exchange, transactions, written interaction), core `LING.*`
  (general range, vocabulary, grammatical accuracy, phonological control — the
  last is load-bearing for Cyrillic), `SOC.sociolinguistic-appropriateness`,
  and `PRAG.*` (coherence, spoken fluency, turntaking).
- **Thin / declare-empty where the CV has no descriptor at these levels or the
  material is unavoidably light:** most `MED.*` (mediation) and `PLUR.*`
  (plurilingual/pluricultural) scales — implement the few with A2/B1 descriptors
  (e.g. `MED.processing-text`, `MED.collaborating-to-construct-meaning`),
  `no-official-descriptor` the rest. `SIGN` is out of scope entirely.

**Mapping units → descriptor IDs.** Every unit's front-matter `curriculum` block
uses `framework: cefr` with `cefr_level` and `cefr_can_do`. Each can-do resolves
to a curriculum ID `{LEVEL}.{DOMAIN}.{SCALE}.{SEQ}` (e.g.
`A1.INT.information-exchange.01`, `A2.REC.reading-for-orientation.02`). Maintain a
unit↔ID coverage manifest so no unit references a non-existent descriptor —
format, global uniqueness, and every `implements:` resolving to a real in-scope
(scale, level).

**Gate.** The reusable workflow
`boulingua/.github/.github/workflows/course-build.yml@v1` runs
`python .curriculum/scripts/conformance_audit.py resolve --manifest
conformance.yml --content content`. `id-audit.sh` audits the framework's *own*
level files and **cannot** validate this repo. Do not wire it here.

---

## 5. Content creation plan

Phased by CEFR level; effort tags **S / M / L** per phase. Recurring cast and
themes give continuity: follow **Оксана** (a student in Lviv), **Марко** (her
cousin abroad), and **пані Коваленко** (a teacher) across units — the same cast
threads dialogues, reading texts, and audio from Level 0 through B1.

**Phase 0 — Script onboarding (`content/level-0/`) · L.**
~6 units: (0.1) the alphabet in blocks + `ґ і ї є` contrasts; (0.2) sound↔letter
mapping and stress; (0.3) reading first words/names; (0.4) numbers, days, basic
signs; (0.5) the apostrophe, soft sign, iotated vowels; (0.6) print↔cursive +
typing. Maps to `preA1` where descriptors exist. Acceptance: a learner can decode
any Ukrainian word aloud and type `ґ`/apostrophe correctly.

**Phase 1 — A1 (`content/level-a1/`) · L.**
~14 units: greetings/introductions, family, home, food/shopping, daily routine,
directions, time, weather, nominative + accusative basics, present tense, gender,
plurals. Acceptance: every A1 in-scope scale mapped; each unit has objectives,
input, practise, produce, reflect; answer keys + teacher notes; ≥1 committed
deck + worksheet; sibling exam.

**Phase 2 — A2 (`content/level-a2/`) · L.**
~16 units: past tense + aspect intro, more cases (genitive, dative, locative,
instrumental), travel, health, work, past experiences, comparisons, future,
prepositions of place/motion. Acceptance as A1, plus audio for all dialogues/
texts using the verified `uk_UA-ukrainian_tts-medium` voice, with dialogue turns
alternating across its three speaker IDs (§2).

**Phase 3 — B1 (`content/level-b1/`) · L.**
~18 units: opinions/argument, conditionals, reported speech, aspect in depth,
vocative in use, work/study, media, culture/history (openly-licensed sources
only), abstract topics. Acceptance as A2, plus mediation-scale coverage where
descriptors exist.

**Exams — first-class siblings.** Each unit gets a sibling `…-exam/` bundle
(`--kind exam`), plus one **level exam** per level (Level 0, A1, A2, B1) with
`duration_min`, `total_points`, `notenschluessel`, and the module skills.
Committed exam PDFs live under `static/downloads/<level>/`.

**Appendices (`content/appendices/`) · M.** Alphabet & pronunciation chart;
Cyrillic↔Latin transliteration table; the seven cases (declension tables);
verb aspect pairs; number/time reference; Ukrainian↔German false friends &
common errors; cultural/intercultural notes; assessment grid. Each ≥1800 chars
carries a VG Wort mark (§7).

**Per-phase acceptance criteria (all phases).** (a) every unit's `curriculum`
block resolves under the §4 conformance gate; (b) `hugo --gc` builds clean; (c) VG Wort
coverage audit shows **0** unregistered editorial pages; (d) materials committed
and thumbnailed; (e) exams present and downloadable; (f) link-check green.

---

## 6. Website & materials

- **Section landings via shortcodes.** Every `_index.md` (`page_type: section`)
  uses `{{< hero >}} / {{< kicker >}} / {{< lead >}}` and `{{< card-grid >}}` /
  `{{< card >}}` for unit tiles — **never raw HTML** (per the standard). Level
  hubs, Materials hub, About all use the shortcode set the kit ships in its
  `layouts/_shortcodes/`.
- **Materials pipeline.** Generate decks and worksheets locally from the kit's
  branded LaTeX/ODF templates (`kit/latex/`, vendored into `_materials/`) —
  `.odp` + PDF decks, PDF worksheets — keyed to the `ufl` accent; **commit** outputs under
  `static/materials/` + `static/downloads/`. CI only *verifies* (`verify_downloads.py`,
  `pdf_attribution.py`) — no TeX Live in the deploy path. Cyrillic in LaTeX needs
  a Unicode engine (XeLaTeX/LuaLaTeX) with a Cyrillic-covering font — confirm the
  kit's LaTeX toolchain uses one before Phase 0 materials.
- **Native-voice audio.** Use the kit's Piper pipeline (`kit/audio/`) with
  **`uk_UA-ukrainian_tts-medium`** (CC0, three speakers in one model) per §2. Add
  its row to `kit/audio/voices.yml` rather than hand-editing a download script; generate OGG/Opus into
  `static/materials/audio/<unit>/` with transcripts in `data/audio/<unit>.json`,
  paired with on-page transcripts. **Decision/note:** Ukrainian is well served —
  five published voices, three of them *high* tier under Apache-2.0 — so
  availability and licence are not risks; the chosen voice's `ґ/ї/є` and stress
  quality must still be spot-checked before audio ships. Strip U+0301 before
  synthesis; keep `ґ ї є` and the apostrophe. Audio is committed, not built in CI.
- **Thumbnails & downloads.** `render_thumbs.py` for deck/worksheet previews;
  the `{{< downloads >}}` shortcode surfaces committed files; `verify_downloads.py`
  gate confirms every referenced file exists and is attributed.

---

## 7. VG Wort — pixel assignment for ALL content pages

**Required and non-skippable.** Every content page that is an original creative
Sprachwerk of **≥ 1800 rendered characters** — every unit, every exam, every
appendix, and long-form editorial prose (About, get-started) — receives **one**
VG Wort Zählmarke, per `kit/docs/vgwort-standard.md`. Navigation surfaces
(home, Materials hub, tag indexes, paginated continuations) and the **templated
legal pages** (Impressum/Datenschutz/Haftungsausschluss) get **no** mark.

**Process (per the standard):**

1. Draw **fresh public codes** (32-hex `Öffentlicher Identifikationscode`) from
   the author's **T.O.M.** account — never invent codes, never expose the private
   code. One code per work, one work per URL.
2. Register each in `data/vgwort.yaml` keyed by `url:` (base-stripped
   `RelPermalink`) or `path:` (`content/<File.Path>`), with `pixel_url` /
   `public_id`, `min_chars: 1800`, `author`, `registered_at`.
3. Rendering goes through the single resolver `layouts/_partials/vgwort/url.html`
   → `<head>` preload + eager `<body>` `<img>` (no JS, no consent gate,
   `visibility:hidden`, never `display:none`).
4. Record every mark in the **private usage registry** (§8 of the standard) —
   `Used / Projekt=ufl / Sprache=Ukrainian / Niveau / Kurstitel / URL / Pixel_URL`
   — kept **outside** this repo.
5. Gates: **coverage audit** (warning — flags any ≥1800-char editorial page
   without a mark), **render verify** (blocking — every registered pixel appears
   on exactly one URL), **hub guard** (blocking — `met.vgwort.de` absent from the
   Materials hub). Exclude `vgwort.de` from lychee.

**Estimated marks needed (full Level 0 + A1–B1):**
~54 units + ~54 sibling exams + 4 level exams + ~8 appendices + ~2 editorial ≈
**~120 Zählmarken** total. Draw them in tranches as content lands — the MVP
(Level 0 + A1: ~14 units, ~14 exams, ~2 level exams, ~4 appendices, ~2 editorial)
needs roughly **~36 marks** first.

---

## 8. Milestones & sequencing

- **M0 — Site live (empty).** §3 done: repo standing on the kit module with
  `_materials/` vendored, `ufl` accent + pentagon, legal placeholders filled, first green build on GitHub Pages.
  *Dependencies:* none. *Blocks:* everything.
- **M1 — Font & voice de-risking.** Confirm `ґ і ї є` + apostrophe render in the
  web font and in the kit's LaTeX templates (XeLaTeX); spot-check
  `uk_UA-ukrainian_tts-medium` for `ґ/ї/є` and stress quality. The voice search
  itself is finished (§2) — this is an audition, not a survey. *Blocks:*
  materials + audio phases.
- **M2 — Curriculum scaffold.** `conformance.yml` (`core`), unit↔ID manifest,
  the §4 conformance gate wired in CI. *Blocks:* content acceptance.
- **M3 — MVP: Level 0 + A1 live.** Script onboarding + A1 units, exams,
  materials, audio, VG Wort marks (~36). This is the **public launch** tranche
  given current demand.
- **M4 — A2 complete.**
- **M5 — B1 complete → full `core` coverage.**
- **M6 — Course complete.** All in-scope A1–B1 scales implemented or explicitly
  `no-official-descriptor`; all ≥1800-char pages carry marks; all gates green.

**Definition of done / ready to flip from *coming soon* to *active* on the world
map:** Level 0 + A1 complete and live (M3) — decode-and-type competence plus a
full A1 level with exams, committed materials, native audio, VG Wort coverage at
0 unregistered pages, the §4 conformance gate green, and a published
`conformance.yml`.
A2/B1 then extend the live course without another "coming soon" gate.

---

## 9. Open decisions & risks

- **Piper voice quality (risk).** Availability and licence are settled — five
  `uk_UA` voices, four licence-clear, a three-speaker CC0 primary (§2) — so the
  only open question is whether `uk_UA-ukrainian_tts-medium` handles stress, `ґ`
  and the apostrophe well enough. *Mitigation:* spot-check at M1; the fallback
  ladder is the three Apache-2.0 *high*-tier voices (`tetiana`, `mykyta`,
  `oleksa`), then transcript-only — **never** Russian TTS, at any point, for any
  segment. Audio phase is gated on this.
- **Font glyph coverage (risk).** Theme system fonts may box `ґ`/`ї`/`є` on some
  platforms. *Mitigation:* self-host an OFL Cyrillic face via `custom.css` only.
- **Orthography drift (decision).** Lock to the 2019 «Український правопис»; note
  where it differs from pre-2019 forms learners may encounter.
- **Transliteration scheme (decision).** Pick one system (recommend the Ukrainian
  national / BGN-PCGN family for names) and apply it consistently; phase out
  through A1.
- **Russian-interference (pedagogical risk).** Learners arriving via Russian
  conflate `і/и`, `г/ґ`, `е/є`, hard/soft signs. *Mitigation:* explicit contrast
  drills in Level 0 and a false-friends/interference appendix.
- **Cursive scope (decision).** Cursive Cyrillic is optional (worksheet track),
  not required for progression.
- **Sources (risk).** Cultural/historical B1 content must use only
  openly-licensed / public-domain sources, correctly cited — no copyrighted text
  reproduced.
- **Conformance honesty (decision).** Ship `core` (A1–B1); declare B2/C1 and thin
  mediation/plurilingual scales as explicit gaps rather than overpromising.
