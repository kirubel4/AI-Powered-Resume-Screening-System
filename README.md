# 📄 AI-Powered Resume Screening System

An end-to-end Natural Language Processing (NLP) project that automatically classifies resumes into job categories and assists recruiters in the resume screening process.

This system demonstrates how machine learning can be used to analyze unstructured resume text, extract meaningful patterns, and predict the most relevant job role for a candidate.

---

# 🚀 Project Overview

Recruiters often receive **hundreds or thousands of resumes** for a single job opening. Manually reviewing each resume is time-consuming, inefficient, and can introduce human bias.

This project aims to build an **AI-powered resume screening system** capable of:

- Automatically analyzing resume text
- Identifying relevant job categories
- Assisting recruiters with faster candidate filtering
- Demonstrating a full machine learning pipeline for text classification

The project covers the entire workflow from **data exploration to model evaluation**.

---

# 🎯 Problem Statement

The hiring process in many organizations involves manually reviewing large volumes of resumes. This creates several challenges:

- Slow resume screening process
- Difficulty identifying relevant skills quickly
- Human bias during candidate selection
- Inefficient recruitment pipelines

The goal of this project is to build a **machine learning system that can automatically classify resumes into job categories**, helping recruiters quickly identify suitable candidates.

---

# 📊 Dataset

The dataset used for this project is the **Resume Dataset for Job Classification** available on Kaggle.

Dataset Link:  
https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset

### Dataset Characteristics

- **Total Resumes:** 2,224
- **Number of Categories:** 24 job roles
- **Data Format:** Text
- **Fields:**
  - `Category` – Job role label
  - `Resume_str` – Full resume text

### Example Job Categories

- Data Science
- Web Developer
- HR
- Mechanical Engineer
- DevOps Engineer
- Testing
- Business Analyst
- Database Administrator

The dataset contains **real-world resume text**, which includes noise such as emails, links, formatting characters, and inconsistent structure.

---

# 🔎 Project Workflow

The project follows a complete **machine learning pipeline**:

1. **Data Loading**
   - Import and inspect the dataset
   - Explore structure and distributions

2. **Exploratory Data Analysis (EDA)**
   - Analyze job category distribution
   - Examine resume length patterns
   - Identify potential data imbalance

3. **Text Cleaning**
   - Remove URLs
   - Remove email addresses
   - Remove special characters
   - Convert text to lowercase

4. **Feature Engineering**
   - Convert resume text into numerical representations
   - Use TF-IDF vectorization
   - Capture important keywords and domain-specific phrases

5. **Model Training**
   - Train multiple machine learning models
   - Compare performance across models

6. **Model Evaluation**
   - Evaluate using accuracy and classification metrics
   - Visualize results using confusion matrices

---

# 🤖 Models Used

Multiple models were explored in order to compare performance:

### Logistic Regression
A baseline model commonly used for text classification problems.

### Support Vector Machine (SVM)
A strong performer for high-dimensional text data such as TF-IDF features.

### Deep Learning Model
A neural network model using sequence representations of resume text.

---

# 📈 Model Performance

The project compares traditional machine learning approaches with deep learning.

| Model | Accuracy |
|------|---------|
| Logistic Regression | ~0.64 |
| Support Vector Machine | ~0.7 |
| Deep Learning (LSTM) | lower on this dataset |

The **SVM model performed best**, which is common for text classification tasks with relatively small datasets.

---

# 🧠 Key Insights

Several insights emerged during the project:

- Traditional machine learning models often outperform deep learning on **smaller NLP datasets**.
- Resume text contains **domain-specific terminology**, which is captured well using TF-IDF features.
- Some job categories share similar vocabulary, making classification more challenging.
- Proper **text cleaning and feature engineering** significantly improve performance.

---

# 📌 Limitations

While the system demonstrates a working resume classification pipeline, there are some limitations:

- Dataset size is relatively small
- Some categories overlap in terminology
- Resumes may contain noisy or inconsistent formatting
- The system currently focuses only on **job category classification**

---

# 🔮 Future Improvements

The project can be expanded in several ways:

- Implement **skill extraction using Named Entity Recognition (NER)**
- Use **transformer-based models such as BERT**
- Build a **web application for resume upload and analysis**
- Improve classification performance through **hyperparameter tuning**
- Add **job recommendation capabilities**

---

# 🏗️ Applications

This system could be used in several real-world scenarios:

- Automated resume screening systems
- AI-powered recruitment tools
- HR analytics platforms
- Candidate recommendation systems

---

# 🎓 Learning Outcomes

This project demonstrates practical experience with:

- Natural Language Processing (NLP)
- Text preprocessing
- Feature engineering with TF-IDF
- Machine learning model comparison
- Model evaluation and visualization
- End-to-end ML project development

---

# ⭐ Project Status

Completed prototype demonstrating the **core machine learning workflow for resume classification**.

Future work will focus on **improving model accuracy and expanding system capabilities**.

---

# 📬 Acknowledgment

Dataset provided by the Kaggle community for educational and research purposes.
