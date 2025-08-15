# 🩺 Multiple Disease Prediction using Machine Learning

## Domain: Healthcare | Medical Diagnostics | Machine Learning in Clinical Decision Support

## 1️⃣ Business Understanding
Early diagnosis of diseases such as Diabetes, Heart Disease, and Parkinson’s is crucial for effective treatment and prevention of severe complications.
Traditional diagnosis methods often require invasive tests, lengthy medical evaluations, and specialized equipment. These can be expensive, time-consuming, and sometimes inaccessible, especially in remote areas.

By leveraging machine learning models, we can predict the likelihood of these diseases based on patient health metrics. This can help:

Assist doctors in early detection

Reduce unnecessary tests

Enable timely medical intervention

Improve accessibility to healthcare insights

## 2️⃣ Problem Statement
Develop a machine learning-based system that can predict the presence or absence of Diabetes, Heart Disease, and Parkinson’s disease using patient health parameters.

## 3️⃣ Goal
To create an integrated predictive model capable of:

Accepting patient medical data as input

Predicting the risk of Diabetes, Heart Disease, and Parkinson’s

Providing results instantly for faster decision-making

## 4️⃣ Solution Approach
The project uses supervised machine learning classification techniques to predict disease likelihood based on historical patient datasets.

The process follows CRISP-DM methodology:

Business Understanding – Define the need for early disease detection.

Data Understanding – Explore medical datasets for all three diseases.

Data Preparation – Clean, normalize, and preprocess the data.

Modelling – Train classification algorithms (e.g., Logistic Regression, Random Forest, SVM).

Evaluation – Measure performance using accuracy, precision, recall, and F1-score.

Deployment – Build a Streamlit web app for user interaction.
## 5️⃣ Understanding the Data
We use three separate datasets, one for each disease:

Diabetes Dataset (PIMA Indians Diabetes Database)
| Feature                  | Description                   |
| ------------------------ | ----------------------------- |
| Pregnancies              | Number of pregnancies         |
| Glucose                  | Plasma glucose concentration  |
| BloodPressure            | Diastolic blood pressure      |
| SkinThickness            | Triceps skin fold thickness   |
| Insulin                  | 2-Hour serum insulin          |
| BMI                      | Body mass index               |
| DiabetesPedigreeFunction | Diabetes likelihood function  |
| Age                      | Patient age                   |
| Outcome                  | 0 = No diabetes, 1 = Diabetes |

Heart Disease Dataset

| Feature        | Description                           |
| -------------- | ------------------------------------- |
| Age            | Age in years                          |
| Sex            | 1 = Male, 0 = Female                  |
| ChestPainType  | Type of chest pain                    |
| RestingBP      | Resting blood pressure                |
| Cholesterol    | Serum cholesterol                     |
| FastingBS      | Fasting blood sugar                   |
| RestingECG     | Resting electrocardiogram             |
| MaxHR          | Maximum heart rate achieved           |
| ExerciseAngina | Exercise-induced angina               |
| Oldpeak        | ST depression induced by exercise     |
| ST\_Slope      | Slope of the peak exercise ST segment |
| HeartDisease   | 1 = Yes, 0 = No                       |

Parkinson’s Disease Dataset
| Feature         | Description                         |
| --------------- | ----------------------------------- |
| MDVP\:Fo(Hz)    | Average vocal fundamental frequency |
| MDVP\:Fhi(Hz)   | Maximum vocal fundamental frequency |
| MDVP\:Flo(Hz)   | Minimum vocal fundamental frequency |
| MDVP\:Jitter(%) | Variation in fundamental frequency  |
| MDVP\:Shimmer   | Variation in amplitude              |
| NHR             | Noise-to-harmonics ratio            |
| HNR             | Harmonics-to-noise ratio            |
| status          | 1 = Parkinson’s, 0 = Healthy        |

## 6️⃣ Data Preparation
Handled missing values (if any)

Normalized/standardized numerical features

Encoded categorical features (e.g., chest pain type)

Split datasets into training (80%) and testing (20%)

## 7️⃣ Modelling
Algorithms used:

Logistic Regression

Random Forest Classifier

Support Vector Machine (SVM)

Gradient Boosting Classifier

Model Selection: Chose the model with the highest accuracy and balanced performance across metrics.

## 8️⃣ Evaluation
Metrics used:

Accuracy

Precision

Recall

F1-score

Confusion Matrix

Example (Heart Disease model performance):
| Metric    | Score |
| --------- | ----- |
| Accuracy  | 0.88  |
| Precision | 0.87  |
| Recall    | 0.85  |
| F1-score  | 0.86  |

## 9️⃣ Conclusion
Developed a Streamlit-based application that predicts the likelihood of Diabetes, Heart Disease, and Parkinson’s from patient data.

ML models achieved high accuracy for all three diseases.

The application can help in screening patients quickly and efficiently.

## 🔟 Future Work
Collect more real-world patient data

Improve interpretability with SHAP/LIME

Add more diseases for prediction

Deploy on cloud for public access

### 📚 References
PIMA Indians Diabetes Database – Kaggle

Heart Disease Dataset – Kaggle

Parkinson’s Disease Dataset – UCI

Scikit-learn documentation: https://scikit-learn.org

