![Statin outreach healthcare analytics banner](<Statin outreach healthcare analytics banner.png>)

**The Guardians of the Statinverse:** [Teammate 1], [Teammate 2], [Teammate 3], [Teammate 4]

# Predicting Statin Discontinuation Risk

An early-warning system that predicts which statin users are at risk of stopping their medication, explains what drives each patient's risk, and drafts a suggested next action for a pharmacist or care manager to review.

> ⚠️ **Prototype** for the University of Michigan Master of Applied Data Science capstone (SIADS 699).
> Not for clinical or coverage decisions.

---

## How It Works

1. **Predict:** a model scores each patient's risk of stopping statins.
2. **Explain:** SHAP shows the main drivers of that risk (for example, high out-of-pocket cost).
3. **Retrieve:** a RAG pipeline finds relevant guidance from public clinical documents.
4. **Draft:** an agent suggests a next action, with citations.
5. **Review:** a person approves, edits, or rejects it in the Streamlit app.

---

## Directory Structure

```
├── README.md
├── requirements.txt
├── .gitignore
├── .claude/      ← Claude Code subagents
├── agent/        ← RAG and next-action agent code
├── app/          ← Streamlit app
├── data/         ← not pushed to GitHub (blocked in .gitignore)
├── docs/         ← project documentation
├── models/       ← saved trained models
├── notebooks/    ← Jupyter notebooks, numbered in run order
├── report/       ← final report
├── results/      ← metrics, SHAP outputs, charts
└── src/          ← Python scripts (MEPS download and cohort build)
```


---

## Notebooks

Shared notebooks run first. **Phase 1** (`p1_`) is the earlier prediction approach; **Phase 2** (`p2_`) is the inference approach used in the final app.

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
| [RAG corpus sources](docs/corpus_sources.md) | Guidance documents used by the RAG pipeline |
| [System architecture](docs/architecture.md) | How the model, RAG, agent, and app connect |
| [Agent setup](docs/agent_setup.md) | How to run the Claude Code subagents |
| [Use of AI tools](docs/ai_use.md) | How the team used AI tools |

---

## Data

We use public **MEPS (Medical Expenditure Panel Survey)** data from the Agency for Healthcare Research and Quality (AHRQ): Panel 27 (2022–2023).

- The data is **not stored in this repo**.
- The file list and download links are in [MEPS data sources](docs/meps_sources.md).
- The download script saves files to `data/raw/` on your computer. These files are never edited.

### Patient IDs

The app and the RAG use a project patient ID (`P0001`–`P1339`) instead of the MEPS person ID (`DUPERSID`). The map between the two is created privately and is not shared or committed (`private/` is git-ignored), to protect MEPS participant privacy. `notebooks/08_project_integration.ipynb` uses the map to convert the patient-level files before the RAG and the app read them.

---

## Requirements

- Python 3.10+ *(TODO: confirm version with team)*
- Packages listed in `requirements.txt`, including pandas, scikit-learn, add model(s), SHAP, LangGraph, and Streamlit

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
3. **Run the notebooks in order**, starting with `notebooks/01_run_pipeline.ipynb`. Notebook 1 runs the MEPS download, person-round linkage, and cohort/label scripts, then displays their summary outputs.

---

## Run the demo app

Once the mock handoff files are available in `data/demo/`, start the prototype with:

```
streamlit run app/streamlit_app.py
```

The app uses only those demo files; do not put MEPS-derived row-level data in `data/demo/` or commit it.

---

## Results

Coming soon.

---

## Use of AI Tools

See [Use of AI tools](docs/ai_use.md).

## License

TODO: to be decided by the team.
