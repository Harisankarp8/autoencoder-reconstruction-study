# Autoencoder Reconstruction Study

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat) ![torchvision](https://img.shields.io/badge/torchvision-8A3B12?style=flat) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat)

A PyTorch study of convolutional, memory-augmented, and hierarchical autoencoders for grayscale image reconstruction, with exploratory industrial-image experiments.

[Workflow](#architecture-and-workflow) · [Run locally](#installation) · [Historical results](#historical-results)

## Problem

A compact image representation should retain enough structure for faithful reconstruction. The study explores how learned memory and multiscale skip connections change the reconstruction design.

## Objectives

- Document three distinct encoder–decoder designs.
- Use reconstruction samples and per-image errors to inspect model behavior.
- Identify what an independent anomaly evaluation would require.

## Key features

- Convolutional baseline with a strided encoder and transposed-convolution decoder.
- Memory-augmented model that retrieves learned vectors with softmax weights.
- Hierarchical model with multiscale features, channel gating, and skip connections.

## Technology stack

PyTorch and torchvision for models and image pipelines, NumPy and Matplotlib for analysis, and KaggleHub for the optional DAGM acquisition cell.

## Methodology

The comparison notebook resizes grayscale images to 128 × 128, defines all three models, and trains the hierarchical demo with Adam and mean squared error before plotting original and reconstructed images. The exploratory notebook inspects per-image MSE and tries different filter widths, MSE, L1, an SSIM-style loss, and regularization.

## Architecture and workflow

```mermaid
flowchart TD
    A["Grayscale images resized to 128 by 128"] --> B["Convolutional baseline"]
    A --> C["Memory-augmented encoder and learned dictionary"]
    A --> D["Hierarchical encoder with gated skip connections"]
    B --> E["Reconstructed image"]
    C --> E
    D --> E
    D --> F["Adam and MSE in the hierarchical demo"]
    E --> G["Visual reconstruction comparison"]
    E --> H["Per-image MSE in the exploratory notebook"]
```

## Repository structure

| File | Purpose |
|---|---|
| [`AE_MemAE_with_Hierarchical_Extension.ipynb`](AE_MemAE_with_Hierarchical_Extension.ipynb) | Architecture definitions and hierarchical reconstruction demo. |
| [`HAE&MemAE.ipynb`](HAE%26MemAE.ipynb) | Exploratory DAGM loss, filter-width, and regularization experiments. |
| [`requirements.txt`](requirements.txt) | Direct Python dependencies and Jupyter tooling. |
| [`.gitignore`](.gitignore) | Excludes local data, credentials, and generated artifacts. |

## Installation

From the repository root in PowerShell, create a virtual environment and install the [listed dependencies](requirements.txt).

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Dependency versions are unpinned. Runtime compatibility has yet to be verified.

## Usage

```powershell
.\.venv\Scripts\python.exe -m jupyter notebook
```

Open the architecture comparison notebook first. Its final demo trains the hierarchical model and displays paired images. The exploratory notebook optionally uses KaggleHub, but its ImageFolder cells still expect the local directory described below.

## Dataset and inputs

The comparison notebook falls back to torchvision MNIST under `data/mnist`, with the official train and test splits. Its alternative ImageFolder path is `data/dagm`. Place an authorized copy of the referenced DAGM 2007 images there for the exploratory notebook. [torchvision MNIST](https://pytorch.org/vision/stable/generated/torchvision.datasets.MNIST.html) · [Referenced DAGM dataset](https://www.kaggle.com/datasets/bassam165/dagm-2007-industrial-defect-detection-dataset)

## Historical results

| Experiment | Historical saved output | Interpretation |
|---|---|---|
| Architecture comparison | No saved comparative scores | The demo trains and visualizes the hierarchical model. |
| Exploratory DAGM configurations | 95.00% printed for multiple configurations | This is the exploratory evaluator’s output under the protocol described below. |

The historical output has yet to be independently reproduced.

## Known limitations

- The exploratory notebook uses the same ImageFolder root for training and evaluation.
- The anomaly threshold is the 95th percentile of errors from the evaluation set itself. Folder class indices are compared directly to binary predictions.
- The saved results do not validate defect detection.

## Future improvements

- Use separate normal training, threshold-calibration, and labeled test sets. Verify the class-to-anomaly mapping.
- Run all three architectures under the same reconstruction protocol and report independent anomaly metrics.

## Acknowledgements and attribution

MNIST is accessed through torchvision. DAGM data is attributed to the original dataset and the Kaggle distribution cited in the dataset section.
