# Data and licences

Every source in this repository is vendored with a `PROVENANCE.md` that maps its licence obligations to how we meet them. The licensing axis we apply is **redistribution compatibility**, not commercial versus non-commercial: a source qualifies if we can ship a derived database built from it.

## Sources

| Source | Used for | Licence | In the repo |
| --- | --- | --- | --- |
| **SEDRA III** (George A. Kiraz), via the `peshitta/sedrajs` packaging | Syriac lexicon, roots, morphology, English glosses, BFBS Peshitta NT as word-record pointers | free for personal and academic use; acknowledgment required | `data/sedra3/`, verbatim |
| **SEDRA IV API** (Beth Mardutho) | vowel-pointed Madnhāyā headwords | API terms | fetched into `data/cache/sedra_api/` by `compile.py fetch-vocalised` |
| **Qur'anic Arabic Corpus 0.4** (Kais Dukes) | Arabic words, segments, lemmas, roots, morphology, vocalised Uthmani text | GNU GPL; text Tanzil Uthmani v1.0.2, CC BY-ND 3.0 | `data/qac/`, byte-exact |
| **camel_morph MSA v1.0** (NYU Abu Dhabi) | English glosses for Arabic lemmas, cross-matched | MIT | `data/camel/camel-msa-glosses.tsv`, distilled by `tools/extract_camel_glosses.py` |
| **Olam** English–Malayalam data | Malayalam gloss drafts, via the English gloss | ODbL 1.0 | `data/olam/olam-enml.tsv` (216,918 rows) |
| **Lexical Aids to the Syriac New Testament**, 3rd ed. (Kiraz & Lee, Gorgias Press 2024) | ranking signal only: which SEDRA word records are common across the NT | all rights reserved | **not** in the repo; the PDF is git-ignored |
| **KeymanWeb** and the `east_syriac_qwerty` layout | optional hardware Syriac typing on the site | MIT | loaded from Keyman's CDN at runtime |
| **Fonts**: Source Serif 4, IBM Plex Sans, Noto Serif Malayalam, Noto Sans Syriac Eastern, Amiri, Noto Naskh Arabic | the site's typography | SIL Open Font License | loaded from Google Fonts at runtime |
| **East Syriac Adiabene** (Beth Mardutho Meltho fonts) | preferred Syriac face when present | freeware, not redistributed | drop into `static/fonts/` yourself |

## Required notices

These travel with every derived artifact: the site footer, the About page, and this repository.

- **SEDRA:** *"This work makes use of the Syriac Electronic Data Retrieval Archive (SEDRA) by George A. Kiraz, distributed by the Syriac Computing Institute."* Citation: G. A. Kiraz, "Automatic Concordance Generation of Syriac Texts", in *VI Symposium Syriacum 1992*, ed. R. Lavenant, Orientalia Christiana Analecta 247, Rome, 1994.
- **Qur'anic Arabic Corpus:** © 2011 Kais Dukes, GNU GPL, with a link to [corpus.quran.com](https://corpus.quran.com). Underlying text © Tanzil.info, CC BY-ND 3.0. Both notices are vendored verbatim in `data/qac/`.
- **Olam:** "Contains data from Olam (olam.in), made available under the Open Database License."
- **camel_morph:** MIT, © 2018–2022 New York University Abu Dhabi.

## How each source is handled

**Vendored data stays verbatim.** `data/qac/` must remain byte-exact, because its licence forbids modification; `data/sedra3/` likewise under Kiraz's terms. All processing happens at read time.

**Signal, not text, for non-permissive sources.** *Lexical Aids* clears no redistribution licence. We use it only to rank which already-licensed SEDRA III records to compile first. Its own text is never stored, displayed or redistributed. This pattern is the template for any future non-permissive source (DECISIONS №27).

**Why camel_morph and not calima-msa.** calima-msa descends from LDC-licensed data and cannot be redistributed; camel_morph's own MIT release can (DECISIONS №18).

**Why no word-by-word Arabic gloss data.** ND-licensed word-by-word translations cannot feed a derived database (DECISIONS №18).

## Open questions, flagged for Dr. Amaldev

1. **SEDRA III and derived databases.** Kiraz's terms say "no altered versions". Whether redistributing a derived SQLite store or dictpress CSV trips that clause is unresolved (DECISIONS №2).
2. **Lexical Aids authorisation.** Use rests on an IIT Goa and Gorgias Press partnership attested by Ameen on 2026-07-05; the written agreement should be attached (DECISIONS №27, `data/lexical_aids/PROVENANCE.md`).
3. **The repository's own licence.** GPL is the likely umbrella because QAC is GPL; not yet confirmed.
4. **Transliteration convention owners.** Syriac tables await Joju Jacob's convention; the Arabic → Malayalam convention has no owner yet (DECISIONS №24).
