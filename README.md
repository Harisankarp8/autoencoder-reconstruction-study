# Autoencoder Reconstruction Study

PyTorch experiments in image reconstruction with convolutional, memory-augmented, and hierarchical autoencoders.

**GitHub topics:** `pytorch`, `autoencoder`, `image-reconstruction`, `computer-vision`, `mnist`

## Methodology

- `AE_MemAE_with_Hierarchical_Extension.ipynb` defines a strided convolutional encoder with transposed-convolution decoding and a MemAE that retrieves learned memory vectors with softmax weights. Its demo trains the hierarchical model using Adam and mean squared reconstruction error, then plots originals and reconstructions. The hierarchical encoder uses multiscale features, channel gating and skip connections. The notebook defines the baseline and MemAE without running a complete side-by-side benchmark.
- `HAE&MemAE.ipynb` retains exploratory DAGM experiments, including a reconstruction-error histogram and filter-width, loss and regularization sweeps. Training explores MSE, L1 and an SSIM-style loss. The thresholds use per-image reconstruction MSE.

## Installation

From the repository root in PowerShell, use a Python environment that supports the listed packages.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Versions are unpinned. Runtime and version compatibility have yet to be tested.

## Data and execution

Run `.\.venv\Scripts\python.exe -m jupyter notebook` and open the comparison notebook first. It uses grayscale 128 × 128 inputs and falls back to the official train and test splits of MNIST via torchvision. The loader can download MNIST to `data/mnist` when run. To use an authorized local ImageFolder dataset, place it in `data/dagm`. [torchvision MNIST documentation](https://pytorch.org/vision/stable/generated/torchvision.datasets.MNIST.html)

The exploratory notebook references the DAGM 2007 dataset via KaggleHub. Its optional download cell requires configured Kaggle access where applicable. The ImageFolder cells read `data/dagm`, so place the authorized dataset there before running them. The original notebook had Kaggle and hosted-environment absolute paths. [Referenced DAGM dataset](https://www.kaggle.com/datasets/bassam165/dagm-2007-industrial-defect-detection-dataset)

## Historical results and limitations

The comparison notebook contains no saved comparative scores. The exploratory notebook prints 95.00% for multiple configurations. Its evaluator labels the highest roughly five percent of its evaluation errors as anomalies using a percentile computed on that same set. Training and evaluation loaders also point to the same ImageFolder root, and folder-class indices are compared directly with binary predictions. The historical values provide no validated defect-detection result. There was no rerun.

## Follow-up work

Use separate normal training, calibration and labeled test sets, verify the class-to-anomaly mapping, and run each architecture under a common reconstruction protocol. Report defect metrics only after independent evaluation.
