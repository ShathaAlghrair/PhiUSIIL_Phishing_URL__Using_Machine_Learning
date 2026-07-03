# 🎣 Phishing Website Detection Using SVM

**Team Machine Minds**
- Ahmad Arafat
- Shatha Al-ghrair

---

## 📖 Overview

This project leverages a **Support Vector Machine (SVM)** with a linear kernel to detect phishing websites. Trained on the **PhiUSIIL Phishing URL Dataset** (235,795 labeled records), the model achieves **99.98% accuracy** after cleaning, feature selection (top 15 features via Pearson correlation), and hyperparameter tuning (`C=1`). The resulting lightweight model is highly interpretable and suitable for real-time cybersecurity applications like browser extensions and email filters.

---

## 📊 Dataset

We used the **PhiUSIIL Phishing URL Dataset**, available on the UCI Machine Learning Repository.

🔗 **Download Link:**
[https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset)

- **Samples:** 235,795 (reduced to 234,987 after removing duplicates)
- **Features:** 54 numerical attributes (15 selected for modeling)
- **Labels:** Binary (`0`: Legitimate, `1`: Phishing)

---

## 📁 Project Structure

```
PhiUSIIL_Phishing_URL__Using_Machine_Learning/
├── Machine_Learning_Project.ipynb   # Main notebook (preprocessing, training, evaluation)
├── AHMAD&SHATHA.pdf                 # Full project report
├── confusion_matrix.png             # Confusion matrix visualization
├── feature_importance.png           # Top 10 important features (SVM weights)
├── fold_accuracy.png                # Accuracy per fold (10-fold CV)
├── anaconda_projects/db             # Anaconda project metadata (auto-generated)
├── .gitignore
├── LICENSE
└── README.md
```

> **Note:** The dataset CSV file (`PhiUSIIL_Phishing_URL_Dataset.csv`) is **not included** in this repository due to its large size. Please download it separately from the link above and place it in the root folder before running the notebook.

---

## ⚙️ Methodology

1. **Preprocessing:**
   - Dropped non-informative columns: `URL`, `Domain`, `Title`, `FILENAME`.
   - Removed 808 duplicate entries.
2. **Feature Engineering:**
   - Used **Pearson correlation** to select the top 15 features most correlated with the target label (e.g., `IsHTTPS`, `URLSimilarityIndex`, `DomainTitleMatchScore`).
3. **Modeling:**
   - Applied a **Linear SVM** classifier.
   - Optimized the regularization parameter `C` using `RandomizedSearchCV` (best value: `C=1`).
4. **Evaluation:**
   - Validated using **10-fold cross-validation** to ensure generalization and avoid overfitting.

---

## 📈 Results

The model demonstrated outstanding performance across all metrics:

| Metric        | Score   |
| :------------ | :------ |
| **Accuracy**  | 99.98%  |
| **Precision** | ~99.98% |
| **Recall**    | ~99.98% |
| **F1-Score**  | ~99.98% |

**Confusion Matrix Highlights:**
- ✅ 134,844 phishing URLs correctly identified
- ✅ 100,123 legitimate URLs correctly identified
- ⚠️ Only 20 misclassifications total (14 false positives, 6 false negatives)

**Top 5 Most Important Features:**
1. `IsHTTPS` – SSL certificate presence
2. `HasTitle` – presence of a page title tag
3. `HasSocialNet` – presence of social network links
4. `HasFavicon` – presence of a favicon
5. `HasCopyrightInfo` – presence of a copyright statement

---

## 🚀 How to Run

### Requirements
- Python 3.8+
- Required libraries: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `ipython`

### Steps
1. **Download the dataset** from the UCI link above and save it as `PhiUSIIL_Phishing_URL_Dataset.csv` in the project root.
2. **Install dependencies** (recommended in a virtual environment):
   ```bash
   pip install pandas numpy scikit-learn matplotlib ipython
   ```
3. **Run the notebook:**
   ```bash
   jupyter notebook Machine_Learning_Project.ipynb
   ```
   Run all cells in order — the notebook will preprocess the data, train the SVM model, and generate the evaluation plots (`confusion_matrix.png`, `feature_importance.png`, `fold_accuracy.png`).

---

## 🔮 Future Work

- Test the model on real-time, dynamic phishing data rather than a static dataset.
- Explore ensembling or deep learning approaches for comparison.
- Package the model as a lightweight browser extension or email filter plugin.

---

## 📚 References

- Abdelhamid, N., Ayesh, A., & Thabtah, F. (2014). *Phishing detection based on hybrid features using association rules.* Expert Systems with Applications, 41(13), 5948–5959.
- Mohammad, R., Thabtah, F., & McCluskey, T. (2015). *An intelligent phishing detection system based on association rule mining.* Decision Support Systems, 88, 13–25.
- Zhang, X., Chen, B., & Yu, L. (2020). *A phishing detection model based on URL and HTML using deep learning.* IEEE Access, 8, 45108–45117.
