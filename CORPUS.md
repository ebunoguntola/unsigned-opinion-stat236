# SCOTUS per curiam authorship: data (v1, built 2026-11-30)

This folder holds the processed corpus for attributing Supreme Court per curiam opinions to individual
justices. Everything was built from supremecourt.gov opinion PDFs (slip opinions, U.S. Reports page proofs
and bound volumes, OT2018 to OT2026). The code that downloads and parses them is in the project repository
(`pull_slip_opinions.py`, `scotus_corpus.py`); you do not need it to do the analysis.

**Use `data_slip_v1.zip`.** In Colab, copy it to the local disk and unzip it there (reading
thousands of small files directly from Drive is very slow):

```python
from google.colab import drive
drive.mount('/content/drive')
!cp "/content/drive/Shared drives/stat236_final_project/scotus/data_slip_v1.zip" /content/
!unzip -q /content/data_slip_v1.zip -d /content/
DATA = "/content/data_slip"
```

Do not edit files in this folder. If you change the data, upload a new zip with a new version number
and add a line to the changelog at the bottom.

---

## 1. The unit of analysis: a *part*

A decision (one case, one PDF) is split into **parts**: the opinion of the Court or per curiam, and each
concurrence, dissent or statement. Every part has an id:

```
part_id = <cluster_id>_<opinion_id>_<k>      e.g. 223895776713894_40390587423267_0
```

`cluster_id` identifies the decision. All parts of one decision share it. `k` is the part's position in the
decision. Ids are stable across rebuilds as long as supremecourt.gov keeps the same PDF links.

Each part's text is in `clean/text/<part_id>.txt`. Its metadata is one row of `clean/parts.csv`. The
count-matrix rows follow `dtm/doc_index.csv`.

## 2. Folder layout

```
data_slip/
├── clean/
│   ├── parts.csv              one row per part: metadata (see §3)
│   ├── text/                  cleaned text, one file per part (what the matrices were built from)
│   ├── text_keepquotes/       same, but quotations left in
│   ├── footnotes/             footnotes separated from the body (best effort)
│   └── paragraphs.jsonl       one JSON line per paragraph: {part_id, para, text, text_keepquotes, n_words}
├── dtm/
│   ├── doc_index.csv          row number -> part_id for the doc-level matrices
│   ├── para_index.csv         row number -> (part_id, para) for the paragraph-level matrices
│   ├── doc_counts_top5000.npz       parts x 5000 word counts (scipy sparse)
│   ├── para_counts_top5000.npz      paragraphs x 5000
│   ├── doc_counts_mw70.npz          parts x 70 (Mosteller–Wallace function words)
│   ├── para_counts_mw70.npz
│   ├── *.mtx                  the same matrices in Matrix Market format (for R)
│   ├── vocab_top5000.txt      column names, one per line, in column order
│   ├── vocab_mw70.txt
│   └── doc_lengths.csv        part_id, n_tokens (all tokens, including ones outside the vocabulary)
└── project/
    ├── targets.csv            the per curiam opinions to attribute (see §4)
    ├── training_majority.csv  20 majority opinions per justice (see §5)
    ├── training_separate.csv  concurrences / dissents / statements by single authors
    ├── counts_by_justice.csv  summary of the training data
    ├── slip_crosscheck.csv    how each decision's author was checked against the Court's tables
    └── per_curiam_list.csv    the hand-made list of per curiams with Use labels
```

## 3. `clean/parts.csv` (the columns you will use)

| column | meaning |
|---|---|
| `part_id`, `cluster_id` | ids, see §1 |
| `case_name`, `date`, `term` | decision date (YYYY-MM-DD); `term` = October Term (decisions from October on count toward the next term) |
| `citation`, `dockets` | U.S. Reports citation if any; docket numbers separated by `;` |
| `role` | `majority`, `per_curiam`, `concurrence`, `dissent`, `concur_dissent`, `statement`, `unknown` |
| `authors` | upper-case last name(s), `;`-separated. **Empty for per curiams.** Several names = jointly written |
| `joiners` | justices who joined the part |
| `role_source` | how the role/author was found: `text_opener` (the "JUSTICE X delivered…" line), `slip_code` (the Court's opinion table), `courtlistener` (fallback label) |
| `n_words` | words after cleaning (see §6). Use this for length filters |
| `n_words_keepquotes` | same, with quotations counted |
| `n_paragraphs` | paragraphs in `paragraphs.jsonl` |
| `dissenters` | justices who dissented in that decision |
| `candidates` | **per curiams only:** justices who could have written it (sitting, participating, and not dissenting) |

Ignore the remaining columns (`cl_*`, `scdb_*`, `text_field`, `mode`, …). They are processing details
or are empty for this source.

## 4. `project/targets.csv`: per curiams to attribute

One row per per curiam on our list: `Case, Decided, Term, Use, Docket, …` from the spreadsheet, plus:

- `part_id`: the per curiam's text (empty if not found)
- `n_words`, `dissenters`, `candidates`: as above
- `separate_opinions`: the other parts of that decision, e.g. `concurrence:GORSUCH; dissent:THOMAS`
- `usable`: True if `Use != Exclude` and `n_words >= 1000`

Current status: 37 found, 23 usable at the 1,000-word cut. Short ones are kept so we can report results
by length.

## 5. `project/training_majority.csv`: training opinions

For each of the 10 justices (Roberts, Thomas, Alito, Sotomayor, Kagan, Gorsuch, Kavanaugh, Barrett, Jackson,
Breyer), the 20 most recent opinions of the Court they wrote in their window that:

- have a single author;
- have at least 1,000 words;
- come from a decision other than one of our per curiams.

Windows: OT2020–OT2025 by default, OT2022–OT2025 for Jackson, OT2018–OT2021 for Breyer.
Columns: `part_id, justice, term, date, case_name, role, n_words, cluster_id, opinion_id`.

`training_separate.csv` has the same columns for single-author concurrences, dissents and statements, with no
cap. Use it as extra training data or for checking that a method transfers from one genre to another.

## 6. What "cleaned" means

Removed: the syllabus, captions, the NOTICE, running heads, page numbers, "Page Proof Pending
Publication", and footnotes where they could be separated.

Replaced by placeholders, which are **not** counted as words:

- `<CITE>`: citations (`590 U. S. 1, 5 (2020)`, `28 U. S. C. §1254`)
- `<CASE>`: case names (`Doe v. Roe`)
- `<QUOTE>`: quotations of 4+ words (in `text/` only; `text_keepquotes/` leaves them in)

Line-break hyphens are rejoined, and paragraphs are separated by blank lines.

## 7. Tokens and matrices

Tokenization, also used for the matrices:
- lower-cased words (internal apostrophes and hyphens kept: `court's`, `well-settled`);
- numbers become `<num>`;
- placeholders become `<cite>`, `<case>`, `<quote>`;
- punctuation `; : , . ! ? ( ) [ ] § ¶ —` are tokens too.

**Function words are kept**, since they are the authorship signal.

- `top5000`: the 5,000 most frequent tokens across all non-per-curiam parts. Placeholders are excluded, and
  each token appears in at least 10 parts. **Caution:** this list was chosen using every signed part,
  including ones you may hold out. For a clean validation, re-select the vocabulary inside each fold from
  the training rows of the count matrix (it's just column sums).
- `mw70`: Mosteller and Wallace's 70 function words, so we can compare with the Federalist Papers results.

Loading in Python:

```python
import numpy as np, pandas as pd, scipy.sparse as sp
X     = sp.load_npz(f"{DATA}/dtm/doc_counts_top5000.npz")          # CSR, int32
vocab = open(f"{DATA}/dtm/vocab_top5000.txt").read().split("\n")
rows  = pd.read_csv(f"{DATA}/dtm/doc_index.csv")                    # row -> part_id
parts = pd.read_csv(f"{DATA}/clean/parts.csv").set_index("part_id").loc[rows.part_id]
train = pd.read_csv(f"{DATA}/project/training_majority.csv")
Xtr   = X[rows.part_id.isin(train.part_id).values]
```

In R: `Matrix::readMM("dtm/doc_counts_top5000.mtx")`.

## 8. Known limitations

- 8 of 384 decisions failed the author cross-check (`slip_crosscheck.csv`, status "not found"). None of them is
  a target, and they're not needed for training.
- Footnote separation is best effort. A footnote that continues onto the next page stays in the body.
- Each per curiam's `candidates` list comes from who dissented and who was sitting. A justice who wrote
  separately to concur can still be a candidate.
- The cleaned text of the page-proof PDFs (most of OT2020–OT2023) and the slip PDFs differ slightly in
  typography, e.g. ligatures. The matrices are lower-cased and tokenized, so this rarely matters, but keep
  it in mind if a method picks up "source" rather than "author".

## Changelog
- v1 (2026-11-30): first release. 384 decisions, 906 parts, 37 per curiams, 20 training opinions per justice.
