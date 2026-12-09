# CLAUDE.md

Guidance for Claude Code (or any Claude instance) working in this repo.

## What this repo is

A [Quartz](https://quartz.jzhao.xyz/) static site publishing the **Tenzig Almanac** — an in-universe, player-facing almanac of the Tenzig sector, a Stars Without Number tabletop campaign setting (campaign: *Dusk's Long Shadow*). The Almanac itself is a **present-day** compilation (era `3200`), cobbled together from sources of every age: pre-Scream Mandate records and fragments, centuries of post-Scream annotation, and contemporary reporting, gossip, and newswire copy. It is a compiled fictional document, not a wiki about the campaign — every file should read as a primary or annotated source *within* the fiction, not as GM reference material.

All page content lives under `content/`. Everything outside `content/` (config, workflow files, this file) is ordinary Quartz repo scaffolding.

## Content conventions

- **Frontmatter: `title` only.** Every page opens with a YAML block holding just the page title (`title: "Perope (0404)"`), which Quartz renders as the heading — so no `# H1` in the body. No other properties (no dates, tags, etc.): source type, provenance, and dates are written *in-fiction*, inside the page body (see "Document formats" below).
- **Wikilinks**, Obsidian/Quartz style: `[[filename]]` or `[[filename|Display Text]]`. Link target is the target file's slug (filename without `.md`), not its title. When adding a new page, check for natural cross-links to existing entries and add them both ways where it makes sense.
- **Never use `[[slug|Display]]` wikilink syntax inside a Markdown table cell.** GFM table parsing splits cells on every unescaped `|`, including the one inside the wikilink's alias syntax — this tears the link in half before it can render (confirmed by direct pipeline test, not just inspection). Backslash-escaping the pipe (`[[slug\|Display]]`) fixes the table split but then breaks the wikilink's own alias parsing instead. Inside tables, use a standard Markdown link — `[Display](slug)` — which has no pipe character at all and resolves to the same page. Wikilinks are fine everywhere else (prose, field notes, blockquotes).
- File slugs are `kebab-case` and descriptive (`the-porth-belt.md`, not `porth.md`).

## Document formats

Entries are built from a small set of in-fiction document types, used as flavor, not as a rigid schema:

- **Mandate Record** — dry, bureaucratic pre-Scream survey data, in a fenced code block:
  ```
  MANDATE RECORD — SYSTEM SURVEY
  Coordinates:   ####
  Star Type:     ...
  Population:    ...
  Tech Level:    TL#
  Starport:      Class #
  Last Verified: YYYY.DDD
  ```
  Variants: `MANDATE RECORD — POLITICAL/ORGANIZATIONAL ENTITY` (factions/companies), `MANDATE RECORD — NAVAL ASSET COMMISSIONING`, `PERSONS OF INTEREST REGISTRY`.
- **Field Dispatch** — first-person, present-tense, unpolished. Header block: `FIELD DISPATCH (RECOVERED, PRE-SCREAM)` or similar, with `Location:` / `Transmission:` lines.
- **Unverified Intelligence Log** — rumors, gossip, secondhand reports. Header block with `Reliability:` (`unverified` / `secondhand` / `confirmed`), `Location:`, `Source:`, `Logged:`.
- **Field Note** — a later annotation on any of the above, signed and dated:
  `> **[FIELD NOTE — Name/Role, stardate]**` followed by the note text.
- Primary fragments (ledgers, proclamations, letters, manifests) don't need a formal header — a simple `*[hand unknown, undated]*` attribution line is enough.
- **Newswire** — present-day public ticker copy, collected on `content/the-perope-wire.md`. New issues go on top as the "Current Issue"; the previous current issue moves down to the head of "Back Issues" (newest first). Also refresh the "Latest from the Wire" callout at the top of `content/index.md` with the new issue's stardate and 3–4 headline links (`[[the-perope-wire#Exact Heading|Exact Heading]]`). Each issue opens with a `TABET–PEROPE PUBLIC NEWSWIRE — WEEKLY DIGEST` header block; headlines and wire text are neutral press copy, with signed field notes in the margins. Source tickers live in the vault as `3200.NNN News ticker.md` — never carry over their `#game/secret` rumor tables.

## Voice

- **Many sources, not a few recurring narrators.** Don't default to the same two or three named annotators across every entry — invent new one-off voices freely (haulers, dockhands, Mandate surveyors, smugglers, Cerberus Corps agents, Archive adepts, warlords, physicians, etc.). A handful of names may recur, but no single voice should dominate the book.
- Mix sources of different ages within an entry where it makes sense: pre-Scream, post-Scream, and present-day. Pre-Scream fragments don't know what's coming; later field notes read them with hindsight, and should sometimes disagree with each other.
- Dry/bureaucratic for Mandate records, terse and unpolished for dispatches, personal and opinionated for field notes. Let entries contradict each other — the book is a compilation, not a single authorial voice, and unresolved contradictions are a feature.

## In-fiction dating

- **The Scream** happened ~600 years before "now." The present, when the Almanac is being compiled and the campaign is live, is `3200.xxx`.
- Pre-Scream Mandate-era dates: roughly `2580`–`2620.xxx`.
- Post-Scream annotations and fragments: anywhere from the Scream to the present, mostly `3100`–`3199.xxx`.
- Present-day material (dossiers, news, recent field notes): `3200.xxx`. Don't date anything later than the most recent session's stardate in the vault, and don't report events the players haven't reached yet.

## Source material — the GM vault (`Tenzig/`)

`Tenzig/` in the repo root is a symlink to the GM's Obsidian campaign folder (`/Users/wfan/SynologyDrive/notes/Games/Stars/Tenzig/`), git-ignored and outside `content/`, so it is never built or published. It holds session logs, NPC/faction/location notes, and GM secrets (`Secrets Tenzig.md`, anything tagged `#game/secret`). It has its own `CLAUDE.md`, which is a GM briefing, not instructions for this repo.

- **Read-only from here.** Never edit, move, or create files in the vault while working on the Almanac.
- Only pull from it when the user directs ("make an entry for Avire from the vault"). Don't trawl it unprompted.
- Never copy vault notes into `content/` verbatim. Treat them as raw facts and rewrite them as in-fiction documents following the conventions above: Obsidian wikilinks repointed to Almanac slugs, GM-voice stat blocks and session mechanics dropped.
- Vault notes regularly state secrets outright. Filter every extraction against the hard constraints below, and against anything players haven't learned in play (check session logs if unsure). When in doubt, ask.

## Hard constraints — do not leak GM-secret material

This is a **player-facing** document. Never include, confirm, or strongly imply any of the following, even obliquely:

- The true methodology of Project Lighthouse (psionic experimentation on children).
- The Eurymedon Concern → Shipyards of Eurymem "founding crime" / cover-up.
- The Lady of Light's true identity (Dr. Seraphine Voss) or her nature.
- Cassiel Voss's precognition or any "second Scream" foreshadowing.
- The Great Archive's true origin (seeded by the Inuar / the Promiton).
- Any named NPC's hidden loyalties or secret backstory not already public in play.

When in doubt, leave it vague, contradictory, or omit it entirely — that's consistent with the book's voice anyway.

**Eurymedon Concern and the Shipyards of Eurymem specifically:** any connection between them must stay at the level of a character's own guess or a coincidence a sharp reader could notice (shared home system, a name that sounds similar, a stamp that's older than it should be) — never stated in the compiler's own neutral voice as settled fact. This includes non-text signals: don't reuse the same logo/image for both, don't give them identical branding, and don't word an unsigned intro paragraph in a way that asserts continuity between them. Players are meant to piece this together themselves.

## Quartz config

- **`ContentMeta` plugin must stay disabled** (`enabled: false` on the `github:quartz-community/content-meta` entry in `quartz.config.yaml`). It renders a real-world "date · N min read" line under every title. Since content files intentionally carry no frontmatter dates, it falls back to git/filesystem timestamps and shows today's date on a document that's supposed to be six hundred years old — an immersion-breaking anachronism, not a bug. Don't re-enable it as part of an unrelated config cleanup.

## Build & publish

```
npx quartz build --serve      # preview locally at localhost:8080
npx quartz sync                # commit + push content changes
```

GitHub Pages deploys via `.github/workflows/deploy.yaml` on push to the default branch. See `README.md` for full publishing steps.
