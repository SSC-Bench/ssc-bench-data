<img src="logo.svg" width="120px" align="right"/>

# Lost in Space: Evaluating Spatial Structural Competence via Code-as-Reasoning in SSC-Bench



<!-- <div> -->
[![Project Page](https://img.shields.io/badge/Project-Page-blue)](https://ssc-bench.github.io)
<!-- </div> -->

<!-- [![Paper](https://img.shields.io/badge/Paper-arXiv-red)](https://ssc-bench.github.io)
[![Dataset](https://img.shields.io/badge/Dataset-SSC--Bench-green)](#dataset)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) -->

<!-- --- -->
<!-- [cite_start][cite: 1] -->

This repository contains the official dataset and evaluation framework for **SSC-Bench**, a diagnostic framework designed to evaluate the **Spatial Structural Competence (SSC)** of Multimodal Large Language Models (MLLMs).

> **Notice:** All code and data will be fully released upon the acceptance of our **ACL 2026** submission. Currently, this repository provides **core implementations and sample data** for review purposes.


## 📖 Overview

As MLLMs are deployed in spatially grounded settings like robotics and 3D understanding, producing verifiable spatial structures has become a critical bottleneck. **SSC-Bench** distinguishes whether model errors arise from cross-modal structural understanding or subsequent symbolic reasoning.

The framework utilizes three standard orthographic perspectives: **Front View (FV)**, **Left View (LV)**, and **Top View (TV)**.

### Dual-Path Evaluation 

* **Spatial Structural Understanding (SSU):** Evaluates the ability to translate perceptual orthographic images into structured symbolic Python code (Image-to-Code).
* **Spatial Structural Reasoning (SSR):** Tests logical synthesis by requiring models to complete missing geometric elements in provided ground-truth code (Code-based Completion).

## 🛠️ Framework Pipeline

The SSC-Bench pipeline consists of three hierarchical stages:
1.  **Construction Pipeline:** A 3D-to-2D synthesis process that generates projections and establishes the Python-based rendering medium using Matplotlib.
2.  **Evaluation Framework:** Decouples spatial competence into SSU (reproduction) and SSR (completion) diagnostic paths.
3.  **Evaluation Metrics:** Utilizes automated scoring via confusion matrices and completion rates for objective geometric verification.

## 📊 Dataset Details

The benchmark features a curated collection of **200 high-quality three-view projection cases**.
* Each case is paired with its corresponding **ground-truth Python rendering code**.
* Includes detailed **spatial reasoning annotations** for the line-completion tasks.
* To create reasoning challenges, three key structural lines are systematically identified and removed from the projections.

## 📈 Benchmark Results

Experiments on 13 representative MLLMs reveal systematic weaknesses in both spatial abstraction and code-mediated reasoning:

### 1. SSU (Image-to-Code Reproduction)
* **Moderate Performance:** Some models perform reasonably in perceptual reproduction, but consistency across views is a primary bottleneck.
* **View Sensitivity:** Models often show a significant performance drop in **Top-View (TV)** perspective synthesis.
* **Top Performers:** ChatGPT 5.2 achieves a high average F1 of 0.918 across three views.

### 2. SSR (Code-based Completion)
* **Reasoning Collapse:** All 13 models, including top-tier closed-source APIs, achieved a **Completion Rate (CR) of 0.00%**.
* **Systemic Weakness:** These results indicate a fundamental inability to perform deductive reasoning based on coordinate relations and projection logic.

| Model Category | Key Models Evaluated|
| :--- | :--- |
| **Closed-Source** | ChatGPT 5.2, Gemini3 Pro, Qwen3-MAX, Kimi-k1.5, Doubao-1.5-Vision-Pro |
| **Open-Source** | Qwen3-VL (30B-235B), Qwen2.5-VL (14B/72B), InternVL3 (78B), InternVL3.5 (241B) |
|  |  |

## 🚀 Quick Start

### Installation
The benchmark is implemented in **Python** using the **Matplotlib** library.
```bash
# Clone the repository
git clone [https://github.com/ssc-bench/ssc-bench-data.git](https://github.com/ssc-bench/ssc-bench-data.git)
cd ssc-bench-data

# Install dependencies
pip install matplotlib numpy
```
### Evaluation Metrics

* **Reproduction Metrics**: Uses a confusion matrix to categorize lines as True Positives (TP), False Positives (FP), or False Negatives (FN) to calculate Accuracy and F1 scores.
* **Reasoning Metrics**: Employs the Completion Rate (CR), where a line is considered correct only if its spatial coordinates and orientation in the generated code strictly align with the target.

## 📝 Citation

If you use SSC-Bench in your research, please cite our work:

```
@article{lostinspace2025,
  title={Lost in Space: Evaluating Spatial Structural Competence via Code-as-Reasoning in SSC-Bench},
  author={Anonymous Authors},
  journal={Anonymous ACL submission},
  year={2025},
  url={[https://ssc-bench.github.io](https://ssc-bench.github.io)}
}
```
  

