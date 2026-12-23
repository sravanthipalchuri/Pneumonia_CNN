# Pneumonia_CNN
Pneumonia Detection from Chest X-ray Images using CNN and PyTorch.


# Pneumonia Classification Using CNN

## Project Overview
This project uses a Convolutional Neural Network (CNN) built with PyTorch to classify chest X-ray images into two categories:

- **NORMAL** – Healthy chest X-ray
- **PNEUMONIA** – Chest X-ray showing signs of pneumonia

The model learns image features through convolutional layers and predicts the corresponding class.

## Dataset
**Chest X-Ray Images (Pneumonia)** – Kaggle

Dataset contains three folders:
- Train
- Validation
- Test

Classes:
- NORMAL
- PNEUMONIA

## Technologies Used
- Python
- PyTorch
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- Kaggle

## Model Architecture
The CNN architecture includes:

1. Convolutional layers
2. Batch Normalization
3. ReLU activation
4. Max Pooling
5. Adaptive Average Pooling
6. Fully Connected Layers
7. Dropout
8. Softmax for probability interpretation during prediction

## Data Preprocessing
- Resized images to 224 × 224 pixels.
- Applied image augmentation during training.
- Converted images into tensors.
- Normalized image pixel values.

## Model Training
- Optimizer: Adam
- Loss Function: Weighted Cross Entropy Loss
- Learning Rate: 0.0001 (final experiment)
- Epochs: 10
- Framework: PyTorch

## Model Evaluation
The model was evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

**Final experiment results:**

| Metric | Score |
|---|---:|
| Accuracy | 77% |
| Precision (weighted) | 77% |
| Recall (weighted) | 77% |
| F1-score (weighted) | 77% |

### Class-wise Performance

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| NORMAL | 0.71 | 0.68 | 0.69 |
| PNEUMONIA | 0.81 | 0.83 | 0.82 |

## Project Files
- `pneumonia_classification.ipynb` – Model development and training notebook.
- `pneumonia_cnn_final.pth` – Trained model checkpoint (if included).

## Future Improvements
- Develop a web application using Streamlit.
- Build a FastAPI backend for predictions.
- Improve model generalization using additional data.
- Explore transfer learning architectures.

## Disclaimer
This project is developed for educational purposes only. It is not clinically validated and should not be used as a substitute for professional medical diagnosis.
