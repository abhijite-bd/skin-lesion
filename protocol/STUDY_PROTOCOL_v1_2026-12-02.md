# Study protocol — HAM10000 skin-lesion classification (frozen before results)

**Version:** 1.0  **Frozen on:** 2026-12-02 (Asia/Dhaka), before any result of the experiments below was seen.
**Target journal:** Applied Computational Intelligence and Soft Computing (Wiley).
**Rule:** every number in the paper comes from a completed run listed here or in the earlier verified runs (Main v2, Ablation v2, CV v2, External, Novel Main, Novel CV). Deviations from this protocol are reported as deviations.

## 1. Data (fixed)
- **Development data:** HAM10000 (10,015 dermoscopic JPEGs, 7 classes: akiec, bcc, bkl, df, mel, nv, vasc).
- **Split (unchanged from all earlier runs):** lesion-level stratified split, train 7,145 / validation 1,429 / test 1,441 images, 0 shared lesions; 5-fold lesion-grouped CV folds identical to CV v2.
- **External test set (never used for training or any choice):** ISIC 2019 training images that are not in HAM10000 (excluded by image ID incl. `_downsampled`, and by `HAM_` lesion IDs), SCC and UNK removed → 14,885 images (BCN 11,982; MSK 2,074; other 829), labels mapped to the 7 HAM classes.
- **Lesion masks (explainability only, never for training):** public HAM10000 segmentation masks matched by image ID; masks covering >95 % of the image are excluded as non-delineating.

## 2. Experiment A — resolution / backbone study (notebook `HAM10000_Resolution_Study.ipynb`)
- **Configurations (all pre-declared, all reported):** ImageNet EfficientNetB0 + GAP head at 224, 320, 384, 448 px; ImageNet EfficientNetB3 + GAP head at 300 px.
- **Training (identical for all):** images loaded once at 448 px and resized with anti-aliasing to the target size; class-balanced batch sampling (online random over-sampling); augmentation = flips + transpose, random resized crop 0.8–1.0, brightness/contrast/saturation jitter, hue ±0.03; phase 1 head only 3 epochs (Adam 1e-3), phase 2 full fine-tuning ≤30 epochs (Adam 1e-4, BatchNorm frozen, ReduceLROnPlateau ×0.5/3, EarlyStopping patience 6 on validation loss, best weights restored); batch 32 (16 only if GPU memory is insufficient, recorded); seed 42; mixed precision.
- **Test-time augmentation (pre-declared):** average of 4 views (identity, horizontal flip, vertical flip, both). Results reported with and without TTA.
- **Selection rule (validation only):** the configuration with the highest **validation balanced accuracy (with TTA)** is the "selected configuration"; ties (difference < 0.005) go to the cheaper configuration. Test and external results of *all* configurations are reported regardless.
- **Comparisons:** every configuration vs EfficientNetB0-224 on the test split and on the external set: exact McNemar (accuracy) and paired bootstrap (1,000 resamples) 95 % CI of the difference in balanced accuracy and macro-F1. No other comparisons are declared confirmatory.

## 3. Experiment B — calibration (same notebook)
- Temperature scaling fitted on the validation split only (minimise NLL).
- Reported on test and external, before/after scaling: ECE (15 equal-width bins), Brier score, NLL; reliability diagrams for the selected configuration.

## 4. Experiment C — quantitative explainability (same notebook, HAM test split)
- Grad-CAM on the last convolutional stage (`top_activation`) for the predicted class.
- **Lesion focus:** fraction of Grad-CAM energy inside the lesion mask vs the mask's area fraction (chance level); pointing-game hit rate (CAM maximum inside the mask); reported overall, per class and for correct vs incorrect predictions.
- **Faithfulness:** deletion curve on a fixed random subset of 300 test images — pixels removed (set to the image mean colour) in order of Grad-CAM importance in 10 % steps; area under the predicted-class probability curve (lower = more faithful) vs random-order deletion.

## 5. Experiment D — near-duplicate audit (same notebook)
- 64-bit difference hash (dHash) of every image; Hamming distance between every HAM10000 image and every external image, and between HAM test and HAM train images of different lesions. Counts at distances 0, 2, 4, 6 reported; the closest pairs are shown for visual inspection. Any confirmed duplicate is removed from the external set and results are recomputed.

## 6. Experiment E — foundation-model baseline (notebook `HAM10000_MONET_Baseline.ipynb`)
- MONET (CLIP ViT-L/14, public weights) as a frozen feature extractor; multinomial logistic regression (class_weight = balanced) with the regularisation strength chosen on the validation split (balanced accuracy); same split, same test and external sets, same metrics and CIs.

## 7. Experiment F — 5-fold CV of the selected configuration
- Same 5 lesion-grouped folds; each fold model also evaluated on the external set; mean ± SD; paired t-test and Wilcoxon across folds and pooled McNemar vs the existing EfficientNetB0-224 CV.

## 8. Metrics (all experiments)
Accuracy, balanced accuracy (primary), macro-F1, macro one-vs-rest AUC, per-class recall (melanoma recall highlighted), 95 % bootstrap CIs (1,000 resamples), mean max-probability (confidence).

## 9. What will NOT be done
- No configuration, threshold or hyper-parameter is chosen using test or external results.
- No new architectures are added after seeing these results unless declared in a new protocol version and evaluated on new, untouched data.
