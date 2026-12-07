# 🏅 Olympic Medal Prediction

A beginner machine learning project that predicts the number of Olympic medals a country may win using historical Olympic data.

The project uses **Linear Regression** to understand how factors such as the number of participating athletes and previous medal counts relate to a country's medal performance.

## 🎯 Project Overview

The objective of this project is to build a regression model that predicts a country's Olympic medal count based on historical information.

The project covers the fundamental stages of a machine learning workflow, from data exploration and preprocessing to model training and evaluation.

## 🛠️ Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## 📊 Dataset

The project uses Olympic historical data containing information about participating countries and their performance.

Some of the available attributes include:

- Team / Country
- Year
- Number of athletes
- Number of events
- Average age
- Previous medal count
- Total medals won

After handling missing values, the dataset contains 2,014 records and 7 columns.

## ⚙️ Project Workflow

1. **Data Exploration:** Examined the dataset and explored relationships between different variables.
2. **Data Preprocessing:** Handled missing values and prepared the data for model training.
3. **Feature Selection:** Selected `athletes` and `prev_medals` as the input features.
4. **Model Training:** Built a Linear Regression model using Scikit-learn.
5. **Train-Test Split:** Used a chronological split, training on data before 2012 and testing on data from 2012 onwards.
6. **Prediction:** Predicted medal counts for the test dataset.
7. **Evaluation:** Evaluated the predictions using Mean Absolute Error (MAE).

## 📈 Model Performance

| Metric | Result |
|---|---:|
| Algorithm | Linear Regression |
| Training records | 1,609 |
| Testing records | 405 |
| Mean Absolute Error (MAE) | 3.30 |

The model achieved an MAE of approximately **3.30 medals**, meaning its predictions differed from the actual medal counts by an average of approximately 3.30 medals on the test dataset.

## 📚 Key Learnings

Through this project, I gained practical experience with:

- Exploring and understanding datasets using Pandas.
- Performing data cleaning and preprocessing.
- Understanding feature selection and correlation.
- Implementing Linear Regression using Scikit-learn.
- Splitting data into training and testing sets.
- Making predictions and evaluating regression models.
- Understanding the importance of model limitations.

## ⚠️ Limitations

The model uses only two predictors: the number of athletes and the previous medal count.

Its predictions may be less reliable for countries with historically low medal counts or changing participation patterns. Additional features and more advanced modelling approaches could improve its performance.

## 🚀 Future Improvements

- Experiment with additional features.
- Compare Linear Regression with other regression algorithms.
- Explore more advanced feature engineering techniques.
- Improve predictions for countries with lower medal counts.

## 👨‍💻 About

This is one of my first hands-on machine learning projects, built while learning the fundamentals of machine learning and implementing the concepts alongside a tutorial.

The project helped me understand how a basic regression model works in practice and gave me a foundation for building more independent machine learning projects.
