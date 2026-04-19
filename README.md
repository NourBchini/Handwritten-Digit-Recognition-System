# Handwritten Digit Recognition System

A neural network-based system for recognizing handwritten digits using the MNIST dataset, achieving 97.68% test accuracy with a CNN architecture.

## 🔢 Project Overview

This project implements a convolutional neural network (CNN) for handwritten digit recognition using the MNIST dataset. The system processes 28x28 pixel grayscale images and classifies them into digits 0-9 with high accuracy, demonstrating practical computer vision applications.

## 🎯 Key Features

- **High Accuracy**: 97.68% test accuracy on MNIST dataset
- **CNN Architecture**: Convolutional neural network with multiple layers
- **Data Preprocessing**: Image normalization and augmentation
- **Model Persistence**: Saved model for production deployment
- **Real-time Prediction**: Live digit recognition capability
- **Comprehensive Evaluation**: Detailed performance metrics

## 🛠️ Technologies Used

- **Python 3.13**
- **TensorFlow/Keras** - Deep learning framework
- **OpenCV** - Computer vision processing
- **NumPy** - Numerical computing
- **Matplotlib** - Data visualization
- **MNIST Dataset** - Handwritten digit database

## 📁 Project Structure

```
03-handwritten-digit-recognition/
├── notebooks/
│   └── num_rec.ipynb              # Main implementation notebook
├── models/
│   └── handwritten_model.keras    # Trained CNN model
├── requirements.txt
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- pip package manager

### Installation
```bash
# Clone the repository
git clone <repository-url>
cd 03-handwritten-digit-recognition

# Install dependencies
pip install -r requirements.txt
```

### Usage
```bash
# Run the Jupyter notebook
jupyter notebook notebooks/num_rec.ipynb

# Or run Python script (if converted)
python src/digit_recognition.py
```

## 🧠 Model Architecture

### CNN Structure
- **Input Layer**: 28x28x1 grayscale images
- **Convolutional Layer 1**: 32 filters, 3x3 kernel, ReLU activation
- **Max Pooling Layer 1**: 2x2 pool size
- **Convolutional Layer 2**: 64 filters, 3x3 kernel, ReLU activation
- **Max Pooling Layer 2**: 2x2 pool size
- **Flatten Layer**: Convert to 1D vector
- **Dense Layer 1**: 128 neurons, ReLU activation
- **Dropout Layer**: 0.1 dropout rate
- **Dense Layer 2**: 10 neurons, Softmax activation (output)

### Training Configuration
- **Optimizer**: Adam
- **Loss Function**: Sparse Categorical Crossentropy
- **Metrics**: Accuracy
- **Epochs**: 3
- **Batch Size**: 128

## 📊 Performance Metrics

### Training Results
- **Training Accuracy**: 99.42%
- **Test Accuracy**: 97.68%
- **Training Loss**: 0.0169
- **Test Loss**: 0.1044
- **Parameters**: ~101,770 trainable parameters

### Model Evaluation
- **Precision**: High across all digit classes
- **Recall**: Excellent performance on test set
- **F1-Score**: Balanced precision and recall
- **Confusion Matrix**: Detailed class-wise performance

## 🔧 Data Preprocessing

### Image Normalization
```python
# Normalize pixel values from 0-255 to 0-1
x_train = tf.keras.utils.normalize(x_train, axis=1)
x_test = tf.keras.utils.normalize(x_test, axis=1)
```

### Dataset Information
- **Training Set**: 60,000 images
- **Test Set**: 10,000 images
- **Image Size**: 28x28 pixels
- **Channels**: 1 (grayscale)
- **Classes**: 10 (digits 0-9)

## 🎨 Visualization Features

### Training Progress
- **Loss Curves**: Training and validation loss over epochs
- **Accuracy Plots**: Accuracy progression during training
- **Sample Predictions**: Visual comparison of predicted vs actual digits

### Model Analysis
- **Confidence Scores**: Probability distribution for each prediction
- **Error Analysis**: Misclassified examples and patterns
- **Feature Maps**: Convolutional layer activations

## 🚀 Real-time Prediction

### Live Recognition
- **Camera Integration**: Real-time digit capture
- **Preprocessing Pipeline**: Image normalization and resizing
- **Prediction Engine**: Fast inference using trained model
- **Confidence Display**: Real-time confidence scores

### API Integration
- **REST API**: HTTP endpoints for digit recognition
- **Batch Processing**: Multiple image processing
- **Model Serving**: Production-ready deployment

## 📈 Model Optimization

### Hyperparameter Tuning
- **Learning Rate**: 0.001 (Adam optimizer)
- **Batch Size**: 128 (optimal for memory)
- **Epochs**: 3 (early convergence)
- **Dropout**: 0.1 (regularization)

### Performance Improvements
- **Data Augmentation**: Rotation, scaling, noise addition
- **Architecture Tuning**: Layer depth and width optimization
- **Regularization**: L1/L2 regularization techniques
- **Ensemble Methods**: Multiple model combination

## 🔍 Error Analysis

### Common Misclassifications
- **Digit 4 vs 9**: Similar vertical structure
- **Digit 3 vs 8**: Curved shape similarities
- **Digit 5 vs 6**: Top loop confusion
- **Digit 1 vs 7**: Vertical line similarities

### Improvement Strategies
- **Data Augmentation**: Increase training data diversity
- **Architecture Changes**: Deeper networks, attention mechanisms
- **Ensemble Learning**: Multiple model predictions
- **Transfer Learning**: Pre-trained feature extractors

## 📝 Dataset Information

### MNIST Dataset
- **Source**: Modified NIST database
- **Creator**: Yann LeCun, Corinna Cortes, Christopher Burges
- **Size**: 70,000 handwritten digit images
- **Format**: 28x28 pixel grayscale images
- **Distribution**: Balanced across all 10 digit classes

### Data Quality
- **Preprocessing**: Centered and size-normalized
- **Noise Level**: Low (clean dataset)
- **Variability**: High (diverse handwriting styles)
- **Standardization**: Industry-standard benchmark

## 🚨 Limitations

- **Single Dataset**: Trained only on MNIST
- **Grayscale Only**: No color information
- **Fixed Size**: 28x28 pixel requirement
- **Handwritten Only**: Not suitable for printed digits

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Nour Bchini**
- Computer Science Student at Skidmore College
- Research Assistant in AI & Robotics
- [GitHub](https://github.com/NourBchini/Projects)
- [LinkedIn](https://www.linkedin.com/in/nour-bchini27/)

---

*This project demonstrates practical applications of computer vision and deep learning, showcasing skills in CNN architecture design, image processing, and model evaluation.*
