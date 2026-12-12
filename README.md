# AI Face Recognition and Verification System

An ongoing research and engineering project exploring face detection, face alignment, deep-learning embeddings, and 1:1 facial verification using Python, OpenCV, InsightFace, ArcFace, and PyTorch-compatible tooling.

> **Project status:** Research prototype in development. Dataset preparation and initial verification-pipeline tests have been completed. Real-dataset benchmark results are not yet published.

## Project goals

- Detect faces and extract facial landmarks.
- Align face images for consistent downstream processing.
- Generate normalized facial embeddings using a pretrained recognition model.
- Compare two enrolled, consenting samples using cosine similarity.
- Calibrate verification thresholds on validation identities.
- Evaluate performance on identity-disjoint test identities.
- Assess robustness under controlled image-quality changes.
- Document limitations, reproducibility, security, and privacy considerations.

## Current implementation

- Face detection using the SCRFD detector provided by InsightFace's `buffalo_l` package.
- Five-point facial landmarks and 112 × 112 face alignment.
- 512-dimensional normalized face embeddings.
- Cosine-similarity comparison and configurable verification thresholds.
- Threshold calibration utilities and verification metrics.
- Automated tests for detection inputs, embeddings, verification, and evaluation utilities.
- LFW dataset manifest and identity-disjoint development, validation, and test partitions.
- Sampled genuine/impostor pair manifests for research evaluation.

The LFW pair manifests are currently undergoing duplicate-pair and benchmark-integrity review. Benchmark results should not be treated as final until this review and the independent test evaluation are complete.

## Technology

- Python
- OpenCV
- InsightFace
- ONNX Runtime
- NumPy and Pandas
- scikit-learn
- Matplotlib
- pytest
- Google Colab

## Repository layout

```text
.
├── configs/
├── docs/
├── notebooks/
├── reports/
├── src/
│   ├── detection/
│   ├── evaluation/
│   ├── preprocessing/
│   └── recognition/
├── tests/
├── requirements.txt
└── README.md
```

## Getting started

The project is currently developed in Google Colab. The notebook workflow is being organized into separate stages for environment setup, face detection, embeddings, verification, and model evaluation.

For a local environment, create a virtual environment and install dependencies from `requirements.txt`. Review package and pretrained-model licensing before downloading or using any model weights.

## Dataset and model notes

This repository does not include the Labeled Faces in the Wild (LFW) images, private face images, facial embeddings, API credentials, or downloaded model weights.

Obtain datasets from their original distributors and follow the applicable access, attribution, research, and redistribution terms. The Kaggle LFW copy used during development indicates that its license is specified in the dataset description; verify those terms before reuse or redistribution.

InsightFace's source code and its pretrained model weights have distinct licensing terms. The pretrained `buffalo_l` weights are subject to non-commercial research restrictions. Do not use them in a commercial deployment without obtaining appropriate permission.

## Privacy and responsible use

This project is intended for controlled research and 1:1 verification of samples supplied by consenting participants. It is not designed to identify unknown people from public images or surveillance footage.

Facial images and face embeddings can constitute sensitive biometric data. Keep them out of source control, restrict access, apply retention controls, and obtain appropriate legal and ethical approval before collecting or processing personal biometric data. For deployments in the EU/EEA, assess GDPR requirements, including the rules for special-category biometric data.

## Testing

Run the current automated test suite from the repository root:

```bash
python -m pytest tests/ -v
```

The tests cover software behaviour and input validation. Passing tests do not establish real-world recognition accuracy or security.

## Research reporting

Final benchmark reports should state the dataset version, identity split, number of participants and pairs, model and detector versions, threshold-selection protocol, FAR, FRR, EER, ROC-AUC, confidence intervals, and robustness conditions. Keep the final test identities separate from all tuning decisions.

## Roadmap

- [x] Initial environment and project structure
- [x] Face detection and alignment module
- [x] Embedding extraction and cosine similarity
- [x] Verification and threshold utilities
- [x] LFW dataset manifest and identity-disjoint partitions
- [ ] Resolve duplicate-pair generation and complete pair-integrity audit
- [ ] Extract/cache embeddings for LFW benchmark images
- [ ] Run validation calibration and independent test evaluation
- [ ] Complete robustness experiments
- [ ] Build API and research dashboard
- [ ] Complete model card, methodology, privacy documentation, and release review

## Disclaimer

Research prototype only. No claim is made that this system is suitable for access control, law enforcement, employment, retail surveillance, or other high-impact decisions.
