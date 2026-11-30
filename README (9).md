![Statin outreach healthcare analytics banner](<Statin outreach healthcare analytics banner.png>)

**University of Michigan. Master of Applied Data Science. SIADS 699 Capstone**<br>
**The Guardians of the Statinverse:** Maria Febus, Christopher Halvonik, Joseph Ferry, Zhiwei Huang


A population-level study of which factors are associated with stopping statins in U.S. adults, and how those findings can shape the questions health plans ask in outreach to higher-risk groups.

---

## Research Question

*Which factors are associated with statin discontinuation in MEPS survey data, and how can they inform the questions health plans ask in outreach to high-risk groups?*

---

## How It Works

1. **Build the cohort:** adults in MEPS Panel 27 who use statins, labeled as continued or discontinued.
2. **Estimate:** a survey-weighted logistic regression finds the factors associated with discontinuation. It uses the MEPS survey weights, so results represent U.S. adults who use statins.
3. **Find subpopulations:** the results point to groups with higher discontinuation (for example, adults rating their mental health good, fair, or poor).
4. **Suggest outreach questions:** each group links to a hand-picked bank of outreach questions, with citations to public clinical guidance.

**Who to contact vs. what to ask:** health plans have medication utilization data, so those findings can help choose who to contact. Plans usually do not have self-rated mental health, so that finding shapes the questions asked during outreach, not who is contacted.

---

## Deliverables

- **Final report:** the full methods, findings, and limitations. It will be in `report/`.
- **Interactive poster:** an HTML poster used for the presentation. Its five tabs cover the summary, associations, subgroups, outreach questions, and methods and limitations. It presents the findings; it is not a working app. *(Coming soon: link and folder.)*

---

## Project Phases

- **Phase 1 (`p1_`)** was the first approach: predicting each patient's risk with machine learning, explaining it with SHAP, and retrieving guidance with RAG.
- **Phase 2 (`p2_`)** is the current approach: population-level inference. We moved to it after mentor feedback, because the cohort has only 107 discontinuation events.

Phase 1 work stays in the repo for transparency.

---

## Directory Structure

```
├── README.md
├── requirements.txt
├── .gitignore
├── chroma_index/   ← vector index from the Phase 1 RAG work
├── data/           ← MEPS data is not pushed to GitHub (blocked in .gitignore)
│   └── rag/        ← RAG corpus inventory, test queries, golden dataset
├── docs/           ← project documentation
├── images/         ← figures used in docs
├── poster/         ← interactive HTML poster (coming soon)
├── models/         ← saved Phase 1 models
├── notebooks/      ← Jupyter notebooks, numbered in run order
├── report/         ← final report
├── results/        ← metrics and charts
│   └── inference/  ← Phase 2 inference outputs
└── src/            ← Python scripts (MEPS download and cohort build)
```

---

## Notebooks

Shared notebooks run first.

| Notebook | What it does |
|----------|--------------|
| 01_run_pipeline | Builds the study cohort and analysis dataset (shared) |
| 02_eda | Explores the data (shared) |
| p1_03_modeling | Phase 1: trains and compares prediction models |
| p1_04_model_evaluation | Phase 1: checks performance, calibration, and fairness across subgroups |
| p1_04b_explainability_fairness | Phase 1: SHAP drivers and fairness checks |
| p2_03_inference_model | Phase 2: survey-weighted logistic regression; writes `results/inference/` |

## Documentation

| Document | What it covers |
|----------|----------------|
| [MEPS data sources](docs/meps_sources.md) | Files we use and their download links |
| [Data dictionary](docs/data_dictionary.md) | Variables we use and what they mean |
| [Data understanding](docs/data_understanding.md) | Plain-English guide to MEPS |
| [Data assessment](docs/data_assessment.md) | Findings from first exploring the data |
| [Cohort and label](docs/cohort_and_label.md) | Who is in the study and what "discontinued" means |
| [RAG corpus sources](docs/corpus_sources.md) | Guidance documents behind the outreach question citations |
| [System architecture](docs/architecture.md) | How the pieces connect |
| [Use of AI tools](docs/ai_use.md) | How the team used AI tools |

---

## Data

We use public **MEPS (Medical Expenditure Panel Survey)** data from the Agency for Healthcare Research and Quality (AHRQ): Panel 27 (2022–2023).

- The data is **not stored in this repo**.
- The file list and download links are in [MEPS data sources](docs/meps_sources.md).
- The download script saves files to `data/raw/` on your computer. These files are never edited.
- To protect MEPS participant privacy, we do not publish MEPS person IDs (`DUPERSID`) or any row-level MEPS data.

---

## Requirements

- Python 3.10+ *(TODO: confirm version with team)*
- Packages listed in `requirements.txt`. The Phase 2 inference notebook uses pandas, NumPy, statsmodels, pyreadstat, and matplotlib.

Check your Python version:

```
python --version
```

---

## Getting Started

1. **Clone the repo**
   ```
   git clone https://github.com/siads699-group20/statin-discontinuation.git
   cd statin-discontinuation
   ```
2. **Install packages**
   ```
   pip install -r requirements.txt
   ```
3. **Run the notebooks in order:**
   - `notebooks/01_run_pipeline.ipynb` runs the MEPS download, person-round linkage, and cohort/label scripts, then shows their summary outputs.
   - `notebooks/02_eda.ipynb` explores the cohort.
   - `notebooks/p2_03_inference_model.ipynb` fits the inference model and writes the results.

---

## Results

The Phase 2 outputs are in `results/inference/`:

| File | What it holds |
|------|---------------|
| `inference_odds_ratios.csv` | Adjusted odds ratios, 95% confidence intervals, and p-values for each factor |
| `subpopulation_drivers.csv` | The higher-discontinuation groups that outreach can target |
| `subgroup_summary.csv` | Weighted % discontinued by subgroup, with odds ratios where available |

A full write-up will be in the final report.

---

## Limitations

- The cohort is small: 107 discontinuation events among 1,339 statin users.
- MEPS shows prescription purchases, not whether people take their pills. "Discontinued" means the purchases stopped.
- Some subgroups are too small for reliable estimates. For example, the mental health "Poor" group (n=24) is shown with a small-sample warning, and outreach questions use the combined good/fair/poor group instead.
- Medication count and Rx purchases are related, so their effects should be read together.
- Results show association, not cause.

---

## Future Work

- Predict individual risk using health plan data, where many more members and discontinuation events are available.
- Bring back RAG to retrieve outreach guidance for each member's risk drivers.

---

## Use of AI Tools

See [Use of AI tools](docs/ai_use.md).

## License

TODO: to be decided by the team.
