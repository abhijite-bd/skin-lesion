XAI comparison on 300 HAM10000 test images with masks (seed 42); model pt_effnet_gap 224 px, lesion-level split seed 42 (retrained; test BA in test_predictions_explained_model.npz).
LIME samples 1000, SHAP evals 1000, IG steps 32, deletion steps 10.
Sanity check: classifier layer randomised, 50 images, Spearman rho at 56x56.
Hardware: Tesla T4 (x2 available, 1 used); TensorFlow 2.21.0; policy mixed_float16
