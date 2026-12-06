# Scientific Papers to a Structured Research Dataset

This laboratory implements a reproducible Python document-processing pipeline that ingests heterogeneous scientific PDFs from multiple academic publishers (`Elsevier`, `IEEE`, `MDPI`, `Springer`, and `Taylor & Francis`), extracts 14 bibliographic and content fields into `papers_dataset.csv`, and evaluates extraction quality per publisher.

Rather than assuming a single uniform extraction rule works across all journals, the pipeline combines `PyPDF2` text and metadata ingestion, verbose regular expressions (`re.VERBOSE`), publisher-aware first-page heuristics, provenance logging (`extraction_notes`), and a manual publisher-by-field audit.

---

## Lab Structure

The laboratory directory is organized into the following layout:

```text
labs/07-papers-to-dataset/
├── README.md                          # Laboratory specification, pipeline architecture, and audit summary
├── main.ipynb                         # Interactive notebook with modular extraction code, outputs, and analysis
├── papers_dataset.csv                 # Verified 12-row, 14-column structured dataset export
└── docs/                              # Assignment brief and multi-publisher PDF corpus
    ├── tp-06                          # Laboratory specification (6-page PDF)
    └── papers/                        # Source corpus of 12 scientific articles across 5 publishers
        ├── Elsevier/                  # 4 Elsevier / ScienceDirect articles
        ├── IEEE/                      # 2 IEEE Access articles
        ├── MDPI/                      # 2 MDPI open-access articles
        ├── Springer/                  # 2 Springer articles (1 conference chapter, 1 journal article)
        └── Taylor&Francis/            # 2 Taylor & Francis articles (with cover sheets on page 1)
```

---

## Pipeline Architecture

The pipeline converts heterogeneous scientific PDFs into a validated tabular dataset through the following four-stage flow:

```text
[ Multi-Publisher PDF Corpus (docs/papers/) ]
                      │
                      ▼
┌───────────────────────────────────────────┐
│  1. Corpus Inspection & PDF Ingestion     │  <- pathlib traversal, PyPDF2 page-by-page
│     (Parts A & B)                         │     extraction, PDF metadata reliability check
└─────────────────────┬─────────────────────┘
                      │
                      ▼
┌───────────────────────────────────────────┐
│  2. Regex & First-Page Heuristic Parsing  │  <- DOI/email/year/heading regexes (re.VERBOSE),
│     (Parts C, D & E)                      │     publisher cues, corresponding author & abstract
└─────────────────────┬─────────────────────┘
                      │
                      ▼
┌───────────────────────────────────────────┐
│  3. Validation & CSV Serialization        │  <- pandas DataFrame (14 columns), missingness
│     (Part F)                              │     checks, duplicate DOI detection, CSV round-trip
└─────────────────────┬─────────────────────┘
                      │
                      ▼
┌───────────────────────────────────────────┐
│  4. Manual Audit & Heterogeneity Study    │  <- Side-by-side PDF comparison, per-publisher
│     (Part G & Sections 5-6)               │     extraction rate vs. verified clean accuracy
└─────────────────────┬─────────────────────┘
                      │
                      ▼
[ Verified Dataset (papers_dataset.csv) ]
```

1. **Traceability First:** Every row retains `source_file`, `raw_text` (first two pages), and `extraction_notes` recording the exact publisher cue or fallback path used.
2. **Front-Page Scoping:** Extracting DOIs, years, and corresponding emails strictly from the first two pages avoids false positives from the reference list while still handling Taylor & Francis cover pages.
3. **Measurement Over Assumption:** Extraction rate (non-empty values) is separated from manually verified clean accuracy so `PyPDF2` text corruption is surfaced explicitly.

---

## Extraction Schema

The exported dataset `papers_dataset.csv` contains one row per paper across 14 fields:

| Field | Description |
| :--- | :--- |
| `source_file` | Relative path inside `docs/papers/` preserved for provenance |
| `title` | Article title extracted via first-page anchors (with Springer metadata fallback) |
| `journal` | Journal or conference proceedings name |
| `publisher` | Canonical publisher inferred from DOI prefix, text cues, or PDF metadata |
| `authors` | Semicolon-separated list of author names |
| `affiliations` | Semicolon-separated list of affiliations (retaining leading markers when present) |
| `corresponding_author` | Corresponding author name(s), semicolon-separated when multiple exist |
| `corresponding_email` | Corresponding author email(s), distinguished from non-corresponding emails |
| `abstract` | Abstract body stripped of its heading, trailing keywords, and hyphenated line breaks |
| `year` | Four-digit publication year (`Int64`), prioritizing online/publication dates over citation years |
| `doi` | Normalized DOI in the form `10.xxxx/xxxxx` without URL prefix or trailing punctuation |
| `keywords` | Author keywords or IEEE `INDEX TERMS`, separated by semicolons |
| `raw_text` | Extracted front-page text retained for downstream NLP tasks |
| `extraction_notes` | Provenance cues and warnings (for example `multiple_corresponding_authors`, `year_from_doi`) |

---

## Heterogeneity Study & Audit Summary

Across all 12 PDFs (`4 Elsevier`, `2 IEEE`, `2 MDPI`, `2 Springer`, `2 Taylor & Francis`), the pipeline achieves **100% extraction rate** across all 14 fields with **0 duplicate DOIs**. Manual verification against the original PDFs highlights where extraction rate diverges from clean text quality:

| Publisher | Papers | Extraction Rate | Verified Clean Accuracy Notes |
| :--- | :---: | :---: | :--- |
| **Elsevier** | 4 | 100% | `S0950705120304822` suffers from `pdfTeX`/`PyPDF2` missing inter-word spaces across 5 text fields; `S0952197619302672` prints `Available online xxxx`, yielding copyright year `2019` instead of volume year `2020`. |
| **IEEE** | 2 | 100% | Both papers extract cleanly after repairing the space inside `10.1 109/` and handling two corresponding authors in the zero-day attacks review. |
| **MDPI** | 2 | 100% | Line-wrapped DOIs and multi-email affiliation blocks are handled cleanly; `safety-11-00121` contains a stray space in `"Hyperparameter T uning"`. |
| **Springer** | 2 | 100% | Envelope glyphs (`(&)` and `B `) and glued `Nameemail` footnotes (`ebfec654`) are resolved; Unicode `fi` ligatures (`ﬁ`) remain in raw text. |
| **Taylor & Francis** | 2 | 100% | Reading pages 1 and 2 together handles the cover page on page 1 and the `ABSTRACT`, `KEYWORDS`, and `CONTACT` blocks on page 2. |

---

## Technology Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Python 3 | Core pipeline implementation |
| **File & Path I/O** | `pathlib`, `open()`, `with` | Recursive corpus traversal and safe binary stream handling |
| **PDF Parsing** | `PyPDF2` (`3.0.1`) | Page-by-page text extraction and PDF metadata inspection |
| **Pattern Matching** | `re` (`re.VERBOSE`, `re.DOTALL`, `re.IGNORECASE`) | Compiled regexes for DOIs, emails, years, headings, and normalization |
| **Data Engineering** | `pandas` (`3.1.1`), `collections.Counter` | DataFrame assembly, missingness/duplicate checks, and CSV export |
| **Environment** | Jupyter Notebook, VS Code | Interactive execution, audit tables, and written analysis |

---

## Running Instructions

### Prerequisites

- Python 3.10 or higher
- Installed packages: `PyPDF2`, `pandas`

### Setup and Execution

From the `labs/07-papers-to-dataset` directory, ensure `PyPDF2` and `pandas` are installed in the local virtual environment, then open and run `main.ipynb` sequentially in VS Code or Jupyter:

```bash
cd labs/07-papers-to-dataset
uv pip install --python .env/bin/python PyPDF2 pandas
```

Running all cells in `main.ipynb` reproduces the corpus inventory, regex unit tests, extraction pipeline, `papers_dataset.csv` export, manual audit output, and per-publisher evaluation tables.

---

## License

This project is licensed under the MIT License - see the [LICENSE](../../LICENSE) file for details.

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
- **Instructor:** Pr. Zouhair ELAMRANI ABOU ELASSAD
- **Institution:** Mundiapolis University, Engineering Cycle
