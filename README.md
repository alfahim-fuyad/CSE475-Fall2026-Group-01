# CSE475 Fall 2026 – Group 01

## BanglaDial: Bengali Regional Dialect Classification

**Course:** CSE475 — Machine Learning  
**Section:** 03  
**Instructor:** Dr. Mohammad Rifat Ahmmad Rashid  
**University:** East West University  
**Department:** Computer Science and Engineering (CSE)

---

## 1. Project Overview

This project focuses on Bengali regional dialect classification using machine learning and transformer-based language models.

We use the **BanglaDial** dataset, a merged and imbalanced text dataset for Bengali regional dialect analysis. The objective is to classify Bengali text into its corresponding regional dialect category.

Two transformer-based models are implemented and evaluated:

- **mBERT** (`bert-base-multilingual-cased`)
- **BanglaBERT** (`csebuetnlp/banglabert`)

The performance of both models is compared using accuracy, macro F1-score, weighted F1-score, and other evaluation results.

## 2. Group Information

| Information | Details |
|---|---|
| Course | CSE475 – Machine Learning |
| Section | 03 |
| Semester | Fall 2026 |
| University | East West University |
| Department | Computer Science and Engineering |
| Group | Group 01 |
| Group Members | 4 |

## 3. Group Members and Contributions

| Student ID | Name | Main Contribution |
|---|---|---|
| 2023-1-60-066 | Md Al Fahim Fuyad | Dataset loading, preprocessing, data cleaning, train-validation-test splitting, and GitHub repository management |
| 2023-1-60-065 | Md Toyabur Rhaman | mBERT model implementation, training, hyperparameter configuration, and performance testing |
| 2023-3-60-208 | Sadat Samin Chowdhury Rafi | BanglaBERT model implementation, training, hyperparameter configuration, and performance testing |
| 2023-3-60-105 | AL Rafi | Model evaluation, accuracy and F1-score calculation, confusion matrices, result visualization, and model comparison |

### Code Contribution Distribution

| Member | Code Contribution |
|---|---:|
| Md Al Fahim Fuyad | 25% |
| Md Toyabur Rhaman | 25% |
| Sadat Samin Chowdhury Rafi | 25% |
| AL Rafi | 25% |
| **Total** | **100%** |

**GitHub Repository Management:** Md Al Fahim Fuyad

## 4. Dataset Information

**Dataset Name:** BanglaDial: A Merged and Imbalanced Text Dataset for Bengali Regional Dialect Analysis.

**Dataset Source:** [Mendeley Data – BanglaDial](https://data.mendeley.com/datasets/sx6ybcps2n/2)

| Property | Details |
|---|---|
| Dataset | BanglaDial |
| Language | Bengali |
| Task | Supervised Regional Dialect Classification |
| Number of Classes | 12 |
| Data Type | Text |
| Train Set | 70% |
| Validation Set | 15% |
| Test Set | 15% |
| Random Seed | 42 |

## 5. Models Used

### Model 1: mBERT

- Model: `bert-base-multilingual-cased`
- Type: Multilingual Transformer
- Training Epochs: 5
- Purpose: Bengali regional dialect classification using multilingual language representations.

### Model 2: BanglaBERT

- Model: `csebuetnlp/banglabert`
- Type: Bengali-specific Transformer
- Training Epochs: 5
- Purpose: Bengali text classification using a language model designed for Bengali.

## 6. Experimental Setup

| Configuration | Details |
|---|---|
| GPU | NVIDIA Tesla T4 |
| Training Epochs | 5 |
| Data Split | 70% / 15% / 15% |
| Random Seed | 42 |
| Models | mBERT and BanglaBERT |
| Task | 12-Class Classification |

## 7. Experimental Results

The following table presents the test performance of both models.

| Evaluation Metric | mBERT | BanglaBERT |
|---|---:|---:|
| Accuracy | 75.01% | **76.20%** |
| Macro F1-Score | 75.18% | **75.80%** |
| Weighted F1-Score | 74.94% | **76.14%** |
| Training Time | 40.79 minutes | Approximately 31 minutes |

### Performance Comparison

- mBERT achieved 75.01% test accuracy and 75.18% macro F1-score.
- BanglaBERT achieved 76.20% test accuracy and 75.80% macro F1-score.
- BanglaBERT performed better than mBERT in the reported evaluation metrics.
- Both models achieved more than 70% accuracy and macro F1-score.

## 8. Project Workflow

1. Dataset collection and loading.
2. Data cleaning and preprocessing.
3. Train, validation, and test data splitting.
4. Tokenization using the respective pretrained tokenizers.
5. mBERT model training.
6. BanglaBERT model training.
7. Model evaluation on the test set.
8. Performance comparison and result visualization.

## 9. Evaluation Metrics

The models are evaluated using the following metrics:

- **Accuracy:** Measures the overall percentage of correctly classified samples.
- **Macro F1-Score:** Calculates the F1-score for each class and takes their unweighted average.
- **Weighted F1-Score:** Calculates the average F1-score considering the number of samples in each class.
- **Confusion Matrix:** Shows correct and incorrect predictions across dialect classes.

## 10. Repository Structure

```text
CSE475 Fall2026 Group 01/
│
├── README.md
│
├── notebooks/
│   └── CSE475 Fall2026 Group 01.ipynb
│
├── report/
│   └── CSE475 Fall2026 Group 01 Report.pdf
│
├── source/
│   └── Report source files
│
├── results/
│   ├── confusion_matrices/
│   ├── training_curves/
│   └── metrics/
│
└── requirements.txt
```

## 11. Kaggle Notebook

The complete implementation, model training, and evaluation are available in our public Kaggle notebook.

**Kaggle Notebook:** [Add Public Kaggle Notebook Link Here]

## 12. Technologies and Tools

- Python
- Google Colab / Kaggle
- PyTorch
- Hugging Face Transformers
- mBERT
- BanglaBERT
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 13. Project Report

The complete project report contains:

- Introduction and project objectives
- Dataset description
- Data preprocessing
- Model architecture and methodology
- Experimental setup
- Results and evaluation
- Confusion matrices and performance comparison
- Error analysis
- Conclusion and limitations
- Individual contributions
- References

**Report:** `report/CSE475 Fall2026 Group 01 Report.pdf`

## 14. Conclusion

This project compares two transformer-based models for Bengali regional dialect classification using the BanglaDial dataset.

Both models achieved more than 70% accuracy and macro F1-score on the test set. BanglaBERT achieved the highest reported accuracy of 76.20% and macro F1-score of 75.80%.

The experimental results demonstrate the effectiveness of transformer-based language models for Bengali regional dialect classification.

## 15. Acknowledgement

We would like to express our gratitude to our course instructor, **Dr. Mohammad Rifat Ahmmad Rashid**, for his guidance and support throughout this project.

We also acknowledge the creators of the BanglaDial dataset for making the dataset available for research and academic purposes.

---

**Course:** CSE475 – Machine Learning  
**Group:** 01  
**Semester:** Fall 2026  
**East West University**