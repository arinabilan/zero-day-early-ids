# Early Network Intrusion Detection: Evaluating the Latency vs. Discriminative Capacity Trade-Off

[![Conference Paper](https://img.shields.io/badge/Format-IEEE%20Conference-00629B.svg)](./conference_101719.pdf)
[![Domain](https://img.shields.io/badge/Domain-Cybersecurity%20%26%20IoT%20NIDS-red.svg)]()
[![ML Paradigm](https://img.shields.io/badge/ML-Unsupervised%20One--Class-brightgreen.svg)]()
[![Dataset](https://img.shields.io/badge/Dataset-TON__IoT%20(PCAP%20%26%20Flow)-blue.svg)]()

> **Research Paper:** *"Evaluación del compromiso entre latencia y capacidad discriminativa para la detección temprana de ciberataques"* (IEEE Conference Format — Spanish manuscript with full methodological appendices).

---

## Overview

Conventional flow-based Network Intrusion Detection Systems (NIDS) introduce an inherent structural delay because they wait for session termination (`TCP FIN/RST`) or inactivity timeouts (typically 60 s) before raising an alert. In fast-propagating IoT and network attacks, malicious payloads are often delivered before flow export even occurs.

This repository hosts the conference manuscript, reproducible LaTeX source, visual benchmarks, and systematic literature synthesis investigating **how early a network flow can be reliably classified using only its first $N$ packets ($N \in \{1, 3, 5, 10, 20\}$)** under strictly **unsupervised one-class learning** (trained exclusively on benign traffic).

---

## Key Contributions

1. **Leakage-Free Incremental Prefix Evaluation:** Direct packet-level dissection of raw `TON_IoT` PCAP captures across micro-windows ($N \in \{1, 3, 5, 10, 20\}$) vs. full-flow baselines, enforcing strict temporal isolation and post-flow feature removal.
2. **Unsupervised One-Class Benchmarking:** Comparative evaluation of **Isolation Forest (iForest)** and **Deep Autoencoders (AE)** tuned via Bayesian optimization (`Optuna` TPE) and calibrated at conservative benign validation quantiles ($Q_{95}$).
3. **Imbalance-Aware & Operational Metrics:** Evaluation using **MCC**, **AUPRC**, **ROC-AUC**, **FPR**, and sub-millisecond **inference latency**, coupled with a multi-objective Pareto formulation separating algorithmic inference time ($T_{\text{inf}}$) from end-to-end network arrival and extraction latency ($T_{\text{red}} + T_{\text{ext}}$).
4. **Systematic Literature Review (2021–2026):** Structured comparative synthesis of 13 primary peer-reviewed studies across Web of Science and Scopus following PRISMA and Kitchenham guidelines.

---

## Key Empirical Findings (`TON_IoT` PCAP Benchmark)

Under a strict benign-calibrated operational threshold ($Q_{95}$), initial packet prefixes preserve strong discriminative signatures that get diluted when aggregated over complete sessions:

| Model / Window | MCC | F1-Macro | AUPRC | ROC-AUC | FPR | Inference Latency (ms/sample) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Isolation Forest ($N = 1$)** | **0.7080** | **0.8365** | 0.9938 | 0.9712 | 0.0337 | 0.0088 |
| Isolation Forest ($N = 3$) | 0.3170 | 0.5052 | 0.9922 | 0.9751 | 0.0168 | **0.0050** |
| Isolation Forest ($N = 10$) | 0.3344 | 0.5233 | **0.9949** | **0.9774** | 0.0144 | 0.0103 |
| Isolation Forest (Full Flow) | 0.1085 | 0.2163 | 0.9913 | 0.9638 | **0.0096** | 0.0112 |
| **Autoencoder ($N = 1$)** | **0.5546** | **0.7308** | 0.9678 | 0.7973 | 0.0385 | 0.0332 |
| Autoencoder ($N = 10$) | 0.2725 | 0.4501 | **0.9928** | **0.9695** | 0.0144 | **0.0320** |
| Autoencoder (Full Flow) | 0.0903 | 0.1896 | 0.9916 | 0.9629 | **0.0072** | 0.0326 |

* **Single-Packet Efficacy:** Isolation Forest at $N=1$ achieves the highest operational balance ($\text{MCC} = 0.7080$, $\text{AUPRC} = 0.9938$) at **0.0088 ms/sample**, making it well-suited for resource-constrained IoT edge gateways.
* **Full-Flow Dilution:** Aggregating complete flows degrades threshold-dependent operational performance ($\text{MCC} \approx 0.09\text{--}0.11$) due to score overlap near $Q_{95}$, despite high global ranking scores ($\text{AUPRC} > 0.99$).

---

## Repository Structure

    ├── conference_101719.pdf      # Compiled IEEE conference paper (6-page main body + appendices)
    ├── conference_101719.tex      # Complete LaTeX source code
    ├── IEEEtran.cls               # Official IEEEtran conference class file
    └── imgs/                      # High-resolution experimental figures (ROC, PR, MCC, latency, score distributions)

> **Experimental Pipeline & Code:** Data sanitization scripts, PCAP prefix parsers, Optuna hyperparameter search, and sanity-check notebooks are available in the companion experimental repository: [`arinabilan/Taller_Investigacion`](https://github.com/arinabilan/Taller_Investigacion).

---

## How to Compile Locally

If you wish to rebuild the PDF from source using `pdflatex`:

    pdflatex conference_101719.tex
    pdflatex conference_101719.tex

---

## Author

**Arina Bilan**  
Department of Informatics Engineering — Universidad de Santiago de Chile (USACH)  
Santiago, Chile · `arina.bilan@usach.cl`
