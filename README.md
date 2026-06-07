# Semantic Anomaly Detection in Text Data

> **Master's thesis at HSE University (MIEM) — "Information Security and AI Technologies" program.**
> A two-stage pipeline for detecting semantic anomalies in text data, applicable to information security scenarios: DLP, anti-phishing, UEBA, and LLM prompt injection defense.

**Result: ROC-AUC 0.9483 on NLP-ADBench (AG News), beating the published SOTA of 0.9226 (OpenAI text-embedding-3-large + LUNAR) while using an open model 4× smaller in dimensionality.**

---

## TL;DR

- 📈 **Beats published SOTA** on NLP-ADBench benchmark: ROC-AUC **0.9483** vs **0.9226** (OpenAI + LUNAR), reaching **0.9537** with an ensemble.
- 🔑 **Key methodological finding**: detector choice matters more than embedding fine-tuning — replacing Isolation Forest with kNN-distance gives **+13.7% ROC-AUC**, while three fine-tuning approaches give at most +0.5%.
- 🧩 **Original method** `positional anchor` for sentence-level anomaly detection — achieves ROC-AUC **0.88** on realistic-length documents (25–70 sentences), beats the classical TextTiling baseline (0.55).
- 🛡 **Validated on real IS data**: Enron Email Dataset (user-centric anomaly detection, mean ROC-AUC 0.75) and Nazario Phishing Corpus (ROC-AUC **0.894**, Precision@k **0.815**).

---

## Problem

Modern corporate systems face increasing volumes of text-based attacks that classical lexical methods (TF-IDF, bag-of-words) cannot detect — because the anomaly lies in **meaning**, not in vocabulary. Four practical IS scenarios motivate this work:

| Scenario | What the anomaly looks like |
|---|---|
| **DLP** | Sensitive information leaking in topics atypical for the user |
| **Anti-phishing** | A phishing fragment inserted into a legitimate email |
| **UEBA** | Account takeover or insider threat — a user starts writing atypical messages |
| **LLM defense** | Prompt injection — adversarial instruction embedded in user input |

In all cases the malicious message is lexically similar to legitimate ones, but **semantically deviates** from the expected pattern.

## Approach

A two-stage pipeline:

```
[Text] → [SBERT encoder (all-mpnet-base-v2, 768d)] → [kNN-distance detector] → [anomaly score]
```

**Why two-stage instead of end-to-end:**
- Pretrained semantic models already encode rich meaning — no need to retrain.
- Classical detectors are interpretable, scalable, and have no hyperparameter explosion.
- Modularity: embedding and detector can be replaced independently.
- Critical for IS: open models run locally without external API calls.

## Key Results

### Document-level (NLP-ADBench, AG News)

| Method | ROC-AUC |
|---|---|
| TF-IDF + kNN | 0.7566 |
| MiniLM + kNN | 0.9396 |
| **MPNet + kNN (proposed)** | **0.9483** |
| OpenAI text-embedding-3-large + LUNAR (published SOTA) | 0.9226 |
| **MPNet + ensemble with contrastive projection (proposed)** | **0.9537** |

Robust across all 4 AG News classes (AUC 0.89–0.99), contamination ratio 1–30% (variance <0.6%), and generalizable to 20 Newsgroups (AUC 0.89).

### Sentence-level

Original method `positional anchor`: first and last sentences of a document serve as a semantic anchor representing the document's topic. Each sentence is then scored by its cosine distance to this anchor.

| Method | ROC-AUC |
|---|---|
| TextTiling (classical baseline) | 0.55 |
| kNN-distance (within-document) | 0.79 |
| Positional anchor (proportional, 20%) | 0.87 |
| **Ensemble: positional anchor + kNN** | **0.88** |

### Real-world IS data

| Dataset | Task | Result |
|---|---|---|
| Enron Email (15 users) | User-centric anomaly detection (UEBA) | Mean ROC-AUC **0.75** (range 0.61–0.98 depending on user) |
| Enron + Nazario (real phishing) | One-class phishing detection | ROC-AUC **0.894**, Precision@k **0.815** |

The phishing detector is stable across phishing rates of 1–30% in the test stream (ROC-AUC 0.885–0.897) — applicable in real-world conditions where attack rates vary.

## Scientific Contribution

1. Demonstrated experimentally that on modern semantic embeddings the choice of detector is a more significant quality factor than fine-tuning the representation model.
2. Identified and explained a fundamental limitation of LOF on semantic embeddings through the phenomenon of distance concentration in high-dimensional spaces.
3. Proposed the `positional anchor` method for sentence-level anomaly detection, including a length-robust proportional variant.
4. Achieved results exceeding the published SOTA of the NLP-ADBench benchmark using an open model.
5. Demonstrated applicability to behavioral analytics on real corporate correspondence (Enron) and to anti-phishing on a real phishing corpus (Nazario).

## Applications in Information Security

- **DLP systems** — content monitoring of corporate communications, detection of topically atypical messages.
- **Anti-phishing gateways** — in two-stage mode: this method provides ranking, a signature-based filter verifies top-k suspicious emails.
- **UEBA systems** — building a user's semantic profile, detecting account compromise and insider threats.
- **LLM-application defense** — detection of prompt injection through anomalous segments in user requests.

All models used are open and do not require paid external APIs — critical for IS systems with data confidentiality requirements.

## Repository Structure

```
.
├── README.md                          # this file (English)
├── README_RU.md                       # Russian version
├── docs/
│   ├── thesis_ru.pdf                  # full thesis text (Russian)
│   └── presentation.pdf               # defense presentation
├── notebooks/
│   ├── 01_doc_level_ag_news.ipynb     # main experiment: MPNet + kNN on AG News
│   ├── 02_sentence_level_anchor.ipynb # positional anchor vs TextTiling
│   ├── 03_enron_user_centric.ipynb    # user-centric anomaly detection on Enron
│   ├── 04_phishing_detection.ipynb    # Enron + Nazario phishing detection
│   └── exploratory/                   # raw exploratory notebooks (not polished)
├── results/
│   ├── tables/                        # CSV tables with experiment results
│   └── figures/                       # PNG plots from the thesis
└── LICENSE                            # MIT
```

## Reproducibility

All experiments were run on Kaggle (NVIDIA T4 GPU) and are publicly available:

- Main document-level experiment: `https://www.kaggle.com/code/muzraevtgmailcom/document-level-experiment-main`
- Sentence-level (positional anchor vs TextTiling): `https://www.kaggle.com/code/muzraevtgmailcom/texttiling-vs-positional-anchor-v2/`
- Enron user-centric: `https://www.kaggle.com/code/muzraevtgmailcom/enron-user-centric`
- Phishing detection (Enron + Nazario): `https://www.kaggle.com/code/muzraevtgmailcom/phishing-anomaly-detection-mpnet-knn-v2`

### Local reproduction

```bash
git clone https://github.com/samuraii-bit/semantic-anomaly-detection-thesis.git
cd semantic-anomaly-detection-thesis
pip install -r requirements.txt
jupyter notebook notebooks/
```

## Documents

- 📄 [Full thesis (PDF, Russian)](docs/thesis_ru.pdf)
- 🎤 [Defense presentation (PDF)](docs/presentation.pdf)

## Technologies

`Python` · `PyTorch` · `sentence-transformers` (`all-mpnet-base-v2`) · `scikit-learn` · `pandas` · `numpy` · `matplotlib` · `NLTK` · `Jupyter`

## Future Directions

- Transfer to Russian-language corpora using RuBERT-family models.
- Extended research on prompt injection detection in LLM applications.
- Integration into a DLP prototype with combined semantic and behavioral signals.
- Adaptive anchor selection methods, robust to arbitrary anomaly distributions.
- Scalability research with approximate nearest neighbor search (FAISS, HNSW).

## Author

**Timur Muzraev** — Master's degree, HSE University (MIEM), "Information Security and AI Technologies" program.

- GitHub: [@samuraii-bit](https://github.com/samuraii-bit)
- Email: muzraevt@mail.ru
- Telegram: [@youmustdefend](https://t.me/youmustdefend)

**Supervisor:** Oleg Olegovich Evsyutin, PhD, Associate Professor — HSE University.

## License

MIT — see [LICENSE](LICENSE) for details.
