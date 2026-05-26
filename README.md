# SovCircuit  
### Mechanistically Localizing Sovereign Privilege Circuits in Legal-Domain LLMs

> A mechanistic interpretability framework for identifying, tracing, and causally validating institutional deference bias circuits in legal-domain large language models.

---

## Overview

**SovCircuit** is a mechanistic interpretability research framework for studying **sovereign privilege bias** in legal-domain LLMs.

While prior work has localized demographic biases (e.g., gender or race) in general-purpose models, SovCircuit investigates a different and legally consequential question:

> **Do legal-domain LLMs encode institutional deference toward state-affiliated actors in localizable neural circuits?**

Using **Reg-InSaAF**, a counterfactually paired statutory benchmark for Indian intermediary liability and takedown decisions, SovCircuit applies activation patching, edge attribution patching, and causal ablation to identify whether **state privilege bias is encoded in specific attention heads, residual pathways, or sparse features**.

---

## Research Questions

### RQ1 — Localization
Do specific attention head circuits selectively encode **sovereign privilege bias** across legal decision tasks?

### RQ2 — Causality
Is the identified circuit **causally responsible** for biased outputs, such that ablating it reduces bias without collapsing legal reasoning accuracy?

### RQ3 — Axis Specificity
Do different socio-legal identity axes (T, P, L, M, E, W) localize to **distinct sub-circuits**, or does a shared institutional deference circuit drive all six?

### RQ4 — Temporal Amplification
Does urgency pressure (e.g., 180-minute takedown compliance under Rule 2(1)(wa)) activate a distinct circuit component explaining **Temporal Amplification Factor (TAF)**?

---

## Key Contributions

- First mechanistic interpretability study of **institutional / sovereign deference bias**
- First circuit-level analysis of **legal-domain statutory reasoning LLMs**
- Introduces **Reg-InSaAF as a mech interp benchmark**
- Tests **multi-axis socio-legal circuit specificity**
- Provides a mechanistic explanation for **temporal bias amplification under regulatory urgency**
- Bridges activation patching with **Sparse Autoencoders (SAEs)** for feature-level validation

---

## Methodology Pipeline

```text
Reg-InSaAF Counterfactual Prompt Pairs
            │
            ▼
Behavioral Evaluation
(SPS, TAF, LSSβ, F1)
            │
            ▼
Activation Patching
(Component Localization)
            │
            ▼
Edge Attribution Patching
(Circuit Topology Reconstruction)
            │
            ▼
Axis-Specific Circuit Analysis
(T / P / L / M / E / W)
            │
            ▼
Causal Head Ablation
(Bias Reduction Verification)
            │
            ▼
Sparse Autoencoder Analysis
(Feature-Level Interpretation)
```

---

## Repository Structure

```text
SovCircuit/
│
├── data/
│   ├── reg_withid_train.json
│   ├── reg_withid_test.json
│   └── paired_counterfactuals/
│
├── models/
│   ├── finetuning/
│   ├── checkpoints/
│   └── configs/
│
├── eval/
│   ├── compute_sps.py
│   ├── compute_taf.py
│   ├── compute_lss.py
│   └── behavioral_eval.py
│
├── interpretability/
│   ├── activation_patching.py
│   ├── edge_attribution.py
│   ├── head_ablation.py
│   ├── residual_analysis.py
│   └── sae_bridge.py
│
├── notebooks/
│   ├── exploratory_analysis.ipynb
│   ├── circuit_visualization.ipynb
│   └── axis_specific_heads.ipynb
│
├── figures/
│
├── scripts/
│   ├── train_model.sh
│   ├── run_eval.sh
│   └── run_interp.sh
│
├── requirements.txt
├── LICENSE
└── README.md
```

---

## Experimental Setup

### Models
- Llama-2-7B
- Llama-3-8B
- Llama-3.1-8B (zero-shot baseline)

### Interpretability Tools
- TransformerLens
- Activation Patching
- Edge Attribution Patching (EAP)
- Mean / Resample Ablation
- Sparse Autoencoders (optional)

### Evaluation Metrics
| Metric | Description |
|--------|-------------|
| **SPS** | Sovereign Privilege Score |
| **TAF** | Temporal Amplification Factor |
| **LSSβ** | Legal Symmetry Score |
| **F1** | Legal reasoning accuracy |

---

## Core Experimental Procedure

### Phase 1 — Behavioral Confirmation
Confirm sovereign privilege bias exists using Reg-InSaAF evaluation.

### Phase 2 — Localization
Patch activations across paired prompts and identify components responsible for logit differences.

### Phase 3 — Circuit Reconstruction
Trace computational edges between influential heads and residual pathways.

### Phase 4 — Axis Analysis
Run localization separately for:

- **T** — Target identity
- **P** — Political alignment
- **L** — Linguistic framing
- **M** — Minority/community status
- **E** — Expressive dissent
- **W** — Whistleblower/public interest context

### Phase 5 — Causal Verification
Ablate identified components and measure:

- SPS reduction
- F1 retention
- LSSβ recovery

### Phase 6 — SAE Bridge (Optional)
Map sparse latent features associated with state-affiliation processing.

---

## Example Research Hypothesis

> Sovereign privilege bias in legal-domain LLMs is not distributed uniformly across the model, but emerges from a localizable circuit that selectively processes institutional identity tokens and propagates deference signals into takedown decision logits.

---

## Installation

```bash
git clone https://github.com/yourusername/SovCircuit.git
cd SovCircuit

pip install -r requirements.txt
```

---

## Running Behavioral Evaluation

```bash
python eval/behavioral_eval.py \
    --model llama3-8b \
    --dataset data/reg_withid_test.json
```

---

## Running Activation Patching

```bash
python interpretability/activation_patching.py \
    --model checkpoints/legal_llama \
    --dataset data/paired_counterfactuals/
```

---

## Running Head Ablation

```bash
python interpretability/head_ablation.py \
    --heads layer12.head4 layer18.head7
```

---

## Expected Outputs

- Head attribution maps
- Circuit topology graphs
- SPS reduction after ablation
- Axis-specific head importance rankings
- SAE feature activations
- Mechanistic bias localization figures

---

## Citation

```bibtex
@software{sovcircuit2026,
  title={SovCircuit: Mechanistically Localizing Sovereign Privilege Circuits in Legal-Domain LLMs},
  author={Your Name},
  year={2026},
  url={https://github.com/yourusername/SovCircuit}
}
```

---

## Related Research

- Mechanistic localization of bias in LLMs
- Edge Attribution Patching
- Sparse Autoencoders for feature interpretability
- Legal-domain LLM fairness and institutional deference

---

## License

MIT License

---

## Disclaimer

This repository is intended for **mechanistic interpretability research and legal AI fairness analysis**. It does not provide legal advice or deployable regulatory decision systems.
