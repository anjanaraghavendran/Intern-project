# Internship Projects – AI/ML, Computer Vision & Predictive Analytics

This repository showcases a collection of projects and technical explorations undertaken during my internship, focusing on **Artificial Intelligence, Computer Vision, Graph-Based Analysis, and Machine Learning**.

The repository contains three projects exploring different approaches to intelligent document processing, structural relationship extraction from electrical diagrams, and predictive maintenance for water treatment systems.

---

## 📂 Projects Overview

### 1. SLD Information Extraction using OCR – Experimental Approaches

**File:** `Intern Task 1.ipynb`

An experimental exploration of Optical Character Recognition (OCR) techniques for extracting relevant information from electrical Single Line Diagrams (SLDs).

The project investigates different image and PDF processing techniques to extract textual information embedded within complex electrical engineering drawings.

**Key Areas Explored:**
- PDF processing and document rendering using **PyMuPDF (fitz)**.
- Image preprocessing and manipulation for improving OCR readability.
- Text extraction experiments using **Tesseract OCR**.
- Evaluation of OCR performance on electrical symbols, labels, equipment identifiers, and annotations.
- Exploration of image enhancement techniques to improve text recognition.
- Experimentation with different preprocessing configurations and OCR pipelines.

**Technologies & Tools:** Python, PyMuPDF (fitz), Tesseract OCR, Image Processing, Computer Vision.

**Objective:** Explore and evaluate OCR-based approaches for converting unstructured electrical diagram documents into machine-readable information, establishing a foundation for automated SLD information extraction.

---

### 2. Intelligent SLD Analysis using Vision-Language Models & Graph-Based Relationships

**File:** `Intern Task 2.ipynb`

An advanced approach to extracting and understanding information from electrical Single Line Diagrams using Vision-Language Models (VLMs) and graph-based representation.

Unlike conventional OCR approaches that primarily focus on text extraction, this approach explores the identification of diagram components and the relationships between them.

**Key Areas Explored:**
- Leveraging **Qwen Vision-Language Models** for visual understanding and component identification within SLDs.
- Extracting relevant component information and electrical equipment details from diagram representations.
- Exploring graph-based modelling to represent identified SLD components as **nodes** and their interconnections as **edges**.
- Analysing relationships and connectivity between electrical components.
- Structuring diagram information into graph representations for improved contextual understanding.
- Exploring connectivity-based analysis to understand the structural organization of electrical diagrams.

**Technologies & Tools:** Python, Qwen, Vision-Language Models (VLMs), Graph-Based Modelling, NetworkX (if used), Computer Vision.

**Objective:** Move beyond standalone text extraction towards contextual understanding of electrical diagrams by identifying components and modelling their interconnections through graph-based representations.

---

### 3. Remaining Useful Life (RUL) Prediction for RO Membrane Systems

**File:** `RO_Membrane_RUL_Pipeline.ipynb`

A Machine Learning-based predictive analytics project focused on estimating the Remaining Useful Life (RUL) of Reverse Osmosis (RO) membrane systems in water treatment plants.

The project explores data-driven techniques to analyse operational parameters, identify degradation patterns, and predict the remaining useful life of membrane systems.

**Key Areas Explored:**
- Exploratory Data Analysis (EDA) to understand operational data and identify underlying patterns.
- Data preprocessing, cleaning, and feature engineering.
- Analysing relationships between operational variables and membrane performance.
- Developing Machine Learning models for Remaining Useful Life (RUL) estimation.
- Model training, prediction, and performance evaluation.
- Exploring predictive maintenance approaches to support data-driven maintenance planning.

**Technologies & Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Machine Learning, Predictive Analytics.

**Objective:** Develop a data-driven approach to estimate membrane degradation and predict remaining useful life, potentially supporting proactive maintenance decisions and improved operational efficiency.

---

## 🛠️ Technology Stack

| Domain | Technologies |
|---|---|
| Programming | Python |
| OCR & Document Processing | Tesseract OCR, PyMuPDF |
| Computer Vision | Image Processing, Visual Analysis |
| Generative AI | Qwen, Vision-Language Models |
| Graph Analysis | Graph-Based Modelling, NetworkX (if used) |
| Data Science | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Google Colab, Jupyter Notebook |
| Version Control | Git, GitHub |

---

## 📁 Repository Structure

```text
Intern-project/
│
├── Intern Task 1.ipynb
│   └── Experimental OCR techniques for SLD information extraction
│
├── Intern Task 2.ipynb
│   └── Qwen-based SLD understanding and graph-based relationship analysis
│
├── RO_Membrane_RUL_Pipeline.ipynb
│   └── Machine Learning pipeline for RO membrane RUL prediction
│
└── README.md
```

---

## 🎯 Key Learning Outcomes

- Hands-on experimentation with OCR technologies and document processing pipelines.
- Understanding the application of Vision-Language Models for complex visual document interpretation.
- Exploring graph representations to model component relationships and connectivity.
- Applying Machine Learning techniques to real-world predictive maintenance problems.
- Experience with Python-based data processing, model development, and analytical workflows.

---

*These projects represent practical technical explorations and development work undertaken as part of my internship, spanning Computer Vision, Generative AI, Graph-Based Analysis, and Data Science.*
