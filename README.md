# Once-More: Continuous Self-Correction for Large Language Models via Perplexity-Guided Intervention

This repository contains the implementation and experimental materials for the paper **“Once-More: Continuous Self-Correction for Large Language Models via Perplexity-Guided Intervention”** submitted to **ICLR 2025**.

> **Status:** Anonymous submission. The repo is currently used to contain experiment logs and supporting codes. The full source will be released soon.

---

## Overview

**Once-More** is an inference-time framework that enables *continuous self-correction* in large language models (LLMs) via four core ideas:

- **Unit-level monitoring** — generate in adaptable units (e.g., sentences, paragraphs, code blocks) and check quality at each step.
- **Perplexity-based triggers** — detect potential errors through local token-level perplexity signals.
- **Guided regeneration** — combine verifier feedback with **perplexity-driven logit redistribution** to steer re-generation.
- **Model-agnostic design** — works with any LLM *without retraining*.

---

## Key Results (Summary)

Experiments on **Qwen3** models (4B, 8B, 14B) show consistent gains:

| Benchmark         | Model Size | Raw   | Once-More | Δ (pts) |
|-------------------|------------|-------|-----------|---------|
| **AIME 2024**     | 4B         | 13.3% | 16.7%     | +3.4    |
| **AIME 2024**     | 8B         | 24.4% | 33.3%     | +8.9   |
| **AIME 2024**     | 14B        | 26.7% | 36.7%     | +10.0   |
| **LiveBench**     | 4B         | 20.3% | 33.0%     | +12.7   |
| **GPQA Diamond**  | 14B        | 48.0% | 55.6%     | +7.6    |

**Token Efficiency:** Once-More uses **~17–21% fewer tokens** than Self-Refine at comparable or better accuracy.

---

## Benchmarks

We evaluate across diverse reasoning tasks:

- **AIME 2024/2025**: Olympiad-level mathematical reasoning  
- **LiveBench Reasoning**: General reasoning  
- **GPQA Diamond**: Graduate-level science  
- **SVAMP**: Arithmetic word problems  
- **GSM8K**: Grade-school mathematics  

---

## Repository Structure

```text
once-more/
├─ experiments/
│  ├─ logs/             # Experiment logs and aggregated results used in the paper
│  └─ baselines/        # Baseline references (Self-Refine, CRITIC)
├─ data/
│  └─ benchmarks/       # Benchmark processing scripts/manifests
├─ notebooks/
└─ README.md
```

---

## Requirements

```txt
python >= 3.8
torch >= 2.0
transformers >= 4.35
numpy
pandas
matplotlib
tqdm
```

> We evaluate with open-weight models available via the Hugging Face ecosystem. CUDA is recommended for speed but not required for reading logs or running the analysis notebook.

---

## Installation

```bash
git clone https://github.com/anonymous/once-more.git
cd once-more
# (Optional) create a venv/conda environment
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

---

## Current Release (Anonymous)

> **Note:** The full Once-More inference-time framework implementation
> (producer–verifier orchestration, perplexity monitoring, and logit redistribution)
> will be open-sourced soon.

---

## Citation

If you use this work, please cite:

```bibtex
@inproceedings{once-more2025,
  title     = {Once-More: Continuous Self-Correction for Large Language Models via Perplexity-Guided Intervention},
  author    = {Anonymous},
  booktitle = {International Conference on Learning Representations},
  year      = {2025}
}
```

---

## Contact

For questions about implementation details or experiments, please open a GitHub Issue in this repository.

> *Note:* To preserve anonymity during review, please avoid including identifying information in issues or commit messages.
