# Results extracted from BISHNUPUR_FINAL_FILE.ipynb

## Dataset and preprocessing
- Eight monument classes.
- Initial RGB data generator: 320 training images and 79 validation images.
- Edge-preprocessed dataset: 399 images, represented as (399, 224, 224, 1).
- Input size: 224 x 224.
- Edge preprocessing: grayscale conversion, 5 x 5 Gaussian blur, Canny edge detection (thresholds 50 and 150), normalization by 255.

## Model experiments (keep results separate)
### Initial RGB-CNN experiment (10 epochs)
- Final training accuracy: 99.37%.
- Final validation accuracy: 93.67%.
- Best validation accuracy in the recorded epoch table: 94.94% (epoch 9).
- These results belong to the initial RGB model, not the later edge-based model.

### Edge-based CNN experiment (20 epochs)
- Final recorded training accuracy: 99.57%.
- Final recorded validation accuracy: 88.75% (epoch 20).
- Highest validation accuracy in the training log: 91.25% (epochs 17 and 19).
- The notebook's later classification_report evaluates 80 validation samples and reports 90.00% accuracy. This is a separately printed evaluation result; do not merge it with the epoch-20 val_accuracy.

## Classification report (edge-based model; 80 validation samples)
| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Dalmadal Canon | 0.9167 | 0.8462 | 0.8800 | 13 |
| Gardarja (Gate of Old Fort) | 0.9231 | 0.9231 | 0.9231 | 13 |
| Jor Bangla Temple | 0.7857 | 1.0000 | 0.8800 | 11 |
| Krishna Balaram Deul Temple | 0.8000 | 0.8889 | 0.8421 | 9 |
| Maleswar Temple | 1.0000 | 0.8333 | 0.9091 | 6 |
| Rasmancha | 1.0000 | 1.0000 | 1.0000 | 9 |
| Shyam Rai Temple | 0.8333 | 1.0000 | 0.9091 | 5 |
| Stone Chariot | 1.0000 | 0.7857 | 0.8800 | 14 |
| **Accuracy** | — | — | **0.9000** | **80** |
| Macro average | 0.9073 | 0.9096 | 0.9029 | 80 |
| Weighted average | 0.9116 | 0.9000 | 0.9002 | 80 |

## Demonstrated information retrieval outputs
- Jor Bangla Temple was predicted, and the notebook displayed its Wikipedia reference, Google Maps location and nearby monuments.
- Gardarja (Gate of Old Fort) was predicted in another example, and the notebook displayed its reference page, Google Maps location and nearby monuments.
- The notebook displays top-3 class predictions and an edge-feature visualization. No specific test-image confidence percentage is stated here because the saved text output does not provide a reliable numeric value.

## Files in this folder
- `rgb_cnn_accuracy_plot.png`: training/validation accuracy plot from the initial RGB experiment.
- `temple_prediction_edge_features_top3.png`: example original/edge/top-3 prediction visualization.
- `jor_bangla_retrieval_output.png`: Jor Bangla information retrieval visualization.
- `gardarja_retrieval_output.png`: Gardarja information retrieval visualization.
- `edge_cnn_multiclass_roc_curve.png`: multiclass ROC plot from the edge-based model.
