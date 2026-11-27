# Email-Fusion

## Introduction

Email-Fusion is a small email-processing and spam-classification project. It brings together two parts of an email workflow: collecting messages from Gmail folders and preparing labelled email text for machine-learning experiments.

The repository includes a Gmail extraction script, a classification notebook, and a Python file containing the classification workflow.

## Overview

The extraction script connects to Gmail over IMAP, reads messages from the Inbox and Spam folders, extracts message text, and saves the collected content into text files. It then converts the two groups into Excel files, assigns binary labels, combines the records, and shuffles the resulting dataset.

The classification notebook works with a labelled dataset of 980 email records. It cleans the text by converting it to lowercase, tokenizing it, and applying stemming. CountVectorizer is used to convert the text into numerical features. The data is split into training and test sets, and several classifiers are compared.

## Main Functionality

- Connect to Gmail using IMAP over SSL.
- Extract message content from Inbox and Spam folders.
- Convert the extracted messages into Excel files.
- Assign spam and non-spam labels and combine the records.
- Clean and tokenize email text for modelling.
- Compare multiple machine-learning classifiers.
- Review model performance using accuracy, classification reports, and confusion matrices.

## Models and Results

The notebook compares Random Forest, Multinomial Naive Bayes, Logistic Regression, K-Nearest Neighbours, Decision Tree, Linear SVM, and RBF SVM.

On the notebook's recorded 20% test split (196 messages), the RBF SVM achieved **97.45% accuracy**. Its recorded spam-class recall was **0.58**, so the overall accuracy should not be read as evidence that the model catches nearly every spam message. The dataset is also imbalanced, with substantially more non-spam than spam examples in the reported test set.

## Implementation

- **Language:** Python
- **Email retrieval:** IMAP / Gmail
- **Text processing:** NLTK
- **Feature extraction:** scikit-learn CountVectorizer
- **Models and evaluation:** scikit-learn
- **Data handling:** Pandas, NumPy
- **Visualisation:** Matplotlib, Seaborn
- **Export:** Excel

## Important Notes

The extraction script uses local Windows-style download paths and requires adjustment for other operating systems. Use an appropriate Gmail authentication method and never commit account passwords, app passwords, or downloaded private emails to a public repository. The notebook also expects a local Excel dataset; update the file path before running it.


## Model Comparison Visual

The chart below reproduces the test-accuracy values saved in the notebook. It is a visualization of the notebook's recorded results, not a new training run.

![Classifier test accuracy comparison](docs/model-accuracy.svg)
