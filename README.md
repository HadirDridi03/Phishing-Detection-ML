# Phishing Website Detection with Machine Learning

Academic project on **containing a phishing campaign**. It has two parts:

1. **AI search** – plan the fastest way to protect a workstation after a phishing alert (BFS, DFS, A\*, uniform cost, local search).
2. **Machine Learning** – classify websites as **phishing** or **legitimate** with the UCI Phishing Websites dataset, comparing a baseline, a logistic regression and a neural network (MLP).

> Figure labels and the notebook are written in French.

---

## 📊 Dataset

- **UCI Phishing Websites** – 11,055 websites described by **30 features** (IP address in URL, URL length, shortening service, SSL certificate state, domain age, pop-up windows, web traffic…).
- Target: **phishing (44.3 %)** or **legitimate (55.7 %)**.
- No missing values, but important data quality issues:
  - 5,206 exact duplicate rows,
  - **64 contradictory profiles** (same features, different labels, 357 rows) → removed.

Source: [UCI Machine Learning Repository – Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing+websites)
> The dataset is not included in this repository. Download `Training Dataset.arff` from the UCI link above and place it in a folder named `data/`.

## ⚙️ Method

| Step | Function | What it does |
|---|---|---|
| 1 | `charger()` | Loads the ARFF file and checks data quality |
| 2 | `preparer()` | Cleans the data and builds train / validation / test sets |
| 3 | `resoudre()` | Search algorithms (BFS, DFS, A\*, uniform cost) |
| 4 | `evaluer()` | Evaluates and compares the models |

**Avoiding data leakage**
- Identical rows always go to the **same split** (`GroupShuffleSplit`), so a row never appears in both training and test.
- Split: **70 % train (7,562) / 15 % validation (1,586) / 15 % test (1,550)**, random seed 42.
- The scaler is fitted on the training set only.
- The decision **threshold is chosen on the validation set**; the test set is used only once, for the final score.

**Cost-aware evaluation.** A missed attack (false negative, FN) is worse than a false alarm (FP), so the threshold minimizes `J = 2×FN + FP`.

**Models**
- **Baseline**: always predicts the majority class
- **Logistic regression** (scikit-learn, with standardization)
- **MLP** (PyTorch): 1 hidden layer of 16 neurons (ReLU), Adam optimizer, early stopping on validation loss

## ✅ Results (test set)

| Model | Accuracy | Precision | Recall | F1 | Missed attacks (FN) | False alarms (FP) | Cost J | Training time |
|---|---|---|---|---|---|---|---|---|
| Baseline (majority) | 0.542 | 0.000 | 0.000 | 0.000 | 710 | 0 | 1420 | 0.001 s |
| Logistic regression | 0.904 | 0.848 | 0.962 | 0.902 | 27 | 122 | 176 | 0.03 s |
| **MLP (PyTorch)** | **0.933** | **0.893** | **0.970** | **0.930** | **21** | **83** | **125** | 17 s |

The MLP is the best model: it misses fewer attacks and raises fewer false alarms than logistic regression, for a longer (but still small) training time. Both models are far above the baseline.

![MLP loss](images/mlp_training_loss.png)

### Error analysis (data mining)

For the best model, the most frequent feature pairs in the errors were compared with correctly classified sites of the same class (lift):
- **Missed phishing sites** often show a *valid* SSL state (`SSLfinal_State = 1`), like legitimate sites.
- **False alarms** often show an invalid SSL state (`SSLfinal_State = -1`) combined with other suspicious-looking features.

This analysis is descriptive: an over-represented combination is not a proven cause.

### Correlation map

Pearson correlation between the 30 features (training set), shown with the file order, a random order and a hierarchical-clustering order. The order changes what the eye sees (blocks of correlated features appear), not the coefficients.

![Correlation map](images/correlation_map.png)

The most correlated pairs are `Favicon` / `popUpWidnow` (r = 0.94) and `Shortining_Service` / `double_slash_redirecting` (r = 0.83).

## 🧠 AI Search Part

After an alert (state **D**), the supervisor must reach **T** (protection verified and evidence recorded). Edge labels are simulated minutes.

```mermaid
flowchart LR
    D((D)) -- 2 --> A((A))
    D -- 5 --> B((B))
    A -- 2 --> C((C))
    A -- 5 --> E((E))
    B -- 1 --> E
    B -- 9 --> T((T))
    C -- 1 --> F((F))
    C -- 8 --> T
    E -- 1 --> F
    F -- 2 --> T
```

| Method | Plan | Cost | Nodes expanded | Optimal |
|---|---|---|---|---|
| BFS | D → B → T | 14 min | 5 | no |
| DFS | D → A → C → T | 12 min | 4 | no |
| **A\*** | D → A → C → F → T | **7 min** | 4 | yes |
| Uniform cost | D → A → C → F → T | 7 min | 6 | yes |

- The heuristic is **admissible and consistent** on the original graph, so A\* finds the optimal plan with fewer expansions than uniform cost.
- **Variant**: if `B → T` is automated (9 → 1 min), the optimal plan becomes D → B → T (6 min), but the same heuristic is no longer admissible and A\* returns the 7-minute plan. The heuristic must be recomputed when costs change.
- **Local search** on the alert threshold: the best threshold changes when a missed attack costs 4× a false alarm instead of 2× (80 % → 40 %).

The report also covers intelligent agent types (simple reflex, model-based, utility-based).

## 🛠️ Tech Stack

Python · pandas · NumPy · SciPy · scikit-learn · PyTorch · Matplotlib · Jupyter

## ▶️ How to Run

```bash
git clone https://github.com/HadirDridi03/phishing-detection-ml.git
cd phishing-detection-ml
pip install -r requirements.txt
jupyter notebook Projet_PIA_phishing.ipynb
```

Tested with **Python 3.13**. Library versions are pinned in `requirements.txt` (`torch` is left unpinned because the right build depends on your machine).

Before running the notebook, download the dataset (see above) and place it at `data/Training Dataset.arff`. The notebook uses only relative paths and writes its outputs (splits, evaluation table, library versions) to `sorties/`. The random seed is fixed to 42, so results can be reproduced.

## 📁 Repository Structure

```
phishing-detection-ml/
├── Projet_PIA_phishing.ipynb        # Notebook: search + Machine Learning
├── compte_rendu_hameconnage.pdf     # Project report
├── data/
│   └── Training Dataset.arff        # UCI dataset
├── images/                          # Figures used in this README
├── requirements.txt
└── README.md
```

## 👩‍💻 Team

Hadir Dridi · Nour Boujneh
