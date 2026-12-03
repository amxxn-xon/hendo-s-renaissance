# How it works

The system is two machines with a database between them. Compilation is offline, slow and reproducible; lookup is online, instant, and can only retrieve. This split follows blueprint §6.1 and is the project's central guarantee: a reader never sees anything that wasn't compiled, labelled and stored beforehand.

```
 vendored sources                 offline                          online
 (data/, tables/)                                                  
 SEDRA III ─┐                                                      
 BFBS NT ───┤                ┌──────────────┐   SQLite store   ┌──────────┐
 QAC 0.4 ───┼── backbone ───▶│ compile*.py  │──▶ data/*.db ───▶│  app.py  │──▶ browser
 camel ─────┤   adapters     └──────────────┘   (read-only     └──────────┘
 Olam ──────┘   (§6.4 shape)                    at runtime)          │
                                                                     └─▶ misses table
                                                                         (feeds next compile)
```

## Compilation (offline)

`compile.py` (Syriac) and `compile_arabic.py` (Arabic) read the vendored sources and assemble one record per word form, in the entry shape of blueprint §6.4: headword, lemma, root, part of speech, decoded morphology, English glosses, Malayalam gloss candidates, transliterations, and attested verses. Each record is written to SQLite with two labels per field, provenance (where it came from) and confidence (how much to trust it).

Coverage is bounded by the backbone lexicon, not the corpus. The corpus (Peshitta NT, Qur'an) supplies frequency, ordering and example verses. On the Syriac side, *Lexical Aids to the Syriac New Testament* can widen a partial build as a ranking signal only; with the full-corpus build (`--top 100000`) every form is already in.

## Lookup (online)

`app.py` serves both dictionaries from one process, at `/syriac/` and `/arabic/`, as two Flask blueprints built from the same factory. A query goes through `suriyani/lookup.py`:

1. **Normalise**: NFC, keep script-appropriate characters, derive the consonantal skeleton.
2. **Resolve** against the store, in order: the vocalised form, the consonantal skeleton, the stored transliterations, then the English meaning.
3. **Render** one of three outcomes: a single entry; ranked candidates when several readings share a spelling; or an honest miss with near matches, logged to the `misses` table.

The "closest headword" dropdown (`/suggest.json`) is the same kind of plain `SELECT`. There is no code path from a keystroke to SEDRA, QAC, camel_morph, Olam, or any generator.

## The one live exception

Every result page carries an **Elsewhere on the web** panel, fetched after the page renders from `/<slug>/online.json` (`online_lookup.py`). It asks Wiktionary (the exact entry, then related pages), the language's own Wikipedia (Aramaic Wikipedia for Syriac, Arabic Wikipedia for Arabic), and, for Arabic, Wikidata lexemes. Results are verbatim, linked to their source, labelled unvetted, and never stored. The route never opens the database, so if those sites are down the compiled page is unaffected. See DECISIONS №28, №33 and №41; widening the panel needs a new DECISIONS entry.

## What an entry contains

| Field | Syriac | Arabic | Confidence label |
| --- | --- | --- | --- |
| Headword, lemma, root, part of speech | SEDRA III | QAC 0.4 | *source* |
| Morphology | SEDRA III bitfields | QAC feature tags | *decoded* |
| Vocalised headword | SEDRA IV API, once fetched | QAC (Uthmani) | *pending* / *source* |
| English gloss | SEDRA III glossary (from Payne Smith) | camel_morph MSA, matched by lemma | *source* / *cross-matched* |
| Malayalam glosses | Olam pivot from the English gloss | same | *machine draft* |
| Malayalam, Latin and IPA readings | rule tables in `tables/` | same | *draft* (unvetted v0) |
| Example verses | first attestation plus concordance | same | *source*, cited |

Two rules hold for every field. AI never produces source-language forms, transliterations or examples; its role is bounded to drafting Malayalam glosses. And no gloss beats a wrong gloss: where a match could be silently wrong, we leave a visible gap (DECISIONS №20).

## One schema, two stores

`suriyani/backbone.py` defines `ENTRY_FIELDS` and the adapter contract `assemble_entries(repo_root, top_n) -> (entries, stats)`. `arabiyya/backbone.py` imports `ENTRY_FIELDS` and asserts its output against it. Field names are schema slots, not descriptions (DECISIONS №22): `headword_eastern` is "the vocalised display headword" for both languages.

`compile.py` owns the SQL schema and `compile_arabic.py` imports it. Each store describes itself in a `meta` table (`language`, `script`, `corpus_label`, `freq_label`, `sources_label`, …), and the app, lookup and exporter read those labels instead of hard-coding them. A third language would need a new backbone package and a `DictConfig` in `dict_registry.py`, nothing else.

## Code map

| Path | Role |
| --- | --- |
| `app.py` | routes for both dictionaries; view-model helpers; 404 and missing-store pages |
| `dict_registry.py` | per-dictionary config (`DictConfig`): store path, script, keyboard builder, online sources, version |
| `online_lookup.py` | the live web panel: fetchers, parsers, timeouts |
| `compile.py` | Syriac build, `fetch-vocalised`, `stats`; owns the schema |
| `compile_arabic.py` | Arabic build and `stats` |
| `export_dictpress.py` | store → dictpress 11-column import CSV (language read from `meta`) |
| `suriyani/sedra3.py` | faithful SEDRA III reader: mapping, parsers, bitfields |
| `suriyani/corpus.py` | BFBS Peshitta: frequency, verses, attestations |
| `suriyani/backbone.py` | Syriac adapter; defines the contract |
| `suriyani/lookup.py` | normalisation, resolution, suggestions (retrieval only) |
| `suriyani/translit.py`, `ipa.py` | rule-table engine and draft IPA |
| `suriyani/olam.py` | Olam index and English → Malayalam pivot |
| `suriyani/sedra_api.py` | SEDRA IV client: cache-first, rate-limited, alignment-checked |
| `suriyani/lexical_aids.py` | Lexical Aids ranking signal |
| `arabiyya/buckwalter.py` | QAC extended Buckwalter ↔ Unicode, every codepoint asserted |
| `arabiyya/qac.py` | the Qur'an as corpus: words, segments, morphology, attestations |
| `arabiyya/glosses.py` | camel_morph gloss matching (exact, then gated folded tier) |
| `arabiyya/translit_ar.py` | Arabic transliteration over the shared rule-table engine |
| `arabiyya/backbone.py` | Arabic adapter |
| `templates/`, `static/` | the site; see [design.md](design.md) for the visual system |

## Front end

Templates are server-rendered Jinja with no build step. JavaScript is progressive enhancement only, and every page works without it:

- `static/keyboard.js` builds the on-screen keyboard from `/keyboard.json` (generated from Python's Unicode database), attaches the optional KeymanWeb Syriac layout, and drives the suggestions dropdown.
- `static/rootgraph.js` draws the root-family graph from data embedded in the page.
- `static/online.js` fills the live web panel.
- `static/ui.js` handles the theme toggle, the `/` shortcut and the copy button.
