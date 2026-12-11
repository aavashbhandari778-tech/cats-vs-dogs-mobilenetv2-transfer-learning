# Cats versus Dogs Image Classification with MobileNetV2 Transfer Learning

A MobileNetV2 network pretrained on ImageNet is trained and fine-tuned to classify cat and dog images from the Asirra dataset.

![Python](https://img.shields.io/badge/python-3.13-blue) ![Licence](https://img.shields.io/badge/licence-MIT-green)

## Abstract

This project classifies images of cats and dogs with transfer learning. MobileNetV2, pretrained on ImageNet, is first trained with a frozen base and then fine-tuned on its top 30 layers, using the Cats vs Dogs (Asirra) dataset from TensorFlow Datasets (23,262 images). Images are resized to 224 × 224 and augmented inside the model with flips, rotation and zoom. On an 80 / 10 / 10 split (2,326 test images), both the frozen and the fine-tuned model reached a test accuracy of 0.9927, so fine-tuning did not improve this metric. No random seed is set, so results vary slightly between runs.

## Problem statement

The task is binary image classification: decide whether a photo shows a cat or a dog.

## Dataset

Cats vs Dogs (Asirra) [1], via TensorFlow Datasets (`cats_vs_dogs`, about 800 MB): 23,262 images. Licence: see source. Images are not redistributed here; see [`data/README.md`](data/README.md).

## Methodology

- MobileNetV2 pretrained on ImageNet [2]; images resized to 224 × 224.
- Augmentation inside the model: flip, rotation and zoom.
- Training with a frozen base, then fine-tuning of the top 30 layers of the base at learning rate 0.00001.

## Evaluation protocol

80 / 10 / 10 train / validation / test split (2,326 test images). Metrics: accuracy and confusion matrix.

## Results

Cell numbers count from 1.

Table 1. Results on held-out data, copied from the saved notebook outputs.

| Model | Result | Notebook cell |
|---|---|---|
| MobileNetV2, frozen base | Test accuracy 0.9927 | 12 |
| MobileNetV2, fine-tuned | Test accuracy 0.9927 | 17 |

![Cats vs dogs](figures/cats_dogs_confusion_matrix_fine_tuned.png)

Figure 1. Confusion matrix of the fine-tuned model on the test set (cell 17).

Not re-run on 11 Dec 2026: training needs a GPU, which the checking environment does not have. Results are from the saved run in Google Colab (T4 GPU).

## Discussion and limitations

- The frozen and fine-tuned models reached the same test accuracy; fine-tuning did not improve this metric.
- No random seed is set, so results vary slightly between runs.

## How to reproduce

1. Clone the repository and create an environment with Python 3.13.
2. `pip install -r requirements.txt`
3. Obtain the data as described in [`data/README.md`](data/README.md).
4. Run `notebooks/01_cats_vs_dogs_mobilenetv2_transfer_learning.ipynb` from top to bottom. The notebook downloads its data automatically (about 800 MB) and needs a GPU (Google Colab, T4).

## Project structure

```
cats-vs-dogs-mobilenetv2-transfer-learning/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── notebooks/
│   └── 01_cats_vs_dogs_mobilenetv2_transfer_learning.ipynb
├── data/
│   └── README.md
├── figures/
└── results/
    └── metrics.md
```

## References

1. Elson, J., Douceur, J. R., Howell, J., & Saul, J. (2007). Asirra: A CAPTCHA that exploits interest-aligned manual image categorization. In *Proceedings of the 14th ACM Conference on Computer and Communications Security (CCS)*. Association for Computing Machinery.
2. Sandler, M., Howard, A., Zhu, M., Zhmoginov, A., & Chen, L.-C. (2018). MobileNetV2: Inverted residuals and linear bottlenecks. In *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition* (pp. 4510–4520).

## Author

Aavash Bhandari, AI & Big Data, College of Global AI Convergence, Seoul Christian University.

## Licence

The code is released under the [MIT License](LICENSE). The images keep their own terms and are not included here.
