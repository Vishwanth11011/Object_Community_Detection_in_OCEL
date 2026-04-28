# Object Community Detection in OCEL

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![NetworkX](https://img.shields.io/badge/NetworkX-Graph_Processing-lightgrey)
![Leidenalg](https://img.shields.io/badge/Algorithm-Leiden-success)

## 📌 Overview
Object-Centric Process Mining (OCPM) captures the true complexity of modern business operations by tracking simultaneous interactions across diverse object types. However, this high-fidelity tracking consistently generates dense, unreadable "spaghetti" networks. 

This project provides a **spatiotemporal community detection framework** designed to abstract chaotic Object-to-Object (O2O) webs into clean, logical operational modules. By embedding an exponential temporal decay function directly into the network edges, the pipeline mathematically prioritizes events that occur close together in time. The time-weighted network is then clustered using the high-resolution **Leiden algorithm**, achieving a >99% reduction in model complexity.

## ✨ Key Features
* **Spatiotemporal Graph Construction:** Weights object interactions using both raw frequency and an exponential temporal decay function ($w = e^{-\lambda \cdot \Delta t}$).
* **Targeted Noise Reduction:** Dynamically calculates average edge weights and strategically prunes noise (edges < 20% of the mean) while preserving critical inter-stage "bridges."
* **High-Resolution Clustering:** Utilizes the Leiden algorithm (`RBConfigurationVertexPartition`) with adjustable resolution parameters ($\gamma$) to bypass the resolution limit flaw of older heuristics like Louvain.
* **Automated Benchmarking Suite:** Automatically pits Leiden against Louvain, Label Propagation, and Greedy Modularity, evaluating them based on Modularity ($Q$) and Complexity Reduction (%).
* **Visual Output:** Generates color-coded, macroscopic network visualizations of the extracted business communities.

## 🛠️ Prerequisites & Installation
The project is built in Python and primarily formatted as a Jupyter Notebook. Ensure you have Python 3.8+ installed.

You will need to install the following advanced graphing and clustering libraries:
```bash
pip install pm4py cdlib leidenalg igraph pandas matplotlib networkx
