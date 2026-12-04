# AMP Triage: AI-Assisted Antimicrobial Peptide Discovery

Mines a proteome for hidden antimicrobial peptides (AMPs), scores each candidate for
antimicrobial activity and hemolytic (toxicity) risk, checks novelty with a from-scratch
Smith-Waterman alignment, and shows a ranked dashboard.

Author: Abdur Rehman (23L-0694), FAST Lahore. Bioinformatics semester project.

## What it does

Some bacteria-killing peptides are hidden inside ordinary proteins. AMP Triage finds them.

1. **Scan.** A window of 8 to 50 residues slides along every protein. Each window gets 35
   descriptors (charge, hydrophobicity, hydrophobic moment, length and so on). The whole human
   proteome (20,414 reviewed proteins) is about 466 million windows.
2. **Score activity.** A gradient-boosted tree model (scikit-learn `HistGradientBoosting`)
   estimates how much each window looks like a known antimicrobial peptide.
3. **Merge.** Overlapping high-scoring windows are merged (non-maximum suppression, overlap
   limit 0.5) and the top 200 are kept.
4. **Check toxicity.** A random forest (500 trees) estimates hemolytic risk.
5. **Check novelty.** A from-scratch Smith-Waterman alignment with BLOSUM62 compares each
   candidate with 17,492 known antimicrobial peptides.
6. **Rank.** `activity^a x (1 - hemolysis)^s x novelty^n`. The weights are set in the dashboard.

## Results

All numbers are on a held-out test set where similar sequences are kept on one side of the split
(1,003 real antimicrobial peptides against 100,279 ordinary protein fragments).

| Model | Result |
|---|---|
| Activity | ROC AUC **0.934**, PR AUC **0.598** |
| Activity | Finds **41.9%** of real peptides at 1 false alarm per 1,000 fragments, **21.2%** at 1 per 10,000 |
| Hemolysis | ROC AUC 0.750 (95% interval 0.674 to 0.816), 208 test peptides |

The negatives are cut from UniProt proteins in the same way as the candidates, so the model
cannot cheat by learning "short means peptide". An earlier version did exactly that. Retraining
with scan-like negatives cut the short-peptide skew from 2.41x to 1.23x (at 1 per 1,000) and
from 3.98x to 1.11x (at 1 per 10,000), at the cost of recall on long peptides
(56% to 39%). The reasoning is in [docs/DECISIONS.md](docs/DECISIONS.md).

Demo run: 9 proteins, 2,250 residues, 85,914 windows scored in 13 seconds. The top candidate was
`B2LT64` residues 616 to 633 (`WYMKMMWAWLQAKRKPRK`), activity 0.95.

**These are computational predictions. Nothing here has been tested in a lab.** That is the
next step, and the output is a ranked shortlist for testing, not a claim that a peptide works.

## Data

Positives come from DBAASP, APD3 and DRAMP. Hemolysis labels come from HAPPENN. Negatives are
cut from UniProt proteins that are not annotated as antimicrobial. Where each file came from,
how it was cleaned and how the sources were combined: [docs/DATA_SOURCES.md](docs/DATA_SOURCES.md)
and [docs/DATASETS.md](docs/DATASETS.md).

## Setup (Windows, Python 3.12)

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
pytest
```

## Run the dashboard

The trained models and datasets are not in git (they are large and rebuilt by the scripts in
`scripts/`; see [docs/DATASETS.md](docs/DATASETS.md)). With them in place:

```powershell
# one-time: build the web dashboard (needs Node 20+)
cd frontend; npm install; npm run build; cd ..

# start everything: API + dashboard on http://localhost:8000
.\.venv\Scripts\python -m uvicorn amp_triage.api.main:app --port 8000
```

Open http://localhost:8000 for the dashboard and http://localhost:8000/docs for the API.
For development run the API as above and `npm run dev` in `frontend/` (http://localhost:5173,
which forwards `/api` to port 8000). Details: [docs/API.md](docs/API.md),
[docs/FRONTEND.md](docs/FRONTEND.md). Tests: `pytest` (Python) and `npm test` (in `frontend/`).

## Layout

| Path | What it holds |
|---|---|
| `src/amp_triage/data/` | Downloading and cleaning AMP, hemolysis and UniProt data |
| `src/amp_triage/features/` | Physicochemical descriptors (charge, hydrophobic moment, ...) |
| `src/amp_triage/alignment/` | Smith-Waterman and BLOSUM62, written from scratch |
| `src/amp_triage/candidates/` | Every window of a proteome with all 35 descriptors, computed in bulk |
| `src/amp_triage/models/` | Activity and hemolysis classifiers |
| `src/amp_triage/novelty/` | Novelty check against 17,492 known AMPs (Smith-Waterman) |
| `src/amp_triage/pipeline/` | Scan, merge overlapping windows, check hemolysis and novelty, rank |
| `src/amp_triage/api/` | FastAPI backend: runs, progress, re-ranking, CSV export |
| `frontend/` | React + TypeScript dashboard (Vite) |
| `data/` | `raw/`, `interim/`, `processed/`, `cache/`. Rebuilt by scripts, not committed |
| `models/saved/` | Trained models. Not committed |
| `notebooks/` | Exploration and Colab training notebooks |
| `docs/` | Plan, design decisions, data sources, API and frontend notes |
| `slides/` | Presentation (`amp-triage-v2.html`, open in a browser, arrow keys to move). Earlier versions kept alongside |
| `AMP-Triage-presentation-prep.docx` / `.pdf` | Plain-language prep notes for the presentation: what was built, method, results, what is next |
| `tests/` | pytest tests |

Plan: [docs/PLAN.md](docs/PLAN.md). Design decisions: [docs/DECISIONS.md](docs/DECISIONS.md).
