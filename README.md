# 🌸 Iris Flower Classification Using Random Forest Classifier

## 📌 Project Overview

This project focuses on building a **Machine Learning classification model using the Random Forest Classifier** to predict the species of Iris flowers based on their physical measurements.

The model uses four numerical features — Sepal Length, Sepal Width, Petal Length, and Petal Width — to classify flowers into three different species: Setosa, Versicolor, and Virginica.

The project demonstrates the complete Machine Learning workflow, from data exploration and preprocessing to model building, hyperparameter experimentation, and performance evaluation.

## 🎯 Business Problem

Accurately identifying flower species based on physical measurements can help automate the classification process and reduce manual identification efforts.

The objective is to develop a reliable classification model that can predict the species of an Iris flower using its physical characteristics.

## 📂 Dataset Description

**Dataset:** Iris Dataset (Scikit-learn)

The dataset contains 150 records and 4 numerical input features.

### Input Features

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal in cm |
| Sepal Width | Width of the sepal in cm |
| Petal Length | Length of the petal in cm |
| Petal Width | Width of the petal in cm |

### Target Variable

The target variable represents three Iris flower species:

- Setosa
- Versicolor
- Virginica

## 🛠️ Technologies & Libraries Used

- **Python** – Programming language
- **NumPy** – Numerical computations
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Machine Learning model development and evaluation
- **Jupyter Notebook** – Development environment

## 🔄 Machine Learning Workflow

The project follows these steps:

1. **Data Collection** – Loaded the Iris dataset from Scikit-learn.
2. **Exploratory Data Analysis (EDA)** – Analyzed feature distributions, relationships, and class distributions.
3. **Data Cleaning** – Checked for missing values and duplicate records.
4. **Feature Selection** – Selected four numerical features for model training.
5. **Train-Test Split** – Divided the dataset into training and testing sets.
6. **Model Building** – Implemented the Random Forest Classifier.
7. **Prediction** – Predicted Iris flower species using test data.
8. **Model Evaluation** – Evaluated performance using classification metrics.
9. **Hyperparameter Experimentation** – Experimented with different Random Forest configurations to improve model performance.

## 🌳 Random Forest Classifier

Random Forest is an ensemble Machine Learning algorithm that combines multiple Decision Trees to make predictions.

For classification tasks, the final prediction is determined through majority voting among the individual decision trees.

The model was trained using the four Iris flower measurements to classify the three species.

## 📊 Model Performance

The model performance was evaluated before and after hyperparameter experimentation.

| Evaluation Metric | Baseline Model | Final Model |
|---|---:|---:|
| Accuracy | 93.33% | 96.67% |

The final model demonstrated strong classification performance across all three Iris flower species.

## ⚙️ Best Model Configuration

The following hyperparameters were selected for the final Random Forest model:

| Hyperparameter | Value |
|---|---|
| n_estimators | 100 |
| max_depth | 3 |
| criterion | gini |
| random_state | 42 |

## 📈 Key Results & Observations

- The baseline Random Forest model achieved 93.33% accuracy.
- Hyperparameter experimentation improved the accuracy to 96.67%.
- The model successfully classified all three Iris flower species with strong overall performance.

## 💡 Conclusion

The Random Forest Classifier successfully predicted Iris flower species using four numerical features.

Through hyperparameter experimentation, the model's accuracy improved from **93.33% to 96.67%**, demonstrating the importance of model optimization.

This project provided practical experience in Exploratory Data Analysis, Machine Learning classification, Random Forest implementation, model evaluation, and hyperparameter tuning.

## 📚 Key Skills Demonstrated

- Machine Learning – Classification
- Random Forest Algorithm
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Feature Selection
- Train-Test Split
- Model Building and Prediction
- Classification Evaluation Metrics
- Hyperparameter Experimentation
- Python Programming

## 👩‍💻 Author

**Machine Learning Project**

Developed as part of my hands-on Machine Learning learning journey.

---

⭐ If you find this project useful, consider giving this repository a star!
