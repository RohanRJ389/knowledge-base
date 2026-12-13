# Second Brain

A personal knowledge base: everything I learn from videos, articles, papers, books and conversations, plus my own tastes and views, stored with its sources so it can be looked up later.

## Structure

- `index.md`: master map of everything stored
- `sources/`: one file per source (videos, articles, papers, books, podcasts, other), with metadata and a summary
- `knowledge/`: what I've learned, organized by domain (ai, wildlife, art, ...), with each note linked to its sources
- `me/`: my profile, then one folder per topic (movies, books, ...) with tastes, logs and lists
- `decisions/`: purchases and choices, with requirements, shortlist and status
- `templates/`: templates for source, knowledge and taste files
- `skills/`: content-generation workflows (blog, Reddit, LinkedIn)

## How to use

Give Claude a link or some information ("save this video: <url>", "I just watched X, loved it") and it will store the source, extract the knowledge and update the index. Ask a question ("what do I know about diffusion models?", "what anime do I like?") and it answers from this knowledge base, citing the files. The full rules are in `CLAUDE.md`.
