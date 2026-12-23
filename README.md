Biblatex-japanese
=================

The package WILL provide a framework to use the [biblatex package](https://github.com/plk/biblatex) for making bibliographies in Japanese articles and books.
The development of the package has been just started; the package is not practical at present.

The present version is designed to work with at least v3.4 of biblatex.

The details are explained in doc/biblatex-japanese.pdf (now only available in Japanese).

Changes in this fork
--------------------

### New options

- `jafirst` (default: `false`): sort Japanese entries before Western entries when `true` (default is Western → Japanese).
- `jalocation` (default: `false`): print publication location (`location`/`address`) for Japanese entries when `true`.
- `singleurl` (default: `true`): keep only one URL-like field with priority `eprint` (arXiv) > `doi` > `url`.
- `comma` (default: `，`), `period` (default: `。`), `colon` (default: `：`): fullwidth punctuation used in Japanese entries.
- `namedelim` (default: `・`): delimiter between Japanese co-author names.

### Updated defaults

- Targets LuaLaTeX + Biber (warns on other TeX engines).
- `biblatex` defaults: `backend=biber`, `sortlocale=ja`, `sorting=nyt`, `isbn=false`.
- When `babel` or `polyglossia` is loaded, defaults to `language=auto,autolang=other*,langhook=extras` (otherwise `language=japanese`).
- Normalizes `langid` (with `language` fallback, default `english`) from BCP 47 / ISO 639-2 / English names to `japanese` / `english` / `french` / `ngerman`, clears `language` from output, and sets `presort` for Western/Japanese separation.
- Default `\biblabelsep` is `0.5\zw` (`0.5em` if `\zw` is undefined).

License
-------

The package may be distributed and/or modified under the terms of
the 2-clause BSD license (see LICENSE).

Contact
-------

Issues and pull requests via [Github](https://github.com/Niccori250k/biblatex-japanese) are welcome.

