# 🛰️ TerraVision — Multispectral Land-Cover Classification

![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Dataset](https://img.shields.io/badge/dataset-EuroSAT--MS%20(13--band)-green)
![Test accuracy](https://img.shields.io/badge/test%20accuracy-93.83%25-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)
![Kryvond Space](https://img.shields.io/badge/Kryvond-Space-purple)

**TerraVision** is a geospatial AI prototype by **Kryvond Space** that classifies
land cover from **13-band Sentinel-2 multispectral imagery** — not just RGB.
It predicts the land-cover class with confidence, computes real **NDVI**
(NIR B08 + Red B04), and renders coloured land-cover maps.

> Trained and tested on the **real EuroSAT multispectral dataset**
> (27,000 geo-referenced Sentinel-2 tiles, 10 classes). No synthetic data,
> no API keys.

![Land-cover simulation](simulation/landcover_simulation.png)

*Simulation on held-out test tiles: true colour → NDVI → predicted
land-cover map (61/64 tiles correct).*

## 📊 Results (real held-out test set)

Protocol: **stratified 70/15/15 train/validation/test split**, seed 42,
exact-duplicate tiles removed, validation-driven early stopping and
best-checkpoint selection, **test set evaluated exactly once**. No leakage.

| Split | Tiles |
|---|---:|
| Train | 18,900 |
| Validation | 4,050 |
| Test | 4,050 |

| Metric | Score |
|---|---:|
| **Test accuracy** | **93.83%** |
| Macro precision | 93.45% |
| Macro recall | 93.55% |
| Macro F1 | 93.49% |
| Best checkpoint | iteration 50 (val acc 93.53%, val log-loss 0.193) |

| Class | Precision | Recall | F1 | Test tiles |
|---|---:|---:|---:|---:|
| AnnualCrop | 0.959 | 0.929 | 0.944 | 450 |
| Forest | 0.998 | 0.996 | 0.997 | 450 |
| HerbaceousVegetation | 0.952 | 0.962 | 0.957 | 450 |
| Highway | 0.809 | 0.789 | 0.799 | 375 |
| Industrial | 0.921 | 0.957 | 0.939 | 375 |
| Pasture | 0.924 | 0.933 | 0.929 | 300 |
| PermanentCrop | 0.890 | 0.885 | 0.888 | 375 |
| Residential | 0.953 | 0.947 | 0.950 | 450 |
| River | 0.940 | 0.965 | 0.953 | 375 |
| SeaLake | 1.000 | 0.991 | 0.996 | 450 |

Full metrics: [`results/metrics.json`](results/metrics.json) ·
training log: [`results/train.log`](results/train.log)

![Training curves](results/training_curves.png)
![Confusion matrix](results/confusion_matrix.png)
![Per-class F1](results/per_class_f1.png)
![Sample predictions](simulation/sample_predictions.png)

## 🧠 Model

Two training paths, same data protocol:

1. **Shipped model** (`models/terravision_model.pkl`, 3.2 MB) — gradient-boosted
   trees over 91 spectral features per tile: per-band mean/std/percentiles for
   all 13 bands, spectral indices (NDVI, NDWI, NDBI, NDMI, EVI-proxy, BSI) and
   NIR texture. Trains on CPU in minutes; this is the model behind the results
   above.
2. **CNN** (`cnn.py`) — PyTorch convolutional network (13-channel input) for
   GPU training on Google Colab, with augmentation, cosine LR schedule and
   validation early stopping. Same 70/15/15 split.

Honest limits: tile-level classification, not pixel-level segmentation;
confidence is uncalibrated; EuroSAT is European top-of-atmosphere (L1C)
Sentinel-2 at 10 m, so other regions/sensors/processing levels will score
lower; a random split can place neighbouring areas in different splits, so
scores are optimistic for entirely new regions.

## 🚀 Quick start

### Local

```bash
git clone https://github.com/kryvondwebops-prog/terravision.git
cd terravision
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

python train.py                 # downloads EuroSAT-MS (~2.1 GB, md5-verified) + trains
python predict.py path/to/tile.tif
python app.py                   # Gradio demo (pip install -r requirements-app.txt)
```

### Google Colab

Open [`notebooks/TerraVision_Colab.ipynb`](notebooks/TerraVision_Colab.ipynb)
(Runtime → Change runtime type → T4 GPU for the CNN path).

### Predict output

```json
{
  "predicted_class": "PermanentCrop",
  "confidence": 0.9987,
  "probabilities": { "PermanentCrop": 0.9987, "Highway": 0.0003, "...": "..." },
  "ndvi": { "mean": 0.343, "min": 0.079, "max": 0.553 }
}
```

## 📦 Dataset

**EuroSAT** — Helber, Bischke, Dengel & Borth, *"EuroSAT: A Novel Dataset and
Deep Learning Benchmark for Land Use and Land Cover Classification"*,
IEEE JSTARS 2019 ([doi:10.1109/JSTARS.2019.2918242](https://doi.org/10.1109/JSTARS.2019.2918242)).

- Download: [Zenodo record 7711810](https://zenodo.org/records/7711810)
  (`EuroSAT_MS.zip`, 2.1 GB, md5 `091174add3c8e680a49244acf185b9f0`)
- Official repo: [github.com/phelber/EuroSAT](https://github.com/phelber/EuroSAT)
- 27,000 Sentinel-2 tiles, 64×64 px, 13 bands
  (B01, B02, B03, B04, B05, B06, B07, B08, B09, B10, B11, B12, B8A), 10 classes
- Dataset licence: MIT; Sentinel-2 data under the Copernicus open-access policy.
  The dataset itself is **not** redistributed in this repo (`data/` is gitignored).

## 🗂️ Repository structure

```
terravision/
├── terravision.py            # core: tile loading, NDVI/indices, features, predict
├── train.py                  # download + 70/15/15 split + train + graphs + simulation
├── cnn.py                    # PyTorch CNN (Colab/GPU path)
├── predict.py                # CLI inference on one 13-band GeoTIFF
├── app.py                    # Gradio demo
├── requirements.txt          # CPU model deps
├── requirements-cnn.txt      # + PyTorch
├── requirements-app.txt      # + Gradio
├── notebooks/
│   └── TerraVision_Colab.ipynb
├── models/
│   └── terravision_model.pkl # trained model (93.83% test accuracy)
├── results/                  # metrics.json, train.log, curves, confusion matrix, F1
├── simulation/               # land-cover map + NDVI + sample predictions
├── tests/                    # unit tests (pytest)
├── CITATION.cff
└── LICENSE                   # MIT
```

## 🧪 Tests

```bash
pip install pytest && python -m pytest -q   # 5 passed
```

## 🤝 Team

Built as a three-AI team project for Kryvond Space:

- **Claude** — architecture, multispectral protocol, bug/improvement review
- **ChatGPT** — builder code and prototype structure
- **Muse** — integration, real-data training, testing, graphs, simulation, repo

## 📄 Licence

MIT — see [`LICENSE`](LICENSE). Dataset © its authors under MIT; Sentinel-2
imagery via the Copernicus programme.
