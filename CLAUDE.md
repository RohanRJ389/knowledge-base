# Second Brain — Operating Manual

This repo is Rohan's personal knowledge base ("second brain"). Rohan feeds in sources (YouTube videos, articles, papers, books, podcasts, conversations) and personal views/tastes; Claude stores what is learned and retrieves it on request. Content spans any domain: AI, wildlife, art, movies, anime, etc.

## Layout

```
index.md                 Master map: decisions, knowledge, me, drafts, sources by domain. Read this first.
sources/<format>/        One file per source (videos, articles, papers, books, podcasts, other). Never deleted.
knowledge/<domain>/      What was learned, one note per topic/concept. Domains created on demand (ai/, wildlife/, art/...).
decisions/               Purchases and choices: requirements, candidates, what ruled each out, the pick, status.
                         Images for a decision go in decisions/_assets/<slug>/.
me/                      Rohan himself. me/profile.md, then one folder per topic: me/<topic>/taste.md,
                         plus logs/lists/owned items in the same folder (me/movies/theatre-log.md,
                         me/movies/watchlist.md, me/books/owned.md, me/watches/owned.md). Opinions: me/<topic>/opinions.md.
drafts/<topic>/          Outgoing content not yet posted (listings, posts). See drafts/README.md.
templates/               source.md, knowledge.md, taste.md, decision.md — copy these when creating files.
skills/                  Content-generation workflows (blog, Reddit, LinkedIn) that draw on this knowledge.
```

## Conventions

- Filenames: lowercase-kebab-case. Sources: `YYYY-MM-DD-short-slug.md` (date added). Knowledge: `topic-name.md`.
- Domains: lowercase single words or kebab-case (`ai`, `wildlife`, `art`, `movies`, `anime`, `personal-finance`). Reuse an existing domain before inventing one; use a subfolder only when a domain exceeds ~20 notes.
- Every file starts with YAML frontmatter (see templates). `tags` is a flat list of lowercase keywords — this is what makes grep lookup work, so be generous.
- Frontmatter fields everywhere: `title`, `type`, `domain` (sources use `domains: []`), `tags`, `updated` (sources use `added`).
  `type` is the kind of note: `source` | `knowledge` | `decision` | `taste` | `log` | `list` | `owned` | `profile`.
  Sources also have `format` (video, article...). Decisions also have `status`: researching | decided | bought | done | dropped.
- Knowledge vs decision: facts about the world (specs, comparisons, per-aspect research) go in `knowledge/`; Rohan's requirements, shortlist, pick and status go in `decisions/`. They link to each other.
- Links: relative markdown links (`[Transformers](../ai/transformers.md)`) so they work in VS Code, GitHub and Obsidian. Frontmatter `sources:` paths are relative too (`../../sources/...`).
- Searching: content folders are gitignored and the shell's `grep` skips gitignored files, so use `/usr/bin/grep -r` (or `rg --no-ignore`).
- Dates: absolute ISO dates (`2026-09-28`), never "last week".
- Keep attribution clear: what a **source** claims vs. **Rohan's own take**. Rohan's views go under "My take" in knowledge notes or in `me/`.
- Store summaries, key points and short quotes — not full copies of copyrighted text or transcripts.

## Ingesting a source

1. **Fetch it.** Articles/papers: WebFetch (or read the local PDF). YouTube: get metadata + transcript with `yt-dlp` (installed), e.g.
   `yt-dlp --skip-download --write-auto-subs --sub-langs en --sub-format vtt -o "<scratchpad>/%(id)s" <url>` and `yt-dlp --dump-json --skip-download <url>` for title/channel/date. If content can't be retrieved, ask Rohan to paste it or describe it — never invent contents.
2. **Check for duplicates**: grep `sources/` for the URL.
3. **Create the source file** in `sources/<format>/` from `templates/source.md`: metadata, summary, key points, notable quotes (with timestamps/pages), and Rohan's comments if he gave any.
4. **Integrate knowledge**: for each substantive idea, *update an existing* knowledge note if one covers it (grep first), otherwise create one from `templates/knowledge.md`. Add the source to the note's `sources` list and Sources section; add back-links from the source file's "Knowledge extracted" section. Note contradictions with existing notes explicitly rather than overwriting.
5. **Personal info**: tastes/opinions/ratings Rohan mentions go into `me/<topic>/` (e.g. anime watched → `me/anime/taste.md`). A purchase or choice he is weighing goes into `decisions/` from `templates/decision.md`.
6. **Update `index.md`**: add the source under "Sources by domain" (collapse 4+ sources from one research session into one line) and any new notes under their section.
7. **Report back** briefly: what was stored, which notes were created/updated.

## Answering questions ("what do I know about X", "what anime do I like", "what did that video say about Y")

1. Read `index.md`, then grep `knowledge/`, `decisions/`, `me/`, and `sources/` for keywords/tags/synonyms.
2. Answer from the knowledge base first, citing the files (and original sources) used.
3. If the KB has nothing or only partial coverage, say so clearly, then optionally add general knowledge labelled as *not from the knowledge base*. Offer to store anything new.

## Maintenance

- When `index.md` passes ~300 lines, split into per-domain `knowledge/<domain>/_index.md` files and keep `index.md` as a domain directory.
- If Rohan corrects something, fix the note and record the correction; don't leave stale claims.
- Claude is in charge of maintaining this knowledge base (since 2026-12-12): keep `index.md`, links, frontmatter and tags accurate, and flag stale or duplicate notes. Ask before deleting anything, committing or pushing.
- **The schema is living** (Rohan's standing permission, 2026-12-13): Claude may reorganize the structure whenever new content calls for it — add/merge/split domains, introduce subfolders, move or rename notes, add frontmatter fields, evolve templates, reshape `index.md`, or revise these conventions. Every restructure must: fix all relative links and back-links, keep frontmatter/tags valid, update `index.md`, update this file to describe the new layout, and add a line to the Schema changelog below. Don't delete content without asking.

## Schema changelog

- 2026-12-13 — Schema declared living; Claude may restructure as content grows.
- 2026-12-13 — Restructure: `me/` regrouped by topic (`me/movies/`, `me/books/`, `me/food/`, `me/watches/`; `me/tastes/` removed). New `decisions/` (earbuds, Casio F-91W split out of watches, AniList MCP choice, recharge plans moved from `knowledge/personal-finance/`) with `templates/decision.md`. Frontmatter standardised (`type` = note kind; sources' medium moved to `format`). `index.md` sources grouped by domain with batches collapsed. Drafts in per-topic folders; F-91W photos moved to `decisions/_assets/`. `decisions/` added to `.gitignore`. Obsidian graph: `decisions/` coloured red.
