# Stemming and Lemmatization with NLTK and spaCy

This laboratory explores morphological normalization in Natural Language Processing (NLP) by comparing heuristic suffix-stripping stemmers (`PorterStemmer`, `LancasterStemmer`, and `SnowballStemmer`) against dictionary- and context-driven lemmatizers (`WordNetLemmatizer` in NLTK and `en_core_web_sm` in spaCy).

Rather than treating word reduction as a single uniform step, the notebook demonstrates how algorithmic aggressiveness, part-of-speech (POS) disambiguation, and target language morphology (English and Arabic) directly affect normalized token quality.

---

## Lab Structure

The laboratory directory is organized into the following layout:

```text
labs/06-stemming-lemmatization/
├── README.md                          # Technical specification, normalization overview, and usage guide
└── lemmatization.ipynb                # Interactive notebook covering stemming, lemmatization, and Arabic stemming
```

---

## Technical Architecture & Normalization Flow

The notebook evaluates morphological normalization across two parallel paradigms:

```text
[ Raw English & Arabic Text / Token Lists ]
                     │
         ┌───────────┴───────────┐
         ▼                       ▼
┌────────────────────┐  ┌────────────────────────────┐
│  Heuristic Stemming│  │  Dictionary Lemmatization  │
│  (NLTK)            │  │  (spaCy & NLTK WordNet)    │
│  - PorterStemmer   │  │  - spaCy POS + lemma_      │
│  - LancasterStemmer│  │  - WordNetLemmatizer (n/v) │
│  - SnowballStemmer │  │  - Irregular plurals/verbs │
│    (EN & Arabic)   │  │                            │
└─────────┬──────────┘  └─────────────┬──────────────┘
          │                           │
          └─────────────┬─────────────┘
                        ▼
    [ Side-by-Side Comparison & POS Analysis ]
```

1. **Stemming Aggressiveness:** Compares `Porter`, `Lancaster`, and `Snowball` side by side on morphological families (for example `generous`, `generation`, `generously`, `generate`), illustrating over-stemming in Lancaster (`gen`) versus balanced truncation in Snowball (`generous`, `generat`).
2. **Context-Aware Lemmatization (spaCy):** Uses `en_core_web_sm` to resolve irregular forms (`ran` -> `run`, `mice` -> `mouse`, `saw` -> `see`) and disambiguate homographs by syntactic role (`meeting` as `VERB` -> `meet` versus `NOUN` -> `meeting`).
3. **Explicit POS Parameterization (NLTK WordNet):** Demonstrates why `WordNetLemmatizer` defaults to noun (`pos='n'`), causing verb forms such as `was` -> `wa` or `running` -> `running` unless `pos='v'` is explicitly passed (`was` -> `be`, `running` -> `run`).
4. **Multilingual Stemming (Arabic):** Applies `SnowballStemmer("arabic")` to Arabic verb/noun variants (`الجري`, `تجري`, `يجرون`, `جري`, `يجري`), noting that spaCy's English model does not perform Arabic lemmatization.

---

## Key Comparisons Covered

| Technique | Library | Strengths | Observed Limitations |
| :--- | :--- | :--- | :--- |
| **PorterStemmer** | NLTK | Fast, deterministic rule-based baseline | Produces non-dictionary stems (`easily` -> `easili`) |
| **LancasterStemmer** | NLTK | Very compact stems for aggressive indexing | Heavy over-stemming (`generous` / `generate` -> `gen`) |
| **SnowballStemmer** | NLTK | Refined English rules plus multilingual support (including Arabic) | Still surface-level suffix stripping without POS awareness |
| **WordNetLemmatizer** | NLTK | Produces valid dictionary lemmas for irregular nouns (`cacti` -> `cactus`, `feet` -> `foot`) | Requires explicit POS tags (`pos='v'`) to lemmatize verbs accurately |
| **spaCy Lemmatizer** | spaCy (`en_core_web_sm`) | Automatic POS tagging and contextual disambiguation (`meeting` verb vs. noun) | Heavier model dependency; language-specific pipeline required |

---

## Technology Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | Python 3 | Core notebook implementation |
| **Stemming & WordNet** | `nltk` (`PorterStemmer`, `LancasterStemmer`, `SnowballStemmer`, `WordNetLemmatizer`, `word_tokenize`) | Rule-based stemming, Arabic stemming, and WordNet lemmatization |
| **Contextual NLP** | `spacy` (`en_core_web_sm`) | Tokenization, POS tagging, and context-aware lemmatization |
| **Environment** | Jupyter Notebook, VS Code | Interactive execution and comparative output tables |

---

## Running Instructions

### Prerequisites

- Python 3.10 or higher
- Installed packages: `nltk`, `spacy`
- Downloaded linguistic resources: `en_core_web_sm`, `wordnet`, `omw-1.4`, `punkt`, `punkt_tab`

### Setup and Execution

From the `labs/06-stemming-lemmatization` directory, install dependencies and download the required models if not already present, then run `lemmatization.ipynb` sequentially:

```bash
cd labs/06-stemming-lemmatization
python3 -m spacy download en_core_web_sm
python3 -c "import nltk; nltk.download('wordnet'); nltk.download('omw-1.4'); nltk.download('punkt'); nltk.download('punkt_tab')"
jupyter notebook lemmatization.ipynb
```

---

## License

This project is licensed under the MIT License - see the [LICENSE](../../LICENSE) file for details.

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
- **Instructor:** Pr. Zouhair ELAMRANI ABOU ELASSAD
- **Institution:** Mundiapolis University, Engineering Cycle
