#🚢 Titanic Survival Prediction #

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


👥 Contributors

Meraz • Lam • Arman
