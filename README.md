🚢 Titanic Survival Prediction

A machine learning project predicting passenger survival on the RMS Titanic using Exploratory Data Analysis, feature engineering, and a Random Forest Classifier.

📂 Files

MainFile.ipynb – Jupyter Notebook with EDA, preprocessing, model training, and evaluation

train.csv / test.csv – Titanic passenger datasets

resultfile.csv – Generated test predictions (PassengerId, Survived)

⚙️ Workflow & Key Features

Data Cleaning: Dropped high-sparsity/redundant columns (Cabin, Ticket, Name).

Feature Engineering:

Extracted and encoded social titles (Title) from passenger names.

Grouped Age into life-stage bins and imputed missing values based on Title mode.

Imputed missing Embarked (mode) and Fare (class mean), then discretized Fare into 4 quartile bands (FareBand).

Model & Results: Trained a RandomForestClassifier (80/20 train-validation split), achieving 84.36% validation accuracy.

🚀 Quick Start

# Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn jupyter

# Run the notebook
jupyter notebook MainFile.ipynb

Algorithm: Random Forest Classifier

The model is trained using passenger features to predict the target variable:

0 = Did not survive

1 = Survived

Data Loading: Import training and testing datasets.

Data Exploration: Analyze dataset structure, columns, and missing values.

Data Visualization: Visualize survival rates and survival patterns based on gender.

Data Cleaning: Remove unnecessary columns and handle missing values.

Feature Engineering: Create AgeGroup, Title, and FareBand features.

Data Encoding: Convert categorical features into numerical values.

Model Training: Split the training data and train a Random Forest Classifier.

Model Evaluation: Evaluate model performance using accuracy score.

Prediction: Generate passenger survival predictions and export them to a CSV file.


👥 Contributors


Meraz

Gender-based survival analysis , prediction, removal of unnecessary Cabin and Ticket columns.

Lam

Handling missing Embarked values, project integration, age grouping, passenger title extraction and title encoding.

Arman

Missing age categorization, age feature mapping, and removal of unnecessary Age and Name columns.
Data loading, initial exploration and model training evaluation
