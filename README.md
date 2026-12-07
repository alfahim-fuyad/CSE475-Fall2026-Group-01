# CSE475 Fall 2026 --- Group 01

## BanglaDial: Bengali Regional Dialect Classification

A machine-learning project that classifies Bengali text into one of 12
regional dialect categories using two pretrained transformer models:
**mBERT** and **BanglaBERT**. The models are fine-tuned on the
BanglaDial dataset and evaluated on the same held-out test set.

------------------------------------------------------------------------

## 1. Course Information

  Information   Details
  ------------- ----------------------------------------
  Course        CSE475 --- Machine Learning
  Section       03
  Semester      Fall 2026
  Group         01
  Instructor    Dr. Mohammad Rifat Ahmmad Rashid
  University    East West University
  Department    Computer Science and Engineering (CSE)

## 2. Project Overview

The objective of this project is to identify the regional dialect
category of a given Bengali text sentence. We use the BanglaDial
dataset, which contains Bengali sentences labeled with regional dialect
categories.

We fine-tune and compare two transformer-based sequence-classification
models:

-   **mBERT** --- `bert-base-multilingual-cased`
-   **BanglaBERT** --- `csebuetnlp/banglabert`

The models are compared using accuracy, macro F1-score, weighted
F1-score, and confusion matrices. Since the dataset is imbalanced, macro
F1-score is also reported to reflect performance across classes without
weighting classes by their sample counts.

## 3. Group Members and Contributions

  -----------------------------------------------------------------------
  Student ID              Name                    Main Contribution
  ----------------------- ----------------------- -----------------------
  2023-1-60-066           Md Al Fahim Fuyad       Dataset loading,
                                                  preprocessing, data
                                                  cleaning,
                                                  train-validation-test
                                                  splitting, and GitHub
                                                  repository management

  2023-1-60-065           Md Toyabur Rhaman       mBERT implementation,
                                                  training,
                                                  hyperparameter
                                                  configuration, and
                                                  performance testing

  2023-3-60-208           Sadat Samin Chowdhury   BanglaBERT
                          Rafi                    implementation,
                                                  training,
                                                  hyperparameter
                                                  configuration, and
                                                  performance testing

  2023-3-60-105           AL Rafi                 Model evaluation,
                                                  metric calculation,
                                                  confusion matrices,
                                                  result visualization,
                                                  and model comparison
  -----------------------------------------------------------------------

### Code Contribution Distribution

  Member                         Code Contribution
  ---------------------------- -------------------
  Md Al Fahim Fuyad                            25%
  Md Toyabur Rhaman                            25%
  Sadat Samin Chowdhury Rafi                   25%
  AL Rafi                                      25%
  **Total**                               **100%**

**GitHub repository management:** Md Al Fahim Fuyad

## 4. Dataset

-   **Dataset name:** BanglaDial: A Merged and Imbalanced Text Dataset
    for Bengali Regional Dialect Analysis
-   **Source:** [Mendeley Data ---
    BanglaDial](https://data.mendeley.com/datasets/sx6ybcps2n/2)
-   **File format used:** Excel (`.xlsx`)
-   **Language:** Bengali
-   **Task:** Supervised text classification
-   **Number of classes:** 12

The notebook loaded **60,729 rows** from the dataset. After removing
missing values, empty text/labels, and duplicate records, **60,331
records** remained for the experiments.

### Class Distribution After Cleaning

  Dialect             Number of Samples
  ----------------- -------------------
  Chittagong                      8,638
  Kishoreganj                     8,539
  Narail                          7,688
  Rangpur                         5,827
  Narsingdi                       5,685
  Tangail                         5,377
  Standard_Bangla                 4,382
  Barisal                         4,044
  Sylhet                          3,710
  Mymensingh                      3,095
  Noakhali                        2,461
  Rajshahi                          885

The class distribution is imbalanced, with Rajshahi having the fewest
samples.

### Dataset Split

The cleaned dataset was split using stratified sampling and random seed
`42`.

  Split          Percentage   Number of Samples
  ------------ ------------ -------------------
  Training              70%              42,231
  Validation            15%               9,050
  Test                  15%               9,050
  **Total**        **100%**          **60,331**

## 5. Models

### Model 1: mBERT

  Setting                 Value
  ----------------------- --------------------------------
  Pretrained checkpoint   `bert-base-multilingual-cased`
  Model type              Multilingual BERT
  Task head               Sequence classification
  Training epochs         5

mBERT provides multilingual representations and is used to classify
Bengali sentences into the 12 dialect categories.

### Model 2: BanglaBERT

  Setting                 Value
  ----------------------- ----------------------------------------
  Pretrained checkpoint   `csebuetnlp/banglabert`
  Model type              Bengali language model (ELECTRA-based)
  Task head               Sequence classification
  Training epochs         5

BanglaBERT is designed for Bengali language processing and is evaluated
on the same dialect-classification task.

## 6. Experimental Setup

  Configuration                     Value
  --------------------------------- -----------------------------
  Platform                          Kaggle
  GPU                               NVIDIA Tesla T4
  Framework                         PyTorch
  Transformers library              Hugging Face Transformers
  Maximum sequence length           128 tokens
  Batch size                        8
  Training epochs                   5
  Learning rate                     `2e-5`
  Random seed                       42
  Train / validation / test split   70% / 15% / 15%
  Number of classes                 12
  Precision mode                    FP16 when CUDA is available

Both models use the same data split and training configuration for
comparison.

## 7. Experimental Results

The following results are taken from the notebook's recorded test-set
evaluation.

  Evaluation Metric             mBERT      BanglaBERT
  ------------------- --------------- ---------------
  Accuracy                 **75.03%**          74.53%
  Macro F1-score           **75.03%**          74.15%
  Weighted F1-score        **74.94%**          74.45%
  Training time         80.62 minutes   56.47 minutes

### Result Analysis

-   mBERT achieved the higher test accuracy, macro F1-score, and
    weighted F1-score in this experiment.
-   BanglaBERT completed training in less time in the recorded run.
-   Both models achieved more than 70% accuracy and macro F1-score.
-   The results indicate that both pretrained models can be applied to
    Bengali regional dialect classification; however, mBERT performed
    slightly better on the reported test metrics.

Training time is the elapsed training duration recorded by the notebook
and may vary with the runtime environment.

## 8. Project Workflow

1.  Load the BanglaDial Excel dataset.
2.  Select the sentence and label columns.
3.  Remove missing values, empty entries, and duplicate records.
4.  Explore the dialect-class distribution and sentence lengths.
5.  Encode the 12 dialect labels.
6.  Split the data into training, validation, and test sets using
    stratified sampling.
7.  Tokenize the text with each model's corresponding tokenizer.
8.  Fine-tune mBERT and BanglaBERT.
9.  Generate predictions on the held-out test set.
10. Calculate accuracy, macro F1-score, and weighted F1-score.
11. Generate classification reports, confusion matrices, and
    training/validation loss curves.
12. Save the trained models, tokenizers, metrics, and training
    histories.

## 9. Evaluation Metrics

-   **Accuracy:** The proportion of test samples classified correctly.
-   **Macro F1-score:** The unweighted average of the F1-scores across
    all dialect classes. Each class contributes equally to this metric.
-   **Weighted F1-score:** The average of class-wise F1-scores weighted
    by the number of true samples in each class.
-   **Confusion matrix:** A table showing the actual and predicted class
    counts, helping identify which dialects are confused with one
    another.

## 10. Repository Structure

``` text
CSE475-Fall-2026-Group-01/
│
├── README.md
├── notebooks/
│   └── cse475-fall2026-group01.ipynb
├── report/
│   └── CSE475-Fall-2026-Group-01-Report.pdf
├── results/
│   ├── mBERT/
│   │   ├── model files and tokenizer
│   │   ├── mBERT_confusion_matrix.png
│   │   ├── mBERT_loss_curve.png
│   │   └── mBERT_training_history.csv
│   ├── BanglaBERT/
│   │   ├── model files and tokenizer
│   │   ├── BanglaBERT_confusion_matrix.png
│   │   ├── BanglaBERT_loss_curve.png
│   │   └── BanglaBERT_training_history.csv
│   └── model_comparison.csv
└── requirements.txt
```

The notebook saves the model checkpoints, tokenizers, training
histories, loss curves, confusion matrices, and model comparison CSV
under `/kaggle/working/bangladial_results`. It also creates a ZIP
archive of that output directory. Download the generated archive from
the Kaggle notebook's Output panel after execution.

## 11. Kaggle Notebook

The notebook contains the complete dataset-loading, preprocessing,
training, and evaluation workflow.

**Public Kaggle Notebook:** \[Add the public Kaggle notebook URL here\]

## 12. Technologies and Tools

-   Python
-   Kaggle Notebooks
-   PyTorch
-   Hugging Face Transformers
-   mBERT
-   BanglaBERT
-   Scikit-learn
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn

## 13. Project Report

The project report documents the motivation, dataset, preprocessing,
methodology, experimental setup, results, evaluation, error analysis,
limitations, conclusion, individual contributions, and references.

**Report file:** `report/CSE475-Fall-2026-Group-01-Report.pdf`

## 14. Conclusion

This project evaluated mBERT and BanglaBERT for 12-class Bengali
regional dialect classification using the BanglaDial dataset. Both
models achieved more than 70% test accuracy and macro F1-score. In the
recorded experiment, mBERT achieved the best overall test metrics, with
75.03% accuracy and a 75.03% macro F1-score. BanglaBERT trained faster
in the recorded run but obtained slightly lower test scores.

These findings provide a comparison of a multilingual transformer and a
Bengali-focused pretrained language model for regional dialect
classification. The class imbalance and variation in per-class
performance remain important considerations for future improvement.

## 15. Acknowledgement

We would like to thank our course instructor, **Dr. Mohammad Rifat
Ahmmad Rashid**, for his guidance and support throughout this project.

We also acknowledge the creators of the BanglaDial dataset for making it
available for research and academic use.

------------------------------------------------------------------------

**CSE475 --- Machine Learning \| Section 03 \| Group 01 \| Fall 2026**\
**Department of Computer Science and Engineering**\
**East West University**
