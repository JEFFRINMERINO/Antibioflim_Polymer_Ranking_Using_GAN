# Antibioflim_Polymer_Ranking_Using_GAN
This project implements an interpretable surrogate modeling and generative design pipeline to predict and optimize antibiofilm performance of polymer surface materials using polynomial Ridge regression and a constraint-aware GAN.
# 🧬 Antibiofilm Polymer Design using Machine Learning and GAN

## 📌 Project Overview

This project builds a machine learning pipeline to:

- Predict antibiofilm activity of polymers  
- Understand feature influence using regression  
- Generate new synthetic polymer candidates using a Vanilla GAN  
- Rank generated polymers based on predicted antibiofilm performance  

The goal is to combine **predictive modeling** with **generative modeling** to explore new candidate materials computationally.

---

## 📊 Dataset

The dataset contains 5000 polymer samples with the following features:

- `hydrophobicity`  
- `surface_charge`  
- `surface_roughness`  
- `hbd` (hydrogen bond donors)  
- `hba` (hydrogen bond acceptors)  
- `elastic_modulus`  
- `antibiofilm` (target score)

The antibiofilm score is treated as a regression problem.

---

## 🏗 Project Structure
# 🧬 Antibiofilm Polymer Design using Machine Learning and GAN

## 📌 Project Overview

This project builds a machine learning pipeline to:

- Predict antibiofilm activity of polymers  
- Understand feature influence using regression  
- Generate new synthetic polymer candidates using a Vanilla GAN  
- Rank generated polymers based on predicted antibiofilm performance  

The goal is to combine **predictive modeling** with **generative modeling** to explore new candidate materials computationally.

---

## 📊 Dataset

The dataset contains 5000 polymer samples with the following features:

- `hydrophobicity`  
- `surface_charge`  
- `surface_roughness`  
- `hbd` (hydrogen bond donors)  
- `hba` (hydrogen bond acceptors)  
- `elastic_modulus`  
- `antibiofilm` (target score)

The antibiofilm score is treated as a regression problem.

---

## 🏗 Project Structure
D:\polymer
│
├── data
│ └── antibiofilm_polymers.csv
│
├── models
│ ├── scaler.pkl
│ ├── poly.pkl
│ ├── ridge.pkl
│ ├── generator.pth
│ └── discriminator.pth
│
├── results
│ ├── model_performance.txt
│ ├── all_generated_polymers.csv
│ └── top_generated_polymers.csv
│
└── plots
├── score_distribution.png
├── gan_loss.png
├── shap_bar.png
└── feature_importance.png


---

## 🔬 Methodology

### 1️⃣ Data Preprocessing

- Feature selection  
- Standard scaling  
- Polynomial feature expansion (degree=2)  

This allows capturing nonlinear interactions between polymer properties.

---

### 2️⃣ Predictive Model – Ridge Regression

- RidgeCV used to find optimal regularization parameter (alpha)  
- 5-fold cross-validation  
- Performance metrics:
  - R² score  
  - Mean Squared Error (MSE)  

Ridge regression prevents overfitting while maintaining interpretability.

---

### 3️⃣ Generative Model – Vanilla GAN

A Vanilla GAN is trained on the scaled polymer features.

**Generator Architecture:**

- Linear → BatchNorm → LeakyReLU  
- Linear → BatchNorm → LeakyReLU  
- Linear → Output (6 features)  

**Discriminator Architecture:**

- Linear → LeakyReLU  
- Linear → LeakyReLU  
- Linear → Sigmoid  

**Training Objective:**

- Generator tries to fool the discriminator  
- Discriminator learns to distinguish real vs synthetic polymers  

---

### 4️⃣ Synthetic Polymer Generation

After GAN training:

- 3000 synthetic polymers are generated  
- Synthetic features are:
  - Converted back to real units  
  - Transformed using polynomial expansion  
  - Evaluated using trained Ridge model  
- Polymers are ranked by predicted antibiofilm score  

Top 10 candidates are saved separately.

---

### 5️⃣ Explainability

SHAP (SHapley Additive exPlanations) is used to:

- Identify most influential features  
- Understand how features contribute to predictions  

This adds interpretability to the regression model.

---

## 📈 Outputs

The pipeline produces:

- Model performance metrics  
- Generated polymer dataset  
- Ranked top candidates  
- GAN loss curves  
- Feature importance plots  
- SHAP explanation plots  

All artifacts are automatically saved.

---
Author
Jeffrin Merino J
