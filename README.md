💵 Loan Approval Prediction – Streamlit ML App

A complete Machine Learning classification web app built with Streamlit to predict loan approval probability based on applicant financial and demographic data.

This project demonstrates end-to-end ML workflow:

Data loading

Preprocessing with pipelines

Model training & evaluation

Interactive prediction UI

⚠️ This project is for learning and practice purposes only, not for real financial decisions.

🚀 Live Features

📂 Load dataset dynamically from CSV

🧠 Train Logistic Regression model on demand

🧹 Automated preprocessing:

Missing value imputation

Feature scaling

One-hot encoding

📊 Model evaluation:

Accuracy

Precision

Recall

F1-Score

Confusion Matrix

🧪 Interactive loan approval prediction

⚡ Caching for fast performance

🧠 Machine Learning Details
Problem Type

Binary Classification

Target Variable

approved

1 → Loan Approved

0 → Loan Rejected

Model Used

Logistic Regression

max_iter = 2000

Preprocessing Pipeline

Numerical Features

Median Imputation

Standard Scaling

Categorical Features

Most Frequent Imputation

One-Hot Encoding (handle_unknown="ignore")

Implemented using Scikit-Learn Pipelines & ColumnTransformer.

🧾 Expected Dataset Schema

Your CSV file should contain columns similar to:

Column Name	Description
applicant_name	Applicant name (optional)
gender	M / F
age	Applicant age
city	City name
employment_type	Employment category
bank	Bank name
monthly_income_pkr	Monthly income
credit_score	Credit score
loan_amount_pkr	Requested loan amount
loan_tenure_months	Loan duration
existing_loans	Number of existing loans
default_history	0 = No, 1 = Yes
has_credit_card	0 = No, 1 = Yes
approved	Target variable (0 / 1)
🖥️ Tech Stack

Python

Streamlit

Pandas / NumPy

Scikit-Learn

📦 Installation & Setup
1️⃣ Clone the repository
git clone https://github.com/your-username/loan-approval-prediction.git
cd loan-approval-prediction

2️⃣ Create virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

3️⃣ Install dependencies
pip install -r requirements.txt

4️⃣ Run the Streamlit app
streamlit run lap.py

📄 requirements.txt

Create a file named requirements.txt with:

streamlit
pandas
numpy
scikit-learn

🧪 How to Use the App

Provide path to CSV dataset (default: loan_dataset.csv)

Click Train / Re-Train to train the model

Review model metrics and confusion matrix

Enter applicant details in the UI

Click Predict Approval

View approval result with probability

📊 Model Output

Approved → Green success message with probability

Rejected → Red error message with probability

👨‍💻 Author

Akbar Pirzada
Data Analyst | Machine Learning Enthusiast

📜 License

This project is released for educational and learning purposes only.