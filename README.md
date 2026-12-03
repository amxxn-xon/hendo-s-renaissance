# Hendo's Renaissance

Two bilingual dictionaries, **East Syriac → Malayalam** and **Qur'anic Arabic → Malayalam**, compiled from named scholarly sources and served as one small web app. Every field on every entry says where it came from and how much checking it has had.

Built for *Automating Dictionary Compilation*, a Hendo Projects internship at IIT Goa.

**Live site:** [East Syriac → Malayalam](https://hendo-s-renaissance.onrender.com/syriac/) · [Arabic → Malayalam](https://hendo-s-renaissance.onrender.com/arabic/)

![An entry page in the East Syriac dictionary](docs/screenshots/entry-syriac.png)

## At a glance

| | East Syriac → Malayalam | Arabic → Malayalam |
| --- | --- | --- |
| Word forms | 19,421 (every word of the Peshitta NT) | 19,886 (every word of the Qur'an) |
| Roots · lemmas | 2,010 · 3,038 | 1,642 · 4,817 |
| Lexical backbone | SEDRA III (G. A. Kiraz) | Qur'anic Arabic Corpus 0.4 |
| English glosses | from SEDRA III, 99.9% of forms | cross-matched from camel_morph, 75% |
| Malayalam glosses | machine drafts via Olam, 92% | machine drafts via Olam, 71% |
| Vocalised headword | pending the SEDRA IV fetch | from source (Uthmani orthography) |
| Example verses | real verses, cited | real verses, cited |

## What makes it different

**Nothing is generated at lookup time.** We compile every entry offline, once, into SQLite. The website can only retrieve what was compiled; if a word isn't there, it says so and logs the search so the next compile can cover it.

**Every field carries its provenance.** Badges on the page (*source*, *decoded*, *cross-matched*, *machine draft*, *draft*, *pending*) say how each piece was made, so a reader can tell a verbatim lexicon gloss from an unvetted transliteration at a glance.

**One pipeline, two languages.** The Arabic dictionary reuses the Syriac machinery through a single adapter contract, which is the point of the project: the workflow should port to other under-resourced scripts.

## Screenshots

| Home | Arabic entry | Phone | Dark |
| --- | --- | --- | --- |
| ![Home page](docs/screenshots/home.png) | ![Arabic entry](docs/screenshots/entry-arabic.png) | ![Entry on a phone](docs/screenshots/mobile-entry.png) | ![Dark theme](docs/screenshots/entry-dark.png) |

## Quick start

```bash
pip install -r requirements.txt                 # Flask, requests, gunicorn: enough to run the site
python3 app.py                                  # serves both dictionaries at http://127.0.0.1:5000
```

The compiled stores (`data/dictionary.db`, `data/dictionary_ar.db`) are committed, so the site runs straight after cloning. To rebuild them from source:

```bash
pip install -r requirements-compile.txt         # adds pymupdf, used only by the Syriac compile
python3 compile.py build --top 100000           # Syriac: every word form of the Peshitta NT
python3 compile_arabic.py build --top 100000    # Arabic: every word form of the Qur'an
python3 compile.py fetch-vocalised              # Syriac vowel-pointed headwords from SEDRA IV
                                                #   (run on a home or campus connection; see docs/deployment.md)
python3 export_dictpress.py                     # writes data/dictpress_import.csv for dictpress
```

## Tests

All five suites run with plain `python3`, no test runner needed, and must stay green after any change.

| Command | Checks | Covers |
| --- | --- | --- |
| `python3 tests/test_core.py` | 9 | SEDRA III parsing and morphology, Unicode map, Olam pivot, normalisation, lookup |
| `python3 tests/test_arabic.py` | 6 | Buckwalter map, corpus shape, transliteration, glosses, adapter contract, lookup |
| `python3 tests/test_lexical_aids.py` | 6 | the Lexical Aids coverage boost (skips cleanly without the PDF) |
| `python3 tests/test_app.py` | 28 | every route, search modes, root and lemma pages, keyboards, 404s |
| `python3 tests/test_online_lookup.py` | 20 | the live web panel, fixture-anchored (2 live checks skip offline) |

## Repository layout

```
app.py                 the website: both dictionaries, /syriac/ and /arabic/
dict_registry.py       per-dictionary settings (store, script, keyboard, version)
online_lookup.py       the "Elsewhere on the web" panel (live, never stored)
compile.py             offline compiler, Syriac: build | fetch-vocalised | stats
compile_arabic.py      offline compiler, Arabic: build | stats
export_dictpress.py    compiled store → dictpress import CSV

suriyani/              Syriac backbone: SEDRA III reader, corpus, lookup, transliteration
arabiyya/              Arabic backbone: QAC reader, Buckwalter map, camel_morph glosses
tables/                transliteration rule tables (TSV, DRAFT v0, human-editable)
templates/  static/    the site's HTML, CSS and JavaScript
data/                  vendored sources (each with a PROVENANCE.md) and the two stores
tests/                 five suites plus recorded fixtures
tools/                 reproducible data-preparation scripts
docs/                  architecture, data and licences, deployment, design, Arabic port

DECISIONS.md           numbered log of every non-obvious choice, with dates
assistance.md          working rules for AI-assisted sessions on this repo
render.yaml            Render deployment blueprint
```

## Documentation

| Read this | For |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | how compilation and lookup work, what an entry contains, the code map |
| [docs/data-and-licences.md](docs/data-and-licences.md) | every source, its licence, and the open licensing questions |
| [docs/deployment.md](docs/deployment.md) | hosting on Render, refreshing the live data, the SEDRA IV fetch |
| [docs/design.md](docs/design.md) | the site's visual system: colours, type, components |
| [docs/arabic-port.md](docs/arabic-port.md) | how the Arabic dictionary maps onto the Syriac machinery |
| [DECISIONS.md](DECISIONS.md) | why things are the way they are |

## Status and known gaps

- **Vocalised Syriac headwords** are pending until `compile.py fetch-vocalised` runs; entries show the consonantal form with a *pending* badge until then. We never synthesise pointing (DECISIONS №3).
- **Transliteration tables** are DRAFT v0. The Syriac tables await checking against Joju Jacob's convention; the Arabic → Malayalam convention has no owner yet (DECISIONS №24).
- **Malayalam glosses** are machine drafts from the Olam pivot and await human review.
- **Arabic English glosses** are deliberately conservative: no gloss beats a wrong gloss (DECISIONS №20).
- **dictpress** is the intended publishing layer; Flask is the interim front end and the export is ready (DECISIONS №1).

## Licences

Full detail, with each obligation mapped to how we meet it, is in [docs/data-and-licences.md](docs/data-and-licences.md). In brief:

- **SEDRA III** © 1996 George A. Kiraz, free for personal and academic use. Required acknowledgment: *"This work makes use of the Syriac Electronic Data Retrieval Archive (SEDRA) by George A. Kiraz, distributed by the Syriac Computing Institute."*
- **Qur'anic Arabic Corpus 0.4** © 2011 Kais Dukes, GNU GPL; underlying text Tanzil Uthmani v1.0.2, CC BY-ND 3.0.
- **camel_morph MSA v1.0** © 2018–2022 NYU Abu Dhabi, MIT.
- **Olam** English–Malayalam data, ODbL 1.0.
- **Lexical Aids to the Syriac New Testament** (Gorgias Press, 2024), all rights reserved: used only as a ranking signal, never stored or redistributed; the PDF is git-ignored.
- **This repository's code:** licence to be chosen with Dr. Amaldev; GPL is the likely umbrella because the Qur'anic corpus is GPL.

## People

Built by project interns **Ameen** (Muhammed Ameen KP) and **Amana** (Amana Parveen K), EFLU Hyderabad, supervised by **Dr. Amaldev Manuel**, IIT Goa, with Hendo Projects.
