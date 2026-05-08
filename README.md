# 📊 Log Classification AI

> **Intelligent AI-Powered Log Analysis & Classification System** — Automatically analyze, process, and classify system logs using ML, NLP, and LLMs.

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white) ![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikitlearn&logoColor=white) ![BERT](https://img.shields.io/badge/BERT-Contextual_NLP-yellow?style=for-the-badge) ![Pandas](https://img.shields.io/badge/Pandas-Data_Processing-150458?style=for-the-badge&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-Numerical_Ops-013243?style=for-the-badge&logo=numpy&logoColor=white)

---

## 📌 Overview

**Log Classification AI** is an end-to-end machine learning system that automatically analyzes and categorizes system logs — combining **BERT** for contextual understanding, **Logistic Regression** for efficient classification, **Regex** for pattern detection, **DBSCAN** for clustering, and **LLMs** for enhanced reasoning.

Modern systems generate massive log volumes that are nearly impossible to monitor manually. This system makes log analysis scalable, fast, and intelligent.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📄 Automated Classification | Categorizes logs into predefined classes automatically |
| 🧠 NLP Feature Extraction | TF-IDF and BERT embeddings for deep log understanding |
| ⚡ End-to-End ML Pipeline | Full training, inference, and prediction workflow |
| 🔍 Pattern Detection | Regex + DBSCAN for clustering and anomaly patterns |
| 📊 Scalable Processing | Handles large log datasets efficiently |
| 🤖 LLM-Enhanced Reasoning | LLMs for contextual log interpretation |

---

## 🏗️ Architecture
Raw System Logs → Data Preprocessing → NLP Feature Extraction
→ TF-IDF / BERT Embeddings → ML Classification Model
→ Classified Log Output
**Models Used:** BERT · Logistic Regression · DBSCAN · Regex · LLMs

---

## 🛠️ Tech Stack

| Technology | Role |
|---|---|
| Python | Core Development |
| Scikit-learn | ML Classification |
| BERT | Contextual NLP |
| TF-IDF / Embeddings | Text Representation |
| DBSCAN | Log Clustering |
| Pandas / NumPy | Data Processing |

---

## 📂 Structure

Log-Classification-AI/
├── data/
├── preprocessing/
├── models/
├── training/
├── inference/
├── notebooks/
├── assets/
├── requirements.txt
├── train.py
└── predict.py
---

## 🚀 Quick Start

```bash
# 1. Clone
git clone https://github.com/vamsimeenan/hilcpds-log-classification.git
cd hilcpds-log-classification

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate        # Mac/Linux
# venv\Scripts\activate         # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Train the model
python train.py

# 5. Run predictions
python predict.py
```

---

## 🎯 Impact

> 🚀 Significantly reduces manual debugging effort in log-heavy production environments.

- Automate log monitoring at scale
- Detect patterns and anomalies faster
- Accelerate root cause analysis
- Simplify large-scale log management

---

## 🔮 Roadmap

- [ ] Real-time streaming log classification
- [ ] Dashboard visualization for log insights
- [ ] Deep learning-based anomaly detection
- [ ] Cloud & Kubernetes monitoring integration
- [ ] AI-powered root cause analysis
- [ ] Distributed log analysis support

---

## 👨‍💻 Author

**Vamsi Meenan Ravuri** — AI • Machine Learning • Software Engineering

[![GitHub](https://img.shields.io/badge/GitHub-vamsimeenan-black?style=flat&logo=github)](https://github.com/vamsimeenan)

---

## 🤝 Contributing

Fork → create a branch → commit → open a Pull Request. All contributions welcome!

---

⭐ **Star** the repo if it helped • 🍴 **Fork** and build on it • 📜 Educational use license

*Because no one should read 10,000 log lines manually. 🔍*
