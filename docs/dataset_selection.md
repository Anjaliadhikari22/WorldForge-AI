# Dataset Research and Preliminary Selection

## 1. Dataset Source

Following the project mentor's recommendation, research-based datasets are being explored through Google Scholar.

## 2. Research Reference

**Title:** D4RL: Datasets for Deep Data-Driven Reinforcement Learning

**Authors:** Justin Fu et al.

**Publication Year:** 2020

**Google Scholar:** https://scholar.google.com/scholar?q=D4RL+Datasets+for+Deep+Data-Driven+Reinforcement+Learning

**Research Paper:** https://arxiv.org/abs/2004.07219

## 3. Shortlisted Dataset

**Dataset Name:** MiniGrid FourRooms – D4RL

**Provider:** Farama Foundation (Minari)

**Dataset ID:** D4RL/minigrid/fourrooms-v0

**Official Source:** https://minari.farama.org/datasets/D4RL/minigrid/

## 4. Dataset Specifications

| Parameter | Details |
|---|---|
| Environment | MiniGrid FourRooms |
| Total Steps | 10,010 |
| Total Episodes | 590 |
| Observation Dimensions | 7 × 7 × 3 |
| Action Space | Discrete (7) |
| Data Type | Sequential environment trajectories |
| Observation Type | Encoded grid representations |
| Policy | Expert policy |

## 5. Selection Rationale

The dataset has been shortlisted because of its:

- Research-backed foundation.
- Sequential observations and corresponding agent actions.
- Manageable computational requirements.
- Compatibility with action-conditioned state prediction.
- Suitability for interactive environment simulation.

## 6. Proposed Preprocessing

- Download and inspect the dataset.
- Analyze observation and action representations.
- Extract state-action-next-state transitions.
- Encode categorical environment features and agent actions.
- Perform episode-level training, validation, and testing splits.
- Visualize representative environment transitions.

## 7. Current Status

Research-backed dataset identified and shortlisted.

Dataset licensing verification, downloading, inspection, and experimental validation are pending. Final selection is subject to mentor approval and technical feasibility.
