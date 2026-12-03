# Repository Guidelines

## Project Structure & Module Organization

This lab implements an active learning loop for YOLO26 object detection.
- `tools/al.py`: local annotation, result import, summaries, and submission checks.
- `tools/core.py`: shared dataset, annotation, selection, and evaluation logic.
- `tools/results.py`: result artifact validation; `tools/train.py`: GPU training.
- `tools/editor.html`: browser annotation editor template.
- `notebooks/Day19_ActiveLearning.ipynb`: Colab training workflow.
- `data/`: pool/test images, frame metadata, attribution, and licenses.
- `labels/`, `selections/`, `prelabels/`, `results/`, and `models/`: workflow artifacts. Generated annotation pages and archives go under ignored `out/`.
- `docs/GUIDELINE.md`: annotation policy; root Markdown files cover checkpoints, rules, reporting, and submission.

## Build, Test, and Development Commands

Run from the repository root using Python 3.10+. Examples use Windows CMD; local annotation commands require only the standard library. There is no build step.

```cmd
py tools/al.py --help
py tools/al.py batch test
py tools/al.py init --seed 42
py tools/al.py summary
py tools/al.py check
```

These display CLI usage, generate `out/label/test.html`, select round-0 images, summarize results, and validate submission artifacts, respectively. Run `init` only when starting round 0.

Use the Colab notebook for training; it installs `ultralytics==8.4.215`. With compatible PyTorch, Pillow, and Ultralytics installed locally, run `py tools/train.py round0 --weights yolo26n.pt`.

## Coding Style & Naming Conventions

Follow existing Python style: four-space indentation, `snake_case` functions and variables, `UPPER_CASE` constants, and descriptive exception messages. Keep laptop utilities standard-library-only. Preserve UTF-8 text and existing Vietnamese documentation. Use `roundN` artifact names, such as `labels/round1.xml` and `selections/round1.txt`. No formatter or linter configuration is currently provided.

## Testing Guidelines

No automated test suite or coverage threshold is configured. For workflow changes, exercise affected CLI commands and inspect generated HTML/XML/results. Run `py tools/al.py check` on a populated submission; missing artifacts in a fresh checkout are expected validation failures. Include reproduction steps and observed output in reviews.

## Commit & Pull Request Guidelines

History uses short, imperative subjects such as `Fix student setup steps for Windows and commit privacy`; follow that pattern. Keep commits focused. PRs should explain behavior changes, link relevant issues, and describe validation. Include screenshots for editor changes and metric comparisons for training/evaluation changes.

## Data Integrity & Configuration

Freeze and commit `labels/test.xml` with `labels/test.sha256` before training; never tune against or alter the frozen test set. Keep comparison settings consistent. Preserve attribution and licenses. Exclude tokens, personal information, generated archives, and intermediate weights; `models/final.pt` is the explicit weight-file exception.
