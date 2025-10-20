Kaiburr Project: Task 5 – Data Science Example

This repository contains the solution for Task 5 of the Kaiburr assessment, which focuses on text classification using consumer complaint data.

The project uses the Consumer Complaint Database to process complaint narratives and build a machine learning model that classifies them into one of four distinct categories.
All steps—from data preprocessing to model evaluation—are implemented in a Jupyter Notebook using Python, Pandas, NLTK, and Scikit-learn.

Project Details

Candidate: Yuvaraj Ayyanar

Institution: Amrita Vishwa Vidyapeetham, Coimbatore

How to Run This Project
1. Prerequisites

Ensure the following are installed on your system:

Python 3.x

pip for package installation

Internet connection (required to download the dataset and NLTK packages)

2. Setup and Execution
Clone the Repository
git clone [YOUR_GITHUB_REPO_LINK]
cd [YOUR_REPO_NAME]

Install Dependencies

It is recommended to use a virtual environment for package management.

# Create and activate a virtual environment (optional)
python -m venv venv
source venv/bin/activate  # For Windows: venv\Scripts\activate

# Install required libraries
pip install -r requirements.txt

Download the Dataset

The dataset is too large to host on GitHub.
Download complaints.csv from the official source below:

Dataset Source:
Consumer Complaint Database – data.gov

After downloading, place the file in the root directory of this project.

Run the Jupyter Notebook

Start the Jupyter Notebook server:

jupyter notebook


Open the file complaint_classification.ipynb.

Run all cells sequentially from top to bottom.
The notebook will automatically download required NLTK resources on the first execution.

Screenshots (Proof of Work)
1. Data Cleaning and Class Distribution

Displays the final distribution of the four target categories after cleaning, sampling, and mapping.
Highlights class imbalance addressed during modeling.

2. Text Pre-processing

Shows a side-by-side comparison of a complaint narrative before and after cleaning, including:

Lowercasing

Stopword removal

Lemmatization

3. Model Performance Comparison

Presents a summary table comparing model performance metrics (Accuracy, F1-Score, Time).
The Linear SVC model achieves the best overall results.

4. Final Model Evaluation

Displays the classification report of the best model (Linear SVC), confirming robust performance across all classes with a weighted F1-score of 0.88.

Technologies Used

Python 3.x

Pandas

NumPy

NLTK

Scikit-learn

Jupyter Notebook

Results Summary

Text preprocessing pipeline built for efficient narrative cleaning.

Multiple classification models trained and compared.

Linear SVC achieved top performance with an F1-score of 0.88.

Demonstrates effective handling of real-world text data with imbalanced classes.