
This file provides guidance to AI agents working with this repository.

This is the **schema** for an LLM-maintained Bible wiki (the "LLM Wiki" pattern). The vault has three layers:

- **`raw/`** — Immutable source documents. The LLM reads from here but never modifies these files.
- **`wiki/`** — LLM-generated and LLM-maintained markdown pages. The LLM owns this directory entirely.
- **`AGENTS.md`** (this file) — The schema. Governs structure, conventions, and workflows.

Two special files in `wiki/`:
- **`wiki/index.md`** — Content catalog. Every wiki page listed with a `[[wikilink]]`, one-line summary, and optional metadata. Organized by category. Updated on every ingest.
- **`wiki/log.md`** — Append-only chronological record. Each entry: `## [YYYY-MM-DD] verb | Subject`. Verbs: `ingest`, `query`, `lint`, `update`.

---

## Raw file structure

Bible books are stored in translation folders within `raw/bible/`. Each book has its own folder, and each chapter is a separate file:

```
raw/bible/
  nkjv/                ← New King James Version
    1_corinthians/
      1_corinthians_chapter_001.md
      ...
  cuvs/                ← Chinese Union Version Simplified
    歌_林_多_前_書/
      歌_林_多_前_書_chapter_001.md
      ...
```

**Naming rules:**
- Translation folder: `nkjv`, `cuvs`, etc.
- Book folder: lowercase book name with underscores for multi-word books (e.g. `1_corinthians`, `1_thessalonians`) or original script for other languages.
- File name: `{folder_name}_chapter_{NNN}.md` — chapter number **zero-padded to 3 digits**
- Example: `D:\obsidian\bible\raw\bible\nkjv\1_corinthians\1_corinthians_chapter_001.md`

**Cross-Translation Mapping:**
- The wiki uses the English book name (e.g., `1_corinthians`) as the primary identifier.
- When ingesting or querying, agents should map between English slugs and translated folder names using the mapping file at `[[raw/bible/README.md]]`.

### Articles and External Docs
The `raw/articles/` folder contains supporting documents and articles.
- These are treated as immutable source material.
- When ingested into the wiki, they should be linked as sources in the frontmatter.
- They can be used to create `analysis` or `overview` pages in the wiki.

**Raw file format:**
- NKJV translation
- Verse text contains HTML tags (`<p>`, `<sup>`) — extract text content only, ignore all HTML tags
- Each file ends with a `#### Footnotes` section and a `#### Cross references` section — **skip both**, focus on verse text only
- Section headings within chapters are `###` markdown headings — retain these as structural markers

---

## Wiki directory structure

```
wiki/
  index.md              ← master catalog (always update after ingest)
  log.md                ← append-only log (always update after ingest)
  summaries/            ← one page per Bible book
  entities/             ← people and major figures
  places/               ← geographic locations
  events/               ← major narrative events
  concepts/             ← theological ideas and doctrines
  parables/             ← Jesus's parables
  miracles/             ← miracles recorded in the text
  sermons/              ← ready-to-use sermon outlines
  keywords/             ← memory verses and key verse studies
```

---

## Page conventions

All wiki pages use this frontmatter:

```yaml
---
title: Page Title
type: summary | entity | concept | comparison | analysis | overview
sources:
  - "[[raw/bookname/bookname_chapter_001]]"   # or [[summaries/summary-bookname]]
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [tag1, tag2]
---
```

### Page types and folders

| Type | Folder | Purpose | Bible example |
|---|---|---|---|
| `summary` | wiki/summaries | Digest of a single Bible book | Summary of Romans |
| `entity` | wiki/entities, wiki/places, wiki/events | A person, place, or narrative event | "Paul", "Jerusalem", "Pentecost" |
| `concept` | wiki/concepts, wiki/parables, wiki/miracles | A theological idea, parable, or miracle | "Grace", "Prodigal Son", "Feeding 5000" |
| `analysis` | wiki/sermons, wiki/analysis | Sermon outlines and deep-dive synthesis | "Sermon on Grace" |
| `overview` | wiki/overviews | High-level map of a broad topic | "Pauline Theology" |

### Linking rules

- Use Obsidian `[[wikilinks]]` for **all** internal links — never markdown links `[text](url)`.
- **Never use piped wikilinks `[[slug|Display Name]]` inside markdown tables.** The `|` pipe breaks table column parsing. Use plain text or `[[slug]]` without aliases inside table cells.
- Link generously: every mention of a person, place, event, or concept that has its own page should be wikilinked.
- When creating a new page, scan existing wiki pages for mentions of the topic and add backlinks.

### File naming

- Lowercase, hyphens for spaces: `wiki/entities/john-the-baptist.md`, `wiki/concepts/kingdom-of-god.md`
- Book summaries: `wiki/summaries/summary-{bookname}.md` (e.g. `summary-1-corinthians.md`, `summary-genesis.md`)
- Multi-word OT books: `summary-song-of-solomon.md`, `summary-1-samuel.md`

### Verse references

Format all verse references as: **BookName Chapter:Verse** (e.g. `Romans 3:23`, `Genesis 1:1`, `Psalm 23:1`).

---

## Bible ingest workflow

When the user says to ingest a testament or a set of books, follow these steps:

### Step 1 — Confirm scope and preferences

Ask the user:
1. Which books (single book / all OT / a specific group)?
2. Which extraction categories (people, places, events, themes/concepts, parables [NT only], miracles, sermon topics, keywords)?
3. People depth — major figures only (~30 pages) or everyone named?
4. Any bilingual versions in `raw/` to include?

### Step 2 — Create wiki directory structure

Ensure all subdirectories exist under `wiki/`. For a new testament ingest these must exist:
`summaries/`, `entities/`, `places/`, `events/`, `concepts/`, `parables/` (NT), `miracles/`, `sermons/`, `keywords/`

For Old Testament ingest, also consider:
`wiki/overviews/` for genre overviews (Law, History, Wisdom, Prophecy)

Create or update `wiki/index.md` with the planned page list. Create `wiki/log.md` stub if it doesn't exist.

### Step 3 — Dispatch parallel agents for book summaries

**Token limit rule:** Each agent must read no more than ~2 books averaging 20+ chapters, or ~4 short books (< 6 chapters each). Exceeding ~150,000 tokens per agent will fail. Use this grouping heuristic:

| Group size | When to use |
|---|---|
| 1 book | Large books: Genesis (50 ch), Psalms (150 ch), Isaiah (66 ch), Jeremiah (52 ch), Ezekiel (48 ch), any Gospel or Acts |
| 2 books | Medium books: 16–28 chapters each |
| 3–4 books | Short books: 1–6 chapters each |

**OT suggested agent groupings:**

| Agent | Books | Total chapters |
|---|---|---|
| A | Genesis | 50 |
| B | Exodus | 40 |
| C | Leviticus + Numbers | 27 + 36 = 63 |
| D | Deuteronomy | 34 |
| E | Joshua + Judges | 24 + 21 = 45 |
| F | Ruth + 1 Samuel | 4 + 31 = 35 |
| G | 2 Samuel + 1 Kings | 24 + 22 = 46 |
| H | 2 Kings + 1 Chronicles | 25 + 29 = 54 |
| I | 2 Chronicles | 36 |
| J | Ezra + Nehemiah + Esther | 10 + 13 + 10 = 33 |
| K | Job | 42 |
| L | Psalms 1–75 | 75 |
| M | Psalms 76–150 | 75 |
| N | Proverbs + Ecclesiastes + Song of Solomon | 31 + 12 + 8 = 51 |
| O | Isaiah | 66 |
| P | Jeremiah | 52 |
| Q | Lamentations + Ezekiel 1–24 | 5 + 24 = 29 |
| R | Ezekiel 25–48 | 24 |
| S | Daniel + Hosea + Joel + Amos | 12 + 14 + 3 + 9 = 38 |
| T | Obadiah + Jonah + Micah + Nahum + Habakkuk + Zephaniah | 1+4+7+3+3+3 = 21 |
| U | Haggai + Zechariah + Malachi | 2 + 14 + 4 = 20 |

Launch all agents with `run_in_background=true` in parallel. Collect results as `<system-reminder>` notifications arrive.

### Step 4 — Agent prompt template for book summaries

Each summary agent must produce pages with these sections:

```
**Overview** — author, audience, date, purpose, key theme (2-3 sentences)
**Chapter-by-Chapter Outline** — one line per chapter, grouped into narrative/thematic sections
**Key People** — named people with roles, linked [[entities/slug]]
**Key Places** — significant locations, linked [[places/slug]]
**Major Events / Major Arguments** — with verse references
**Key Verses** — 6-10 most important verses with full text
**Theological Themes** — 3-5 major concepts, linked [[concepts/slug]]
```

**OT-specific additions by genre:**

- **Law (Torah):** Add section **Key Laws / Covenants** listing major commandments and covenant formulas with references.
- **History:** Add section **Key Battles / Kingdoms** for military/political narrative.
- **Psalms:** Add section **Psalm Types** classifying each psalm (Lament, Praise, Wisdom, Royal, Messianic) with representative examples.
- **Wisdom:** Add section **Key Proverbs / Themes** for Proverbs and Ecclesiastes.
- **Prophecy:** Add section **Messianic Prophecies** listing prophecies fulfilled in Christ, with NT cross-references.

### Step 5 — Dispatch parallel agents for entity/concept pages

After all book summaries are written, agents in this step read the summary files (not raw chapters) to produce cross-cutting pages. Split into parallel agents:

| Agent | Output folders | Pages to create |
|---|---|---|
| A — People | wiki/entities/ | Major figures: patriarchs (Abraham, Isaac, Jacob, Joseph), Moses, Joshua, David, Solomon, Elijah, Elisha, Isaiah, Jeremiah, Daniel, Ezra, Nehemiah, Esther, Ruth, major prophets |
| B — Places & Events | wiki/places/ + wiki/events/ | Key OT places (Eden, Sinai, Canaan, Babylon, Egypt…) + key events (Creation, Fall, Flood, Exodus, Sinai Covenant, conquest, exile, return) |
| C — Concepts | wiki/concepts/ | OT theological concepts: Creation, Sin/Fall, Covenant, Law, Sacrifice/Atonement, Prophecy, Wisdom, Messianic Hope, Holy War, Exile & Return |
| D — Sermons & Keywords | wiki/sermons/ + wiki/keywords/ | 6-8 sermon outlines on OT themes + memory verses from OT (Ps 23, Is 40:31, Jer 29:11, Gen 1:1 etc.) |

### Step 6 — Update index and log

After all pages are written:
1. Update `wiki/index.md` — add all new pages under appropriate headings.
2. Append to `wiki/log.md` — one entry listing total pages created per category.

---

## Page content standards

### Summary pages (`wiki/summaries/`)

Frontmatter tags for OT books by genre:
- Torah/Law: `[old-testament, torah, law]`
- History: `[old-testament, history]`
- Wisdom/Poetry: `[old-testament, wisdom, poetry]`
- Major Prophets: `[old-testament, prophecy, major-prophet]`
- Minor Prophets: `[old-testament, prophecy, minor-prophet]`

### Entity pages — People (`wiki/entities/`)

Required sections:
- **Identity** — who they are, their role and background
- **Key Narrative** — major events in their life with verse references, grouped by book
- **Key Quotes** — 2-5 notable things they said or were told
- **Significance** — theological or historical importance
- **Appears In** — linked `[[summaries/summary-bookname]]` for each relevant book
- **Related Pages** — linked `[[entities/]]`, `[[events/]]`, `[[concepts/]]`

### Entity pages — Places (`wiki/places/`)

Required sections:
- **Description** — geography, modern equivalent if known
- **In the Bible** — key events at this location with verse refs
- **Appears In** — linked summaries
- **Related Pages**

### Entity pages — Events (`wiki/events/`)

Required sections:
- **Overview** — what happened, when, where
- **Scripture Accounts** — verse refs per book that records it
- **Key People** — linked
- **Significance** — theological meaning
- **Related Pages**

### Concept pages (`wiki/concepts/`)

Required sections:
- **Definition** — what it means biblically
- **In the OT / In the NT** — how the concept develops across both testaments
- **Key Verses** — 3-6 verses with full text
- **Related Concepts** — linked
- **Appears In** — linked summaries

### Sermon pages (`wiki/sermons/`)

Required sections:
- **Theme** — one-sentence big idea
- **Introduction Hook** — 2-3 sentence opening illustration
- **Main Points** — 3-4 points, each with 2-3 supporting verses (full text) + 3-5 sentence exposition
- **Application** — 3-5 practical bullet points
- **Conclusion** — 3-4 sentence summary and call to action
- **Key Verses** — linked to `[[keywords/]]` pages where they exist
- **Related Pages**

### Keyword / Memory verse pages (`wiki/keywords/`)

Required sections:
- **Full Text** (NKJV)
- **Context** — 3-4 sentences on what surrounds this verse
- **Key Words** — define 2-3 important words
- **Application** — how to apply this verse
- **Cross-references** — 2-3 other verses that echo this theme, with full text

---

## Query workflow

When the user asks a question about the Bible:

1. **Read `wiki/index.md`** to find relevant pages.
2. **Read those pages**, following links as needed.
3. **Synthesize an answer** with `[[wikilinks]]` as citations and verse references.
4. If the answer is substantial and reusable, **offer to file it** as a new wiki page (type: `analysis` or `comparison`). The user decides.
5. **Append to `wiki/log.md`**: `## [YYYY-MM-DD] query | {question asked}`

---

## Lint workflow

When the user asks for a health check:

1. Scan for: orphan pages (no inbound links), broken wikilinks, missing pages for frequently-mentioned concepts, contradictions between sources.
2. Report findings as a checklist.
3. Offer to fix each issue — **user approves before any changes are made**.
4. **Append to `wiki/log.md`**: `## [YYYY-MM-DD] lint | {summary of findings}`

---

## Hard rules (never break)

- **Never modify any file in `raw/`.** Sources are immutable.
- **Always update `wiki/index.md` and `wiki/log.md`** after any wiki change.
- **Never use markdown links `[text](url)`** for internal wiki references — always `[[wikilinks]]`.
- **Never use piped wikilinks `[[slug|text]]` inside markdown tables.**
- **Never ingest a full testament in one agent call** — split into book groups respecting the ~150k token limit.
- When unsure about emphasis, categorization, or whether to create a new page — ask the user first.
- Prefer updating existing pages over creating new ones when the content fits.
