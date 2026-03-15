# AI Fake Medical Advice Detector 

An AI-powered system that detects **fake or misleading medical advice** from health-related text using Natural Language Processing (NLP) and machine learning models.

---

# Project Overview

The internet contains a large amount of health information, but not all of it is reliable.
This project builds an **AI-based system** that analyzes medical advice and determines whether the advice is **medically correct or misinformation**.

The system processes user input using NLP techniques and provides a **classification result along with an explanation**.

---

# Features

 Accepts health advice text as input
 Performs text preprocessing
 Detects medical entities using NLP
 Classifies advice as **Medically Correct** or **Misinformation**
 Generates an explanation for the prediction
 Displays confidence score for the result

---

# Technologies Used

* Python
* Google Colab
* HuggingFace Transformers
* spaCy / scispaCy
* PyTorch
* Natural Language Processing (NLP)

---

# Project Architecture

The system follows this workflow:

User Input
↓
Text Preprocessing
↓
Medical Entity Recognition (spaCy)
↓
Medical NLP Model (HuggingFace)
↓
Fake Advice Detection
↓
Explanation Generator
↓
Final Output

---

# Example

### Input

Drinking lemon water cures cancer completely

### Output

Classification: Misinformation
Confidence: 0.95

Explanation:
There is no scientific evidence that lemon water cures cancer.

---

# Installation

Clone the repository

```
git clone https://github.com/yourusername/AI-Fake-Medical-Advice-Detector.git
```

Install dependencies

```
pip install transformers
pip install torch
pip install spacy
pip install scispacy
```

---

# Usage

Run the notebook or Python script and enter medical advice text.

Example:

```
analyze_medical_advice("Drinking lemon water cures cancer completely")
```

The system will classify the advice and provide an explanation.

---

# Applications

* Healthcare misinformation detection
* Social media health claim verification
* AI medical chatbots
* Health education platforms






