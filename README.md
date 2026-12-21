# Student Marks Prediction Using Linear Regression

## Project Overview
A supervised machine learning (regression) project that predicts students' final examination marks from their study hours.

## Assignment Objectives
1. Create or collect a dataset of study hours and examination marks.
2. Apply Linear Regression.
3. Train and test the model.
4. Predict marks for a student who studies 6 hours.
5. Calculate the model's performance.
6. Plot the regression line.

## Research Question
**Does increasing study hours improve predicted examination marks?**

## Dataset Description
`data/student_scores.csv` is a **synthetic** dataset. It is not real student data.

| Column | Meaning |
|---|---|
| `Study_Hours` | Hours studied (1.1 to 9.8) |
| `Exam_Marks` | Examination marks (32.5 to 98.3, on a 0–100 scale) |

It has 120 observations, generated with seed 42 as `marks = 30 + 6 × hours + noise` (normal noise, standard deviation 7), limited to 0–100.

## Technologies Used
Python, Pandas, NumPy, Matplotlib, Scikit-learn, Jupyter Notebook / Google Colab

## Linear Regression Explanation
Linear Regression fits a straight line that minimises the sum of squared errors:

`Marks = Intercept + Slope × Study Hours`

- **X (independent variable):** study hours
- **y (dependent variable):** examination marks
- **Slope (5.7580):** predicted marks rise by about 5.76 for each extra hour
- **Intercept (31.3053):** predicted marks at 0 hours (outside the data range, so interpret with care)

It suits this problem because the target is a continuous number and the data shows a roughly linear trend.

## Project Structure
```
student-marks-prediction/
├── data/student_scores.csv
├── notebooks/student_marks_prediction.ipynb
├── reports/regression_plot.png
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation Instructions
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## How to Run
```bash
jupyter notebook notebooks/student_marks_prediction.ipynb
```
Then choose **Run > Run All Cells**.

## Google Colab Instructions
1. Open [Google Colab](https://colab.research.google.com).
2. Choose **File > Upload notebook** and select `student_marks_prediction.ipynb`.
3. Choose **Runtime > Run all**.

No CSV upload is needed: if the file is missing, the notebook recreates the same synthetic dataset.

## Model Performance Metrics
Split: 96 training rows and 24 testing rows (`random_state=42`). Metrics use the testing data only.

| Metric | Value | Meaning |
|---|---|---|
| MAE | 5.8087 | Predictions are off by about 5.8 marks on average |
| MSE | 50.6128 | Average squared error; punishes large mistakes |
| RMSE | 7.1143 | Typical error size in marks, weighted towards large errors |
| R² Score | 0.8479 | The model explains about 84.8% of the variation in test marks |

## 6-Hour Prediction
For **6 study hours**, `model.predict()` gives **65.85 marks**. This is an estimate, not a guarantee.

## Regression Visualization
![Study Hours vs Examination Marks](reports/regression_plot.png)

## Results and Conclusion
**Yes, in this model increasing study hours raises the predicted marks.** The correlation is 0.9014, the coefficient is positive (5.7580) and the regression line goes upward.

Correlation is not causation. Attendance, preparation quality, prior knowledge and exam difficulty can also influence marks.

## Limitations
- The data is synthetic and was built with a positive relationship, so the results say nothing new about real students.
- Only one input feature is used.
- The test set is small (24 rows).
- A straight line can predict more than 100 marks for very high study hours.
- Predictions outside the observed range of study hours are unreliable.

## Author Information
**Muhammad Anees**, AI & Data Science Developer, Karachi, Pakistan

**Skills:** Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Machine Learning, Data Analysis, Data Visualization, n8n Automation, LlamaIndex

**Email:** aneessheikh1590@gmail.com

## GitHub and LinkedIn Links
- GitHub: https://github.com/aneessheikh1590-glitch
- LinkedIn: https://www.linkedin.com/in/anees-sheikh-8646b9366/
