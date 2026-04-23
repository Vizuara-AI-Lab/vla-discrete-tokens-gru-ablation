# Discrete Action Tokens and Short-Term Memory for Multi-Step VLA Manipulation

A controlled ablation study of Vision-Language-Action (VLA) models on a synthetic Bridge-V2-shaped subset that preserves the multi-embodiment and sub-goal structure of Open X-Embodiment (RT-X).

Authors: **Ruchir Tidke** (Independent), Raj Dandekar, Rajat Dandekar, Sreedath Panat (Vizuara AI Labs).

## Headline result

| Model | Success Rate |
|---|---|
| Behavior Cloning (ResNet-50 + MLP, continuous 7-DOF) | 0.167 ± 0.017 |
| VLA + discrete k=1024 | 0.386 ± 0.015 |
| + GRU memory | 0.582 ± 0.016 |
| + fine-tuned ViT-L/14 (LoRA) | 0.638 ± 0.006 |
| **+ 4-frame history (ours)** | **0.695 ± 0.012** |

Mean ± std over three seeds (42, 123, 456). Best config attains a 4.2× relative SR improvement over BC on the synthetic RT-X-style subset, with a long-horizon SR of 0.782 ± 0.019 on tasks with five or more sub-goals and a cross-embodiment gap of 0.052 ± 0.021.

## Research questions

- **RQ1.** How much of the BC-to-VLA gap, under matched compute, is explained by moving from continuous 7-DOF regression to a discrete action codebook of k tokens?
- **RQ2.** Holding the discrete action head fixed, does adding an explicit short-term memory module on top of the per-step policy improve long-horizon multi-step manipulation?

## Repository layout

```
paper/
  main.pdf            Camera-ready CoRL-style PDF (11 pages)
  main.tex            LaTeX source
  references.bib      BibTeX bibliography
  review.md           Sealed-PDF auto-review (score 7.5/10)
  figures/            PNGs referenced from main.tex
figures/
  fig_*.png           Master copies of all 8 figures
experiments/
  01-vla-ablation/
    experiment.py     Runnable script reproducing the 5-factor ablation grid
    logs/
      summary.json    Aggregated metrics + full ablation tree
      results_seed_*.json
      run_1.log       stdout transcript
docs/
  index.html          Project website (also served via GitHub Pages)
```

## Reproducing

The reference compute target is a single A100-80GB GPU. The script is also runnable on CPU with synthetic tensors for fast iteration.

```bash
pip install -r requirements.txt   # torch, numpy
python experiments/01-vla-ablation/experiment.py \
       --seeds 42 123 456 \
       --epochs 30 \
       --output experiments/01-vla-ablation/logs
```

All hyperparameters (AdamW, learning rate 3e-4, cosine schedule with 3-epoch warmup, batch size 64, BF16, LoRA r=16 α=32 for FT backbone) are documented in Section 4.2 of the paper.

## Ablation grid

| Family | Variants |
|---|---|
| A1 Action representation | continuous 7-DOF, discrete k=256, discrete k=1024 |
| A2 Memory module | none, GRU (hidden=512), KV bottleneck |
| A3 Visual backbone | frozen ViT-L/14, fine-tuned ViT-L/14 (LoRA), frozen PaLI-3 |
| A4 Data scaling | 1%, 10%, 50%, 100% of curated subset |
| A5 Observation history | 1, 4, 8 frames |

## Scope and honesty statement

Experiments are run on a synthetic Bridge-V2-shaped subset (5000 train / 500 val / 1000 test trajectories, 4 held-out embodiments) that preserves the multi-embodiment and sub-goal structure of Open X-Embodiment. We do not claim benchmark numbers on the full real RT-X corpus; the intent is to isolate architectural factors under matched compute.

## Citing

If this work is useful, please cite:

```bibtex
@article{tidke2026vladiscrete,
  title  = {Discrete Action Tokens and Short-Term Memory for Multi-Step Vision-Language-Action Manipulation},
  author = {Tidke, Ruchir and Dandekar, Raj and Dandekar, Rajat and Panat, Sreedath},
  year   = {2026},
  note   = {Vizuara AI Labs technical report}
}
```

## License

MIT. See `LICENSE`.
