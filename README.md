# Deep Learning-Based Emotion Classification

Deep learning project for text-based emotion classification using Bidirectional LSTM neural networks. This project classifies text into six emotion categories: sadness, joy, love, anger, fear, and surprise.

## 📁 Project Structure

```
Deep Learning-Based Emotion Classification/
└── Deep Learning-Based Emotion Classification .ipynb    # Complete analysis and model notebook
```

## 📋 Overview

This project implements a deep learning solution for emotion classification from text using:

- **Bidirectional LSTM** neural networks for sequence modeling
- **Natural Language Processing** (NLP) preprocessing
- **Text preprocessing** including chat word expansion and normalization
- **Embedding layers** for word representation
- **Multi-class classification** for 6 emotion categories

## 🔬 Methodology

### Problem Statement

Classify text into one of six emotion categories:
- **0: Sadness**
- **1: Joy**
- **2: Love**
- **3: Anger**
- **4: Fear**
- **5: Surprise**

### Dataset

- **416,809 text samples** with emotion labels
- Text data with corresponding emotion labels
- Preprocessed and cleaned for model training

### Data Preprocessing

1. **Data Cleaning**:
   - Remove duplicate entries
   - Handle missing values
   - Label mapping (numeric to emotion names)

2. **Text Preprocessing**:
   - Chat word expansion (LOL → Laughing Out Loud, etc.)
   - Text normalization
   - Stopword removal
   - Tokenization

3. **Feature Engineering**:
   - Text tokenization
   - Sequence padding
   - Vocabulary creation

## 🧠 Model Architecture

### Deep Neural Network

**Architecture:**
- **Embedding Layer**: 
  - Input dimension: 60,000 (vocabulary size)
  - Output dimension: 100 (embedding vector size)
  - Input length: 100 (sequence length after padding)

- **Bidirectional LSTM Layer**:
  - 64 units in each direction
  - Total output: 128 dimensions
  - Captures context in both forward and backward directions

- **Batch Normalization**:
  - Normalizes layer outputs
  - Stabilizes training and speeds convergence

- **Dropout Layer** (0.5):
  - Regularization to prevent overfitting
  - Randomly disables 50% of neurons during training

- **Dense Layer** (64 units, ReLU activation):
  - Fully connected layer for feature extraction

- **Dropout Layer** (0.5):
  - Additional regularization

- **Output Layer** (6 units, Softmax activation):
  - Multi-class classification output
  - Returns probability distribution over 6 emotions

### Training Configuration

- **Loss Function**: Sparse Categorical Crossentropy
- **Optimizer**: Adam
- **Metrics**: Accuracy
- **Early Stopping**: Prevents overfitting
- **Sequence Padding**: Max length 100 tokens

## 🛠️ Dependencies

### Required Python Libraries
- `tensorflow` / `keras` - Deep learning framework
- `pandas` - Data manipulation
- `numpy` - Numerical computations
- `matplotlib` - Data visualization
- `nltk` - Natural language processing
- `scikit-learn` - Model evaluation metrics

### NLTK Data Required
- `punkt` - Tokenizer
- `stopwords` - Stopword list

### Installation

```bash
pip install tensorflow pandas numpy matplotlib nltk scikit-learn jupyter

# Download NLTK data
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords')"
```

## 🚀 Usage

### Running the Notebook

1. **Open Jupyter Notebook**:
   ```bash
   jupyter notebook "Deep Learning-Based Emotion Classification .ipynb"
   ```

2. **Follow the notebook cells**:
   - Data loading and exploration
   - Data cleaning and preprocessing
   - Text preprocessing (chat word expansion, tokenization)
   - Model definition and training
   - Model evaluation
   - Prediction on test data

### Key Steps

1. **Data Exploration**:
   - Load and examine dataset
   - Check for duplicates and missing values
   - Analyze emotion class distribution

2. **Text Preprocessing**:
   - Expand chat abbreviations
   - Remove stopwords
   - Tokenize text
   - Create sequences

3. **Model Training**:
   - Prepare training data
   - Define neural network architecture
   - Train the model
   - Evaluate performance

4. **Evaluation**:
   - Confusion matrix
   - Precision, Recall, F1-score
   - Accuracy metrics

## 📊 Model Performance

The model is evaluated using:
- **Accuracy**: Overall classification accuracy
- **Confusion Matrix**: Per-class performance visualization
- **Precision, Recall, F1-Score**: Per-class metrics
- **Sparse Categorical Crossentropy**: Loss function for multi-class classification

## 🔍 Key Features

### Text Preprocessing

**Chat Word Expansion:**
- Expands common abbreviations (LOL, BRB, etc.)
- Handles internet slang and chat terminology
- Improves model understanding of informal text

**NLP Pipeline:**
- Tokenization using NLTK
- Stopword removal
- Text normalization
- Sequence padding for uniform input length

### Model Architecture Highlights

- **Bidirectional LSTM**: Captures context from both directions
- **Embedding Layer**: Learns word representations
- **Regularization**: Dropout and batch normalization prevent overfitting
- **Multi-class Output**: Softmax activation for probability distribution

## 📝 Notes

- **Data File**: The `text.csv` file should be in the same directory as the notebook
- **Model Size**: Vocabulary size of 60,000 words
- **Sequence Length**: Padded to 100 tokens
- **Class Balance**: Check emotion distribution for potential class imbalance

## 🎯 Use Cases

- Sentiment analysis
- Social media monitoring
- Customer feedback analysis
- Chatbot emotion detection
- Content moderation

## 👤 Author

**Student ID**: 2401304  
**Course**: Deep Learning / NLP

## 📄 License

This project is part of academic coursework. Please respect academic integrity policies.

## 🙏 Acknowledgments

- NLTK community
- TensorFlow/Keras team
- Course instructors and materials

## 📚 References

- [TensorFlow Documentation](https://www.tensorflow.org/)
- [Keras Documentation](https://keras.io/)
- [NLTK Documentation](https://www.nltk.org/)

---

*For questions or issues, please refer to the course materials or contact the course instructor.*

