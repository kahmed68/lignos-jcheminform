# Figures for LIGNOS paper

Drop PDF/PNG files here. Planned figures:

| File | Content | Source |
|---|---|---|
| `fig1_architecture.pdf` | LIGNOS three-specialist + router + Stage 2 schematic | **Done** — rendered by `cosmobridge_v5/scripts/generate_lignos_diagram.py`. Regenerate with `python3 cosmobridge_v5/scripts/generate_lignos_diagram.py`. |
| `fig2_a2_backbone.pdf` | A2 pretrained backbone internals (gated Morgan + Chemprop residuals over cached V4 ensemble) | **Done** — rendered by `cosmobridge_v5/scripts/generate_a2_diagram.py`. |
| `fig2_gating_curve.pdf` | R² vs. retention quantile (core-7 and lignin) | `results/a5_bma_stage2_scalar.json` |
| `fig3_task2_per_fold.pdf` | Bar chart of per-fold R² (A2 vs A5.9 ensemble vs LIGNOS Tier 2), highlighting fold 3 rescue | `results/a59_ensemble_baran_task2.json`, pending `results/a59_tier2_baran_task2.json` |
| `fig4_virtual_screen_heatmap.pdf` | 63×63 heatmap of predicted lignin yield, cation (rows) × anion (cols) | `data/virtual_screen/ranked_candidates.csv` |
| `fig5_tsne_specialists.pdf` | t-SNE of specialist embedding spaces (optional) | specialist checkpoints |

Keep the main.tex `\includegraphics{figures/...}` calls using these filenames so no path changes are needed when figures are produced.
