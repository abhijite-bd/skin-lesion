# Leakage-controlled, externally validated evaluation of dermoscopic skin-lesion classifiers (HAM10000 → ISIC 2019)

Code, frozen study protocol and result tables for the manuscript

> **A Leakage-Controlled Evaluation of Deep Learning Models for Dermoscopic Skin Lesion Classification on HAM10000 with External Validation on ISIC 2019**
> A. D. Barman, K. R. Roy, T. Sultana, A. K. Mandal, P. Bhowmik (submitted).

## What is in this repository
| Folder | Content |
|---|---|
| `protocol/` | Study protocol v1, frozen on 2026-12-02 before the resolution, MONET and 448-px CV experiments were run |
| `notebooks/1_from_scratch/` | From-scratch CNN-SE-SK, MobileNetV3-SE, EffNet-CBAM at 32/64/96 px, soft-voting and stacking ensembles (`Main_Run_v2`), attention/imbalance ablations (`Ablation_Run_v2`), 5-fold lesion-grouped CV (`CrossValidation_Run_v2`), deep + classical baselines (`Baselines_Run`) |
| `notebooks/2_pretrained_ablation/` | ImageNet-pretrained EfficientNetB0/DenseNet121 at 224 px and the CC-MSAF-Net ablation chain: hold-out (`Novel_Main`) and 5-fold CV (`Novel_CV`) |
| `notebooks/3_resolution_foundation/` | Pre-registered resolution/backbone study with TTA, calibration, Grad-CAM lesion-focus, deletion test and duplicate audit (`Resolution_Study`); MONET foundation-model linear probe + concept audit (`MONET_Baseline`); 5-fold CV of the selected configuration (`CV448`) |
| `notebooks/4_external/` | External evaluation of the from-scratch models on ISIC 2019 (non-HAM) images (`External_ISIC2019`) |
| `notebooks/5_revision/` | Revision experiments: the same EfficientNetB0 trained on an image-level vs a lesion-level split, three seeds (`Leakage_Experiment`); Grad-CAM, Grad-CAM++, Integrated Gradients, LIME and SHAP compared on lesion focus, pointing, deletion and a model-randomisation sanity check (`XAI_Comparison`) |
| `results/` | Summary tables (CSV/JSON) of every completed run (incl. `resolution_study_cv448/`), split/fold assignments, the external image list, the leakage audit, and the revision outputs (`revision_leakage/`, `revision_xai/`) with per-image predictions |

## Data (not redistributed)
* **HAM10000** — Tschandl et al., *Scientific Data* 5:180161 (2018). Kaggle: "Skin Cancer MNIST: HAM10000".
* **ISIC 2019 training set** (external test set; every HAM10000 image removed) — Kaggle: "ISIC_2019_challenge".
* **HAM10000 lesion segmentations** (explainability evaluation only) — Kaggle: "HAM10000 Lesion Segmentations".

Please respect the original licences/terms of use of these datasets.

## Leakage control
* One **lesion-level** split (train 7,145 / val 1,429 / test 1,441 images, no shared lesions) and one set of **5 lesion-grouped CV folds**, identical in every notebook (`results/splits/`).
* External set: ISIC 2019 training images minus all HAM10000 images (by image ID incl. `_downsampled`, and by `HAM_` lesion IDs), SCC/UNK removed → 14,885 images.
* Model selection, early stopping and calibration use the validation split only; the external set is never used for any choice.
* Duplicate audit: difference hash + MONET-embedding similarity (`results/leakage_audit/`).

## How to reproduce (Kaggle, GPU T4)
Each notebook is self-contained and finds its inputs under `/kaggle/input`. Turn **Internet ON** for notebooks that download ImageNet or MONET weights. Each notebook writes a `*_results.zip`.

| Order | Notebook | Inputs | Approx. time |
|---|---|---|---|
| 1 | `1_from_scratch/HAM10000_Main_Run_v2` | HAM10000 | 4.7 h |
| 2 | `1_from_scratch/HAM10000_Ablation_Run_v2` | HAM10000 | 5.0 h |
| 3 | `1_from_scratch/HAM10000_CrossValidation_Run_v2` | HAM10000 | 5.7 h (`FOLDS_TO_RUN` can be split) |
| 4 | `1_from_scratch/HAM10000_Baselines_Run` | HAM10000 | |
| 5 | `4_external/HAM10000_External_ISIC2019` | HAM10000, ISIC 2019, models zip of step 1 | 0.5 h |
| 6 | `2_pretrained_ablation/HAM10000_Novel_Main` | HAM10000, ISIC 2019 | 1.6 h |
| 7 | `2_pretrained_ablation/HAM10000_Novel_CV` | HAM10000, ISIC 2019 | ~4 h |
| 8 | `3_resolution_foundation/HAM10000_Resolution_Study` | HAM10000, ISIC 2019, lesion masks | 3.9 h |
| 9 | `3_resolution_foundation/HAM10000_MONET_Baseline` | HAM10000, ISIC 2019 | 0.2 h |
| 10 | `3_resolution_foundation/HAM10000_CV448` | HAM10000, ISIC 2019, lesion masks | ~1.3 h per fold |
| 11 | `5_revision/HAM10000_Leakage_Experiment` | HAM10000, ISIC 2019 | |
| 12 | `5_revision/HAM10000_XAI_Comparison` | HAM10000, lesion masks | |

Every notebook has a `SKIN_SMOKE_TEST=1` hook (environment variable) that runs the full pipeline on tiny settings for testing.

## Implementation notes
* Keras' `EfficientNetB0/B3` contain an internal rescaling layer and expect **0–255** inputs; `MobileNetV3Small` is used with `include_preprocessing=False` and BatchNorm momentum 0.99. Feeding [0,1] images to these backbones silently produces near-constant inputs.
* The CBAM head of the from-scratch EffNet-CBAM follows the original code base (average pooling for both channel descriptors, two MLPs, double sigmoid); the pretrained models use CBAM as in Woo et al. (2018).
* Software: TensorFlow 2.21 / Keras 3 (Kaggle image), scikit-learn, imbalanced-learn, XGBoost; MONET via PyTorch + Hugging Face Transformers (`chanwkim/monet`).

## Citation
Please cite the manuscript (details to be added on publication). Repository: https://github.com/abhijite-bd/skin-lesion

## Licence
Code: MIT (see `LICENSE`). Result tables: CC BY 4.0. Datasets: see the original sources.

## Figures and diagrams

- `figures/diagrams/study_design.drawio`, `figures/diagrams/cc_msaf_net.drawio`: editable draw.io sources of the study-design and CC-MSAF-Net diagrams (open with https://app.diagrams.net).
- `figures/paper/`: figures of the manuscript generated from the result files in `results/`.
