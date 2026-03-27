# Activation Functions in Neural Networks  
### A Comparison of ReLU, Sigmoid, and Tanh in a Multilayer Perceptron

## 📌 Overview
This project explores how different activation functions affect the performance of a neural network. The focus is on comparing three commonly used activation functions: **ReLU, Sigmoid, and Tanh**.

The experiment is based on a Multilayer Perceptron (MLP) trained on the **Fashion-MNIST dataset**, a standard image classification dataset.

The goal is to understand how activation functions influence:
- Training speed  
- Model accuracy  
- Learning behaviour  

---

## 🎯 Objective
The main objective of this project is to demonstrate how the choice of activation function impacts the performance of neural networks.

Only the activation function in the hidden layers is changed, while all other parameters are kept the same to ensure a fair comparison.

---

## 📊 Dataset
The project uses the **Fashion-MNIST dataset**, which contains:
- 28x28 grayscale images  
- 10 different clothing categories  
- Training and test splits provided  

---

## 🧠 Model Architecture
A Multilayer Perceptron (MLP) was used with the following structure:
- Input layer (flattened images)  
- Hidden layer 1: 256 neurons  
- Hidden layer 2: 128 neurons  
- Output layer: 10 neurons (Softmax activation)  

---

## ⚙️ Experimental Setup
Three models were trained using different activation functions:

- Sigmoid  
- Tanh  
- ReLU  

All models used:
- Optimiser: Adam  
- Learning rate: 0.001  
- Loss function: Sparse categorical crossentropy  
- Epochs: 15  
- Batch size: 128  

---

## 📈 Results Summary

| Activation | Test Accuracy | Training Time (seconds) |
|-----------|-------------|------------------------|
| Sigmoid   | 0.88        | 69                     |
| Tanh      | 0.88        | 69                     |
| ReLU      | 0.89        | 63                     |

### Key Observations:
- ReLU achieved the highest accuracy and fastest training time  
- Sigmoid showed slower learning due to vanishing gradients  
- Tanh performed better than sigmoid but slower than ReLU  

---

## 📊 Outputs
The notebook generates:
- Training vs validation accuracy plots  
- Training vs validation loss plots  
- Bar charts comparing performance  
- Confusion matrix for the best model  
- Classification report  

---

## ▶️ How to Run
How to Run 
i.Clone this repository:
```bash
git clone https://github.com/Asmu26/24144073-7pam2021-cw
ii. Open Google Collab and upload the .ipynb file. 
iii. Run the notebook
iv. Run all cells to reproduce results.
