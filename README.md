# FactAlign – Multimodal AI Framework

### See the image. Question the context.

**FactAlign** is a multimodal AI framework designed to detect contextual misalignment between images and their accompanying text. It combines visual and textual representations with deep learning, evidence retrieval, and AI-generated explanations to help identify potentially misleading or out-of-context content.

---

## Project Overview

Images and text are frequently shared together on social media and online platforms. However, an image may be genuine while its accompanying caption or claim describes a different event or context.

FactAlign addresses this challenge by analyzing the relationship between an image and its associated text, identifying potential inconsistencies, and presenting supporting evidence to help users understand the result.

The system is designed to support contextual analysis, not to determine the absolute truth or falsity of a claim.

## Key Features

- **Multimodal Analysis:** Analyzes image and text information together.
- **Contextual Misalignment Detection:** Identifies potential inconsistencies between an image and its accompanying claim.
- **Alignment Scoring:** Provides a score indicating the degree of image-text mismatch.
- **Evidence Retrieval:** Retrieves relevant supporting information using RAG.
- **AI-Generated Explanations:** Provides explanations to help users understand the analysis.
- **Visual Interpretability:** Uses Grad-CAM to provide visual insights.
- **Analysis History:** Allows users to review previous analyses.
- **Interactive Interface:** Provides an application for submitting images and text and viewing analysis reports.

## System Architecture

FactAlign combines multiple AI components in an end-to-end workflow:

1. **Input Processing:** Receives an image and its accompanying textual claim.
2. **Image and Text Encoding:** Uses CLIP to generate visual and textual representations.
3. **Feature Fusion:** Combines multimodal features for classification.
4. **Misalignment Classification:** Uses a trained MLP classifier to predict potential image-text misalignment.
5. **Evidence Retrieval:** Uses Retrieval-Augmented Generation (RAG) to retrieve relevant supporting information.
6. **Explanation Generation:** Uses a Large Language Model (LLM) to generate an explanation based on the analysis and retrieved evidence.
7. **Visual Interpretation:** Uses Grad-CAM to help visualize relevant image regions.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyTorch | Deep learning implementation |
| CLIP (ViT-B/32) | Image and text representation |
| MLP Classifier | Multimodal classification |
| RAG | Evidence retrieval |
| Large Language Models (LLMs) | Explanation generation |
| Grad-CAM | Visual interpretability |
| Jupyter Notebook | Model development and experimentation |

## Dataset

The supervised experiments were conducted using a subset of the **Fakeddit multimodal dataset**.

The experimental dataset contains **20,000 valid image-text examples**, divided into:

| Dataset Split | Number of Examples |
|---|---:|
| Training | 10,000 |
| Validation | 2,000 |
| Testing | 8,000 |
| **Total** | **20,000** |

The held-out test set contains 4,000 examples from each class to support balanced evaluation.

## Model Performance

The trained multimodal classifier achieved the following results on the held-out test set:

| Metric | Result |
|---|---:|
| Accuracy | 89.68% |
| Macro F1-Score | 89.67% |
| PR-AUC | 96.38% |
| ROC-AUC | 96.22% |

These results demonstrate the model's ability to identify image-text contextual misalignment within the evaluated dataset.

## Application Screenshots

The FactAlign application provides an interactive interface for analyzing image-text pairs and reviewing the generated reports.

### Analysis Report

The application displays the submitted image, textual claim, AI-generated description, and the predicted alignment status.

### Explanation and Evidence

Users can explore the model's explanation and review retrieved supporting sources.

### Model Evaluation

The application also provides access to model performance metrics and model details.

## Project Structure

```text
FactAlign/
│
├── notebooks/
│   ├── FactAlign_Training.ipynb
│   ├── FactAlign_Test_Demo.ipynb
│   └── FactAlign_Final_Demo.ipynb
│
├── app/
│   └── Test_App/
│
├── models/
│
├── assets/
│   └── application_screenshots/
│
├── results/
│
├── requirements.txt
├── .gitignore
└── README.md
```

*Note: The structure above is a suggested organization. Adjust folder names to match the actual repository contents.*

## Getting Started

### 1. Clone the Repository

```bash
git clone https://
