# Brain Tumor Identification Desktop App

A desktop MRI classification application built with **Python and CustomTkinter** as part of an MS thesis implementation.

## Features

- Select one or multiple MRI images
- Thumbnail gallery with zoom/remove controls
- Automatic preprocessing to grayscale 200×200 images
- Wavelet, HOG, and CNN feature extraction
- CNN + Random Forest + SVM + KNN + Logistic Regression inference
- Accuracy-weighted soft-voting ensemble
- Tumor / Healthy prediction display
- Batch prediction summary

## Model Performance

The trained pipeline used by this application reported:

- **Validation ensemble accuracy: 97.50%**
- **Separate unseen-set ensemble accuracy: 97.17%** on 600 images

## Models

The `models/` folder contains the trained CNN, classical estimators, PCA transformers, and scalers used by the application. Each individual model artifact is below GitHub's 25 MB browser-upload limit.

## Run

```bash
pip install -r requirements.txt
cd src
python brain_tumor_identification.py
```

Raw MRI datasets are not redistributed in this public package. See `data/README.md`.

## Disclaimer

This is an academic research prototype and **not a clinical diagnostic system**.
