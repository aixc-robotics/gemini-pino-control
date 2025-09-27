# Gemini Robotics-ER 1.5 × Physics-Informed Neural Operators

**Anonymous Conference Submission**

This repository contains the implementation code for the paper "Gemini Robotics-ER 1.5 × Physics-Informed Neural Operators: Toward Robots that Think in Language and React in Physics at Low Latency".

## Overview

A hierarchical architecture that couples the Gemini Robotics-ER 1.5 large-multimodal model with Physics-Informed Neural Operators (PINO) to build robots that think in language and react in physics at low latency.

**Key Performance Metrics:**
- PINO inference latency: 0.059 ms
- MPC-CBF solving: 0.100 ms  
- Total control latency: 0.159 ms (1 kHz control)
- 3.6× improvement over black-box baselines
- 92.1% success rate (Press-Fit), 95.4% success rate (Peg-in-Slot)

## Repository Structure

```
├── pino/                    # Physics-Informed Neural Operator implementation
├── mpc_cbf/                # Model Predictive Control with Control Barrier Functions
├── brax_envs/              # Brax simulation environments
├── gemini_interface/       # Gemini Robotics-ER 1.5 API interface
├── data/                   # Training and evaluation datasets
├── configs/                # Configuration files
└── scripts/                # Training and evaluation scripts
```

## Quick Start

### Installation

```bash
pip install -r requirements.txt
```

### Training PINO Model

```bash
python scripts/train_pino.py --config configs/pino_config.yaml
```

### Running Simulation

```bash
python scripts/run_simulation.py --task peg_in_slot --model_path checkpoints/pino_model.pt
```

## Key Components

- **PINO World Model**: Physics-informed neural operator for contact-rich dynamics with rigid-body and complementarity constraints
- **MPC-CBF Controller**: Safety-critical control with formal guarantees via conformal prediction
- **Gemini Interface**: High-level task planning via Gemini Robotics-ER 1.5 API
- **Brax Environments**: Fast differentiable physics simulation for press-fit and peg-in-slot tasks

## Artifact Availability

**Companion Materials:**
- **Model Artifacts**: Pre-trained PINO checkpoints available at [zenodo.org/communities/gemini-pino-models](https://zenodo.org/communities/gemini-pino-models/)
- **Prompt Library**: Complete Gemini Robotics-ER 1.5 prompts at [osf.io/p8yxe](https://osf.io/p8yxe/)

## Citation

```bibtex
@inproceedings{anonymousauthors2025gemini,
  title={Gemini Robotics-ER 1.5 × Physics-Informed Neural Operators: Toward Robots that Think in Language and React in Physics at Low Latency},
  author={Anonymous Author(s)},
  booktitle={IEEE International Conference on Robotics and Automation},
  year={2025}
}
```