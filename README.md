# albert.luppol.com

[![ci](https://github.com/aluppol/aluppol.github.io/actions/workflows/ci.yml/badge.svg)](https://github.com/aluppol/aluppol.github.io/actions/workflows/ci.yml)

The source of [albert.luppol.com](https://albert.luppol.com), the personal site of Albert Luppol: a home page, a page for each of the four main projects and the privacy notice of the demo apps on luppol.com. English is served at the root, Russian under [`/ru/`](https://albert.luppol.com/ru/).

## How it works

```mermaid
flowchart LR
    texts["i18n/en.json, i18n/ru.json<br/>every visible text"] --> generator
    templates["src/*.html<br/>one template per page"] --> generator
    generator["build.py and sitegen/<br/>check the sources, render the pages"] --> pages["index.html, nanolink/, family-tree/, life-balance/,<br/>platform/, privacy/, ru/<br/>generated pages, committed"]
    pages --> github["GitHub Pages<br/>albert.luppol.com"]
    static["styles.css, img/, sig/<br/>hand-written"] --> github
    projects["crazy-fingers, resume-v0, beetroot<br/>their own repositories"] -->|"/crazy-fingers/, /resume-v0/dist/, /beetroot/index/"| github
```

Every visible text lives in `i18n/<lang>.json`; the templates in `src/` hold the layout and `{{key}}` placeholders. `python3 build.py` turns them into static pages, `sitemap.xml` and `robots.txt`, which are committed, because GitHub Pages serves the repository as it is. GitHub Pages answers every missing address with `/404.html`. The project sites of the same GitHub account are served under this domain from their own repositories.

The generator is Python 3.11 or newer with the standard library only. A pure core turns the sources into pages (strings in, strings out); two edge modules read and write the files and run the command line.

| Module | What it does |
|---|---|
| `build.py` | the entry point: `python3 build.py [--check]` |
| `sitegen/site.py` | the sources of the site → its pages and warnings, or a refusal |
| `sitegen/texts.py` | one language file → its texts by key; fills `{{other.key}}` references |
| `sitegen/checks.py` | the checks across the sources: same keys in every language, known variables, same links, unused keys |
| `sitegen/pages.py` | one template in one language → one page |
| `sitegen/blocks.py` | the generated blocks: hreflang alternates, the language switcher, its flags |
| `sitegen/sitemap.py` | `sitemap.xml` (every page in every language, with its alternates) and `robots.txt` |
| `sitegen/markup.py` | `**bold**`, `[links](…)`, line breaks and escaping |
| `sitegen/settings.py` | the languages, the default language, the page variables, where the sources live |
| `sitegen/model.py` | the plain data the core passes around and the build error |
| `sitegen/disk.py` | edge: reads the sources, reads and writes the pages |
| `sitegen/cli.py` | edge: the two commands, write and check |

## Layout

- **Sources:** `src/` (one template per page), `i18n/` (the texts and their editing guide), `CNAME` (the domain).
- **Generated, committed, never edited by hand:** `index.html`, `nanolink/`, `family-tree/`, `life-balance/`, `platform/`, `projects/` (an old address that leads to the projects on the home page), `privacy/`, `404.html` and the same pages under `ru/`; `sitemap.xml`, `robots.txt`.
- **Hand-written:** `styles.css`, the one stylesheet of every page; `img/`, the pictures of the projects (1170×735, the demos as a guest sees them); `favicon.svg`; `og.png`, the link-preview picture, rendered once in a headless browser at 1200×630 from `preview/og.html`; and `sig/`, an e-mail signature page with its icons, which mail clients load by address: nothing in it is renamed or moved.
- **The generator, its tests and tools:** `build.py`, `sitegen/`, `tests/`, `tools/`, `.github/workflows/ci.yml`.
- **Not published:** `_config.yml` lists what GitHub Pages leaves out: the sources, the generator, the tests, the tools, `preview/` and this README.

## Change a text

1. Edit the value in `i18n/en.json` and `i18n/ru.json`; the keys stay the same in both files.
2. Run `python3 build.py` in the repository root.
3. Commit the JSON files together with the pages the build rewrote.

How to write bold text, links, line breaks and references inside a text, and how to add a page: [`i18n/README.md`](i18n/README.md).

## Build, check, test

```bash
python3 build.py                        # write the pages, sitemap.xml and robots.txt from src/ and i18n/
python3 build.py --check                # exit 1 if a committed page is not what the sources produce
python3 -m unittest discover -s tests   # contract, command-line, house-rules and layering tests
```

Both commands of `build.py` exit with 0 when they succeed; with 1 when the build refuses the sources (the message names the file, and the key where the refusal is about one; nothing is written) or when `--check` finds a file that differs from the build, a file that is missing, or a page under `ru/` that no source produces; with 2 on an unknown argument.

The CI workflow runs the tests and `python3 build.py --check` on every push and pull request, with Python 3.11 and the newest Python 3.

`python3 tools/shared_files.py <folder>` compares the files this repository shares with the repository of luppol.com (`build.py`, `sitegen/`, `tests/`, `tools/`, `styles.css`, `_config.yml`, `.gitignore`) with their copies in another checkout, and exits with 1 if any of them differs.

## Rules of the site

- No JavaScript and no third-party requests: a page load is the HTML, `/styles.css`, `/favicon.svg` and the pictures of that page from `/img/`.
- System fonts; light and dark follow `prefers-color-scheme`.
- English and Russian, with the same facts in both.
- The code follows the repository's rules, and the tests check them: `tests/test_house_rules.py` reads every Python file for comments, docstrings, functions over 30 lines, chains of more than 3 calls inside one module (a call into another module's public function is that module's first level, and recursion adds none), functions that change one of their own arguments, boolean parameters and vague names; `tests/test_layering.py` keeps the core free of file, process and terminal access.
