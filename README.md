#  Student Placement Prediction using Multiple Machine Learning Models

This project predicts whether a student is likely to get placed by comparing the performance of multiple Machine Learning algorithms.

The system evaluates different models, compares their accuracy, and uses the best-performing model for final placement prediction.

---

##  Features

- Student Placement Prediction
- Model Comparison
- Feature Scaling using StandardScaler
- Probability-Based Prediction
- Feature Importance Analysis
- Data Visualization
- Model Persistence using Joblib
- User Input Validation

---

##  Machine Learning Models Used

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)

---

## Dataset Features

The model uses the following inputs:

- CGPA
- Aptitude Score
- Communication Skills
- Number of Projects
- Internship Status
- Certifications Count

### Target Variable

- Placement (Yes / No)

---

##  Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Joblib

---

##  Project Structure

```
student-placement-prediction-model-comparison/
│
├── students_placement_10000.csv
├── placement_model.pkl
├── placement_prediction.py
└── README.md
```

---

##  Model Evaluation

The models are evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix
- Feature Importance Analysis

Visualizations include:

- Placement Distribution
- Feature Importance Chart
- Placement Prediction Analysis

---

##  Feature Scaling

This project uses StandardScaler to normalize feature values before training.

Benefits:

- Improved model performance
- Better KNN and SVM accuracy
- Consistent feature representation

---

##  Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/student-placement-prediction-model-comparison.git
```

Install required packages:

```bash
pip install pandas matplotlib scikit-learn joblib
```

Run the project:

```bash
python placement_prediction.py
```

---

##  Sample Input

```
CGPA: 8.5
Aptitude: 85
Communication: 90
Projects: 4
Internship: Yes
Certifications: 5
```

### Sample Output

```
Best Model: Random Forest

Chance of Placement: 96.40%

Prediction: Placed
```

---

##  Learning Outcomes

- Data Preprocessing
- Feature Scaling
- Model Comparison
- KNN Classification
- SVM Classification
- Random Forest Analysis
- Model Evaluation
- Data Visualization
- Machine Learning Workflow

---

##  Future Improvements

- Add XGBoost and CatBoost
- Hyperparameter Tuning
- Streamlit Dashboard
- Real-Time Placement Prediction
- Cloud Deployment
- Explainable AI (SHAP)

---

##  Author

Developed as a Machine Learning project to compare multiple classification algorithms and predict student placement using academic and skill-based features.

⭐ If you found this project useful, don't forget to star the repository!
