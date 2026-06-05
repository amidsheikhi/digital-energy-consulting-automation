# Digital Building Energy Consulting Automation Suite

This repository contains a dual-script automation pipeline designed to replace manual data entry slips with high-fidelity, code-compliant thermodynamic calculations.

## 🛠️ Repository Structure & Scripts

### 1. Building Envelope Calculation & Data Input Module
* **File Name:** `[Insert_Your_First_File_Name_Here]` (e.g., `energy_input_calculation.ipynb`)
* **Purpose:** Maps architectural parameters directly into an object-oriented Python algorithm to eliminate manual translation and rounding errors before individual remediation roadmaps (iSFP) are generated.
* **Outputs:** Automates the continuous linear heat flux formula to output precise transmission heat loss coefficients ($H_T = 97.36 \text{ W/K}$) and specific building envelope target values ($H_T' = 0.325 \text{ W/(m²·K)}$) in strict compliance with the German Building Energy Act (GEG)[cite: 2].

### 2. Systemic Thermal Flow Visualizer (MFA)
* **File Name:** `[Insert_Your_Second_File_Name_Here]` (e.g., `sankey_mfa_visualizer.ipynb`)
* **Purpose:** Implements Industrial Engineering Material Flow Analysis (MFA) principles to model the building envelope as an open thermodynamic system[cite: 2].
* **Outputs:** Uses Plotly script configurations to construct interactive Sankey diagrams, mapping open thermodynamic linkages to show exactly where structural heat dissipation occurs—helping teams instantly identify the highest-ROI retrofits[cite: 2].

## 📊 Core Standards Target Matrix
* **Regulatory Compliance:** Gebäudeenergiegesetz (GEG), DIN V 18599[cite: 2].
* **Quality Assurance Benchmarks:** VDI 2519 FMEA Matrix tracking against DIN 4108 Beiblatt 2[cite: 2].
