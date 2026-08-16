# Machine Learning Internship Projects

## Overview

This repository contains the projects and practical tasks completed during my **5-week Machine Learning internship**.

The internship focused on applying Machine Learning concepts to real-world datasets, including regression, optimization, recommendation systems, Natural Language Processing (NLP), and customer segmentation.

Each week's work is organized in a separate folder containing the corresponding **Jupyter Notebook and dataset used for the task**.

---

## 📂 Repository Structure

```text
INTERNSHIP-PROJECTS/
│
├── WEEK-1/
│   ├── Regression_Analysis.ipynb
│   └── House Price India.csv
│
├── WEEK-2/
│   ├── Genetic_Algorithm_Optimization.ipynb
│   ├── wdbc.data
│   ├── wdbc.names
│   └── breast+cancer+wisconsin+diagnostic.zip
│
├── WEEK-3/
│   ├── Recommender_System.ipynb
│   ├── ml-latest-small/
│   └── ml-latest-small.zip
│
├── WEEK-4/
│   ├── Spam_Detection.ipynb
│   └── spam.csv
│
└── WEEK-5/
    ├── Customer_Segmentation.ipynb
    └── Mall_Customers.csv
```

---

# 📅 Weekly Projects

## Week 1 — Regression Analysis

### Objective

The objective of Week 1 was to understand and implement regression techniques for predicting continuous values using real-world data.

### Tasks Performed

* Loaded and explored the dataset.
* Performed Exploratory Data Analysis (EDA).
* Generated histograms and correlation heatmaps.
* Handled missing values.
* Encoded categorical features.
* Applied `StandardScaler` for numerical feature scaling.
* Trained a **Linear Regression** model.
* Trained a **Random Forest Regressor**.
* Compared model performance.

### Evaluation Metrics

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

### Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## Week 2 — Genetic Algorithm Optimization

### Objective

The objective of Week 2 was to understand how a **Genetic Algorithm (GA)** can be used for feature selection and optimization of a Random Forest classifier.

### Tasks Performed

* Loaded and prepared the dataset.
* Trained a baseline Random Forest classifier.
* Recorded baseline accuracy.
* Represented feature subsets using binary strings.
* Implemented a fitness function based on Random Forest accuracy.
* Implemented Genetic Algorithm operations:

  * Population initialization
  * Selection
  * Crossover
  * Mutation
* Ran the Genetic Algorithm for multiple generations.
* Selected an optimal feature subset.
* Trained a new Random Forest model using selected features.
* Compared the optimized model with the baseline model.

### Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* Genetic Algorithms
* Jupyter Notebook

---

## Week 3 — Recommender System

### Objective

The objective of Week 3 was to develop a movie recommendation system using **content-based filtering, collaborative filtering, and a hybrid approach**.

### Tasks Performed

### Content-Based Filtering

* Processed movie genre information.
* Converted genres into numerical representations using **TF-IDF**.
* Calculated similarity using **Cosine Similarity**.
* Generated Top-5 similar movie recommendations.

### Collaborative Filtering

* Created a user-item rating matrix.
* Calculated item-item similarity.
* Generated recommendations based on users' highly rated movies.

### Hybrid Recommendation

Combined content-based and collaborative filtering scores to generate a final recommendation list.

Example weighting:

```text
30% Content-Based
70% Collaborative
```

### Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* TF-IDF
* Cosine Similarity
* Jupyter Notebook

---

## Week 4 — Spam Detection

### Objective

The objective of Week 4 was to build a Machine Learning model for detecting whether an SMS message is **spam or legitimate (ham)**.

### Text Preprocessing

The text data was processed using:

* Lowercase conversion
* Punctuation removal
* Stopword removal
* Porter Stemming

### Feature Extraction

Text messages were converted into numerical features using:

**TF-IDF (Term Frequency–Inverse Document Frequency)**

### Machine Learning Models

Two classification models were trained:

* Multinomial Naive Bayes
* Logistic Regression

### Evaluation

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Classification Report

### Technologies

* Python
* Pandas
* NumPy
* NLTK
* Scikit-learn
* TF-IDF
* Jupyter Notebook

---

## Week 5 — Customer Segmentation

### Objective

The objective of Week 5 was to segment customers into meaningful groups based on their **Annual Income** and **Spending Score**.

### Tasks Performed

* Loaded the Mall Customers dataset.
* Explored the dataset.
* Selected relevant features.
* Used the **Elbow Method** to determine the appropriate number of clusters.
* Plotted inertia against different values of K.
* Applied **K-Means Clustering**.
* Visualized customer clusters using scatter plots.
* Interpreted the characteristics of each customer segment.

### Example Customer Segments

* High Income, High Spending
* High Income, Low Spending
* Low Income, High Spending
* Low Income, Low Spending
* Moderate Income, Moderate Spending

### Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* K-Means Clustering
* Jupyter Notebook

---

# 🛠️ Technologies Used

| Technology        | Purpose                            |
| ----------------- | ---------------------------------- |
| Python            | Programming language               |
| Jupyter Notebook  | Development and experimentation    |
| Pandas            | Data manipulation                  |
| NumPy             | Numerical computation              |
| Matplotlib        | Data visualization                 |
| Seaborn           | Statistical visualization          |
| Scikit-learn      | Machine Learning algorithms        |
| NLTK              | Natural Language Processing        |
| TF-IDF            | Text feature extraction            |
| K-Means           | Customer clustering                |
| Random Forest     | Classification and regression      |
| Genetic Algorithm | Feature selection and optimization |

---

# 📈 Machine Learning Concepts Covered

During the five-week internship, the following concepts were implemented:

* Exploratory Data Analysis
* Data Cleaning
* Missing Value Handling
* Feature Encoding
* Feature Scaling
* Regression
* Classification
* Feature Selection
* Genetic Algorithms
* Recommendation Systems
* Content-Based Filtering
* Collaborative Filtering
* Hybrid Recommendation
* Natural Language Processing
* TF-IDF
* Text Classification
* K-Means Clustering
* Elbow Method
* Model Evaluation
* Data Visualization

---

# 📁 How to Run the Projects

### 1. Clone the repository

```bash
git clone https://github.com/zohaibshahid07/internship-projects.git
```

### 2. Open the project

Open the downloaded `internship-projects` folder in **VS Code**.

### 3. Install required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn nltk jupyter
```

### 4. Open a notebook

Navigate to the required week:

```text
WEEK-1
WEEK-2
WEEK-3
WEEK-4
WEEK-5
```

Open the corresponding `.ipynb` file in VS Code or Jupyter Notebook.

### 5. Run the notebook

Run the cells sequentially or use **Run All** after selecting the appropriate Python kernel.

---

# 🎯 Internship Learning Outcomes

This internship provided practical experience in developing Machine Learning solutions from data preparation to model training and evaluation.

The projects helped develop skills in:

* Data preprocessing
* Exploratory data analysis
* Machine Learning model development
* Model evaluation
* Feature engineering
* Optimization techniques
* Natural Language Processing
* Recommendation systems
* Unsupervised learning
* Data visualization
* Jupyter Notebook development
* Git and GitHub version control

---

# 👤 Author

**Mirza Zohaib Shahid**

Machine Learning Internship Projects — 2026

---

## 📌 Note

The datasets included in this repository are used for educational and internship project purposes. The notebooks demonstrate the implementation and practical application of Machine Learning concepts covered during the internship.
