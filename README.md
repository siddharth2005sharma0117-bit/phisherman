# 🎣 Phisherman

### Explainable AI-Powered Phishing Email Detection Platform

Phisherman is an AI-powered phishing email detection platform designed to analyse suspicious emails, identify potential threats, and explain the evidence behind its predictions.

Unlike conventional detection systems that primarily classify emails as safe or malicious, Phisherman aims to provide **transparent, evidence-based explanations** that help users understand why an email may be dangerous.

> **Our goal:** Move beyond phishing detection towards explainable and trustworthy email threat analysis.

---

## 🚧 Project Status

**Currently under active development.**

The project is in its initial development and research phase. Dataset investigation, research planning, system architecture and foundational development are ongoing.

Features described below represent the intended capabilities and development roadmap, not necessarily completed functionality.

---

## 🎯 Project Objectives

- Develop an intelligent phishing email detection system.
- Analyse multiple email-related signals rather than relying exclusively on textual content.
- Investigate the effectiveness of combining text-based and URL-based features.
- Provide understandable explanations behind model predictions.
- Improve prediction reliability through probability calibration.
- Evaluate model performance across different datasets and testing conditions.

---

## ⚙️ Planned Capabilities

| Component                | Intended Functionality                                              |
| ------------------------ | ------------------------------------------------------------------- |
| Email Analysis           | Analyse email content and structure.                                |
| URL Inspection           | Extract and investigate embedded URLs and domains.                  |
| Header Analysis          | Examine email headers and authentication information.               |
| AI/ML Detection          | Predict potential phishing threats using machine learning.          |
| Explainable AI           | Identify and communicate important factors influencing predictions. |
| Threat Assessment        | Present threat probabilities and supporting evidence.               |
| Security Recommendations | Suggest appropriate actions based on analysis.                      |
| Dashboard                | Present analysis results and security insights.                     |
| Reporting                | Generate structured security analysis reports.                      |

---

## 🧠 Research and AI/ML Direction

A major focus of Phisherman is investigating how different information sources contribute to phishing email detection.

The research direction includes:

- **Text-based analysis:** Extracting meaningful patterns from email content.
- **URL-based analysis:** Investigating characteristics of embedded links and domains.
- **Feature fusion:** Combining multiple feature categories for improved detection.
- **Explainable AI (XAI):** Understanding which features influence model predictions.
- **Probability calibration:** Evaluating whether predicted confidence scores are reliable.
- **Generalisation:** Investigating model performance across different datasets.

Potential evaluation techniques include:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC
- Brier Score
- Expected Calibration Error (ECE)

The final methodology and model selection will be determined through research and experimentation.

---

## 🏗️ Planned Technology Stack

### Frontend

- React.js
- TypeScript
- Vite
- Tailwind CSS

### Backend

- Python
- FastAPI

### AI/ML and Data Analysis

- pandas
- NumPy
- scikit-learn
- NLP libraries
- Explainable AI techniques

### Development Tools

- Git and GitHub
- Visual Studio Code
- Google Colab

*The technology stack may evolve as development progresses.*

---

## 🗂️ Project Architecture

The intended high-level workflow is:

```text
              USER
                |
                v
       FRONTEND INTERFACE
                |
                v
          FASTAPI BACKEND
                |
       +--------+--------+
       |        |        |
       v        v        v
     EMAIL     URL     HEADER
    ANALYSIS  ANALYSIS  ANALYSIS
       |        |        |
       +--------+--------+
                |
                v
       FEATURE EXTRACTION
                |
                v
        MACHINE LEARNING
                |
                v
        EXPLAINABILITY
                |
                v
       THREAT ASSESSMENT
                |
                v
       RESULTS & EVIDENCE
```

This represents the intended architecture and is subject to implementation and refinement.

---

## 🔬 Dataset Research

Dataset investigation is an important part of the project's research foundation.

The current research direction involves examining multiple email datasets for:

- Data quality and structural consistency.
- Email content and MIME characteristics.
- URL and domain availability.
- Email authentication information.
- Duplicate and near-duplicate records.
- Dataset bias and potential data leakage.
- Compatibility between different datasets.

The objective is to establish a reliable experimental foundation before finalising the machine learning methodology.

---

## 🛣️ Development Roadmap

- [x] Initial project repository established.
- [x] Initial project direction and objectives defined.
- [x] Preliminary system architecture planned.
- [ ] Complete dataset investigation and validation.
- [ ] Finalise research question and experimental methodology.
- [ ] Develop baseline machine learning models.
- [ ] Implement text-based and URL-based feature extraction.
- [ ] Experiment with combined feature models.
- [ ] Integrate explainability techniques.
- [ ] Evaluate probability calibration and model reliability.
- [ ] Develop backend analysis APIs.
- [ ] Integrate frontend and backend.
- [ ] Build the interactive threat analysis dashboard.
- [ ] Perform comprehensive testing and evaluation.

---

## 🌟 Core Philosophy

Phisherman is being developed around three fundamental principles:

**1. Detection**
Identify potentially malicious emails using multiple relevant signals.

**2. Explainability**
Provide meaningful evidence behind predictions rather than presenting unexplained classifications.

**3. Reliability**
Evaluate model performance, confidence and generalisation instead of relying on accuracy alone.

---

## 📌 Disclaimer

Phisherman is currently an academic research and development project. It is not yet a production-ready email security solution.

Its findings, predictions and intended capabilities will be evaluated and refined throughout development.

---

**Phisherman | Every Threat Has a Reason. We Find It.**
