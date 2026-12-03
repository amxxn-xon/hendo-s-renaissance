# Design

The site should read like a printed reference work: calm, dense where it needs to be, and honest about what it knows. The look borrows from East Syriac manuscripts, which rubricate in red: ink on warm vellum, one red accent, a little illumination gold.

Everything lives in `static/style.css`. Components never hard-code a colour; they read the tokens below, so a palette change happens in one place (two, counting the dark block).

## Colour

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `--paper` | `#f6f3ec` | `#15130f` | page ground |
| `--card` | `#fffdf8` | `#1d1a15` | raised surfaces: header, cards, keys, the headword plate |
| `--soft` | `#eee9df` | `#221e18` | recessed surfaces: context strips, footer band |
| `--ink` | `#1f1b17` | `#ece6da` | text |
| `--ink-2` | `#48413a` | `#cfc7b8` | secondary text |
| `--muted` | `#6e665a` | `#a0978a` | captions, hints |
| `--line` / `--line-2` | `#e3dccf` / `#cdc3b1` | `#332d25` / `#4a4236` | hairlines / control borders |
| `--rubric` | `#8c2a22` | `#dc8d7d` | the single accent: links, labels, active states, primary buttons |
| `--gold` | `#a77b22` | `#d6a849` | sparingly: attestations, word of the day, the root-graph highlight |
| `--mark` | `#f1e1b8` | `#5a461c` | the highlighted word inside a verse |

Confidence badges have their own muted pairs (`--b-source-*`, `--b-decoded-*`, `--b-cross-*`, `--b-machine-*`, `--b-draft-*`, `--b-pending-*`), one hue per tier, tuned for both themes.

Dark mode applies when the visitor's system prefers it, or when they pick it with the header toggle (stored in `localStorage`). The two dark variable blocks in the stylesheet must stay identical.

## Type

| Role | Face | Notes |
| --- | --- | --- |
| Reading text, headings, figures | Source Serif 4 | optical sizing on; lining tabular figures in the stats strip |
| Labels, controls, captions | IBM Plex Sans | section labels are 0.72rem, uppercase, 0.12em tracking |
| Malayalam | Noto Serif Malayalam | matches the serif reading text |
| Syriac | East Syriac Adiabene if installed, else Noto Sans Syriac Eastern | `.syr` sets RTL and isolation |
| Arabic | Amiri, then Noto Naskh Arabic | `.ar` sets RTL and isolation |

Fonts load in one Google Fonts request per dictionary, so the Syriac pages never download Arabic faces and vice versa.

## Shape and surface

- Radii are small and consistent: 3px for badges and chips, 5px for controls, 7px for cards and panels. Soft, never pill-round.
- Surfaces are flat with hairline borders. Shadows appear only on hover and on the suggestions dropdown. No gloss, gradients or glass.
- Section labels are small-caps sans in rubric, with a hairline running to the right edge. Collapsible sections use the same treatment with a chevron.

## Page anatomy

- **Header:** a 3px rubric band at the very top; a slim bar with the site name, the dictionary switch and the theme toggle; the dictionary title with its Malayalam name; the search field; section tabs (the active tab is underlined in rubric). A double rule closes the header.
- **Headword plate** (entry, lemma and root pages): a card with a rubric top edge. The headword sits large at the right, as the script reads; part of speech and the Malayalam, Latin and IPA readings sit at the left with their badges.
- **Lists** (browse, candidates, root families): hairline-ruled rows rather than boxes, with the headword first and the frequency chip at the far right.
- **Footer:** a recessed band with two columns, sources on the left (the required notices live here) and the project on the right.

## Responsive

Below 760px the home page and footer go to one column. Below 640px the dictionary switch takes its own full-width row, display sizes step down, the headword plate stacks (headword above readings), and list rows wrap so morphology sits on a second line.

## Checking a change

Run the app and look at, at minimum: the home page, a Syriac entry, an Arabic entry, the roots page and browse, each in light and dark and at phone width. Then run all five test suites: several `test_app.py` checks assert on page text, so copy changes can break them.
