<h1 align="center">Hi, I'm Abdul Sami </h1>
<h3 align="center">AI Enthusiast | Database Developer | ML Researcher | Pakistan</h3>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=samiwadh&label=Profile%20views&color=0e75b6&style=flat" alt="profile views" />
</p>


## 👨‍💻 About Me

- 🎓 Currently pursuing a **Master's in Data Science** at the **University of Milano-Bicocca**, Milan, Italy (expected 2028)
- 🎓 **Bachelor's in Computer Science**, University of Sindh, Pakistan
- 🗄️ Background as a **database engineer** (SQL, PL/SQL, Oracle) before moving into machine learning
- 📍 Based in **Milan, Italy**

I am passionate about Artificial Intelligence, Machine Learning and Data Science, with a strong focus on building practical, data-driven solutions using real-world datasets. I enjoy working on projects involving data analysis, predictive modeling and intelligent systems that turn raw data into actionable insights, and on checking whether models are accurate for the right reasons.

---

## 🛠️ Skills & Technologies

### Programming Languages
Python, C#, SQL, PL/SQL, R

### Machine Learning & AI
Scikit-learn, TensorFlow, Keras, PyTorch, OpenCV

### Data Analysis & Visualization
Pandas, NumPy, Matplotlib, Plotly, Statsmodels, Excel, KNIME

### Databases
Oracle, SQL Server, MySQL

### Tools & Frameworks
Django, FastAPI, Linux, Git, VS Code

---

## 🎯 Areas of Interest

- Data Analysis & Data Visualization
- Machine Learning & Predictive Modeling
- Artificial Intelligence & Deep Learning Systems
- Data Engineering & Database Systems
- Business Intelligence & Decision Support Systems
- Explainable AI (XAI) & Model Interpretability

---

## 🔬 Research

- **Accuracy Is Not Attention: Grad-CAM Lesion Localisation Across Medical Imaging Domains** *(sole author, manuscript in preparation)*
  Trained ResNet50 (3 seeds) on 5 public medical imaging datasets across 4 modalities and evaluated Grad-CAM explanations against expert annotations (IoU, pointing game, bootstrap confidence intervals). Found that a brain MRI model with 0.880 balanced accuracy placed only ~4% of its attention on the tumour. Identified and corrected a spurious effect in my own preliminary pipeline.

---
## 🚀 Projects

### ⭐ Featured

**[ComplaintLens: Routing and Theme Discovery in Consumer Finance Complaints](https://github.com/samiwadh/complaintlens)** · NLP · team project
Classifies real US consumer finance complaints (CFPB, 2023–2024) into 5 product teams and discovers complaint themes without labels.
- Built the data pipeline from **1.24M complaints** down to a balanced, de-duplicated sample (20,000 sampled, 8.7% exact duplicates removed)
- Found that **~7% of test complaints were near-copies of training complaints** (template letters); this leakage inflated macro-F1 by ~1 point, so I removed them with TF-IDF cosine similarity (≥ 0.90)
- **TF-IDF + logistic regression: macro-F1 0.859** (95% bootstrap CI 0.846–0.873), beating sentence embeddings (all-MiniLM-L6-v2, 0.837) while training **18× faster**
- *My part:* data collection, de-duplication and leakage analysis, pre-processing, and the classification task

`Python` `scikit-learn` `Sentence-Transformers` `NLTK` `TF-IDF` `LDA` `bootstrap CI`

**[Knowledge Graph-Enhanced RAG for Academic Question Answering](https://github.com/samiwadh/Knowledge-Graph-Enhanced-RAG-System-for-Academic-Question-Answering-in-a-Data-Science-Curriculum)** · LLM / RAG
Question-answering assistant over Data Science course material (University of Milano-Bicocca), comparing plain RAG with RAG enriched by a lightweight knowledge graph of courses and related concepts.
- Ingested **118 lecture PDFs** from 3 courses and split them into **1,048 overlapping chunks** (500 words, 50-word overlap)
- Embedded chunks with Sentence-BERT (all-MiniLM-L6-v2) and stored them in a **ChromaDB** vector database (cosine similarity)
- Generated answers with a **local LLM (Llama 3 via Ollama)**, grounded in the top-5 retrieved chunks with course and file citations
- Built a **20-question blind A/B evaluation** (answers shuffled, scored without knowing which system wrote them): both systems scored **4.40 / 5**
- Traced the null result to **low KG coverage** (context added to only 3 of 20 questions) and run-to-run LLM variation; replaced an earlier auto-filled score of 3.0 vs 4.0

`Python` `PyMuPDF` `Sentence-Transformers` `ChromaDB` `Ollama` `Llama 3` `RAG`

**[Explainable Brain Tumor MRI Classification](https://www.kaggle.com/code/samiwadho/explainable-brain-tumor-classification-grad-cam)** · Computer vision · XAI
Four-class MRI classifier (EfficientNetB0, transfer learning) with Grad-CAM analysis focused on misclassified scans; identified glioma–meningioma confusion as the main error mode.

`TensorFlow / Keras` `EfficientNet` `Grad-CAM` `Kaggle`

**[Determinants of Financial Literacy Among Italian Adults](https://github.com/samiwadh/Determinants-of-Financial-Literacy-Among-Italian-Adults-Evidence-from-the-IACOFI-2023-Survey)** · Survey analytics · team project
Bank of Italy IACOFI 2023 survey (~5,000 adults): cleaned non-response codes, built composite scores for financial knowledge, behaviour and attitudes (OECD/INFE framework) and a digital-finance score, then used multiple linear regression and K-Means (k = 3, elbow method, PCA) to identify groups at risk of low financial literacy, with an explicit discussion of correlation vs causation.

`Python` `pandas` `scikit-learn` `seaborn` `regression` `clustering`

**[Global & Italy SDI Analysis (1950–2021)](https://github.com/samiwadh/Global-Burden-of-Disease-Project)** · Time series
Time-series analysis and forecasting of Socio-Demographic Index trends.
🏅 Selected for publication on [DataPitch](https://datapitch.it/#pdf/global-burden-of-disease-to-sdi-analysis-socio-demographic-index-trends-19502021), curated by Prof. Andrea Nelson Mauro (University of Milano-Bicocca).

`Python` `Statsmodels` `Plotly` `forecasting`

### 🧩 More projects

| Project | What it does | Tools |
|---|---|---|
| [Drug API Integrator](https://github.com/samiwadh/Drug-API-Integrator) | Integrates heterogeneous drug data from the RxNorm and OpenFDA APIs into one quality-checked dataset | Python, REST APIs |
| [Mental Health Data Integration](https://github.com/samiwadh/mental-health-data-integration-analysis) | Combines WHO and World Bank data in SQL to study mental health and socioeconomic factors, with data quality assessment | Python, SQL |
| [US Retail Sales & Public Holidays](https://github.com/samiwadh/US-Retail-Sales-and-Public-Holidays-Analysis) | Pipeline joining retail transactions with a public-holiday API to analyse seasonal demand | Python, pandas, APIs |
| [Audio Keyword Recognition](https://github.com/samiwadh/audio-keyword-recognition-dl) | CNN on Log-Mel spectrograms for speech commands (95%+ accuracy), compared with MobileNetV2 transfer learning | TensorFlow / Keras |
| [Spine Health Classification](https://github.com/samiwadh/ML-Classification-of-Spine-Health-for-Predicting-Lower-Back-Pain) | Predicts spinal condition from biomechanical features with SMOTE for class imbalance; Gradient Boosted Trees ~87% accuracy | KNIME, scikit-learn |

---

## 💼 Experience

- **Residence Peer-to-Peer Tutor** – University of Milano-Bicocca (2026 – Present)
- **Junior AI Engineer** – AIEYS (Apr 2025 – May 2025): supported machine learning research and experimentation
- **AI Research Intern** – AIEYS (Oct 2024 – Mar 2025): model development, dataset preparation and evaluation
- **Database Engineer** – FA Cyber Solutions (Feb 2022 – Feb 2023): built and managed SQL-based systems and reporting solutions
- **Database Engineer Intern** – FA Cyber Solutions (Nov 2021 – Feb 2022): developed database solutions with C#, SQL and PL/SQL; created applications and reports with Oracle Forms

---

## 🎯 Goal

Seeking opportunities in:
- Data Science
- Machine Learning Engineering
- Data Analysis / Business Intelligence
- Research in Explainable AI

### Research & Professional Interests

`Artificial Intelligence` `Machine Learning` `Deep Learning` `Medical AI` `Generative AI` `Computer Vision` `Natural Language Processing` `Reinforcement Learning` `Database Systems` `Big Data Analytics` `Data Engineering` `Explainable AI (XAI)` `MLOps`

---

## 🌍 Languages

English (B2, IELTS) · Urdu & Sindhi (native) · Italian (beginner, learning)

---
## 🤝 Connect with Me

<p align="left">
  <a href="https://www.linkedin.com/in/abdul-sami-b021ab2bb/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://www.kaggle.com/samiwadho" target="_blank">
    <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" />
  </a>
  <a href="mailto:samiwadho19075@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---
---

