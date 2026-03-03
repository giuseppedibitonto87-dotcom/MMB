# Multiscale and Multimodal Biocybernetics — Heart Failure Readmission Risk Stratification

> *Multiscale and Multimodal Biocybernetics — Master's Degree in Biomedical Engineering, Politecnico di Torino, A.A. 2025/26*

## Project

Design and specification of a **multimodal and multiscale framework** to estimate the probabilistic risk of **unplanned 30-day readmission** in Heart Failure (HF) patients, integrating three clinical data modalities:

- **EHR** (Electronic Health Records) — structured clinical data from MIMIC-IV
- **ECG** (12-lead ElectroCardioGram) — raw waveforms from MIMIC-IV-ECG
- **ECHO** (Echocardiography) — DICOM images from MIMIC-IV-Echo

## Architecture

```
MIMIC-IV (EHR) ──→ LASSO + XGBoost ──────────────────────────────────────────────┐
                                                                                   │
MIMIC-IV-ECG ────→ DWT Denoising + LSTM + Classification Head ──────────────────→ Weighted Soft Voting → 30-day Risk
                                                                                   │
MIMIC-IV-Echo ───→ U-Net ROI Segmentation + Radiomics + LASSO + XGBoost ──────────┘
```

Each branch outputs an independent probabilistic score; the three scores are combined via **decision-level fusion (weighted soft voting)**, with graceful degradation when a modality is missing.

## Technical Details

| Branch | Scale | Input | Methods |
|--------|-------|-------|---------|
| EHR | Macro (systemic) | Clinical features, labs, therapies | LASSO feature selection → XGBoost |
| ECG | Micro (electrophysiology) | Raw 12-lead waveforms, 500 Hz | DWT denoising, R-peak detection, beat segmentation → LSTM → classification head |
| ECHO | Meso (cardiac structure) | Transthoracic DICOM frames | U-Net segmentation (LV/LA/myocardium) → morpho-functional + radiomics features → LASSO → XGBoost |

## Key Features

- **Multimodal fusion**: combines systemic (EHR), high-temporal-resolution (ECG), and structural (ECHO) signals for a clinically comprehensive risk estimate
- **Missing modality handling**: automatic weight re-normalization when a modality is unavailable
- **Explainability (XAI)**: SHAP for EHR/ECHO branches, 1D saliency maps for ECG; enables clinician-interpretable attribution
- **Uncertainty quantification (UQ)**: entropy-based (EHR/ECHO), Monte Carlo Dropout (ECG), plus cross-modal disagreement flagging
- **Biocybernetic loop**: closed-loop architecture linking prediction → clinical action → data update, supporting iterative risk monitoring across the hospitalization and post-discharge phases

## Datasets

- [MIMIC-IV v3.1](https://physionet.org/content/mimiciv/3.1/) — EHR
- [MIMIC-IV-ECG v1.0](https://physionet.org/content/mimic-iv-ecg/1.0/) — ~800k 12-lead ECGs
- [MIMIC-IV-Echo v0.1](https://physionet.org/content/mimic-iv-echo/0.1/) — Echocardiographic exams

## Repository Structure

```
MMB/
└── report/
    └── HF3_re_DEF.pdf    # Full project report
```

> **Team:** Di Bitonto Giuseppe, Ejupi Eduard, Garofalo Nicolò, Buzit Marion
