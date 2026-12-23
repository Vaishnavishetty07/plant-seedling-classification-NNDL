# Plant Seedling Classification Using Convolutional Neural Networks (CNN)

## Project Overview

Plant Seedling Classification is a Deep Learning project developed to identify and classify different plant seedling species from images using **Convolutional Neural Networks (CNNs)**.

The model learns visual patterns and features from plant images to predict their corresponding species. The project demonstrates the application of Deep Learning and Computer Vision in agricultural image classification and automated plant identification.

This project was developed as part of the **Neural Networks and Deep Learning (NNDL)** course.

## Project Objectives

- Develop a CNN-based image classification model for identifying plant seedling species.
- Apply image preprocessing techniques to prepare data for model training.
- Extract relevant visual features using convolutional layers.
- Train the model to classify plant images into different species.
- Generate predictions for unseen images and export results in CSV format.

## Technologies and Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning Framework | TensorFlow, Keras |
| Image Processing | PIL (Pillow) |
| Data Processing | NumPy, Pandas |
| Machine Learning | Scikit-learn |
| Data Visualization | Matplotlib |
| Development Environment | Google Colab, Jupyter Notebook |

## Dataset

The project uses the **Plant Seedlings Classification Dataset** from Kaggle.

The dataset contains images of different plant seedling species, organized into separate directories for training and testing.

**Dataset:** [Plant Seedlings Classification – Kaggle](https://www.kaggle.com/c/plant-seedlings-classification)

## Methodology

### 1. Data Collection
- Downloaded the dataset using the Kaggle API.
- Loaded training and testing images from their respective directories.
- Extracted image paths and corresponding species labels.

### 2. Image Preprocessing
- Converted images into RGB format.
- Resized images to 128 × 128 pixels.
- Normalized pixel values to a range of 0 to 1.
- Encoded species labels into numerical values.
- Divided the training data into 80% training and 20% validation sets.

### 3. CNN Model Architecture

Developed a Sequential Convolutional Neural Network consisting of:

- Three convolutional layers with 32, 64, and 128 filters.
- ReLU activation functions for feature learning.
- Max Pooling layers for dimensionality reduction.
- A Flatten layer to convert extracted features into a one-dimensional representation.
- A fully connected Dense layer with 128 neurons.
- A Softmax output layer for multi-class classification.

### 4. Model Training

- Optimizer: Adam
- Loss Function: Categorical Cross-Entropy
- Training Epochs: 10
- Validation: 20% of the training dataset

### 5. Prediction and Evaluation

- Generated predictions for unseen test images.
- Identified the predicted plant species based on the highest output probability.
- Analyzed prediction confidence scores and class distribution.
- Evaluated model performance when labeled test data was available.

### 6. Model Saving and Output

- Saved the trained model in `.keras` format.
- Generated a `submission.csv` file containing image filenames and their predicted plant species.

## CNN Architecture

| Layer | Configuration |
|---|---|
| Convolutional Layer 1 | 32 filters, 3 × 3, ReLU |
| Max Pooling Layer 1 | 2 × 2 |
| Convolutional Layer 2 | 64 filters, 3 × 3, ReLU |
| Max Pooling Layer 2 | 2 × 2 |
| Convolutional Layer 3 | 128 filters, 3 × 3, ReLU |
| Max Pooling Layer 3 | 2 × 2 |
| Flatten Layer | Feature transformation |
| Dense Layer | 128 neurons, ReLU |
| Output Layer | Softmax activation |

## Project Structure

```text
plant-seedling-classification-NNDL/
│
├── seed-classifier.ipynb
├── README.md
├── LICENSE
└── sample_submission.csv
```

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/Vaishnavishetty07/plant-seedling-classification-NNDL.git
```

### 2. Navigate to the Project Directory

```bash
cd plant-seedling-classification-NNDL
```

### 3. Install Dependencies

```bash
pip install tensorflow numpy pandas scikit-learn matplotlib pillow
```

### 4. Open the Notebook

Open `seed-classifier.ipynb` using Google Colab or Jupyter Notebook.

### 5. Configure the Dataset

- Configure your Kaggle API credentials.
- Download the Plant Seedlings Classification dataset.
- Ensure the training and testing directories are available in the expected locations.

### 6. Execute the Notebook

Run the notebook cells sequentially to perform image preprocessing, model training, prediction, and result generation.

## Applications

- Automated plant species identification.
- Agricultural image classification.
- Plant monitoring and research.
- Computer Vision applications in smart agriculture.

## Future Enhancements

- Improve classification performance through hyperparameter tuning.
- Explore transfer learning architectures such as MobileNet and ResNet.
- Develop a web-based interface for image upload and plant species prediction.
- Extend the model to support additional plant categories.

## Author

**Vaishnavi Shetty**

- **GitHub:** [Vaishnavishetty07](https://github.com/Vaishnavishetty07)
- **LinkedIn:** [Vaishnavi Shetty](https://www.linkedin.com/in/vaishnavishetty04/)
- **Project Repository:** [Plant Seedling Classification Using CNN](https://github.com/Vaishnavishetty07/plant-seedling-classification-NNDL)

---

*An academic Deep Learning project demonstrating CNN-based image classification using Python and TensorFlow.*
