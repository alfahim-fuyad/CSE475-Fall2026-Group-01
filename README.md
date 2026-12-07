<div align="center">

# 🗣️ BanglaDial

### Bengali Regional Dialect Classification with mBERT & BanglaBERT

*CSE475 — Machine Learning · Fall 2026 · Group 01*

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/🤗%20Transformers-FFD21E?logoColor=black)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white)
![Classes](https://img.shields.io/badge/Dialect%20Classes-12-blueviolet)
![Best Accuracy](https://img.shields.io/badge/Best%20Accuracy-75.03%25-brightgreen)

</div>

---

## 📌 Overview

This project classifies Bengali text into one of **12 regional dialect categories** by fine-tuning two pretrained transformer models on the **BanglaDial** dataset:

| Model | Checkpoint | Type |
|-------|-----------|------|
| **mBERT** | `bert-base-multilingual-cased` | Multilingual BERT |
| **BanglaBERT** | `csebuetnlp/banglabert` | Bengali ELECTRA-based model |

Both models are trained on the same split with identical hyperparameters and evaluated on the same held-out test set, using **accuracy**, **macro F1**, **weighted F1**, and **confusion matrices**. Because the dataset is imbalanced, macro F1 is reported to show performance across classes without weighting by sample count.

## 🏆 Key Results

| Metric | mBERT | BanglaBERT |
|--------|:-----:|:----------:|
| Accuracy | **75.03%** | 74.53% |
| Macro F1-score | **75.03%** | 74.15% |
| Weighted F1-score | **74.94%** | 74.45% |
| Training time | 80.62 min | **56.47 min** |

> **Takeaway:** mBERT scored slightly higher on every test metric, while BanglaBERT trained about **30% faster**. Both models exceeded 70% accuracy and macro F1.

## 📑 Table of Contents

- [Dataset](#-dataset)
- [Experimental Setup](#️-experimental-setup)
- [Results in Detail](#-results-in-detail)
- [Workflow](#-workflow)
- [Getting Started](#-getting-started)
- [Repository Structure](#️-repository-structure)
- [Evaluation Metrics](#-evaluation-metrics)
- [Team](#-team)
- [Tech Stack](#-tech-stack)
- [Acknowledgements](#-acknowledgements)

## 📚 Dataset

**BanglaDial: A Merged and Imbalanced Text Dataset for Bengali Regional Dialect Analysis**
🔗 [Mendeley Data](https://data.mendeley.com/datasets/sx6ybcps2n/2) · Format: `.xlsx` · Language: Bengali · Task: supervised text classification

- **Raw rows:** 60,729
- **After cleaning** (missing values, empty text/labels, duplicates removed): **60,331**

<details>
<summary><b>Class distribution after cleaning (click to expand)</b></summary>

| Dialect | Samples |
|---------|--------:|
| Chittagong | 8,638 |
| Kishoreganj | 8,539 |
| Narail | 7,688 |
| Rangpur | 5,827 |
| Narsingdi | 5,685 |
| Tangail | 5,377 |
| Standard_Bangla | 4,382 |
| Barisal | 4,044 |
| Sylhet | 3,710 |
| Mymensingh | 3,095 |
| Noakhali | 2,461 |
| Rajshahi | 885 |

The dataset is imbalanced — **Rajshahi** has the fewest samples.

</details>

### Data Split

Stratified sampling with random seed `42`.

| Split | Share | Samples |
|-------|:-----:|--------:|
| Training | 70% | 42,231 |
| Validation | 15% | 9,050 |
| Test | 15% | 9,050 |
| **Total** | 100% | **60,331** |

## ⚙️ Experimental Setup

| Configuration | Value |
|---------------|-------|
| Platform | Kaggle Notebooks |
| GPU | NVIDIA Tesla T4 |
| Framework | PyTorch + Hugging Face Transformers |
| Max sequence length | 128 tokens |
| Batch size | 8 |
| Epochs | 5 |
| Learning rate | `2e-5` |
| Precision | FP16 (when CUDA is available) |
| Random seed | 42 |
| Classes | 12 |

## 📊 Results in Detail

- mBERT achieved the higher accuracy, macro F1, and weighted F1 on the test set.
- BanglaBERT finished training in less time in the recorded run.
- Both pretrained models are viable for Bengali regional dialect classification, with mBERT performing slightly better on the reported metrics.

> ℹ️ Training time is the elapsed duration recorded by the notebook and may vary with the runtime environment.

### Confusion Matrices

| mBERT | BanglaBERT |
|:-----:|:----------:|
| ![mBERT confusion matrix](results/mBERT_confusion_matrix.png) | ![BanglaBERT confusion matrix](results/BanglaBERT_confusion_matrix.png) |

### Training / Validation Loss

| mBERT | BanglaBERT |
|:-----:|:----------:|
| ![mBERT loss curve](results/mBERT_loss_curve.png) | ![BanglaBERT loss curve](results/BanglaBERT_loss_curve.png) |

### Raw Result Files

- [`model_comparison.csv`](results/model_comparison.csv) — side-by-side test metrics
- [`mBERT_per_class_metrics.csv`](results/mBERT_per_class_metrics.csv) and [`BanglaBERT_per_class_metrics.csv`](results/BanglaBERT_per_class_metrics.csv) — per-dialect precision, recall, and F1
- [`loss_per_epoch.csv`](results/loss_per_epoch.csv) — loss values per epoch

## 🔄 Workflow

```mermaid
flowchart LR
    A[Load Excel dataset] --> B[Clean data]
    B --> C[Explore classes & lengths]
    C --> D[Encode labels]
    D --> E[Stratified 70/15/15 split]
    E --> F[Tokenize]
    F --> G[Fine-tune mBERT & BanglaBERT]
    G --> H[Predict on test set]
    H --> I[Metrics, confusion matrices, loss curves]
    I --> J[Save results]
```

## 🚀 Getting Started

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/CSE475_Fall2026_Group_01.git
cd CSE475_Fall2026_Group_01
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Run the notebook**

Open `notebooks/CSE475_Fall2026_Group_01.ipynb` locally (a CUDA GPU is recommended), or run it on Kaggle:

📓 **Public Kaggle Notebook:** [https://www.kaggle.com/code/toyaburrhaman/cse475-fall2026-group01](https://www.kaggle.com/code/toyaburrhaman/cse475-fall2026-group01)

> The notebook saves checkpoints, tokenizers, training histories, loss curves, confusion matrices, and the comparison CSV to `/kaggle/working/bangladial_results`, and also creates a ZIP archive you can download from the Kaggle **Output** panel.
>
> The large model checkpoints and tokenizers are **not included in this repository**. Only the plots and CSV results are in [`results/`](results/).

## 🗂️ Repository Structure

```text
CSE475_Fall2026_Group_01/
├── README.md
├── requirements.txt
├── notebooks/
│   ├── CSE475_Fall2026_Group_01.ipynb
│   └── CSE475_Fall2026_Group_01.pdf           # PDF export of the notebook
├── report/
│   └── CSE475_Fall2026_Group_01_Report.pdf
├── results/
│   ├── model_comparison.csv
│   ├── loss_per_epoch.csv
│   ├── mBERT_confusion_matrix.png
│   ├── mBERT_loss_curve.png
│   ├── mBERT_per_class_metrics.csv
│   ├── BanglaBERT_confusion_matrix.png
│   ├── BanglaBERT_loss_curve.png
│   └── BanglaBERT_per_class_metrics.csv
└── source/
    └── CSE475_Fall2026_Group_01_Report.docx   # editable report source
```

📄 **Full report:** [`report/CSE475_Fall2026_Group_01_Report.pdf`](report/CSE475_Fall2026_Group_01_Report.pdf) — covers motivation, preprocessing, methodology, results, error analysis, limitations, and references.

## 📐 Evaluation Metrics

| Metric | Description |
|--------|-------------|
| **Accuracy** | Proportion of test samples classified correctly |
| **Macro F1** | Unweighted mean of per-class F1 — every dialect counts equally |
| **Weighted F1** | Per-class F1 weighted by the number of true samples per class |
| **Confusion matrix** | Actual vs. predicted counts, showing which dialects get confused |

## 👥 Team

**Course:** CSE475 — Machine Learning · Section 03 · Fall 2026
**Instructor:** Dr. Mohammad Rifat Ahmmad Rashid
**Institution:** Department of CSE, East West University

| Student ID | Name | Contribution |
|------------|------|--------------|
| 2023-1-60-066 | **Md Al Fahim Fuyad** | Dataset loading, preprocessing, cleaning, splitting; report; GitHub repository management |
| 2023-1-60-065 | **Md Toyabur Rhaman** | mBERT implementation, training, hyperparameters, testing |
| 2023-3-60-208 | **Sadat Samin Chowdhury Rafi** | BanglaBERT implementation, training, hyperparameters, testing |
| 2023-3-60-105 | **AL Rafi** | Evaluation, metrics, confusion matrices, visualization, model comparison |

Code contribution: **25% each** across all four members.

## 🧰 Tech Stack

`Python` · `PyTorch` · `Hugging Face Transformers` · `Scikit-learn` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Kaggle Notebooks`

## 🙏 Acknowledgements

We thank our instructor, **Dr. Mohammad Rifat Ahmmad Rashid**, for his guidance and support throughout this project, and the creators of the BanglaDial dataset for making it available for research and academic use.

---

<div align="center">

**CSE475 — Machine Learning · Section 03 · Group 01 · Fall 2026**
Department of Computer Science and Engineering · East West University

</div>