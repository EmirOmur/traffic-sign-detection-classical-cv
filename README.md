# Traffic Sign Detection with Classical Computer Vision

A classical computer vision pipeline for detecting circular traffic signs in the German Traffic Sign Detection Benchmark (GTSDB).

The project studies Canny edge detection parameters and compares two circle-detection approaches implemented from scratch: the Hough Transform and RANSAC.

## Highlights

- Canny edge-detection parameter sensitivity analysis
- Hough circle detection implemented from scratch
- RANSAC circle fitting implemented from scratch
- IoU-based detection matching
- Precision, recall, F1-score, and PR-curve evaluation
- Runtime comparison
- Multi-scale detection and non-maximum suppression
- Failure-case analysis

## Methods

### Canny Edge Detection

Different threshold and Gaussian-blur configurations are evaluated using edge density and edge-level precision, recall, and F1-score.

### Hough Transform

Circle candidates are generated through gradient-guided voting in parameter space. Candidate circles are filtered using accumulator thresholds, three-dimensional non-maximum suppression, and circumference coverage.

### RANSAC

Circle hypotheses are estimated from randomly sampled edge-point triplets. Candidate models are ranked using their inlier support and geometric consistency.

## Dataset

This project uses the German Traffic Sign Detection Benchmark (GTSDB).

The dataset is not included in this repository. Place the files in the following structure:

```text
data/
├── images/
│   ├── img00.ppm
│   ├── img01.ppm
│   └── ...
└── gt.txt
```

Ensure that your use of the dataset complies with its original license and terms.

## Installation

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook traffic_sign_detector.ipynb
```

## Reported Results

The notebook reports the following results at an IoU threshold of 0.5:

| Method | Average IoU | Precision | Recall | F1-score | Runtime |
|---|---:|---:|---:|---:|---:|
| Hough | 0.520 | 0.514 | 0.279 | 0.362 | 0.45 sec/image |
| RANSAC | 0.012 | 0.005 | 0.015 | 0.008 | 15.40 sec/image |

Results may vary depending on the environment, dataset version, and random seed.

## Repository Structure

```text
.
├── traffic_sign_detector.ipynb
├── requirements.txt
├── .gitignore
├── LICENSE
└── data/
    └── README.md
```

## Limitations

- The detector focuses primarily on circular signs.
- Performance is sensitive to edge quality and parameter selection.
- RANSAC is computationally expensive in the current implementation.
- Background clutter can lead to false-positive circle candidates.

## Academic Integrity

This repository is shared for portfolio and educational purposes. Students taking a similar course should follow their institution's academic-integrity rules and must not submit this work as their own.
