# Beyond the Prediction: Does AI Really Look at the Disease?

A model can reach a high accuracy and still learn the wrong thing. This project asks what a CNN uses to separate **cataract** eyes from **normal** eyes: general image properties (brightness, contrast, sharpness, color) or something closer to the lens itself.

## Research question

> Can simple image features separate cataract from normal eyes, and what does that tell us about what a deep model like ResNet50 relies on?


## Dataset

[Cataract Image Dataset](https://www.kaggle.com/datasets/nandanp6/cataract-image-dataset) (Kaggle, `nandanp6`), two classes: `cataract` and `normal`, already split into `train` and `test`.


## What the notebook does

| Section | Content |
|---|---|
| 1. Setup | GPU check, dataset download |
| 2. Data audit | Exact duplicates (MD5), near-duplicates between train and test (average hash), removal of leaked test images, train/validation split, augmentation of the training set |
| 3. Simple baseline | Six features per image (brightness, contrast, sharpness, mean R/G/B), Mann-Whitney tests, Logistic Regression, Random Forest |
| 4. ResNet50 | ImageNet weights, frozen backbone, new last layer, 10 epochs, best epoch chosen on validation F1 |
| 5. Test results and image changes | Test evaluation, then blur, brightness, contrast and JPEG changes applied to the test images, one change at a time |
| 6. Grad-CAM | Heatmaps for 8 test images, original and blurred |
| 7. Modern encoders | DINOv2 and SigLIP 2 as frozen encoders with Logistic Regression, and SigLIP 2 zero-shot with text prompts, tested with the same image changes |
| 8. Final figures | Model comparison, confusion matrices, ROC curves, sensitivity heatmap, all test predictions, ResNet50 mistakes with Grad-CAM |
| 9. Summary | Results table, limitations, conclusion |

### Data audit in numbers

- 612 images in the original files. 182 (about 30%) were exact copies of another file, leaving 430.
- 54 groups of copies had files in both `train` and `test`, so the original test set was not independent of the training set.
- 4 more test images matched a train image by average hash (checked by eye, they are the same photo). After removing them: **426 images**.
- Most of the removed copies were cataract images: cataract went from 306 to 165 images, normal from 306 to 261.
- Final split: train 118 cataract + 180 normal, validation 30 + 45, test 17 + 36. The 62 augmented images (flip and small rotation) are added to the cataract class in `train` only.

## Results


| Model | Val accuracy | Test accuracy | Test F1 (cataract) |
|---|---|---|---|
| Logistic Regression (6 features) | 0.653 | 0.736 | 0.300 |
| Random Forest (6 features) | 0.720 | 0.698 | 0.333 |
| ResNet50 (frozen, new last layer) | 0.960 | 0.981 | 0.970 |
| DINOv2 + Logistic Regression | 0.947 | 0.943 | 0.914 |
| SigLIP 2 + Logistic Regression | 0.947 | 0.962 | 0.938 |
| SigLIP 2 zero-shot (no training) | 0.813 | 0.830 | 0.690 |

### Test accuracy under image changes

| Model | Original | Blur r=4 | JPEG q=20 |
|---|---|---|---|
| ResNet50 | 0.981 | 0.906 | 0.925 |
| DINOv2 + LR | 0.943 | 0.849 | 0.943 |
| SigLIP 2 + LR | 0.962 | 0.736 | 0.925 |
| SigLIP 2 zero-shot | 0.830 | 0.698 | 0.792 |

Brightness and contrast changes moved the three trained models only a little (accuracy between 0.887 and 0.981).

## Main findings

- **The six simple features are a weak reference.** None of them differs clearly between the classes (all Mann-Whitney p-values above 0.05), and both baselines are close to always predicting "normal".
- **ResNet50 is far above the baselines** (0.981 vs 0.736 and 0.698 test accuracy), so it uses something that the six features do not capture.
- **ResNet50 is stable under brightness and contrast changes** and loses some accuracy under strong blur and JPEG compression. This fits the data audit: brightness is almost the same in both classes (p = 0.37), so a brightness shortcut was not expected.
- **Grad-CAM is mixed.** In several cataract images the hot area is on or next to the lens. In others it is on the eyelid or on something that is not an eye (one cataract image is a before/after collage with text).
- **The modern encoders are not more robust.** SigLIP 2 and DINOv2 with a linear probe come close to ResNet50 on clean images, but they lose more under blur (SigLIP 2 the most).
- **SigLIP 2 zero-shot** reaches 0.830 without any training, but it depends strongly on the wording of the text prompt.


## Limitations

- Very small test set (53 images, 17 cataract), so differences of one or two images are noise.
- 7 of the 75 validation images match a train image (average hash), so validation scores and the choices made with them (best epoch, `C`, prompt) can be a little too optimistic. The test set has no such matches.
- The two classes look different in style. In the samples we looked at, cataract images are mostly clinical close-ups (some with a caption or text), and many normal images look like cosmetic or stock photos. A model could use photo style instead of the lens. We did not test this.
- Rotation leaves black corners that appear only in the augmented cataract images, so a model could learn them as a cue. We did not test this.
- All images are resized to 224x224 without keeping the aspect ratio.
- Blur and other changes can also remove real signs of the disease, so a drop in performance does not prove a shortcut.
- Grad-CAM is visual evidence only, and it was not applied to DINOv2 and SigLIP 2.
- DINOv2 and SigLIP 2 were trained on natural images, not on eye photos.

