# 🏆 Kaggle Playground Series S5E8 — Classification Challenge

## 📌 Overview

This repository contains my solution for the **Kaggle Playground Series - Season 5, Episode 8** competition.
The task is a **binary classification problem**, where the goal is to predict the target variable based on given features.

I explored multiple models including **Random Forest** and **XGBoost**, tuned hyperparameters, and submitted predictions to Kaggle.
The XGBoost model achieved **0.81 public leaderboard accuracy**.

---

## 📂 Repository Structure

```
kaggle-playground-s5e8/
│
├── data/                     # (Not uploaded to GitHub, add .gitignore for large files)
│
├── notebooks/
│   ├── EDA.ipynb
│   ├── preprocessing.ipynb
│
├── requirements.txt          # list of dependencies
├── README.md                 # project documentation
├── .gitignore                # ignore large files like datasets
```

---

## 🚀 Approach

### 1️⃣ Data Preprocessing

* Handled missing values
* Encoded categorical variables
* Normalized numerical features where required

### 2️⃣ Models Tried

* **Gradient Boosting** — Public Score: `0.68`
* **XGBoost** — Public Score: `0.81` ✅ *(Best so far)*

### 3️⃣ XGBoost Parameters

```python
model = XGBClassifier(
    n_estimators=300,
    learning_rate=0.05,
    max_depth=6,
    subsample=0.8,
    colsample_bytree=0.8,
    random_state=42,
    eval_metric='logloss',
    use_label_encoder=False
)
```

---

## 📊 Results

| Model             | Public Score |
| ----------------- | ------------ |
| Gradient Boosting | 0.68         |
| XGBoost           | 0.81 ✅      |

---

## 📦 Installation & Usage

```bash
# Clone the repo
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Install dependencies
pip install -r requirements.txt

# Run preprocessing and training
python src/train_xgboost.py
```

---

## 🏁 Submission

The **submission file** is generated as `submission.csv` in the directory and can be directly uploaded to Kaggle.

---

## 📌 Future Improvements

* Try **LightGBM** and **CatBoost** models
* Apply **stacking/blending** for higher accuracy
* More extensive **hyperparameter tuning**
* Feature selection and engineering

---

## 📜 License

This project is open-source and available under the [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).

