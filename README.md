# Traffic Sign Classification using CNN

A Convolutional Neural Network (CNN) to classify traffic signs from images.  
The model is trained on a dataset of 58 classes of traffic signs and can predict the class of new images.

---

## 🚀 Features

- Preprocesses traffic sign images and labels.
- Splits dataset into training and testing sets.
- Implements a CNN with convolution, pooling, and dropout layers.
- Trains the model and visualizes accuracy and loss.
- Evaluates performance on a separate test dataset.
- Saves the trained model for future use.

---

## 🗂 Dataset

- **Training Images:** Stored in subfolders `0` to `57` under the `train` directory.  
- **Test Data:** CSV file (`Test.csv`) with `Path` and `ClassId` columns.

---

## 🏗 Model Architecture

- **Conv Layers:** 4 layers with ReLU activation  
- **Pooling Layers:** 2 MaxPool2D layers  
- **Dropout:** Reduces overfitting  
- **Dense Layer:** 256 neurons, ReLU activation  
- **Output Layer:** 58 neurons, Softmax activation

---

## ⚙ Training

- **Loss:** `categorical_crossentropy`  
- **Optimizer:** Adam  
- **Batch size:** 32  
- **Epochs:** 15  
- **Validation:** 20% of dataset  

---

## 💻 Usage

1. Clone the repository:

```bash
git clone <repository-url>
cd <repository-folder>
