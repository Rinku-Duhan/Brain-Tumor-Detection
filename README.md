# Brain Tumor Detection Using Deep Learning

This project focuses on detecting brain tumors from MRI images using a deep learning-based classification model. It utilizes medical imaging to identify and classify brain scans as either having a tumor (positive) or not (negative). The system is trained on a labeled dataset and aims to support early and accurate diagnosis of brain tumors through automated analysis.

Key Features:

* Binary classification of brain MRI scans into tumor-positive and tumor-negative categories.
* Deep learning model trained using CNN architecture for high accuracy and robustness.
* Uses annotated datasets with labeled images for training and validation.
* Visual inspection of results using model prediction and example images.
* Flexible setup using custom YAML configuration for dataset paths and class labels.

Technologies Used:

* Python
* TensorFlow / Keras or PyTorch (depending on your implementation)
* OpenCV
* NumPy
* Matplotlib
* Jupyter Notebook

Project Structure:

* brain\_tumor\_prediction.ipynb: Main notebook containing the model training, evaluation, and visualization.
* brain-tumor-detection-train.ipynb: Training-specific notebook to handle data augmentation, splitting, and preprocessing.
* data.yaml: Configuration file containing dataset directory structure and class labels.
* dataset/: Contains subfolders for training, validation, and testing images organized by class (e.g., 'positive', 'negative').
* image.png: Contains example MRI images showing comparisons between negative and tumor-affected cases.

How It Works:

1. Dataset contains MRI images categorized into 'positive' (with tumor) and 'negative' (without tumor).
2. Images are preprocessed (resized, normalized) before feeding into the CNN.
3. The model is trained using supervised learning on labeled images.
4. Evaluation is done on a validation set with accuracy and loss metrics.
5. Predictions are visualized on unseen data to verify model performance.

Requirements:

Install the required libraries using pip:

pip install tensorflow opencv-python matplotlib numpy

Usage:

1. Open the `brain_tumor_prediction.ipynb` notebook.
2. Ensure dataset path in `data.yaml` is correct or update as needed.
3. Run all cells to load data, train the model, and visualize results.
4. Optionally, use `brain-tumor-detection-train.ipynb` for extended training or experiments.

Notes:

* Ensure your dataset structure matches the paths provided in `data.yaml`.
* You can expand this model to perform multiclass classification for tumor types.
* The included image comparison shows healthy vs tumor-affected scans for visual understanding.

This project demonstrates how deep learning can assist in medical image analysis and early disease detection. It's a step toward building intelligent systems that support radiologists and doctors in critical diagnoses.
