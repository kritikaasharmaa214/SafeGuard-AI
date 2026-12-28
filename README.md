
# 🛡️ SafeGuard AI — Intelligent Online Safety System

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-FF6F00?style=for-the-badge)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-8A2BE2?style=for-the-badge)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?style=for-the-badge)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kritikaasharmaa214/SafeGuard-AI/blob/main/SafeGuard_AI_Threat_Detection.ipynb)

## 📌 Project Overview

SafeGuard AI is a Machine Learning and Natural Language Processing (NLP) based online safety system designed to identify potentially harmful and toxic text messages.

The project aims to promote safer digital communication by automatically analyzing text and identifying content that may contain harassment, cyberbullying, abusive language, or threatening expressions.

It combines text preprocessing, exploratory data analysis, feature extraction, multiple machine learning algorithms, and an interactive Gradio interface.

## 🎯 Project Objectives

- Promote safer online communication.
- Identify potentially harmful and toxic messages.
- Apply Natural Language Processing techniques to real-world text data.
- Train and compare multiple machine learning algorithms.
- Evaluate model performance using standard classification metrics.
- Develop an interactive interface for real-time text analysis.
- Explore responsible AI applications in digital safety.

## ✨ Key Features

- Real-time text classification
- Automated toxicity detection
- NLP-based text preprocessing
- TF-IDF feature extraction
- Multiple ML model comparison
- Automated model selection using F1 score
- Exploratory data analysis and visualization
- Confusion matrix and classification report
- Model-generated confidence scores
- Indicative risk-level classification
- Interactive Gradio dashboard
- Trained model serialization using Joblib
- Google Colab compatibility

## 🧠 Machine Learning Algorithms

| Algorithm | Purpose |
|-----------|---------|
| Logistic Regression | Binary text classification |
| Multinomial Naive Bayes | Probabilistic text classification |
| Random Forest | Ensemble-based classification |

The models are compared using accuracy and F1 score.

F1 score is used for model selection because the dataset may contain an imbalanced distribution of toxic and non-toxic comments.

## 🛠️ Technology Stack

| Technology | Application |
|------------|-------------|
| Python | Core programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning |
| NLP | Text processing |
| TF-IDF | Feature extraction |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Hugging Face Datasets | Dataset loading |
| Gradio | Interactive user interface |
| Joblib | Model serialization |
| Google Colab | Development environment |
| GitHub | Version control |

## 📊 Dataset

This project uses the Civil Comments dataset available through Hugging Face.

**Dataset:** [Civil Comments](https://huggingface.co/datasets/google/civil_comments)

The dataset contains online comments annotated with toxicity-related scores.

For computational efficiency, the notebook uses a randomized subset of 30,000 comments before preprocessing.

### Classification Labels

| Label | Category |
|-------|----------|
| 0 | Non-toxic |
| 1 | Potentially Harmful |

Comments with a toxicity score greater than or equal to 0.5 are classified as potentially harmful during dataset preparation.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Civil Comments Dataset] --> B[Data Preprocessing]
    B --> C[Exploratory Data Analysis]
    C --> D[Text Cleaning]
    D --> E[Train Test Split]
    E --> F[TF-IDF Vectorization]

    F --> G[Logistic Regression]
    F --> H[Naive Bayes]
    F --> I[Random Forest]

    G --> J[Model Evaluation]
    H --> J
    I --> J

    J --> K[Best Model Selection]
    K --> L[Prediction System]
    L --> M[Gradio Interface]
    K --> N[Model Serialization]
```

## ⚙️ Project Workflow

### 1. Data Collection

Load the Civil Comments dataset using the Hugging Face Datasets library.

### 2. Data Preprocessing

- Remove missing values.
- Remove duplicate comments.
- Convert toxicity scores into binary labels.
- Prepare text for machine learning.

### 3. Exploratory Data Analysis

- Analyze class distribution.
- Identify dataset imbalance.
- Visualize toxic and non-toxic comment categories.

### 4. Natural Language Processing

- Convert text to lowercase.
- Remove URLs and HTML tags.
- Remove unnecessary special characters.
- Normalize whitespace.

### 5. Feature Engineering

TF-IDF vectorization converts textual data into numerical features that machine learning models can process.

The project uses unigram and bigram features.

### 6. Model Training

The dataset is divided into:

- Training data: 80%
- Testing data: 20%

Three machine learning models are trained and compared.

### 7. Model Evaluation

Evaluate classification performance using accuracy, precision, recall, F1 score, and confusion matrix.

### 8. User Interface

A Gradio interface allows users to enter a message and receive an automated toxicity classification.

## 📈 Model Evaluation

The notebook calculates the following evaluation metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

Actual model performance can be viewed by executing the notebook.

No estimated or unverified accuracy values are reported in this README.

The current implementation uses the test split for model comparison and selection. A separate validation set and an untouched final test set would improve the reliability of future evaluations.

## 🖥️ Application Interface

The Gradio interface is designed to provide:

- Text message input
- Automated message classification
- Indicative risk level
- Model confidence score
- Harmful content score
- Example messages for testing

### Example Input

```
Thank you for your help and support.
```

### Possible Output

```
Prediction: Likely Non-toxic Message
Risk Level: Low
```

### Example Input

```
I hate you and I will hurt you.
```

### Possible Output

```
Prediction: Potentially Harmful Message
Risk Level: High
```

These outputs are illustrative examples, not verified model predictions.

## 🚀 Getting Started

### Method 1: Run Using Google Colab (Recommended)

1. Click the Open in Colab button below.
2. Open the project notebook.
3. Select Runtime from the menu.
4. Click Run all.
5. Wait for dataset loading and model training.
6. Run the Gradio interface cell.
7. Open the generated application link.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kritikaasharmaa214/SafeGuard-AI/blob/main/SafeGuard_AI_Threat_Detection.ipynb)

No local Python installation is required for this method.

### Method 2: Run Locally

#### Clone the Repository

```bash
git clone https://github.com/kritikaasharmaa214/SafeGuard-AI.git
cd SafeGuard-AI
```

#### Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib seaborn gradio datasets joblib notebook
```

#### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
SafeGuard_AI_Threat_Detection.ipynb
```

Run the notebook cells sequentially.

For local execution, skip the final Google Colab-specific file download cell.

## 📂 Repository Structure

```text
SafeGuard-AI/
│
├── SafeGuard_AI_Threat_Detection.ipynb
└── README.md
```

The notebook also generates the following model artifact when the model-saving cell is executed:

```text
safeguard_ai_model.pkl
```

The saved pipeline contains the fitted TF-IDF vectorizer and classifier. Apply the same text-cleaning procedure before using the exported model for predictions.

## 🌍 Real-World Applications

SafeGuard AI demonstrates potential applications in:

- Social media content moderation
- Cyberbullying detection
- Online community safety
- Educational platform moderation
- Gaming community moderation
- Digital communication safety
- Workplace communication monitoring
- Responsible AI research

These are potential applications rather than validated production deployments.

## ⚠️ Limitations

- The model primarily supports English-language text.
- Sarcasm, humor, and contextual meaning may be difficult to identify.
- False positives and false negatives are possible.
- Model confidence scores are not necessarily calibrated probabilities.
- Risk thresholds are illustrative and not validated safety assessments.
- Toxicity classification does not independently establish whether a threat is genuine.
- Dataset biases may influence predictions.
- Human review is necessary for sensitive moderation decisions.

## 🔮 Future Enhancements

- Deep learning-based text classification
- BERT and RoBERTa transformer integration
- Multilingual toxicity detection
- Hindi and Hinglish language support
- Multi-label threat and harassment classification
- Explainable AI using SHAP or LIME
- Independent validation and testing
- Probability calibration
- Bias and fairness evaluation
- REST API integration using FastAPI
- Cloud deployment
- Real-time moderation dashboard
- Browser extension for online safety

## 🔐 Responsible AI

SafeGuard AI is developed for educational and research purposes.

The system is intended to assist human decision-making rather than replace it. Automated predictions should not be used as the sole basis for disciplinary, legal, or emergency decisions.

Users should avoid submitting confidential or personally identifiable information to publicly accessible application instances.

## 👩‍💻 Developer

**Kritika Sharma**

Machine Learning | Artificial Intelligence | Data Science | Python

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/kritikaasharmaa214)

## 🤝 Contributions

Suggestions, improvements, and contributions are welcome.

Feel free to fork the repository, create an issue, or submit a pull request.

## 🙏 Acknowledgements

- Civil Comments Dataset
- Hugging Face
- Scikit-learn
- Google Colab
- Gradio
- Python Open Source Community

---

⭐ If you find this project useful, consider giving the repository a star.

**SafeGuard AI — Building Safer Digital Spaces Through Artificial Intelligence.**

