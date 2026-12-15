# Texts and languages

The site is in English and Russian. Every visible text lives in one file per language:

- `en.json`: English, the default, served at the site root (`/`, `/nanolink/`, `/family-tree/`, `/life-balance/`, `/platform/`, `/privacy/`)
- `ru.json`: Russian, served under `/ru/`

The page layouts are the templates in `../src/` (one per page). A template shows a text by its key: `{{home.hero.title}}` is `"home" → "hero" → "title"` in the JSON files.

## Change a text

1. Edit the value in the JSON file of that language (keep the keys identical in both files).
2. In the repository root run `python3 build.py`. It rewrites every generated page, the ones under `ru/` too.
3. Commit the JSON together with the generated HTML. GitHub Pages serves the HTML as it is.

`python3 build.py --check` fails if the committed HTML is not what the sources produce; run it before pushing (the CI workflow runs it on every push too). If a key is missing in any language, the build stops, names the file and the key and writes nothing.

Both commands exit with 0 when they succeed, with 1 when the build refuses the sources or `--check` finds a page that differs from the build, and with 2 on an unknown argument. The generator is `build.py` with the package `sitegen/`; `../README.md` describes it and its tests.

## Inside a text

- `**bold**` makes bold text; `[text](address)` makes a link (a text must link to the same addresses in both languages).
- `\n` is a line break; `\u00ad` (the soft hyphen, U+00AD) marks a place where a long word may break on a narrow phone.
- `{{site.email}}` inserts another key's text.
- Texts used in the page title or meta tags must be plain; the build says so if one is not.

## Add a text or a page

Add the key to both files and use `{{key}}` in the template. A new page is a new `src/<name>.html`, served at `/<name>/` and `/ru/<name>/`; a template whose name starts with `_` is not a page; `src/404.html` is the page GitHub Pages shows for a missing address, written to `/404.html` and `/ru/404.html`, without alternates and outside `sitemap.xml`. Links to this site's pages are written `{{@prefix}}/nanolink/` so that they stay in the reader's language; links to the live demos end in `{{@demo}}`, which adds `?lang=ru`; `{{@lang}}` is the code of the page's language. A text may use these three; `{{@url}}` (the page's own absolute address), `{{@origin}}` (the site's), `{{@alternates}}` and `{{@switcher}}` are for the templates only.

## Rules

- Product names, technologies, and people's and company names stay in Latin script in every language.
- `/sig/` is not generated and stays English. Never move or rename anything in it: Gmail caches the signature images by address.
