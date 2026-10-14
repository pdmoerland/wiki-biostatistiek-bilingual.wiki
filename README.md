# Wiki Biostatistics (bilingual) – source

Git repository behind the bilingual Dutch/English version of the
[Amsterdam UMC wiki biostatistiek](https://github.com/pdmoerland/wiki-biostatistiek-bilingual/wiki):
answers to frequently asked questions about statistics in medical research.
Migrated from the former MediaWiki (wikistatistiek.amc.nl) in September 2026.

## Dutch original, English translation

The Dutch pages are the original. The English pages were translated from them using AI
and have not been fully reviewed; where the two differ, the Dutch version takes precedence
(as noted at the top of each English page).

**When making changes, edit the Dutch page and then have the corresponding English page
updated by AI**, rather than editing the English page by hand. This keeps the two languages
in sync and the Dutch page the single source of truth.

## Structure

- One Markdown file per page; the file name is the page title.
- Dutch pages have no suffix (`Correlatie.md`); English pages end in `-EN` (`Correlation-EN.md`).
- `Home.md` / `Home-EN.md` are the start pages; `_Sidebar.md` and `_Footer.md` are shared.
- Images and attachments (PDF, DOC) sit in the root folder.

## Editing

```
git clone https://github.com/pdmoerland/wiki-biostatistiek-bilingual.wiki.git
```

- Internal links omit `.md`: `[t-test](T-test-EN)`.
- Keep the "Read this page in English" / "Deze pagina lezen in het Nederlands" link at the top of each page.
- Dutch pages use decimal commas (0,05); English pages use decimal points (0.05).
- Add new pages (in both languages) to `_Sidebar.md`.

Questions: statistiek@amsterdamumc.nl
