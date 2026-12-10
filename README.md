# Patient-disjoint benchmarking of retinal OCT classification (OCTDL)

Code accompanying the manuscript submitted to the Journal of Medical Imaging.

## Data
OCTDL (Kulyabin et al., Scientific Data 2024), CC BY 4.0, not redistributed here:
- Zenodo: https://doi.org/10.5281/zenodo.10839556
- IEEE DataPort: https://doi.org/10.21227/fpvs-8n55

## Notebooks (run on Google Colab or Kaggle with a GPU)
| File | Content |
|---|---|
| code_repo/notebooks/01_centralized_B3_CBAM_cv_heldout_ablation_xai.ipynb | EfficientNet-B3 + CBAM, five patient-grouped folds, 280-image held-out set, fold-0 ablation, Integrated Gradients and occlusion maps |
| code_repo/notebooks/02_federated_FedAvg_FedProx_B0.ipynb | Eight-client federated simulation (IID and Dirichlet non-IID), FedAvg and FedProx, per-round logs, calibration |
| code_repo/notebooks/03a to 03d (baselines) | DenseNet-121, ResNet-50, ViT-B/16 and ConvNeXt-Base, fine-tuned on the same five patient-grouped folds |

Outputs are saved inside the notebooks.

## Notes
- Patient identifiers are derived from file names. Folds use StratifiedGroupKFold (seed 42).
- Grad-CAM++ could not be attached to the nested backbone and produced no maps. It is not reported.
- The four baselines were trained on the same folds as the main model. Their recipes differ from the main model (see Table 3 of the manuscript).

## License
MIT (see the license file).
