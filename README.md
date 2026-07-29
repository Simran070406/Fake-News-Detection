# AI-Powered Fake News Detection Using Text Classification

A machine learning project that detects and classifies fake news articles using **Natural Language Processing (NLP)** and **Machine Learning** techniques. The project builds an end-to-end text classification pipeline to accurately distinguish between real and fake news.

---

## Project Overview

This project was developed as part of a **Summer Internship Program in AI & Machine Learning**. It demonstrates the complete workflow of a machine learning project, from data preprocessing and feature extraction to model training, evaluation, and performance comparison.

The primary objective is to build a reliable fake news detection system using text classification algorithms.

---

## Features

- Text preprocessing and cleaning
- Stopword removal and tokenization
- TF-IDF feature extraction
- Training multiple machine learning models
- Performance evaluation using standard metrics
- Comparison of different classification algorithms

---

## Machine Learning Pipeline

### 1. Data Preprocessing
- Text cleaning
- Removing punctuation and special characters
- Stopword removal
- Tokenization

### 2. Feature Engineering
- TF-IDF (Term Frequency–Inverse Document Frequency) Vectorization
- Conversion of text into numerical feature vectors

### 3. Model Building
The following machine learning models were trained and compared:

- K-Nearest Neighbors (KNN)
- Logistic Regression
- Random Forest Classifier
- Multi-Layer Perceptron (MLPClassifier)

### 4. Model Evaluation
Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## Repository Contents

| File | Description |
|------|-------------|
| `Fake_News_Detection.ipynb` | Main Jupyter Notebook containing preprocessing, model training, and evaluation |
| `Final_Report.docx` | Detailed project report in IEEE format |
| `Fake_News_Detection_Presentation.pptx` | Project presentation slides |
| `project_work_1.pdf` | Original project statement and guidelines |

> **Note:** The datasets (`Fake.csv` and `True.csv`) are not included in this repository due to GitHub file size limitations. You can download them from Kaggle and place them in the project root directory before running the notebook.

---

## Dataset

Download the dataset from Kaggle:

**Fake and Real News Dataset**

https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset

After downloading, place the following files in the project folder:

```
Fake.csv
True.csv
```

---

## How to Run the Project

1. Clone this repository.

```bash
git clone https://github.com/Simran070406/Fake-News-Detection.git
```

2. Navigate to the project folder.

3. Download the dataset from Kaggle.

4. Place `Fake.csv` and `True.csv` inside the project directory.

5. Install the required libraries.

```bash
pip install pandas numpy scikit-learn nltk matplotlib seaborn
```

6. Open **Fake_News_Detection.ipynb** in Jupyter Notebook or JupyterLab.

7. Run all cells to preprocess the data, train the models, and evaluate their performance.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Regular Expressions (Regex)
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Outcome

The project successfully classifies news articles as **Real** or **Fake** by applying NLP preprocessing techniques and multiple machine learning algorithms. Performance comparison helps identify the most effective model for fake news detection.

---

## Author

**Simran**

B.Tech – Mathematics and Computing  
Indira Gandhi Delhi Technical University for Women (IGDTUW)

---

If you found this project useful, consider giving this repository a star!
