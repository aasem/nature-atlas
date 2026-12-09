# Atlas of the Idea of Nature

A hundred and fifty-two texts on nature from Greece and Rome, China, India, Islam, the Bible and Christendom, the Renaissance, the new philosophy of the seventeenth century, its critics, the occult tradition, the perennialists, the twentieth century and the present, each read through one governing question:

> What is nature, where do we stand in it, and what may we do to it?

Each text answers four questions (nature, the human, knowing, and what may be done) and meets its strongest objection. The Big Picture sets the four questions against the twelve traditions on one chart, with four routes through it, and opens onto every page.

The atlas has a companion, the [Atlas of Educational Philosophy](https://aasem.github.io/edu-atlas/), whose first question, what kind of being the learner is, is this atlas's middle clause. Where an author appears in both atlases, the entry links to the other reading.

## What is in the repository

- `index.html`: the reader, with its styles, the page shell and the code
- `data/frame.js`: the traditions, the four questions and their classifications, the essays and closing pages, key words, short names and name links
- `data/entries-*.js`: the entries, one file per tradition
- `data/chart.js`: the Big Picture's cells and routes
- `readings.js`: the reader's own reading of each entry; write in it directly, or write on the page and use **Copy readings.js**

## Editing an entry

Each entry is a JavaScript object. The fields are:

| Field | Meaning |
|---|---|
| `n`, `t`, `home`, `d`, `era` | name, tradition, home (if any), date as shown, period |
| `by`, `wk` | author, and the encyclopedia article the title links to |
| `l`, `f` | the classifications: the picture of nature, and where the human stands (codes listed in `data/frame.js`) |
| `read`, `tr`, `ol` | passages to read, a translation, and free texts online |
| `ea` | the matching author in the Atlas of Educational Philosophy, if any |
| `w` | the work and its setting |
| `nat`, `p`, `x`, `e` | the answers in prose: 1 nature, 2 the human, 3 knowing, 4 what may be done. The first sentence of each appears on the question pages |
| `o` | the strongest objection |
| `v` | what still needs checking against the primary text (optional) |

The page reads the data files directly, so an edit appears on the next reload. No build step is needed. Keep each entry's `n` unchanged, since `readings.js` and the chart refer to entries by name. Addresses from the earlier one-page atlas (`#map`, `#traditions`, `#across` and each entry's own address) still work.

## Verification

Passage numbers follow the translations named in each entry, and some differ between editions. The classifications and the chart's one-line summaries are interpretations, meant to be contested in the readings.

© 2026 Asim D. Bakhshi. Text and readings: CC BY 4.0. Code: MIT.
