# Natural Language Processing Laboratory Portfolio

This repository hosts practical implementations, machine learning algorithms, and
analytical architectures developed for the Natural Language Processing (NLP) and
Artificial Intelligence curriculum at Mundiapolis University.

---

## Laboratory Overview

| Laboratory | Domain & Topic | Core Methodology | Primary Results | Reference |
| :--- | :--- | :--- | :--- | :--- |
| **[01-multinomial-nb](./01-multinomial-nb)** | Supervised Text & Spam Classification | Regex sanitization, stopword filtering, CountVectorizer sparse modeling, Multinomial Naive Bayes | **Accuracy: 99.19%**<br>Spam F1: 0.97 | [Notebook](./01-multinomial-nb/main.ipynb) |
| **[02-neural-network](./02-neural-network)** | Deep Learning Foundations from Scratch | 2-2-1 Multi-Layer Perceptron, vectorized NumPy calculus, analytical backpropagation via chain rule | **Exact XOR Separation**<br>(MSE $\to$ 0) | [Notebook](./02-neural-network/main.ipynb) |
| **[03-file-manipulation](./03-file-manipulation)** | Document Ingestion & Corpus Engineering | File descriptor I/O, cursor seek, UTF-8 multilingual normalization, tabular data (CSV/Excel), PDF stream extraction (PyPDF2), regex lexical matching | **Multi-Format Ingestion Pipeline**<br>Decoded corpora, PDF parsing & merging | [Notebook](./03-file-manipulation/main.ipynb) |
| **[04-regular-expressions](./04-regular-expressions)** | Lexical Pattern Matching & Text Engineering | Verbose regex compilation (`re.VERBOSE`), named capture groups, zero-width lookaround assertions, dynamic callback substitutions, backreference deduplication, CSV serialization | **Corpus Sanitization & Extraction Pipeline**<br>Log auditing, contact validation, ISO date normalization, relational CSV mapping | [Notebook](./04-regular-expressions/main.ipynb) |
| **[05-spaCy-NLTK-tokenisation](./05-spaCy-NLTK-tokenisation)** | Word Tokenisation & Sentence Boundary Disambiguation | Lexical parsing, orthographic shape extraction, contraction/clitic splitting, zero-copy span slicing, Arabic script processing, dependency parsing (spaCy), Punkt unsupervised collocations (NLTK), custom pipeline component injection | **Benchmark & Disambiguation Suite**<br>spaCy vs. NLTK evaluations, custom boundary pipeline | [Notebook](./05-spaCy-NLTK-tokenisation/main.ipynb) |
| **[06-stemming-lemmatization](./06-stemming-lemmatization)** | Morphological Normalization (Stemming & Lemmatization) | NLTK `PorterStemmer`, `LancasterStemmer`, and `SnowballStemmer` (English and Arabic), NLTK `WordNetLemmatizer` with explicit POS tags, spaCy POS-aware lemmatization (`en_core_web_sm`) | **Comparative Normalization Suite**<br>Over-stemming analysis, POS-disambiguated lemmas, Arabic stemming | [Notebook](./06-stemming-lemmatization/lemmatization.ipynb) |
| **[07-papers-to-dataset](./07-papers-to-dataset)** | Scientific PDF Ingestion & Research Dataset Engineering | Multi-publisher `PyPDF2` extraction, verbose regexes (`re.VERBOSE`), publisher-aware first-page heuristics, `pandas` validation & CSV serialization, per-publisher heterogeneity audit | **12-Paper Structured Dataset**<br>100% extraction rate across 5 publishers, `papers_dataset.csv`, manual quality audit | [Notebook](./07-papers-to-dataset/main.ipynb) |
| **[resources](./resources)** | Theoretical Optimization Foundations | Multiple linear regression, analytical MSE gradient derivation, discrete iteration updates | Theoretical Verification Baseline | [Directory](./resources) |

---

## General Running Instructions

### Prerequisites

- **Python:** 3.10 or higher
- **Git**
- **Virtual Environment Tooling:** `venv`

### Setup and Environment

1. **Clone the repository:**
   ```bash
   git clone git@github.com:ind4x/nlp-lab.git
   cd nlp-lab
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install required dependencies:**
   ```bash
   pip install numpy pandas scikit-learn nltk openpyxl PyPDF2 spacy jupyter
   ```

4. **Download language models and NLTK linguistic corpora:**
   ```bash
   python3 -m spacy download en_core_web_sm
   python3 -c "import nltk; nltk.download('stopwords'); nltk.download('punkt'); nltk.download('punkt_tab'); nltk.download('wordnet'); nltk.download('omw-1.4')"
   ```

### Executing Laboratories

Launch Jupyter Notebook from the repository root:

```bash
jupyter notebook
```

Navigate to:
- `01-multinomial-nb/main.ipynb` to execute the spam classification pipeline and review metrics.
- `02-neural-network/main.ipynb` to verify analytical derivations and run XOR network training.
- `03-file-manipulation/main.ipynb` to execute data ingestion, encoding verification, PDF stream parsing, and regex extraction.
- `04-regular-expressions/main.ipynb` to execute server log parsing, directory validation, text normalization, and CSV extraction.
- `05-spaCy-NLTK-tokenisation/main.ipynb` to execute lexical tokenisation, orthographic shape analysis, Arabic script processing, and sentence boundary disambiguation.
- `06-stemming-lemmatization/lemmatization.ipynb` to compare Porter, Lancaster, and Snowball stemming against POS-aware spaCy and WordNet lemmatization (including Arabic stemming).
- `07-papers-to-dataset/main.ipynb` to run the multi-publisher scientific PDF extraction pipeline, export `papers_dataset.csv`, and review the per-publisher heterogeneity audit.

---

## Technology Stack

- **Programming Language:** Python 3
- **Numerical Computing:** NumPy
- **Data Engineering:** Pandas
- **Document & Spreadsheet Processing:** PyPDF2, Openpyxl
- **Natural Language Processing:** spaCy (`en_core_web_sm`), NLTK (`stopwords`, `punkt`), Regular Expressions (`re`)
- **Machine Learning:** Scikit-learn (`CountVectorizer`, `MultinomialNB`, `LabelEncoder`, `metrics`)
- **Interactive Development:** Jupyter Notebook, VS Code

---

## Author

- **Author:** Youssef Fellah ([ind4x_](https://github.com/ind4x))
- **Institution:** Mundiapolis University, Engineering Cycle
