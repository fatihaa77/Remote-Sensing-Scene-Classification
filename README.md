# Remote Sensing Scene Classification

An academic computer vision project by Fatiha Arshad (HITEC University, Taxila), exploring transfer learning for aerial scene classification using six deep learning architectures.

## Dataset

The experiments use a custom 10,500-image, 12-class subset of NWPU-RESISC45, not the full 45-class benchmark. The categories are Airfield, Anchorage, Beach, Dense Residential, Farm, Flyover, Forest, Game Space, Parking Space, River, Sparse Residential and Storage Cisterns.

Original dataset reference: Cheng, Han and Lu, *Remote Sensing Image Scene Classification: Benchmark and State of the Art*, Proceedings of the IEEE, 2017. https://doi.org/10.1109/JPROC.2017.2675998

The custom dataset is referenced in the notebooks as Kaggle dataset `fatihaarshadd/nwpu-resisc45`. Its current availability and redistribution permissions have not been verified. Images are not redistributed here.

## Methodology

The notebooks explore ImageNet-pretrained models, image resizing and normalization, training augmentation, model fine-tuning, validation and classification metrics. See individual notebooks for exact settings.

## Historical results

| Model | Reported test accuracy | Test samples |
|---|---:|---:|
| [EfficientNet-B3](notebooks/efficientnet-b3.ipynb) | 99.52% | 1,050 |
| [ConvNeXt](notebooks/convnext.ipynb) | 99.33% | 1,050 |
| [RegNetY-8GF](notebooks/regnety-8gf.ipynb) | 99.33% | 1,050 |
| [Swin Transformer](notebooks/swin-vit.ipynb) | 98.95% | 1,050 |
| [DenseNet121](notebooks/densenet121.ipynb) | 98.10% | 1,050 |
| [ResNet50](notebooks/resnet50.ipynb) | 94.22% | 1,575 |

These are saved notebook outputs, not independently reproduced results. Different splitting methods were used, and ResNet50 uses a different test size. The results are descriptive, not a controlled ranking. Duplicate-image leakage and generalization have not been independently audited.

## Getting started

1. Install Python and create a virtual environment.
2. Install dependencies with `python -m pip install -r requirements.txt`. For GPU support, select compatible PyTorch and Torchvision builds from https://pytorch.org/get-started/locally/.
3. Obtain the original custom 12-class dataset, subject to its terms. Arrange images in one folder per class inside `data/NWPU_RESISC45/`.
4. Launch Jupyter from the repository root with `jupyter lab`.
5. Open a notebook and replace its original Kaggle dataset path with the absolute path to your local dataset folder (or attach the original dataset in Kaggle).
6. Run cells in order. Pretrained weights may require internet access. Training requires substantial compute; a CUDA GPU is recommended.

The notebooks retain original code and outputs. Dependencies are an unpinned starting list, not a verified environment lock. Model checkpoints and original split manifests are not supplied. Exact reproduction requires the original dataset and split conditions.

## Repository contents

- `notebooks/`: six original model experiments, including saved evaluation outputs.
- `results/historical_accuracy.csv`: summary transcribed from saved outputs.
- `requirements.txt`: dependencies.
- `.gitignore`: excludes datasets, checkpoints and local environment files.

## Status

Academic experiment archive; not a deployed application. Original report and presentation are kept outside this repository to avoid publishing student identifiers and third-party imagery without permission.
