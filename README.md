# Spam-email-detection

# Spam Email Detection Web Application

## Overview

Spam Email Detection is a Machine Learning-based web application that identifies whether an email message is spam or not spam (ham). The application helps users quickly detect fraudulent, promotional, and unwanted emails.

## Problem Statement

Online users frequently receive fraudulent and unwanted emails. Manually identifying spam emails can be difficult and time-consuming. This project uses Machine Learning techniques to classify emails as Spam or Not Spam automatically.

## Features

* Detects spam emails accurately.
* User-friendly web interface.
* Fast prediction using a trained Machine Learning model.
* Helps users identify potentially fraudulent emails.

## Technologies Used

### Programming Language

* Python

### Libraries

* NumPy
* Pandas
* Seaborn
* Scikit-learn
* NLTK

### Tools

* Jupyter Notebook
* PyCharm
* Machine Learning

## Dataset

The dataset was downloaded from Kaggle and used for training the Machine Learning model.

## Project Workflow

1. Downloaded the dataset from Kaggle.
2. Performed data preprocessing and cleaning in Jupyter Notebook.
3. Trained the Machine Learning model.
4. Saved the trained model as a `.pkl` file.
5. Created a virtual environment (venv) in PyCharm.
6. Developed the web application.
7. Integrated the trained model with the web interface.

## Installation

### Clone the Repository

```bash
git clone <repository-url>
cd spam-email-detection
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python app.py
```

## Usage

1. Open the web application in your browser.
2. Paste the email content into the input box.
3. Click the "Predict" button.
4. The application will display whether the email is Spam or Not Spam.

## Project Structure

```text
spam-email-detection/
│
├── app.py
├── model.pkl
├── vectorizer.pkl
├── requirements.txt
├── templates/
│ 
├
│   
│   
├── notebook/
│   └── spam_detection.ipynb
├── dataset/
│   └── spam.csv
└── README.md
```

## Future Enhancements

* Improve model accuracy.
* Support multiple languages.
* Real-time email analysis.
* Email attachment scanning.

## Author

Abhishek

## License

This project is developed for educational and learning purposes.
