# Spam Email NLP Analysis

An end-to-end natural language processing project for spam classification, topic discovery, semantic topic comparison, and organization extraction from historical email.

## Repository metadata

- **Recommended repository name:** `spam-email-nlp-analysis`
- **GitHub description:** End-to-end NLP analysis of the Enron Spam dataset: sparse TF-IDF classification, LDA topic discovery, semantic topic distance, and spaCy organization extraction.
- **Suggested topics:** `nlp`, `spam-detection`, `text-classification`, `topic-modeling`, `named-entity-recognition`, `spacy`, `scikit-learn`

## Project objectives

The notebook addresses four questions:

1. Can an email be classified as spam or legitimate (`ham`)?
2. Which themes recur in the spam subset?
3. How semantically cohesive and distinct are those themes?
4. Which organizations are most frequently detected in legitimate email?

## Key results

The source contains 5,171 messages. Removing 178 exact duplicate texts before splitting leaves 4,993 unique emails: 3,531 ham and 1,462 spam.

The stored clean run uses a stratified 60/20/20 train-validation-test split. A sparse word unigram/bigram TF-IDF representation and logistic regression classifier produce:

| Metric | Test result |
|---|---:|
| Accuracy | 0.986 |
| Spam precision | 0.960 |
| Spam recall | 0.993 |
| Spam F1 | 0.977 |
| ROC-AUC | 0.998 |
| Average precision | 0.993 |

The operating threshold is `0.475`. It is selected on the validation set—not on the test set—by maximizing spam recall among thresholds with at least 98% validation precision. That validation constraint is not a guarantee on unseen data.

An internal NPMI comparison selects five exploratory LDA topics, manually interpreted as:

1. health and wellness promotions;
2. software and pharmaceutical offers;
3. Computron product mailings;
4. account, security, and luxury offers; and
5. stock and investment promotions.

The notebook then measures cosine distance using the static vectors in spaCy's medium English model. Organization NER runs on the original cased ham messages and counts complete `ORG` spans rather than individual tokens.

## Methodology

### Data integrity

- Reads a local `data/spam_dataset.csv` when present; otherwise downloads from a pinned upstream commit.
- Validates the CSV with SHA-256 checksum `2493bd53546e8dbf4e78c06e6d1054e3ba1559103934febc196608cd497c05d9`.
- Checks schema, labels, missing values, and duplicate texts.
- Deduplicates before splitting and asserts that train, validation, and test texts are disjoint.

### Spam classification

- Raw text is preserved so URLs, numbers, and punctuation-like signals are not destroyed prematurely.
- TF-IDF uses word unigrams and bigrams, sublinear term frequency, and a 30,000-feature limit.
- The document-term matrix stays sparse.
- Logistic regression provides a fast, reproducible probabilistic baseline.
- Final evaluation reports precision, recall, F1, ROC-AUC, average precision, and a confusion matrix.

### Topic modeling

- Subject prefixes, URLs, HTML tags, and frequent markup artifacts are removed.
- Terms appearing in fewer than five spam messages or more than 75% of them are excluded.
- Deterministic batch LDA models with 2–8 topics are compared using mean NPMI among top words.
- Static term tables and plots render directly in GitHub's notebook viewer.

### Semantic analysis and NER

- spaCy `en_core_web_md` supplies 300-dimensional static word vectors and English NER.
- Within-topic distance is the mean pairwise cosine distance among high-weight terms.
- Between-topic distance compares probability-weighted topic centroids.
- NER uses raw, cased messages and aggregates both mentions and documents containing each organization.

## Repository structure

```text
spam-email-nlp-analysis/
├── README.md
├── requirements.txt
└── spam_email_nlp_analysis.ipynb
```

The dataset is intentionally not included.

## Installation

Python 3.12 is recommended.

```bash
git clone https://github.com/<your-username>/spam-email-nlp-analysis.git
cd spam-email-nlp-analysis

python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

The requirements file installs the medium English spaCy model from its official wheel, so no separate `spacy download` command is needed.

## Usage

```bash
jupyter lab
```

Open `spam_email_nlp_analysis.ipynb` and run all cells in order. The first run needs internet access unless the CSV has been placed at `data/spam_dataset.csv`.

The committed notebook was executed from a clean kernel with Python 3.12.9. All 22 code cells completed sequentially without notebook errors.

## Data source and licensing

The dataset is fetched from the [ProfessionAI Natural Language Processing repository](https://github.com/ProfAI/natural-language-processing/tree/main/datasets/Verifica%20Finale%20-%20Spam%20Detection). The upstream repository does not currently expose a license or detailed provenance for this CSV. Confirm reuse terms before redistributing the data.

A license applied to this repository's original code would not automatically cover the dataset or the pretrained spaCy model.

## Limitations

- The corpus is historical and centered on Enron-era email; performance may not generalize to modern spam or other organizations.
- A random split does not simulate temporal drift, coordinated campaigns, or adversarial messages.
- The validation-selected threshold reflects one risk policy and should be recalibrated for a real deployment.
- LDA topics and their labels are exploratory and can vary with preprocessing or the evaluation criterion.
- Static vectors ignore word context and sense.
- NER results are model predictions and may contain aliases, split names, or false positives.
- Real email may contain names, contact details, deceptive content, or offensive language. Avoid exposing message bodies unnecessarily.

## Responsible use

This analysis is educational. A production email-filtering system requires current representative data, security review, privacy controls, calibration monitoring, drift detection, human escalation paths, and explicit false-positive costs.
