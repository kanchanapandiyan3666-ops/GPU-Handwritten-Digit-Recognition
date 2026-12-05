#  GPU-Based Handwritten Digit Recognition Using CNN

<p align="center">

  **An AI-Powered Handwritten Digit Recognition System**

  *Recognizing handwritten numbers from 0 to 9 using Deep Learning and Convolutional Neural Networks.*

</p>

---

## Project Overview

Handwritten Digit Recognition is an Artificial Intelligence project that identifies handwritten numerical digits using a Convolutional Neural Network (CNN).

This project uses the **MNIST Handwritten Digit Dataset** and TensorFlow to train a deep learning model that can recognize digits from 0 to 9.

The project also explores GPU acceleration to understand how parallel processing can improve deep learning performance.

##  Project Objectives

- 🔹 Recognize handwritten digits from 0 to 9.
- 🔹 Develop a CNN-based deep learning model.
- 🔹 Train and test the model using MNIST.
- 🔹 Improve image recognition accuracy.
- 🔹 Visualize predictions and model performance.
- 🔹 Explore GPU acceleration and CPU vs GPU performance.

##  Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow | Deep learning framework |
| Keras | CNN model development |
| NumPy | Numerical operations |
| Pandas | Data handling |
| Matplotlib | Data visualization |
| Scikit-learn | Model evaluation |
| Google Colab | Development environment |
| NVIDIA GPU / CUDA | GPU acceleration when available |

##  Dataset Information

This project uses the MNIST handwritten digit dataset.

| Dataset Details | Information |
|---|---|
| Training Images | 60,000 |
| Testing Images | 10,000 |
| Image Size | 28 × 28 pixels |
| Number of Classes | 10 |
| Digit Classes | 0–9 |
| Image Format | Grayscale |

## CNN Model Architecture

The project uses a Convolutional Neural Network to identify handwritten digits.

**Model Architecture:**

1. Input Layer – 28 × 28 grayscale image
2. Conv2D – 32 filters
3. MaxPooling2D – Feature reduction
4. Conv2D – 64 filters
5. MaxPooling2D – Feature reduction
6. Flatten – Converts features into a vector
7. Dense – 128 neurons
8. Dropout – Reduces overfitting
9. Output Layer – 10 digit classes

**Total Trainable Parameters:** 225,034

##  Project Workflow

```text
        Handwritten Images
                |
                ▼
         MNIST Dataset
                |
                ▼
       Image Preprocessing
                |
                ▼
          CNN Model
                |
                ▼
        Model Training
                |
                ▼
        Model Evaluation
                |
                ▼
       Digit Recognition
                |
                ▼
       Prediction Results
```

##  GPU Acceleration

GPU acceleration is an important part of this project.

TensorFlow can use compatible NVIDIA GPU hardware to accelerate deep learning operations.

The project includes:

- GPU availability detection.
- CNN model training.
- Model prediction.
- CPU execution time measurement.
- GPU execution time measurement when GPU hardware is available.
- Performance comparison.

**Note:** Actual GPU execution requires a GPU-enabled runtime. If a GPU is unavailable, the project runs using CPU.

## Project Outputs

The project generates the following results:

- Training accuracy graph.
- Validation accuracy graph.
- Training loss graph.
- Validation loss graph.
- Handwritten digit predictions.
- Confusion matrix.
- Prediction results in CSV format.
- Trained CNN model.

## Project Structure

```text
GPU-Handwritten-Digit-Recognition/
│
├── GPU_Handwritten_Digit_Recognition.ipynb
│
├── handwritten_digit_model.keras
│
├── prediction_results.csv
│
├── confusion_matrix.png
│
├── README.md
│
└── requirements.txt
```

## Installation and Execution

**Step 1:** Open Google Colab.

**Step 2:** Upload the project notebook.

**Step 3:** Install the required libraries.

```bash
pip install -r requirements.txt
```

**Step 4:** Enable GPU acceleration if available.

**Step 5:** Run all notebook cells.

**Step 6:** View the handwritten digit predictions and evaluation results.

## Expected Outcomes

- Successful recognition of handwritten digits.
- Accurate digit classification.
- Visualization of model performance.
- Understanding of CNN architecture.
- Practical experience with GPU-based deep learning.
- Comparison of CPU and GPU performance when supported.

##  Future Enhancements

- Real-time handwritten digit recognition.
- Recognition using uploaded handwritten images.
- Improved CNN architecture.
- Mobile application integration.
- GPU performance optimization.
- Deployment as a web application.

##  Learning Outcomes

Through this project, we explore:

- Deep Learning and Artificial Intelligence.
- Convolutional Neural Networks.
- Image preprocessing and classification.
- TensorFlow and Keras.
- GPU computing concepts.
- Model evaluation and performance analysis.

##  Project Information

**Project Title:** GPU-Based Handwritten Digit Recognition Using CNN

**Course:** GPU Specialization – Capstone Project

**Platform:** Google Colab

**Programming Language:** Python

**Dataset:** MNIST Handwritten Digit Dataset

---

<p align="center">

   **Thank you for visiting this project!** 

  *Exploring Artificial Intelligence through GPU-Accelerated Deep Learning.*

</p>
