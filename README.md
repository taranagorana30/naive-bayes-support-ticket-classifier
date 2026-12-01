# AI Support Ticket Classification using Naive Bayes

A Machine Learning desktop application that automatically classifies customer support tickets into different departments using the **Naive Bayes algorithm**.

This project uses Python, Scikit-learn, TF-IDF, Pandas, Matplotlib, and Tkinter to build an interactive customer support ticket classification system.

## Project Overview

Customer support teams receive many tickets every day. Manually assigning tickets to departments takes time and can cause delays.

This application predicts the correct department based on the customer's ticket message.

### Departments

- Billing
- Account
- Technical
- Shipping

## Features

- Customer support ticket input
- Automatic department prediction
- Naive Bayes classification
- TF-IDF text feature extraction
- Prediction confidence percentage
- Department probability graph
- Interactive Tkinter GUI
- Prediction history table
- Model accuracy evaluation
- Confusion matrix visualization
- Classification report

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Tkinter | Desktop GUI |
| Pandas | Dataset management |
| Scikit-learn | Machine Learning |
| TF-IDF | Text feature extraction |
| Multinomial Naive Bayes | Text classification |
| Matplotlib | Graph visualization |

## Machine Learning Workflow

1. Create a customer support ticket dataset.
2. Separate input features and target labels.
3. Split the dataset into training and testing data.
4. Convert text into numerical features using TF-IDF.
5. Train the Multinomial Naive Bayes model.
6. Predict the department for new tickets.
7. Evaluate the model using accuracy, precision, recall, and F1-score.
8. Visualize prediction probabilities and the confusion matrix.

## Project Structure

```text
naive-bayes-support-ticket-classifier/
│
├── support_ticket_classifier.py
├── README.md
└── requirements.txt
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/naive-bayes-support-ticket-classifier.git
```

### 2. Open the project folder

```bash
cd naive-bayes-support-ticket-classifier
```

### 3. Install required libraries

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python support_ticket_classifier.py
```

## Requirements

Create a `requirements.txt` file with:

```text
pandas
scikit-learn
matplotlib
```

Tkinter is included with most standard Python installations. On some Linux systems, it may need to be installed separately.

## Sample Ticket Predictions

| Customer Ticket | Expected Department |
|---|---|
| My payment was declined | Billing |
| I forgot my account password | Account |
| The mobile application keeps crashing | Technical |
| My delivery has not arrived | Shipping |

## Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

These metrics help measure how effectively the model classifies customer support tickets.

## Learning Objectives

This project demonstrates:

- Supervised Machine Learning
- Text classification
- Naive Bayes algorithm
- TF-IDF vectorization
- Train-test split
- Machine Learning pipelines
- Model evaluation
- Tkinter GUI development
- Matplotlib graph integration

## Future Improvements

- Train the model using a larger real-world dataset
- Load customer tickets from CSV or Excel
- Add ticket priority classification
- Store prediction history in a database
- Integrate with a customer support API
- Deploy the model using Flask or FastAPI
- Compare Naive Bayes with Logistic Regression and SVM

## Important Note

This is an educational company-style Machine Learning project using a small sample dataset.

The model's accuracy and prediction probabilities should not be considered reliable for real business decisions without training and validation on a larger, representative dataset.

## Author

Created as a Python and Machine Learning practice project.

If you find this project useful, please consider giving it a ⭐ on GitHub.
