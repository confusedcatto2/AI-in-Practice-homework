# Mini Hungarian LLM Leaderboard: HuCB and HuCoPA

- **Leaderboard and evaluation (GitHub Pages):** https://confusedcatto2.github.io/AI-in-Practice-homework/
- **Source code, notebooks and results (GitHub repository):** https://github.com/confusedcatto2/AI-in-Practice-homework

Zero-shot evaluation of three open language models (≤ 8 B parameters) on two tasks of the Hungarian Language Understanding benchmark ([HuLU](https://hulu.nytud.hu/), HUN-REN NYTK). The leaderboard and the full evaluation, including an error analysis of 20 failures, are on the [project page](https://confusedcatto2.github.io/AI-in-Practice-homework/) (`index.html`, published with GitHub Pages).

| # | Model | HuCB acc. | HuCB macro-F1 | HuCoPA acc. | HuCoPA macro-F1 | Avg. acc. |
|---|---|---|---|---|---|---|
| 1 | Qwen 2.5 7B Instruct | **0.563** | **0.517** | **0.690** | **0.689** | **0.627** |
| 2 | Llama 3.1 8B Instruct | 0.350 | 0.345 | 0.600 | 0.514 | 0.475 |
| 3 | PULI LlumiX 32K (base) | 0.340 | 0.186 | 0.490 | 0.436 | 0.415 |
| – | Majority-class baseline | 0.398 | 0.190 | 0.510 | 0.338 | 0.454 |

The scores are on the labeled HuCB `dev` (103 examples) and HuCoPA `val` (100 examples) splits, because the HuLU test labels are not public. All models ran in 4-bit NF4 quantization on an NVIDIA Tesla T4.

A second run produced predictions for the full test sets (250 HuCB and 500 HuCoPA examples per model) in the format of the official HuLU submission system, which scores them on the hidden labels. The run reproduces the development scores exactly. Official test scores are not reported here.

## Contents

| Path | Description |
|---|---|
| `index.html` | Leaderboard and evaluation (GitHub Pages entry point) |
| `hulu_leaderboard_eval.ipynb` | Reproducible evaluation notebook (data download, model loading, scoring, metrics, error sampling) |
| `notebook.html` | The executed notebook, rendered for the browser |
| `hulu_eval_results/` | Predictions, scores, figures, run metadata and the error-analysis files |
| `hulu_test_submission.ipynb` | Second run: development and test predictions, consistency check, HuLU submission files |
| `notebook_test.html` | The executed test-set notebook, rendered for the browser |
| `eval_final/` | Test-run outputs: `submissions/` (six JSON files for hulu.nytud.hu, also as `submissions.zip`), all predictions, the consistency check, predicted-label distributions, run metadata |

## Method

Each example is formatted as a Hungarian prompt that lists the answer options as numbers. Instead of generating free text, the model's next-token probabilities at the answer position are compared, and the most probable answer number is the prediction (zero-shot multiple choice by log-likelihood). Instruction-tuned models receive the prompt through their chat template, and the base model receives it as plain text. Dataset files and model weights are pinned to exact commits.

## Reproducing

Open `hulu_leaderboard_eval.ipynb` in Google Colab with a T4 GPU runtime. Add a Hugging Face access token as the Colab secret `HF_TOKEN`: Llama 3.1 is gated and requires accepting Meta's license. Then run all cells. The results are written to `MyDrive/hulu_eval_results`.

The test-set predictions come from `hulu_test_submission.ipynb`, run the same way. Its outputs go to `MyDrive/eval_final`. The JSON files in `eval_final/submissions/` are uploaded one per task and model through the submission form at [hulu.nytud.hu](https://hulu.nytud.hu/). HuCB labels are written as label names, and HuCoPA labels as the zero-based index of the chosen alternative.

## Publishing with GitHub Pages

Push this folder to a GitHub repository. Then open *Settings → Pages*, choose *Deploy from a branch*, and select branch `main` and folder `/ (root)`. The `.nojekyll` file makes GitHub Pages serve the files without Jekyll processing.

## Data and licenses

- HuCB: [nytud/HuCommitmentBank](https://github.com/nytud/HuCommitmentBank) (also [NYTK/HuCommitmentBank](https://huggingface.co/datasets/NYTK/HuCommitmentBank) on the Hugging Face Hub), CC-BY-SA-4.0
- HuCoPA: [NYTK/HuCoPA](https://huggingface.co/datasets/NYTK/HuCoPA), BSD-2-Clause
- Models: [Llama 3.1 8B Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) (Llama 3.1 Community License), [Qwen 2.5 7B Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) (Apache-2.0), [PULI LlumiX 32K](https://huggingface.co/NYTK/PULI-LlumiX-32K) (Llama 2 license)
