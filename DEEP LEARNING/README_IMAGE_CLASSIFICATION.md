
# Image Classification — Transfer Learning and Fine-Tuning with VGG16

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-Image%20Classification-blue)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-VGG16-orange)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

## Overview

This project explores multiclass image classification using Convolutional Neural Networks (CNNs), Transfer Learning and Fine-Tuning.

The main objective is to compare three different Deep Learning approaches:

- A custom CNN trained from scratch.
- Transfer Learning using a pre-trained VGG16 model with frozen convolutional layers.
- Fine-Tuning using a pre-trained VGG16 model with trainable convolutional layers.

The project analyzes how pre-trained visual representations can improve classification performance when limited training data is available per category.

Developed as part of the Master's Degree in Applied Artificial Intelligence at Instituto Europeo de Posgrado (IEP).

## Objectives

- Develop a multiclass image classification system.
- Implement a custom Convolutional Neural Network.
- Reuse pre-trained ImageNet features through Transfer Learning.
- Implement Fine-Tuning of a pre-trained architecture.
- Compare different model training strategies.
- Analyze model accuracy, loss and overfitting.
- Understand the advantages and limitations of pre-trained models.

## Dataset

The project uses the Caltech 101 object categories dataset.

The dataset is organized into separate training and validation directories, containing images from 101 object categories.

| Characteristic | Value |
|---|---:|
| Total images | 8,677 |
| Training images | 6,907 |
| Validation images | 1,770 |
| Object categories | 101 |
| Input image size | 224 × 224 |
| Color channels | 3 (RGB) |

The relatively small number of images per category makes this dataset particularly suitable for exploring Transfer Learning.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Programming and model development |
| TensorFlow | Deep Learning framework |
| Keras | Neural network architecture and training |
| VGG16 | Pre-trained convolutional architecture |
| ImageNet | Source of pre-trained model weights |
| ImageDataGenerator | Image loading and preprocessing |
| Google Colab | Interactive experimentation and GPU acceleration |

## Methodology

### 1. Image Preprocessing

Images are loaded directly from class-specific directories using Keras ImageDataGenerator.

The preprocessing pipeline includes:

- Image resizing to 224 × 224 pixels.
- Pixel normalization to the range [0, 1].
- Categorical label encoding.
- Batch generation.
- Random shuffling.

| Parameter | Value |
|---|---:|
| Training batch size | 32 |
| Validation batch size | 16 |
| Input shape | 224 × 224 × 3 |
| Classification mode | Categorical |

### 2. CNN Trained from Scratch

A custom convolutional architecture is implemented using the Keras Sequential API.

| Layer | Configuration |
|---|---|
| Conv2D | 32 filters, 3 × 3, ReLU |
| MaxPooling2D | 2 × 2 |
| Conv2D | 64 filters, 3 × 3, ReLU |
| MaxPooling2D | 2 × 2 |
| Conv2D | 64 filters, 3 × 3, ReLU |
| Flatten | Feature vector |
| Dense | 512 neurons, ReLU |
| Dropout | 0.5 |
| Dense | 101 neurons, Softmax |

The model learns visual representations directly from the training dataset without using pre-trained weights.

Training configuration:

- Optimizer: Adam.
- Loss function: categorical cross-entropy.
- Evaluation metric: accuracy.
- Training epochs: 20.

### 3. Transfer Learning with VGG16

The VGG16 architecture is initialized using pre-trained ImageNet weights.

The original classification layers are removed using `include_top=False`.

All layers of the pre-trained convolutional base are frozen, preserving the visual representations learned during ImageNet training.

A custom classification head is added:

- Flatten layer.
- Dense layer with 512 neurons and ReLU activation.
- Dropout layer with a rate of 0.5.
- Dense output layer with 101 neurons and Softmax activation.

| Hyperparameter | Value |
|---|---:|
| Pre-trained weights | ImageNet |
| Convolutional base | Frozen |
| Learning rate | 0.0001 |
| Optimizer | Adam |
| Training epochs | 20 |
| Dropout | 0.5 |

Only the newly added classification layers are trained.

### 4. Fine-Tuning with VGG16

A separate VGG16 model is initialized using pre-trained ImageNet weights.

Unlike the previous approach, all convolutional layers are made trainable.

The same custom classification head is used, while a lower learning rate is applied to reduce the risk of excessively modifying pre-trained representations.

| Hyperparameter | Value |
|---|---:|
| Pre-trained weights | ImageNet |
| Convolutional base | Trainable |
| Learning rate | 0.00001 |
| Optimizer | Adam |
| Training epochs | 20 |
| Dropout | 0.5 |

This approach allows the entire network to adapt to the target image classification problem.

## Deep Learning Workflow

```mermaid
flowchart TD
    A[Image Dataset] --> B[Image Preprocessing]
    B --> C[Training and Validation Generators]
    C --> D[CNN from Scratch]
    C --> E[VGG16 Transfer Learning]
    C --> F[VGG16 Fine-Tuning]
    D --> G[Model Training]
    E --> H[Frozen Convolutional Base]
    F --> I[Trainable Convolutional Base]
    H --> J[Custom Classification Head]
    I --> K[Custom Classification Head]
    J --> L[Model Training]
    K --> M[Model Training]
    G --> N[Performance Evaluation]
    L --> N
    M --> N
    N --> O[Model Comparison]
```

## VGG16 Classification Architecture

```mermaid
flowchart TD
    A[Input Image 224 x 224 x 3] --> B[VGG16 Convolutional Base]
    B --> C[Flatten]
    C --> D[Dense 512 - ReLU]
    D --> E[Dropout 0.5]
    E --> F[Dense 101 - Softmax]
    F --> G[Predicted Object Category]
```

The convolutional base extracts visual features, while the custom classification head maps these features to the 101 target categories.

## Results

The following results were recorded in the original notebook:

| Model | Accuracy | Loss |
|---|---:|---:|
| CNN from Scratch | 52.32% | 3.0725 |
| VGG16 Transfer Learning | 89.60% | 0.4155 |
| VGG16 Fine-Tuning | 88.31% | 0.4959 |

Transfer Learning achieved the best recorded performance, improving classification accuracy by approximately 37.29 percentage points compared with the CNN trained from scratch.

Fine-Tuning also achieved strong classification performance, although its final accuracy was slightly lower than that of the frozen VGG16 model.

These results were obtained using the validation dataset, which was also used during training. They should not be interpreted as independent test performance.

## Model Comparison

### CNN from Scratch

The custom CNN achieved approximately 52% accuracy.

Training a model from scratch requires learning both low-level visual features and higher-level object representations directly from the available dataset.

The limited number of training images per category restricts the effectiveness of this approach.

### Transfer Learning

The frozen VGG16 model achieved approximately 90% accuracy.

Reusing visual representations learned from ImageNet significantly improved classification performance compared with the custom CNN.

This approach also reduces the number of trainable parameters.

### Fine-Tuning

The fully trainable VGG16 model achieved approximately 88% accuracy.

Although training accuracy reached very high values, validation accuracy remained lower, indicating potential overfitting.

The results suggest that preserving pre-trained visual representations may be more effective than updating the entire convolutional architecture for this particular dataset and training configuration.

## Conclusions

The experiment highlights the effectiveness of Transfer Learning for image classification tasks with limited training data per category.

The frozen VGG16 architecture achieved the highest recorded accuracy and the lowest evaluation loss.

Fine-Tuning did not improve performance in this experiment, demonstrating that increasing the number of trainable parameters does not necessarily lead to better generalization.

The results emphasize the importance of selecting an appropriate training strategy based on dataset size, computational resources and model complexity.

## How to Run

### 1. Install Dependencies

```bash
pip install -r requirements_image.txt
```

### 2. Prepare the Dataset

Obtain the Caltech 101 image dataset and organize the images into training and validation directories.

The expected directory structure is:

```text
101_ObjectCategories/
├── train/
│   ├── category_1/
│   ├── category_2/
│   └── ...
└── val/
    ├── category_1/
    ├── category_2/
    └── ...
```

The prepared dataset is not included in the repository.

### 3. Open the Notebook

[Practica_3_Deep_Learning.ipynb](./Practica_3_Deep_Learning.ipynb)

The original notebook was developed in Google Colab.

GPU acceleration is recommended.

### 4. Configure the Dataset Path

Update the `PATH` variable to match the location of the prepared dataset.

When running locally, remove or adapt the Google Drive mounting instructions.

### 5. Train and Evaluate the Models

Execute the image classification section of the notebook sequentially to train and compare the three architectures.

An internet connection is required to download the pre-trained VGG16 weights if they are not already cached.

## Key Skills Demonstrated

- Computer Vision.
- Multiclass image classification.
- Convolutional Neural Networks.
- Transfer Learning.
- Fine-Tuning.
- Pre-trained neural network architectures.
- TensorFlow and Keras.
- Image preprocessing.
- Neural network regularization.
- Hyperparameter configuration.
- Comparative model evaluation.
- Overfitting analysis.

## Limitations and Future Improvements

- Introduce an independent test dataset.
- Apply VGG16-specific input preprocessing.
- Implement Data Augmentation.
- Use progressive layer unfreezing for Fine-Tuning.
- Replace Flatten with Global Average Pooling.
- Implement Early Stopping and Model Checkpointing.
- Optimize learning rates and batch sizes.
- Analyze per-class precision, recall and F1 score.
- Generate confusion matrices.
- Introduce model explainability using Grad-CAM.
- Compare alternative architectures such as ResNet, EfficientNet and MobileNet.
- Save and export trained models.
- Develop an interactive image classification application.
- Improve dependency management and reproducibility.

## Project Status

Completed academic project focused on Computer Vision, Transfer Learning and comparative Deep Learning experimentation.
