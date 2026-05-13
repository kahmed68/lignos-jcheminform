# LIGNOS — Journal of Cheminformatics submission

Draft LaTeX project for the paper:

> **LIGNOS: A Calibrated Multi-Modal Ensemble with Cross-Task Feature Distillation for Ionic Liquid Lignin Dissolution Prediction and Virtual Screening**

Target venue: **Journal of Cheminformatics** (Springer Nature / BMC, open access).

## Files

- `main.tex` — single-file manuscript with abstract, 7 sections, all tables. Loads `hyperref` so all citations, cross-references, and DOIs render as clickable links.
- `references.bib` — 29 entries covering physics-based methods, MTL/stacking, uncertainty, ILs/lignin. Every entry carries a `doi=` or `url=` field — the chosen bibliography style hyperlinks them automatically.
- `figures/` — empty placeholder; drop PDFs/PNGs here when ready.
- `.gitignore` — strips LaTeX build artifacts (`.aux`, `.bbl`, `.log`, …) from version control.

## Compile locally

`main.tex` is now formatted for the Springer Nature unified journal class (`sn-jnl.cls`) per J. Cheminform 2024+ requirements. **You must download the template files first** (Springer license forbids redistribution):

1. **Easiest path — Overleaf gallery (recommended).** Search "Springer Nature LaTeX template" or "Journal of Cheminformatics" on Overleaf, open the template, and download as ZIP. Extract `sn-jnl.cls` and `sn-mathphys-num.bst` (and any required `Spr-*.bst` companions) into this directory next to `main.tex`.
2. **From Springer's author services:** <https://www.springernature.com/gp/authors/campaigns/latex-author-support> — pick the "Math, Physical Sciences and Engineering" template.

Then compile:
```bash
cd /work/nvme/bgte/Dataset_Chemistry/paper/j_cheminform
pdflatex main.tex && bibtex main && pdflatex main.tex && pdflatex main.tex
```

If `sn-jnl.cls` is not yet available, the working `\documentclass{article}` version is preserved as **`main_articleclass.tex.bak`**. To regenerate a PDF without the journal template, run:
```bash
cp main_articleclass.tex.bak main_article.tex
pdflatex main_article.tex && bibtex main_article && pdflatex main_article.tex && pdflatex main_article.tex
```

(Edit content in `main.tex` so the sn-jnl version stays current; the article-class backup is for emergency PDF generation only.)

## Upload to Overleaf

### Option A — ZIP upload (fastest)

1. Zip this directory:
   ```bash
   cd /work/nvme/bgte/Dataset_Chemistry/paper
   zip -r lignos_jcheminform.zip j_cheminform
   ```
2. Go to https://www.overleaf.com/project
3. Click **New Project → Upload Project**
4. Select `lignos_jcheminform.zip`

### Option B — git sync (RECOMMENDED — bidirectional)

This repo is set up to live on GitHub and sync with Overleaf in both directions.

1. **Make sure local repo is pushed** (`git push` from this directory).
2. In Overleaf, go to https://www.overleaf.com/project and click **New Project → Import from GitHub**.
   - If GitHub isn't connected yet: **Account Settings → Integrations → GitHub → Link** and authorize Overleaf (requires Overleaf Premium for GitHub sync).
3. Pick the `lignos-jcheminform` repo from the list. Overleaf clones the `main` branch.
4. Open the imported Overleaf project, click **Menu → GitHub** to set:
   - default branch `main`
   - "Push to GitHub" and "Pull from GitHub" both enabled.
5. Workflow:
   - Edit on **Overleaf** → click **Menu → GitHub → Push to GitHub** to send commits upstream.
   - Edit on **local / GitHub** → in Overleaf click **Menu → GitHub → Pull from GitHub** to fetch the latest commit before resuming editing.

**No Overleaf Premium?** Use the manual loop:
```bash
# pull latest from GitHub before editing locally
git pull
# … edit … then push
git add -A && git commit -m "edits" && git push
# in Overleaf: Menu → Source → "Upload from Zip" with a fresh archive of the repo
```
or use Overleaf's git remote feature (`https://git.overleaf.com/<project-id>`) as a separate remote.

### Option C — point-and-click

Log into Overleaf, click **New Project → Blank Project**, name it "LIGNOS — J Cheminform", then drag-drop `main.tex`, `references.bib`, and `figures/` into the project.

## Journal of Cheminformatics template swap

The current draft uses a generic `article` class for rapid iteration. Before final submission, swap to the official Springer Nature template:

1. In Overleaf, click **Menu → Copy Project**.
2. On the copy, click **New Project → Templates → Journal of Cheminformatics** (or search for "Springer Nature Unified Article Template", `sn-jnl.cls`).
3. Paste the body sections (Introduction through Conclusions) into the template's `main.tex`.
4. Re-verify:
   - Author block format (Springer uses `\author{}` with affiliation footnotes)
   - Bibliography style (Springer uses `sn-mathphys.bst` or `sn-nature.bst`; we currently have `unsrtnat`)
   - Figure placement uses `\begin{figure}` with `\caption` below
   - Table format (the current `booktabs`-style will render fine)

Springer Nature LaTeX template download: https://www.springernature.com/gp/authors/campaigns/latex-author-support

## What still needs doing before submission

### High priority
- [x] Tier-2 Baran Task 2 result integrated (job 17805095 all 5 folds complete; Tier 2 hurts OOD by $-0.59$, key paper finding now in §4.3 and §6)
- [x] Seed 9 of μ¹aug¹ integrated (final 10-seed μ¹aug¹ lignin = 0.750 ± 0.037; updated in abstract, §3, Table 1, Table `tab:baran-task1`, and conclusions)
- [x] Resolve all `TBD` citations in `references.bib` — every entry now has a verified DOI or URL; `hyperref` makes citations clickable in the PDF
- [ ] Fill in `<TBD>` GitHub and Zenodo URLs in `\S`"Availability of data and code"
- [ ] Acknowledgments — fill in collaborator names

### Figures to produce
1. **Figure 1** — LIGNOS architecture schematic (three specialists, router, Stage 2 head with pred-μ feeding arrow)
2. **Figure 2** — confidence-gating curve (R² vs. retention quantile)
3. **Figure 3** — per-fold Task 2 results: single-model vs ensemble, showing fold-3 rescue
4. **Figure 4** — virtual screening top-100 heatmap (cation chain-length × anion family)
5. **Figure 5 (optional)** — t-SNE of specialist embedding spaces illustrating architectural diversity

### Polish
- [ ] Run paper through grammar checker
- [ ] Verify all table numbers match the final merged JSON
- [ ] Consistent number formatting (three decimal places for R²)
- [ ] Proof Abstract word count against J Cheminform limit (check submission guidelines)
- [ ] ORCID iDs for authors

## Architecture naming rationale

**LIGNOS** = **L**ignin-**I**L **G**ated **N**eural **O**rchestrated **S**pecialists.
- Captures target application (lignin dissolution) and domain (ionic liquids).
- "Gated" = per-property sigmoid gates in the deep lignin head and scalar router.
- "Neural Orchestrated Specialists" = three architecturally distinct specialists (A/B/C) combined via scalar BMA router.
- Greek-root stem "lignos" (λιγνός, λίγνης) evokes the wood/lignin connection, matching the paper's framing.

## Related artifacts

- **Codebase**: `/work/nvme/bgte/Dataset_Chemistry/cosmobridge_v5/`
- **Scripts referenced**: `train_a5_bma_pipeline.py`, `train_a5_bma_tier2.py`, `compare_a59_tier2_vs_baran.py`, `aggregate_a59_tier2_baran.py`
- **Results referenced**: `results/a5_bma_pipeline_scalar.json`, `results/a5_bma_stage2_scalar.json`, `results/a5_bma_tier2_merged.json`, `results/a59_tier2_baran_task2.json` (pending)
- **Dataset**: `data/LignoIL_unified/cached_{train,val,test}.npz`
- **Companion paper**: `paper/jcim/cosmobridge_jcim.tex` — the upstream COSMOBridge architecture paper; cited here as \cite{ahmed2024cosmobridge}
