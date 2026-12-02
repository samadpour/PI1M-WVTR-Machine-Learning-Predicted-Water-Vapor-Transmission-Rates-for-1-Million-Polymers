# PI1M-WVTR: Machine-Learning-Predicted Water Vapor Transmission Rates for ~1 Million Polymers

An open dataset of predicted **water vapor transmission rate (WVTR)** of polymers, built to speed up the discovery of encapsulation materials for **perovskite solar cells (PSCs)**.

The polymer structures (P-SMILES) come from the **PI1M** benchmark database (Ma & Luo, *J. Chem. Inf. Model.* 2020). This repository adds **WVTR values predicted by our own machine-learning model** for each PI1M polymer.

> **Status:** release in progress. Files and links will be added step by step.

---

## Overview

Perovskite solar cells are highly efficient but degrade quickly in humid air. Good polymer encapsulation can slow this down, but measuring WVTR experimentally for many candidate polymers is slow and expensive.

This repository provides:

- **A curated experimental database** of ~570 polymer formulations with measured WVTR values and the conditions they were measured at (temperature, relative humidity, thickness). The data was collected from the literature (2011-2026) and from polymer handbooks. It was used to train the model.
- **A trained XGBoost regression model** that predicts WVTR from polymer structure and environmental conditions.
- **Predicted WVTR values for the ~1 million polymers in PI1M.** To our knowledge, this is one of the largest predicted-WVTR resources for PSC encapsulation materials.
- **All analysis code**: preprocessing, feature generation, model training, evaluation and interpretation (SHAP).

## Source of the polymer structures: PI1M

[PI1M](https://github.com/RUIMINMA1996/PI1M) is a benchmark database of ~1 million polymer structures, published by Ruimin Ma and Tengfei Luo. A generative model was trained on ~12,000 polymers from PolyInfo, and that model then generated the PI1M structures. The polymers are stored as **p-SMILES**, where `*` marks the connection points of the repeat unit.


## Acknowledgements

This work was carried out within an **SNSF Scientific Exchanges** project between **K. N. Toosi University of Technology** (Tehran, Iran) and the **ZHAW Zurich University of Applied Sciences** (Switzerland).

- Dr. Mahmoud Samadpour, K. N. Toosi University of Technology
- Prof. Dr. Wolfgang Tress, ZHAW

We thank Ruimin Ma and Tengfei Luo for making PI1M publicly available.

## License and terms of use

- **Data:** the PI1M structures are provided by their authors for **academic purposes only**. The predicted dataset in this repository builds on PI1M and is therefore also released **for academic, non-commercial use only.
