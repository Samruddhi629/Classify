# Iris Flower Prediction App 🌸

A Machine Learning web application built using Python, Streamlit, and Scikit-learn that predicts the species of an Iris flower based on four user-provided measurements.

## 📌 Project Overview

This application uses a Random Forest Classifier to predict the species of an Iris flower.

Users can provide four input measurements through interactive sliders in the Streamlit sidebar:

- Sepal Length (cm)
- Sepal Width (cm)
- Petal Length (cm)
- Petal Width (cm)

Based on these measurements, the trained machine learning model predicts the flower species.

## 🎯 Dataset

This project uses the built-in Iris dataset provided by Scikit-learn.

The dataset contains three Iris flower species:

- Iris Setosa
- Iris Versicolor
- Iris Virginica

It contains 150 samples with four numerical features.

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- Streamlit
- Random Forest Classifier

## ⚙️ Machine Learning Workflow

1. Load the Iris dataset using Scikit-learn.
2. Convert the dataset into a Pandas DataFrame.
3. Separate input features and target labels.
4. Train a Random Forest Classifier.
5. Collect user input through Streamlit sliders.
6. Pass the input measurements to the trained model.
7. Display the predicted Iris flower species.

## 📂 Project Structure

```text
iris-flower-prediction/
│
├── app.py
├── README.md
└── requirements.txt
```

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/iris-flower-prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd iris-flower-prediction
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
streamlit run app.py
```

The application will open in your default web browser.

## 📦 Requirements

Create a `requirements.txt` file with the following dependencies:

```text
streamlit
pandas
scikit-learn
```

## 💡 Example Prediction

The user enters the following measurements:

| Feature      |  Value |
| ------------ | -----: |
| Sepal Length | 5.1 cm |
| Sepal Width  | 3.5 cm |
| Petal Length | 1.4 cm |
| Petal Width  | 0.2 cm |

The model predicts:

**Iris Setosa**

_Note: The prediction depends on the input measurements and the trained model._

## 🔮 Future Improvements

- Display prediction probabilities.
- Add model evaluation metrics such as accuracy and confusion matrix.
- Improve the user interface.
- Add visualizations for dataset exploration.
- Implement model persistence using Joblib.

## 👨‍💻 Author

Samruddhi

---

**If you find this project useful, consider giving the repository a star! ⭐**
