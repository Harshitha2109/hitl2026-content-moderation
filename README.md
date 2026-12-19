# HITL 2026: Human-Assisted Content Moderation

Semester project for **Human-in-the-Loop Machine Learning (WiSe 26/27, HSBI)**.

Online platforms get more comments than moderators can check by hand. In this project we look at how people and a model can work together to find toxic comments, using the [Civil Comments](https://huggingface.co/datasets/google/civil_comments) dataset (binary label: `toxicity >= 0.5`).

## Team
- Harshitha Kuppala
- Harish Shanmugam

## Deliverables

| Deliverable | Main notebook | Content |
|---|---|---|
| Baseline | [`baseline/baseline.ipynb`](baseline/baseline.ipynb) | TF-IDF + Logistic Regression baseline, error analysis |
| **1: Active Learning** | [`active_learning/active_learning_experiments.ipynb`](active_learning/active_learning_experiments.ipynb) | Random vs. uncertainty vs. diversity vs. representative sampling, 5 repetitions, learning curves, discussion |
| **2: Human Annotation** | [`annotation/annotation_quality.ipynb`](annotation/annotation_quality.ipynb) | Annotation task in Label Studio, guidelines, 30 comments labeled by both of us, agreement, quality checks, aggregation |

## Deliverable 2: Human Annotation and Quality Evaluation

| Material | Link |
|---|---|
| Annotation specification and guidelines | [`annotation/guidelines.md`](annotation/guidelines.md) |
| Label Studio configuration | [`annotation/labelstudio_config.xml`](annotation/labelstudio_config.xml) |
| Sample selection notebook | [`annotation/prepare_sample.ipynb`](annotation/prepare_sample.ipynb) |
| Comments we annotated | [`annotation/data/sample.csv`](annotation/data/sample.csv), pilot: [`annotation/data/pilot.csv`](annotation/data/pilot.csv) |
| Exported annotations | [`annotation/exports/`](annotation/exports/) (`annotator_A.json` = Harshitha, `annotator_B.json` = Harish) |
| Adjudication of disagreements | [`annotation/data/adjudication.csv`](annotation/data/adjudication.csv) |
| Final labels | [`annotation/exports/final_labels.csv`](annotation/exports/final_labels.csv) |
| Quality evaluation notebook | [`annotation/annotation_quality.ipynb`](annotation/annotation_quality.ipynb) |

**Reproducing the annotation setup**
1. Run `annotation/prepare_sample.ipynb` (for example in Colab) to create `sample.csv` and `pilot.csv`.
2. Install and start Label Studio:
   ```bash
   pip install label-studio
   label-studio start
   ```
3. In Label Studio (http://localhost:8080): create a project, paste `labelstudio_config.xml` under *Settings > Labeling Interface > Code*, and import `sample.csv` (choose "treat CSV as list of tasks").
4. Label all comments, then export with *Export > JSON*.
5. Put the exports in `annotation/exports/` and run `annotation/annotation_quality.ipynb`.

Label Studio ran locally on our laptops, so there is no public project URL; the configuration and all exports are in this repository.

## Repository structure
```
├── README.md
├── requirements.txt
├── baseline/
│   └── baseline.ipynb
├── active_learning/
│   └── active_learning_experiments.ipynb
└── annotation/
    ├── guidelines.md
    ├── labelstudio_config.xml
    ├── prepare_sample.ipynb
    ├── annotation_quality.ipynb
    ├── data/       <- sample, pilot, reference scores, adjudication
    └── exports/    <- Label Studio exports and final labels
```

## Installation
```bash
git clone https://github.com/Harshitha2109/hitl2026-content-moderation.git
cd hitl2026-content-moderation
pip install -r requirements.txt
```

## Data
No data is stored in this repository except the small annotation sample. The notebooks download Civil Comments automatically from the Hugging Face Hub:
```python
from datasets import load_dataset
ds = load_dataset("google/civil_comments")
```
We sample 25,000 training comments (the unlabeled pool) and 5,000 test comments with `seed=42`.

## Running the notebooks
- **Google Colab:** open a notebook in Colab (File > Open notebook > GitHub), then Runtime > Run all. A CPU runtime is enough.
- **Locally:** `jupyter notebook`, then open the notebook.

The active learning experiment (5 strategies, 5 seeds, 20 rounds each) took about 3 minutes in Colab, plus a few minutes to download the dataset. Results are saved to `active_learning/results/al_results.csv`; set `RUN_EXPERIMENTS = False` to reload them without rerunning.
