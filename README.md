Handwritten Character Recognition using EMNIST

Deep Learning Project
June 2025

Overview

This project focuses on building a handwritten character recognition system using the EMNIST Letters dataset. EMNIST is an extension of the classic MNIST dataset and includes handwritten alphabetical characters derived from NIST Special Database 19.

The goal of this project is to preprocess the dataset, train a neural network model, and evaluate its ability to correctly classify handwritten letters.

Background

The EMNIST dataset provides grayscale images of handwritten characters in a 28×28 pixel format, making it compatible with standard MNIST-based deep learning pipelines. Compared to digit-only datasets, character recognition introduces additional complexity due to similarities between letter shapes.

This project uses the Letters split of EMNIST, which contains balanced samples for all 26 English alphabets.

Note:
This project is actively being improved and refined. The current implementation focuses on correctness and clarity rather than heavy optimization.

Dataset

Dataset: EMNIST Letters

Total samples: 145,600

Classes: 26 (A–Z)

Image size: 28×28 grayscale

The dataset is publicly available and widely used for academic and learning purposes.

Project Structure
├── source/             # Jupyter notebooks containing model training and evaluation
├── data/               # Dataset files or data loading scripts
├── requirements.txt    # Python dependencies
├── README.md           # Project documentation

Requirements

Python 3.8 or higher

Jupyter Notebook

All required Python packages are listed in requirements.txt.

To install dependencies:

pip install -r requirements.txt

Running the Project
1. Environment Setup

It is recommended to create a virtual environment.

python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt


If needed, core libraries can be installed manually:

pip install numpy pandas matplotlib seaborn jupyter tensorflow

2. Launch the Notebook

Start Jupyter Notebook and open the notebook inside the source/ directory:

jupyter notebook source/


Run the cells sequentially to train the model and view the results.

Notes

This project is intended for learning and experimentation with deep learning models.

Further improvements such as hyperparameter tuning or advanced architectures can be added later.

Results may vary depending on training configuration and hardware.