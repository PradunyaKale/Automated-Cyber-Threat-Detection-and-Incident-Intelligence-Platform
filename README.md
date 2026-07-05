# 🧠 Automated Cyber Threat Detection and Incident Intelligence Platform

An AI-powered network intrusion detection system that combines **signature-based attack classification**, **unsupervised anomaly detection**, and a **local LLM** to generate human-readable, SOC-analyst-style incident reports — all wrapped in an interactive web app.

Built and trained on the **CICIDS2017** intrusion detection dataset.

---

## 📌 Overview

Most intrusion detection demos stop at "attack / not attack." This project goes a step further by layering three detection mechanisms and feeding the result into an LLM that explains *what happened* and *what to do about it* — closer to how a real SOC (Security Operations Center) triages incidents.

**Pipeline:**

```
Network Log
     │
     ▼
Attack Detector (RandomForest, binary)
     │
     ├── attack = 1 ──► Attack Type Classifier (RandomForest, multi-class) ──► Known Attack
     │
     └── attack = 0 ──► Isolation Forest (anomaly check)
                              ├── anomaly  ──► Suspicious / Unknown Traffic
                              └── normal   ──► Normal Traffic
```

A known attack that also looks statistically unusual isn't demoted to "unknown" — the anomaly result is layered on top as a `Highly Anomalous` behavior flag, not a separate branch. This mirrors how real hybrid IDS/SIEM systems prioritize signature-based detection first and use anomaly detection as a fallback for novel/zero-day-like activity.

Every classified log is then passed to a **local LLM (Ollama + Llama 3.2)**, which generates a short, actionable recommendation — no cloud API key required.

---

## ✨ Features

- **Binary attack detection** — RandomForest classifier flags traffic as normal or malicious
- **Multi-class attack typing** — identifies the specific attack (DDoS, PortScan, Patator brute-force, Web Attack, Bot, etc.)
- **Unsupervised anomaly detection** — Isolation Forest catches statistically unusual traffic that doesn't match any known signature
- **LLM-generated recommendations** — a local Llama 3.2 model (via Ollama) turns raw predictions into concise, SOC-style action items
- **Interactive Gradio web app** — analyze a single log via a form, or upload a CSV for batch analysis
- **Full evaluation suite** — classification reports, ROC-AUC, and confusion matrices for every model

---

## 🛠 Tech Stack

| Component            | Technology                          |
|----------------------|--------------------------------------|
| Data processing      | pandas, numpy                       |
| ML models            | scikit-learn (RandomForest, IsolationForest) |
| Model persistence    | joblib                              |
| Visualization        | matplotlib, seaborn                 |
| LLM inference        | Ollama (Llama 3.2) via OpenAI-compatible API |
| Web interface        | Gradio                              |
| Dataset              | [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) |

---

## 📁 Project Structure

```
your_project/
├── Cyber.ipynb                # Main notebook — full pipeline, training, evaluation, Gradio app
├── requirements.txt
├── README.md
├── data/
│   ├── cicids2017_balanced.csv    # Balanced dataset (generate or place here — see Setup)
│   └── batch_test.csv             # Sample batch input for testing
└── models/
    ├── attack_detector.pkl
    ├── attack_classifier.pkl
    ├── anomaly_model.pkl
    └── feature_columns.pkl
```

---

## ⚙️ Setup

### 1. Clone and install dependencies

```bash
git clone <your-repo-url>
cd your_project
pip install -r requirements.txt
```

### 2. Install and start Ollama (for LLM recommendations)

This project uses a **local** LLM — no OpenAI API key needed. The `openai` package is only used as a client to talk to Ollama's OpenAI-compatible local endpoint.

```bash
# Install Ollama: https://ollama.com/download
ollama pull llama3.2
ollama serve
```

Ollama must be running at `http://localhost:11434` before generating LLM recommendations. If it isn't running, the notebook and app fall back gracefully with a "LLM unavailable" message instead of crashing.

### 3. Get the dataset

Download the **CICIDS2017** dataset ([official source](https://www.unb.ca/cic/datasets/ids-2017.html)) and either:
- Run the data-merging cells at the top of the notebook (currently commented out) to build `cicids2017_balanced.csv` from the raw CSVs, **or**
- Place your own pre-balanced `cicids2017_balanced.csv` directly into `data/`

### 4. Run the notebook

```bash
jupyter notebook Cyber.ipynb
```

Run all cells top to bottom. The last cell launches the Gradio app in your browser.

---

## 📊 Model Evaluation

### Attack Detector (Binary Classification)

| Metric | Normal | Attack |
|--------|--------|--------|
| Precision | 1.00 | 1.00 |
| Recall | 0.99 | 1.00 |
| F1-score | 1.00 | 1.00 |

**Overall accuracy:** 1.00 (4,000 test samples) · **ROC-AUC:** 0.9999

![Attack Detector Confusion Matrix](assets/confusion_matrix_attack_detector.png)

### Attack Type Classifier (Multi-Class)

Achieves **1.00 precision/recall/F1** across all 14 attack categories (DDoS, PortScan, Bot, Patator variants, Web Attacks, Heartbleed, Infiltration, etc.) on 13,854 held-out test samples.

![Attack Classifier Confusion Matrix](assets/confusion_matrix_attack_classifier.png)

> **Note on near-perfect scores:** CICIDS2017's flow-level features make attack vs. benign traffic highly separable, which is a known property of this dataset — not a sign of data leakage in this pipeline (identifier columns like IP, Flow ID, and Timestamp are dropped before training). Still, a 100% score is always worth stating explicitly and being ready to explain in review.

### Isolation Forest (Anomaly Detection) — Sanity Check

Since IsolationForest is unsupervised, its output was cross-checked against ground-truth labels as a sanity check rather than a true evaluation:

| Metric | Normal | Attack/Anomaly |
|--------|--------|-----------------|
| Precision | 0.13 | 0.90 |
| Recall | 0.92 | 0.10 |

**Overall accuracy:** 0.21

**Honest limitation:** this is noticeably weak agreement with ground truth, largely because the `contamination` parameter (0.10) doesn't match the dataset's real attack ratio (attacks make up the majority of rows here, not 10%). In production, this layer would use a tuned contamination rate or a continuous anomaly score with multiple severity tiers instead of a single binary cutoff. It's kept in the pipeline as a secondary fallback signal for traffic the primary classifiers miss, not as a standalone detector.

---

## 🖥️ Application Screenshots

### Single Log Analysis

Enter key network flow features manually and get an instant classification with an LLM-generated recommendation.

![Single log input form](assets/ui_single_log_form.png)

![Single log analysis result](assets/ui_single_log_result.png)

### Batch Log Analysis

Upload a CSV of multiple logs and get a per-log breakdown plus an aggregate summary.

![Batch analysis results table](assets/ui_batch_results.png)

The system also generates one overall action plan across all analyzed logs:

![Batch LLM recommendation](assets/ui_batch_recommendation.png)

---

## 🧩 Design Notes

- **Why signature detection runs before anomaly detection:** a known, classified attack is more actionable for an analyst than a generic "anomaly" flag, even if that attack also looks statistically unusual. The anomaly result is layered on as a behavior flag rather than overriding the known-attack classification.
- **Why balanced sampling:** both the binary and batch-level datasets are balanced across classes to avoid a classifier that just learns to predict the majority class.
- **Local LLM, not cloud API:** keeps the project fully self-contained and free to run, with no external API costs or data leaving the machine.

## 🚧 Known Limitations & Future Work

- Isolation Forest's contamination parameter is fixed rather than tuned to the true anomaly rate (see evaluation section above)
- Recommendations depend on Ollama running locally; no cloud LLM fallback is currently implemented
- Rare attack classes (e.g. Heartbleed, Infiltration) have very few samples in CICIDS2017, which can limit classifier robustness on those categories in the wild
- No persistence layer (e.g. a database or log file) for historical incident tracking — each session is stateless

Planned improvements: SHAP-based feature-importance explanations per prediction, a tuned/adaptive anomaly threshold, and optional persistent incident logging.

---

## 👤 Author

**Pradunya Kale**

---