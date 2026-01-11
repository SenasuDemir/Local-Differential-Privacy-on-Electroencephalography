# 🧠 Privacy-Preserving EEG Signal Analysis Using LDP, Classification, and Fuzzy TOPSIS

## 📌 Project Overview

This project presents a comprehensive **EEG-based decision-support framework** that integrates signal preprocessing, advanced feature engineering, machine learning classification, and privacy-preserving mechanisms. The primary objective is to analyze and optimize the **privacy–utility trade-off** in EEG-based medical data using **Local Differential Privacy (LDP)** combined with **Classical and Fuzzy TOPSIS** decision-making methods.

The framework evaluates different privacy budgets (ε) across multiple patient groups and identifies optimal configurations that preserve analytical performance while minimizing privacy leakage.

---

## 📂 Dataset Description

The EEG dataset consists of **single-channel EEG recordings** stored as `.txt` files. Each file represents a complete EEG signal and contains **4097 time-domain samples**.

### 📁 Dataset Structure

| Folder | Description | Patient Group |
|------|------------|---------------|
| Z | Healthy subjects (eyes open) | Normal Patient |
| O | Healthy subjects (eyes closed) | Normal Patient |
| N | Epileptic patients (interictal) | Epilepsy Patient |
| F | Epileptic patients (interictal) | Epilepsy Patient |
| S | Epileptic patients during seizure | Epilepsy Patient During Seizure |

### 🏷 Class Construction

The dataset is reorganized into three main patient classes:

- **Normal Patient** → Z + O
- **Epilepsy Patient** → N + F
- **Epilepsy Patient During Seizure** → S

Each EEG signal is treated as an independent sample and labeled accordingly.

---

## 🧹 EEG Preprocessing

### 🔹 Independent Component Analysis (ICA)

To reduce noise and remove shared artifacts across EEG signals, **Fast Independent Component Analysis (FastICA)** is applied:

- Each row corresponds to a full EEG signal
- ICA is applied **across patients**, not across time windows
- Selected independent components can be removed to suppress artifacts

This step improves signal quality while preserving discriminative patterns.

---

## 🛠 Feature Engineering

Raw EEG signals are transformed into a structured feature space suitable for machine learning models. Each EEG signal is represented by a fixed-length feature vector.

### 📈 Extracted Features

#### 🔹 Statistical Features
- Mean
- Standard Deviation
- Kurtosis
- Zero Crossing Rate
- Peak Count

#### 🔹 Nonlinear and Complexity Features
- **Sample Entropy**
- **Higuchi Fractal Dimension**
- **Hjorth Parameters**
  - Activity
  - Mobility
  - Complexity

This feature engineering process converts high-dimensional time-series data into a compact, informative representation.

---

## ⚖️ Class Imbalance Handling

To address class imbalance among patient groups, **SMOTE (Synthetic Minority Over-sampling Technique)** is applied to the feature dataset before classification.

---

## 🤖 Classification Models

Multiple machine learning classifiers are evaluated to assess the discriminative power of the extracted features.

### 🔹 Evaluated Models
- Gaussian Naive Bayes
- Bernoulli Naive Bayes
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Gradient Boosting Classifier
- K-Nearest Neighbors
- LightGBM Classifier

### 📊 Evaluation Metrics
- Accuracy
- F1-score
- RMSE
- Execution Time

📌 **Observation:**  
Ensemble-based models, particularly **LightGBM**, achieve the highest classification performance, validating the effectiveness of the feature extraction strategy.

---

## 🔐 Local Differential Privacy (LDP)

To protect sensitive EEG data, **Local Differential Privacy** is enforced using the **Laplace mechanism**.

### 🔹 Privacy Mechanism
- Laplace noise is added only to numeric EEG signal values
- Privacy budget **ε (epsilon)** controls noise magnitude
- Sensitivity is dynamically estimated from data characteristics

### 🔹 Privacy and Utility Metrics

| Metric | Description |
|------|------------|
| **Leakage Probability (LP)** | Fraction of values exceeding a distortion threshold |
| **Data Accuracy (DA)** | Similarity between original and noisy data |
| **Sensitivity Score** | Entropy-based data sensitivity |
| **Execution Time** | Computational overhead |

---

## ⚖️ Classical TOPSIS for Privacy–Utility Optimization

Classical TOPSIS is applied to rank different ε combinations using multiple criteria.

### 🔹 Decision Criteria
- Accuracy (benefit)
- Privacy Need (LP) (benefit)
- Sensitivity (benefit)
- Execution Time (cost)

### 🔹 TOPSIS Outputs
- Positive Ideal Solution (A⁺)
- Negative Ideal Solution (A⁻)
- Separation measures (S⁺, S⁻)
- Relative closeness score (C*)

This approach enables systematic selection of optimal privacy budgets.

---

## 🌫 Fuzzy TOPSIS Framework

To capture uncertainty and vagueness in decision criteria, **Fuzzy TOPSIS** is applied separately for:

- Normal Patient
- Epilepsy Patient
- Epilepsy Patient During Seizure

### 🔹 Fuzzy Modeling
- Criteria values are represented using **triangular fuzzy numbers**
- Linguistic terms: *Low*, *Medium*, *High*
- Criteria weights are also fuzzified

### 🔹 Fuzzy Decision Criteria
- LP (Privacy Need)
- LA (Learning Accuracy)
- CR (Computational Runtime)
- DS (Data Sensitivity)

### 🔹 Fuzzy TOPSIS Outputs
- Fuzzy Positive Ideal Solution (A⁺)
- Fuzzy Negative Ideal Solution (A⁻)
- Fuzzy separation distances (S⁺, S⁻)
- Fuzzy closeness coefficient (C*)

---

## 📊 Results and Observations

- Moderate ε values (approximately **ε = 3–4**) provide the best privacy–utility balance
- Similar optimal ε values are observed across different patient groups
- Fuzzy TOPSIS yields more robust and interpretable rankings than classical TOPSIS
- LDP preserves classification performance while significantly enhancing privacy protection

---

## 🚀 Key Contributions

- End-to-end EEG analysis pipeline
- Integration of Local Differential Privacy with machine learning
- Entropy-based data sensitivity modeling
- Classical and Fuzzy TOPSIS-based optimization
- Patient-group–specific privacy budget selection
