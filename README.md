# wl-widgets

Interactive practice activities shared across the Optima Academy Online world language
courses. Each widget is one self-contained HTML file — no build step, no dependencies,
nothing loaded from anywhere else — so it works inside a Canvas lesson page through an
`<iframe>` and on a phone on a school network.

Served from GitHub Pages at `https://optimaondemand.github.io/wl-widgets/`.

## Widgets

### `conjugation-drill.html`

A full verb paradigm laid out by person and number: singular and plural side by side,
1st / 2nd / 3rd reading down each column. Two modes over the same grid — fill-in and
flip-card. French (present, passé composé, imparfait), Spanish (present, preterite,
imperfect) and Latin (present, imperfect, future, perfect).

**Embedding one paradigm in a lesson.** Lock it to the verb and tense that module has
taught, and hide the pickers, so the drill can never show vocabulary the student has not
met:

```
conjugation-drill.html?lang=es&verb=hablar&tense=preterite&mode=fill&pick=0
```

| Parameter | Values |
|---|---|
| `lang`  | `es`, `la` |
| `verb`  | the infinitive, with or without its marks (`hablar`, `venio`, `veniō`) |
| `tense` | `present`, `preterite`, `imperfect` (Spanish) · `present`, `imperfect`, `future`, `perfect` (Latin) |
| `mode`  | `fill`, `flip` |
| `vos`   | `0` drops the vosotros slot |
| `pick`  | `0` hides the language / verb / tense pickers |

**Adding verbs.** The `DATA` block near the top of the file holds everything. Forms are
always listed in paradigm order — `[1sg, 2sg, 3sg, 1pl, 2pl, 3pl]`. Adding an entry is
all that is needed; nothing else in the file has to change.

**How marking works, and why it differs by language.** The widget names the mistake
rather than just marking it wrong: right-verb-wrong-person, right-person-wrong-tense,
the dictionary form, and so on. How it treats a missing accent or macron is set per
language by `markDecides`:

- **Spanish — a missing accent can be marked wrong.** The accent is standard
  orthography and it carries the person and the tense. `hablo` typed where `habló`
  belongs is the real *yo* present form, so accepting it would teach the wrong thing.
- **Latin — a missing macron is never marked wrong.** A macron is an editorial aid our
  texts print, not something a Roman wrote. It is still always explained: where the
  macron is the only thing separating two forms (`venit` / `vēnit`, `venīmus` /
  `vēnimus`) the feedback says exactly that.

This asymmetry is deliberate and was confirmed by David on 2026-09-22. Please do not
"harmonise" the two.

- **French — practice-strict (`markStrict`), David 2026-09-28.** A missing accent is
  wrong even where nothing else rides on it; practice asks more than the graded quiz.
  A typed subject pronoun is fine (`j'ai joué`), `je ai` is named as an elision mistake.
  Optional letters in brackets are accepted either way: `suis arrivé(e)` takes
  `suis arrivé` and `suis arrivée`. Reflexive answers are checked as typed before any
  pronoun is stripped (`nous lavons` is the answer, not a pronoun + `lavons`).

### `spelling.html` and `practice.html` — the module Practice Tools page

`practice.html?data=<url of a module list>` is one page for every course and module:
a Spelling tab (`spelling.html`) and a Conjugation tab (`conjugation-drill.html`), both
fed from the same JSON and both locked to it. The header carries a small language
flair (French tricolour, Spanish papel picado, Latin SPQR wreath), drawn in the page.

```
{ "lang": "fr", "course": "...", "title": "...", "audioBase": "../../audio/",
  "words": [ { "t": "le cinéma", "en": "the movie theater", "audio": "..." } ],
  "verbs": [ { "inf": "regarder", "gloss": "to watch", "tag": "regular -er",
               "forms": { "present": [6 forms], "passe_compose": [6 forms] } } ] }
```

The lists are generated, never hand-written: for French 1, `03_Development/tools/practice/build_practice.py`
in the build tree reads each module's word bank and lessons and proves every verb and
tense has been taught first (David 2026-09-29/30: nothing is practised that was not
introduced previously). The page is ungraded and carries no Mark as Done.

## Character banks

Every fill-in mode carries the accents or macrons that language needs, as tap-to-insert
buttons plus a plain strip that can be selected and copied. That strip is the version
that survives inside a Canvas quiz, where JavaScript is stripped out. See
`_Shared/ACCENT-INPUT-STANDARD.md` in the build tree for the rule this implements.

## Source of truth

The canonical copy of each widget lives in the build tree under
`World Language Builds 2026/_Shared/`. This repo is the deployment. Edit the build-tree
copy, then copy it here and push.
