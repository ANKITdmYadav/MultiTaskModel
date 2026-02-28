Multi-Task NLP: Emotion Detection + Hate Speech Classification

A PyTorch-based Multi-Task Learning model that simultaneously performs:

🎭 Emotion Classification (6 classes)

🚨 Hate Speech Detection (3 classes)

The model uses a shared Embedding + LSTM backbone with task-specific output heads.

📌 Project Overview

This project combines two NLP tasks into a single shared architecture:

Task	Dataset	Classes
Emotion Classification	Emotions Dataset	sadness, joy, love, anger, fear, surprise
Hate Speech Detection	Hate Speech & Offensive Language Dataset	Hate Speech, Offensive, Neither

Instead of training two separate models, we use Multi-Task Learning to improve generalization and efficiency.

🏗 Model Architecture
Input Text
     ↓
Shared Embedding Layer
     ↓
Shared LSTM
     ↓
Global Average Pooling
     ↓
Dropout
     ↓
 ┌──────────────┬──────────────┐
 │ Emotion Head │ Hate Head    │
 │ (6 classes)  │ (3 classes)  │
 └──────────────┴──────────────┘

 Architecture Details

Embedding Dimension: 128

LSTM Hidden Units: 64

Dropout: 0.5

Loss Function: CrossEntropyLoss

Optimizer: Adam (lr=1e-3)


⚙️ Installation
  pip install -r requirements.txt

  Download NLTK resources:
  import nltk
  nltk.download('stopwords')
  nltk.download('punkt')

  Model is saved as:
  torch.save(model.state_dict(), "multitask_lstm.pth")

  📁 Project Structure
    .
    ├── emotions.csv
    ├── Hate-speech-offensive-language-dataset.csv
    ├── multitask_lstm.pth
    ├── notebook.ipynb
    └── README.md