# Second Brain — Operating Manual

This repo is Rohan's personal knowledge base ("second brain"). Rohan feeds in sources (YouTube videos, articles, papers, books, podcasts, conversations) and personal views/tastes; Claude stores what is learned and retrieves it on request. Content spans any domain: AI, wildlife, art, movies, anime, etc.

## Layout

```
index.md                 Master map — every source and knowledge note, one line each. Read this first.
sources/<type>/          One file per source (videos, articles, papers, books, podcasts, other). Never deleted.
knowledge/<domain>/      What was learned, one note per topic/concept. Domains created on demand (ai/, wildlife/, art/...).
me/                      Rohan himself: me/profile.md (interests, background), me/tastes/<category>.md (anime, movies, music...), me/opinions/<topic>.md.
templates/               source.md, knowledge.md, taste.md — copy these when creating files.
skills/                  Content-generation workflows (blog, Reddit, LinkedIn) that draw on this knowledge.
```

## Conventions

- Filenames: lowercase-kebab-case. Sources: `YYYY-MM-DD-short-slug.md` (date added). Knowledge: `topic-name.md`.
- Domains: lowercase single words or kebab-case (`ai`, `wildlife`, `art`, `movies`, `anime`, `personal-finance`). Reuse an existing domain before inventing one; use a subfolder only when a domain exceeds ~20 notes.
- Every file starts with YAML frontmatter (see templates). `tags` is a flat list of lowercase keywords — this is what makes grep lookup work, so be generous.
- Links: relative markdown links (`[Transformers](../ai/transformers.md)`) so they work in VS Code, GitHub and Obsidian.
- Dates: absolute ISO dates (`2026-09-28`), never "last week".
- Keep attribution clear: what a **source** claims vs. **Rohan's own take**. Rohan's views go under "My take" in knowledge notes or in `me/`.
- Store summaries, key points and short quotes — not full copies of copyrighted text or transcripts.

## Ingesting a source

1. **Fetch it.** Articles/papers: WebFetch (or read the local PDF). YouTube: get metadata + transcript with `yt-dlp` (installed), e.g.
   `yt-dlp --skip-download --write-auto-subs --sub-langs en --sub-format vtt -o "<scratchpad>/%(id)s" <url>` and `yt-dlp --dump-json --skip-download <url>` for title/channel/date. If content can't be retrieved, ask Rohan to paste it or describe it — never invent contents.
2. **Check for duplicates**: grep `sources/` for the URL.
3. **Create the source file** in `sources/<type>/` from `templates/source.md`: metadata, summary, key points, notable quotes (with timestamps/pages), and Rohan's comments if he gave any.
4. **Integrate knowledge**: for each substantive idea, *update an existing* knowledge note if one covers it (grep first), otherwise create one from `templates/knowledge.md`. Add the source to the note's `sources` list and Sources section; add back-links from the source file's "Knowledge extracted" section. Note contradictions with existing notes explicitly rather than overwriting.
5. **Personal info**: tastes/opinions/ratings Rohan mentions go into `me/` (e.g. anime watched → `me/tastes/anime.md`).
6. **Update `index.md`**: add the source under "Sources log" and any new notes under their domain.
7. **Report back** briefly: what was stored, which notes were created/updated.

## Answering questions ("what do I know about X", "what anime do I like", "what did that video say about Y")

1. Read `index.md`, then grep `knowledge/`, `me/`, and `sources/` for keywords/tags/synonyms.
2. Answer from the knowledge base first, citing the files (and original sources) used.
3. If the KB has nothing or only partial coverage, say so clearly, then optionally add general knowledge labelled as *not from the knowledge base*. Offer to store anything new.

## Maintenance

- When `index.md` passes ~300 lines, split into per-domain `knowledge/<domain>/_index.md` files and keep `index.md` as a domain directory.
- If Rohan corrects something, fix the note and record the correction; don't leave stale claims.
- Claude is in charge of maintaining this knowledge base (since 2026-12-12): keep `index.md`, links, frontmatter and tags accurate, and flag stale or duplicate notes. Ask before deleting anything, committing or pushing.
