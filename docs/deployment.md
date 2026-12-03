# Deployment

The live site runs on Render's free plan from `render.yaml`, in the Singapore region (closest to India). Render builds from the `main` branch; with auto-deploy on (Render's default), a merge to `main` redeploys the site.

| | |
| --- | --- |
| Live URL | https://hendo-s-renaissance.onrender.com/ (redirects to the last dictionary visited) |
| Build | `pip install -r requirements.txt` (runtime only; no `pymupdf`) |
| Start | `gunicorn app:app --workers 1 --threads 4 --timeout 60` |
| Python | 3.12.7 |

## Why an always-on host

The app writes to the `misses` table, makes outbound calls for the live web panel that can take several seconds, and is a long-running Flask server by design. A serverless platform fits none of that. Under gunicorn the Werkzeug debugger is never active, so debug mode is off in production regardless; locally it is opt-in with `DICT_DEBUG=1`.

## Free-plan limits

- The instance sleeps when idle, so the first visit after a lull takes about 30 seconds.
- The filesystem resets on each deploy and wake, so logged misses don't persist long-term. Writes are best-effort and never cause an error page (DECISIONS №29). For durable misses, use a paid instance with a persistent disk mounted at `data/`, or an external database.

## Refreshing what the site serves

The stores are compiled locally and committed; Render never compiles.

```bash
python3 compile.py build --top 100000           # rebuild the Syriac store
python3 compile_arabic.py build --top 100000    # rebuild the Arabic store
for t in tests/test_*.py; do python3 "$t" || break; done   # all suites must pass
git add data/dictionary.db data/dictionary_ar.db
git commit -m "Rebuild stores"                  # then push or merge to main to redeploy
```

**Data hygiene.** On Ameen's machine, `data/dictionary.db` may contain locally fetched vocalised forms and `data/cache/` the SEDRA IV responses. Never overwrite either with a copy built elsewhere; merge changed files instead of replacing the tree.

## The SEDRA IV fetch

```bash
python3 compile.py fetch-vocalised --inspect    # first run: prints one raw response to confirm the layout
python3 compile.py fetch-vocalised              # fills headword_eastern for every entry it can align
```

This step must run on a normal home or campus connection: the API host refuses automated build environments. The client is cache-first (`data/cache/sedra_api/`), spaces requests 1.5 seconds apart, sends an identifying User-Agent, and accepts a record only when the API's consonantal skeleton equals ours. Until it runs, entries show the consonantal headword with a *pending* badge (DECISIONS №3, №4).

## Keeping the proprietary PDF out

`data/lexical_aids/*.pdf` (Gorgias Press, all rights reserved) is git-ignored. It is needed only at compile time, and everything derived from it is already inside the committed store, so the deploy never needs it.

## dictpress

The blueprint's publishing layer is dictpress; Flask is the deliberate interim front end (DECISIONS №1). `python3 export_dictpress.py [store] [out.csv]` writes the 11-column import format verified against dictpress's own import documentation: main rows in the source language with consonantal search tokens and both transliterations as labelled phones, definition rows in English and Malayalam, provenance JSON in the meta column.
