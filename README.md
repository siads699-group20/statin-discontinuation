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
│   └── rag/        ← Phase 1 RAG files: corpus inventory, test queries, golden dataset, judge results
├── images/         ← figures used in docs
├── poster/         ← interactive HTML poster (coming soon)
├── models/         ← saved Phase 1 models
├── notebooks/      ← Jupyter notebooks, numbered in run order
├── report/         ← final report
├── results/        ← metrics and charts
│   ├── inference/  ← Phase 2 inference outputs
│   └── health_equity/ ← Phase 2 health equity outputs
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
| p1_05_rag | Phase 1: RAG pipeline, retrieval evaluation, and LLM judge |
| p2_03_inference_model | Phase 2: survey-weighted logistic regression; writes `results/inference/` |
| p2_04_health_equity_analysis | Phase 2: survey-weighted discontinuation rates by race/ethnicity, sex, age and insurance, adjusted race odds ratios from the final weighted model, and a literature comparison; writes `results/health_equity/` |

## Data

We use public **MEPS (Medical Expenditure Panel Survey)** data from the Agency for Healthcare Research and Quality (AHRQ): Panel 27 (2022–2023).

- The data is **not stored in this repo**.
- The download script saves files to `data/raw/` on your computer. These files are never edited.
- To protect MEPS participant privacy, we do not publish MEPS person IDs (`DUPERSID`) or any row-level MEPS data.

| File | What it holds | Year(s) |
|------|---------------|---------|
| [HC-252](https://meps.ahrq.gov/mepsweb/data_files/pufs/h252/h252dta.zip) | Longitudinal file, Panel 27 | 2022–2023 |
| [HC-239A](https://meps.ahrq.gov/mepsweb/data_files/pufs/h239a/h239adta.zip) | Prescribed medicines | 2022 |
| [HC-248A](https://meps.ahrq.gov/mepsweb/data_files/pufs/h248a/h248adta.zip) | Prescribed medicines | 2023 |
| [HC-241](https://meps.ahrq.gov/mepsweb/data_files/pufs/h241/h241dta.zip) | Medical conditions | 2022 |
| [HC-249](https://meps.ahrq.gov/mepsweb/data_files/pufs/h249/h249dta.zip) | Medical conditions | 2023 |

### Cohort and outcome

- **Who is included:** adults 18 or older, observed through all five interview rounds, with at least one statin purchase in rounds 1–2. People who died, were institutionalized, were on active military duty, or moved out of the country are excluded.
- **Potentially discontinued:** no statin purchases in rounds 3, 4, and 5.
- **Continued:** at least one statin purchase in rounds 3–5. Switching from one statin to another counts as continued.
- **Statins** are identified by MEPS therapeutic subclass code 173, or by a recognized generic or brand name.
- All explanatory variables come from rounds 1–2 only.

---

## Requirements

- Python 3.11 (3.12 also works). Python 3.13 or newer will not install.
- Packages listed in requirements.txt. The Phase 2 inference notebook uses pandas, NumPy, statsmodels, pyreadstat, and matplotlib.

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
   - `notebooks/p2_04_health_equity_analysis.ipynb` estimates weighted rates by group and compares them with the adjusted odds ratios and published findings. Run `p2_03` first: it needs `results/inference/inference_odds_ratios.csv`.

---

## Results

The Phase 2 outputs are in `results/inference/`:

| File | What it holds |
|------|---------------|
| `inference_odds_ratios.csv` | Adjusted odds ratios, 95% confidence intervals, and p-values for each factor |
| `inference_odds_ratios_unweighted.csv` | The same table from the unweighted model, for the robustness check |
| `subpopulation_drivers.csv` | The higher-discontinuation groups used to organize the outreach questions |
| `subgroup_summary.csv` | Weighted % discontinued by subgroup, with odds ratios where available |
| `question_bank.csv` | 15 outreach questions (5 per driver), each with a cited source and an escalation note |
| `significant_odds_ratios.png`, `weighted_vs_unweighted_odds_ratios.png` | Charts of the significant adjusted odds ratios, and of weighted vs unweighted odds ratios |

The health equity outputs are in `results/health_equity/`:

| File | What it holds |
|------|---------------|
| `weighted_subgroup_rates.csv` | Survey-weighted % discontinued with 95% CIs by race/ethnicity, sex, age and insurance, with small groups flagged |
| `adjusted_race_odds_ratios.csv` | Race odds ratios vs Non-Hispanic White from the final weighted model, with event counts |
| `literature_comparison.csv` | Direction of our adjusted associations compared with published findings |
| `*_rates.png`, `adjusted_race_forest.png`, `race_disparities_two_panel.png` | Charts of the rates and odds ratios above (`mental_health_and_race_rates.png` also uses the mental health rates from `results/inference/`) |
| `findings_to_questions.png` | Presentation chart: how each finding leads to outreach questions |

A full write-up will be in the final report.

### Report figures

| Figure | What it shows | Notebook | File |
|--------|---------------|----------|------|
| 1 | Weighted rates by mental health and race | p2_04 | `results/health_equity/mental_health_and_race_rates.png` |
| 2 | Significant adjusted odds ratios | p2_03 | `results/inference/significant_odds_ratios.png` |
| 3 | Rates by race and ethnicity | p2_04 | `results/health_equity/race_and_ethnicity_rates.png` |
| 4 | Rates by age and insurance | p2_04 | `results/health_equity/age_rates.png`, `results/health_equity/insurance_rates.png` |
| 5 | Adjusted race odds ratios | p2_04 | `results/health_equity/adjusted_race_forest.png` |
| 6 | Weighted vs unweighted odds ratios | p2_03 | `results/inference/weighted_vs_unweighted_odds_ratios.png` |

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

**Development helpers:** the team used Claude and Claude Code for explaining concepts, brainstorming, and cleaning or optimizing code.

**AI inside the project:** only the Phase 1 RAG notebook (`p1_05_rag`) used AI models. Phase 2 uses no AI in its outputs; the outreach question bank is hand-picked.

| Component | Tool | Purpose |
|-----------|------|---------|
| Embeddings | BAAI/bge-small-en-v1.5 (Hugging Face, runs locally) | Turns guidance passages into vectors for search |
| Vector store | Chroma | Stores the passages and finds the closest matches |
| Generator | gpt-oss-120b on Groq | Picks and words the outreach questions from the retrieved passages |
| Judge | Gemini 3.5 Flash-Lite (Google AI Studio) | Grades retrieved passages for relevance and support |

## Submission Checklist

- [x] **requirements.txt:** installs on Python 3.11 or 3.12; NumPy is pinned below 2 because pandas 2.1.4 needs it.
- [x] **Relative paths:** notebooks find the repo root themselves; no saved output prints an absolute path.
- [x] **Keys:** no API keys or credentials in the repo. The Phase 1 RAG notebook reads keys from environment variables.
- [x] **Unused code:** unused notebooks and scripts removed; the Phase 2 notebooks import only what they use.
- [x] **Data access:** MEPS public use files from AHRQ, downloaded by the scripts in `src/` and not stored in the repo (see Data).
- [ ] **No person IDs:** saved outputs in `02_eda` and `p1_03_modeling` still show `DUPERSID` values.
- [x] **Attributions:** data from AHRQ MEPS; literature references in `p2_04_health_equity_analysis`; a cited source for every outreach question in `question_bank.csv`; AI tools listed above.

---

## License

The code in this repository is released under the [MIT License](LICENSE).

The raw MEPS files are not included in this repository. Some saved notebook outputs and model files contain de-identified, MEPS-derived person-level data; MEPS public use files are available from AHRQ at https://meps.ahrq.gov.
