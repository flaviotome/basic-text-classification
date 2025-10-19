# Classificação de Imagens com TensorFlow / Image Classification with TensorFlow

---

## 🇧🇷 Português

### 📋 Descrição

Este projeto implementa uma rede neural para classificação de imagens de roupas utilizando TensorFlow e Keras. O modelo é treinado no dataset Fashion MNIST, que contém 70.000 imagens em escala de cinza de 10 categorias diferentes de vestuário.

### 🎯 Objetivo

Treinar um modelo de aprendizado de máquina capaz de classificar automaticamente imagens de roupas em uma das seguintes categorias:
- T-shirt/top
- Calça (Trouser)
- Pullover
- Vestido (Dress)
- Casaco (Coat)
- Sandália (Sandal)
- Camisa (Shirt)
- Tênis (Sneaker)
- Bolsa (Bag)
- Bota (Ankle boot)

### 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **TensorFlow 2.x**
- **NumPy** - Manipulação de arrays
- **Matplotlib** - Visualização de dados

### 📊 Dataset

**Fashion MNIST**
- 60.000 imagens de treino
- 10.000 imagens de teste
- Dimensões: 28x28 pixels
- Escala de cinza
- 10 classes de vestuário

### 🏗️ Arquitetura do Modelo

O modelo utiliza uma arquitetura Sequential com as seguintes camadas:

1. **Flatten Layer** - Transforma a matriz 28x28 em um array linear de 784 elementos
2. **Dense Layer (128 neurônios)** - Camada totalmente conectada com função de ativação ReLU
   - ReLU (Rectified Linear Unit): Reduz a não linearidade (valores negativos tornam-se 0)
3. **Dense Layer (10 neurônios)** - Camada de saída que produz 10 valores (probabilidades para cada classe)

### ⚙️ Configuração do Modelo

- **Otimizador**: Adam
- **Função de Perda**: SparseCategoricalCrossentropy
- **Métrica**: Accuracy (Acurácia)
- **Épocas**: 10

### 📈 Pré-processamento

As imagens são normalizadas dividindo os valores dos pixels (0-255) por 255.0, convertendo-os para uma escala de 0 a 1. Isso ajuda o modelo a convergir mais rapidamente durante o treinamento.

### 🚀 Como Executar

1. Clone o repositório
2. Instale as dependências:
   ```bash
   pip install tensorflow numpy matplotlib
   ```
3. Abra o notebook `image_classification.ipynb`
4. Execute todas as células sequencialmente

### 📊 Resultados Esperados

- **Acurácia de Treino**: ~91% após 10 épocas
- **Acurácia de Teste**: ~88%

### ⚠️ Overfitting

O projeto demonstra o conceito de **overfitting**, que ocorre quando:
- A performance do modelo diminui quando aplicado a um dataset novo
- O modelo "memoriza" os detalhes específicos do conjunto de treino
- A diferença entre a acurácia de treino (~91%) e teste (~88%) indica leve overfitting

### 📝 Aprendizados

Este projeto é ideal para:
- Entender os fundamentos de redes neurais
- Aprender sobre classificação de imagens
- Compreender o pipeline de treinamento do TensorFlow/Keras
- Visualizar e interpretar dados de imagens
- Entender conceitos como normalização e overfitting

---

## 🇺🇸 English

### 📋 Description

This project implements a neural network for clothing image classification using TensorFlow and Keras. The model is trained on the Fashion MNIST dataset, which contains 70,000 grayscale images across 10 different clothing categories.

### 🎯 Objective

Train a machine learning model capable of automatically classifying clothing images into one of the following categories:
- T-shirt/top
- Trouser
- Pullover
- Dress
- Coat
- Sandal
- Shirt
- Sneaker
- Bag
- Ankle boot

### 🛠️ Technologies Used

- **Python 3.x**
- **TensorFlow 2.x**
- **NumPy** - Array manipulation
- **Matplotlib** - Data visualization

### 📊 Dataset

**Fashion MNIST**
- 60,000 training images
- 10,000 test images
- Dimensions: 28x28 pixels
- Grayscale
- 10 clothing classes

### 🏗️ Model Architecture

The model uses a Sequential architecture with the following layers:

1. **Flatten Layer** - Transforms the 28x28 matrix into a linear array of 784 elements
2. **Dense Layer (128 neurons)** - Fully connected layer with ReLU activation function
   - ReLU (Rectified Linear Unit): Reduces non-linearity (negative values become 0)
3. **Dense Layer (10 neurons)** - Output layer that produces 10 values (probabilities for each class)

### ⚙️ Model Configuration

- **Optimizer**: Adam
- **Loss Function**: SparseCategoricalCrossentropy
- **Metric**: Accuracy
- **Epochs**: 10

### 📈 Preprocessing

Images are normalized by dividing pixel values (0-255) by 255.0, converting them to a scale of 0 to 1. This helps the model converge faster during training.

### 🚀 How to Run

1. Clone the repository
2. Install dependencies:
   ```bash
   pip install tensorflow numpy matplotlib
   ```
3. Open the `image_classification.ipynb` notebook
4. Run all cells sequentially

### 📊 Expected Results

- **Training Accuracy**: ~91% after 10 epochs
- **Test Accuracy**: ~88%

### ⚠️ Overfitting

The project demonstrates the concept of **overfitting**, which occurs when:
- Model performance decreases when applied to new datasets
- The model "memorizes" specific details from the training set
- The difference between training accuracy (~91%) and test accuracy (~88%) indicates slight overfitting

### 📝 Key Learnings

This project is ideal for:
- Understanding neural network fundamentals
- Learning about image classification
- Comprehending the TensorFlow/Keras training pipeline
- Visualizing and interpreting image data
- Understanding concepts like normalization and overfitting

---

## 📄 License

This project is for educational purposes.

## 👤 Author

Flavio

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## ⭐ Show your support

Give a ⭐️ if this project helped you!

