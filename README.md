# Cats vs. Dogs Image Classification with VGG16

This Colab notebook demonstrates a binary image classification task using the Cats vs. Dogs dataset from TensorFlow Datasets. It utilizes a pre-trained VGG16 model as a feature extractor, followed by a custom classification head.

## Project Overview

The goal of this project is to classify images as either 'cat' or 'dog' using transfer learning with the VGG16 architecture.

## Dependencies

This notebook requires the following libraries:

*   `tensorflow`
*   `tensorflow_datasets`
*   `keras`

These can typically be installed via pip:
```bash
pip install tensorflow tensorflow-datasets keras
How to Run
Load Data: The notebook starts by loading the cats_vs_dogs dataset from TensorFlow Datasets.
Preprocess Data: Images are resized to 224x224 pixels and normalized.
Model Setup: A pre-trained VGG16 model (without its top classification layer) is loaded. Its layers are frozen to prevent retraining.
Custom Head: A custom classification head with Flatten, Dense, and Dropout layers is added on top of the VGG16 base.
Compile & Train: The model is compiled with the Adam optimizer and binary cross-entropy loss, then trained on the prepared dataset.
Simply run all cells in the Colab notebook sequentially to execute the entire pipeline, from data loading to model training.

Results
The training process will output accuracy and loss metrics for both the training and validation sets over the specified number of epochs. Due to an intentional KeyboardInterrupt in the provided notebook state, the training might not have completed all epochs. ```


[ ]
