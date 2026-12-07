# Wheelchair Balance Learning — Multi-Subject Gyroscope Analysis

Analysis of wheelchair balance data collected from multiple subjects using **gyroscope sensors** and **Kinovea video analysis**.

## Overview

This project was developed as part of a biomedical engineering study at **JUNIA — Ingénierie Médicale et Santé** to evaluate the learning curve of wheelchair balance using quantitative metrics.

Two measurement methods are compared:
- **Gyroscope** (smartphone app) — angular velocity data integrated with the trapezoidal rule to compute inclination angle
- **Kinovea** (video motion analysis) — raw angle values extracted frame by frame from video recordings

## Notebook: `donnee_gyro_inclination.ipynb`

| Section | Content |
|---------|---------|
| 1 | Dependencies |
| 2 | Processing pipeline (gyroscope + Kinovea) |
| 3 | Visualisation functions |
| 4 | Subject data file registry |
| 5 | Automated analysis — all subjects |
| 6 | Cross-subject comparison chart |
| 7 | Detailed single-subject exploration |
| 8 | Observations |

## Method — Gyroscope Integration

Inclination is computed from angular velocity ω(t) via the **trapezoidal rule**:

```
Δθᵢ = −(ωᵢ + ωᵢ₊₁) / 2 × Δt
θ(t) = Σ Δθᵢ   (cumulative sum)
Inclination(t) = θ(t) − θ(0)   (relative to initial posture)
```

**Equilibrium zone** (gyroscope data): 8° ≤ inclination ≤ 45°

## Subjects

| Subject | File | Method |
|---------|------|--------|
| Dylan | `dylangyrofeuille.xls` | Gyroscope |
| Minette | `minetteaurelie.xls` | Gyroscope |
| Carelle | `carelle.xls` | Gyroscope |
| Ornella | `ornella.xls` | Gyroscope |
| Trésor | `tresor.xls` | Gyroscope |
| Van Mbourrou | `vanMbourrou.xls` | Gyroscope |
| Alice | `AliceDONNEEXCELKINO2.xlsx` | Kinovea |

## Running in Google Colab

1. Upload your `.xls` / `.xlsx` files to Colab (or mount Google Drive)
2. Update the `SUBJECTS` dictionary in Section 4 with your file paths
3. Run all cells

```python
from google.colab import drive
drive.mount('/content/drive')
```

## Key Outputs

- Per-subject **inclination curve** with equilibrium zone shaded
- **Comparative bar chart** — % time in equilibrium per subject
- Summary statistics table (duration, sampling frequency, % equilibrium)

## Related Project

For a more advanced gyroscope analysis using the **Phyphox** mobile app (higher precision, real-time streaming), see:  
👉 [`Codieye/phyphox-balance-analysis`](https://github.com/Codieye/phyphox-balance-analysis)

## Authors

- Aurélie Minette
- Cheikhou Ousmane Dieye
- Mourwa Said Ali

JUNIA — Ingénierie Médicale et Santé
