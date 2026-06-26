# IOAI TST Kazakhstan — Solutions (Days 1–4)

These are my solutions to the **IOAI Team Selection Tests (TST)** in Kazakhstan — the
multi-day selection round used to pick the national team that represents Kazakhstan at the
**International Olympiad in Artificial Intelligence (IOAI)**.

Each day was a separate Kaggle competition with a different sub-field of AI: computer vision,
unsupervised learning, classic ML on text, and NLP with transformers. Instead of keeping four
scattered repositories, I merged them here — one repo per day, each in its own folder, with the
**full original commit history preserved** (via `git subtree`).

## The four tasks

| Day | Folder | Task | Field | Approach (short) | Metric | Score |
|-----|--------|------|-------|------------------|--------|-------|
| 1 | [`day1-image-restoration/`](day1-image-restoration/) | Restore images corrupted by a 2×2 per-channel filter | Computer Vision | Custom U-Net with residual + Squeeze-and-Excitation blocks, filter info fed into the net | PSNR | **24.3** |
| 2 | [`day2-player-clustering/`](day2-player-clustering/) | Cluster football players by in-game attributes, allowing multi-position roles | Unsupervised / Clustering | Feature engineering + clustering tuned for overlapping positions | B-Cubed F1 (multi-label) | **0.534** |
| 3 | [`day3-code-difficulty/`](day3-code-difficulty/) | Classify code snippets as easy / medium / hard | ML on text | Handcrafted code features + TF-IDF, LightGBM, oversampling for class balance | F1 | **0.377** |
| 4 | [`day4-masked-word/`](day4-masked-word/) | Predict the original position of a masked word in a sentence | NLP / Transformers | Fine-tuned `bert-base-multilingual-cased` + capitalization heuristic | Accuracy | **0.537** |

Metrics are the scores my submissions reached on the respective competition leaderboards. They
vary a lot in absolute value because the metrics aren't comparable across tasks — PSNR (image
quality, higher = better, unbounded) sits next to an F1 and an accuracy on completely different
problems.

## Repo layout

```
ioai-tst-kazakhstan/
├── README.md                     <- this file
├── day1-image-restoration/       <- IOAI-TST-solution-day1 (full history)
├── day2-player-clustering/       <- IOAI-TST-solution-day2 (full history)
├── day3-code-difficulty/         <- IOAI-TST-solution-day3 (full history)
└── day4-masked-word/             <- IOAI-TST-solution-day4 (full history)
```

Each day folder keeps its **original README** with the detailed write-up (problem statement,
solution walkthrough, dependencies, and how to reproduce the submission), plus the solution
notebook itself.

## A note on the history

This repository was assembled with `git subtree`, so `git log` shows every original commit from
all four source repositories — not a single squashed "import" commit. The four standalone repos
still exist separately as well.

— Batyr Yerdenov
