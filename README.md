### 📧 Email Text Classification 

This project demonstrates a simple but effective text classification pipeline using TF‑IDF vectorization and Logistic Regression.
The goal is to categorize short email messages into four categories:

Work

Personal

Promotions

Spam

The project includes data preprocessing, feature extraction, model training, evaluation, and a confusion matrix visualization.

### 🗂️ Project Overview

This project uses a small simulated dataset of email texts and their corresponding categories.
The workflow includes:

Creating a labeled dataset

Converting text into numerical features using TfidfVectorizer

Training a Logistic Regression classifier

Evaluating the model using a classification report

Visualizing performance using a confusion matrix heatmap

### 🧰 Technologies Used

Python

Pandas

Scikit‑learn

TfidfVectorizer

LogisticRegression

classification_report

confusion_matrix

Matplotlib

Seaborn
### 📘 Dataset

A small, manually created dataset of 10 email messages:

| Email Text                                      | Category   |
|-------------------------------------------------|------------|
| "Meeting rescheduled to Monday at 9am."         | Work       |
| "50% off your next online order!"               | Promotions |
| "Don't forget Mom's birthday dinner."           | Personal   |
| "Important: Your account security alert."       | Work       |





