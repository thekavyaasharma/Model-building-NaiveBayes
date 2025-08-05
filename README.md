
# Naive Bayes Model Building

This repository contains a complete implementation of **Naive Bayes classifiers** using Python and scikit-learn, focusing on text classification tasks such as spam detection or topic labeling.

---

### Project Overview

This project demonstrates:

- Theoretical background of **Naive Bayes classifiers**
- Implementation of both:
  - **Multinomial Naive Bayes** – for text data using word frequency
  - **Bernoulli Naive Bayes** – for binary text presence
- Use of **CountVectorizer** for feature extraction from raw text
- Label encoding, data splitting, model training, and prediction
- Output of class probabilities using `.predict_proba()`

---

### Files in This Repository

| File | Description |
|------|-------------|
| `NaiveBayes-model-building.ipynb` | Jupyter Notebook containing all code, explanations, and model implementation |
| `README.md` | This documentation file |

---

### Technologies Used

- **Python**
- **Pandas** – Data manipulation
- **scikit-learn** – ML model and preprocessing
- **NumPy** – Numerical computations
- **Jupyter Notebook**

---

### Key Concepts Covered

- Bayes' Theorem and independence assumptions
- Difference between **Multinomial** and **Bernoulli** Naive Bayes
- Text vectorization using `CountVectorizer`
- Training and testing using `train_test_split`
- Evaluating predictions with `.predict()` and `.predict_proba()`

---

### Getting Started

#### 1. Clone the repo

```bash
git clone https://github.com/yourusername/naive-bayes-model.git
cd naive-bayes-model
```

#### 2. Install dependencies

```bash
pip install -r requirements.txt
```

Or manually install:

```bash
pip install pandas numpy scikit-learn jupyter
```

#### 3. Run the notebook

```bash
jupyter notebook NaiveBayes-model-building.ipynb
```

---

### 📊 Example Outputs

- **X_train** and **y_train** splits
- Vocabulary extracted from text using `CountVectorizer`
- Model predictions and class probabilities
- DataFrame of transformed features

---

### 🏁 Future Enhancements

- Add performance metrics (accuracy, confusion matrix, etc.)
- Include support for TF-IDF vectorization
- Expand to real-world datasets like movie reviews or emails

---

### Contact

For questions or collaboration: **Kavya Sharma (mailto: kavyash1804@gmail.com)**
