# AI & Python Study Guide (2026)

A practical, copy-paste roadmap bridging **Python fundamentals** with **Machine Learning, Deep Learning, and AI-assisted coding**—built for students, freshers, and professionals transitioning into AI roles.

---

## 1. Core Python Skills You Actually Need for AI
Before touching ML frameworks, make sure you are comfortable with:
* **Data structures:** Lists, dictionaries, tuples, sets, and list comprehensions.
* **Functions & modules:** Writing reusable functions, imports, and virtual environments (`python -m venv .venv`).
* **File & API handling:** Reading CSV/JSON files (`pathlib`, `json`) and calling REST APIs (`requests`).
* **OOP basics:** Understanding classes and methods (`model.fit()`, `model.predict()`).

---

## 2. The Modern Python AI Stack

| Layer | Essential Libraries | What They Do |
| :--- | :--- | :--- |
| **Numerical Computing** | `NumPy` | Fast multi-dimensional arrays & matrix math |
| **Data Wrangling** | `pandas` *(or `Polars` for large datasets)* | Cleaning, filtering, and analyzing tabular data |
| **Visualization** | `Matplotlib`, `Plotly` | Static and interactive charts to inspect data |
| **Classical ML** | `scikit-learn`, `XGBoost` | Regression, classification, clustering & pipelines |
| **Deep Learning** | `PyTorch` | Neural networks, training loops, and GPU acceleration |
| **LLMs & Agents** | `Hugging Face Transformers`, `LangChain`, `LlamaIndex` | Pretrained models, RAG, and AI agent workflows |
| **Quick Apps** | `Streamlit`, `Pydantic` | Turning Python scripts into web demos & validating data |

---

## 3. Minimal End-to-End Examples

### A. Data Loading & Vectorized Filtering (`pandas` + `NumPy`)
Avoid slow `for` loops over rows—vectorized operations run in C/Rust under the hood and are dramatically faster:

```python
import numpy as np
import pandas as pd

# Create sample dataset
df = pd.DataFrame({
    "student": ["Asha", "Rohan", "Meera", "Kabir"],
    "score": [88, 62, 95, 74],
    "hours": [10, 4, 14, 7],
})

# Handle missing values & filter cleanly
df["score"] = df["score"].fillna(0)
top_students = df.query("score >= 80")

print(f"Average score: {np.mean(df['score']):.2f}")
print(top_students)
```

### B. Classical ML Workflow (`scikit-learn`)
Always split your data into **train** and **test** sets before fitting to prevent data leakage:

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score

X = df[["score", "hours"]]
y = [1, 0, 1, 1]  # 1 = Pass with distinction target, 0 = Review needed

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=42)

model = LogisticRegression()
model.fit(X_train, y_train)
preds = model.predict(X_test)

print(f"Accuracy: {accuracy_score(y_test, preds):.2f}")
```

---

## 4. Prompting AI Assistants for Reliable Python Code
Whether you use ChatGPT, Gemini, Claude, or Copilot, specific prompts produce runnable code on the first try:

| Weak Prompt | Strong Prompt |
| :--- | :--- |
| *"Clean this dataset."* | *"Using `pandas`, fill missing values in the `revenue` column of `sales_df` with `0` and return the updated DataFrame."* |
| *"Write code to calculate average."* | *"Write complete, runnable Python code (including imports) using `numpy` to compute the mean and standard deviation of a list called `values`."* |
| *"Filter the rows."* | *"Filter `sales_df` to keep rows where `revenue >= 1000` using `df.query()` (avoid `.loc`)."* |

**Rule of thumb:** Always state **(1) the task**, **(2) the library**, **(3) inputs & outputs**, and **(4) any constraints**.

---

## 5. 4-Week Starter Roadmap
1. **Week 1 (Python + Data):** Lists/dicts, `pathlib`, `NumPy` arrays, and `pandas` DataFrames (CSV loading, filtering, `groupby`).
2. **Week 2 (Classical ML):** Train/test split, scaling, `scikit-learn` Pipelines, and evaluation metrics (Accuracy, Precision/Recall, RMSE).
3. **Week 3 (Deep Learning / Pretrained AI):** Run a pretrained model using `Hugging Face Transformers` or build a simple neural network in `PyTorch`.
4. **Week 4 (Mini Project):** Wrap one model or API call inside a simple **Streamlit** web app and push it to GitHub with a clear `README.md`.

---

> Explore more free guides, certifications, and resume templates at [StudentsTips](https://github.com/studentstips/StudentsTips) | [studentstips.com](https://studentstips.com)
