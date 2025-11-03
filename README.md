# 🧠 Students' Mental Health Dashboard – Business Analytics Project

## 📋 Project Overview

This project aims to analyze and visualize **students’ mental health patterns** using **Business Analytics techniques**.  
By leveraging **Python** for data preprocessing and **Tableau** for interactive visualizations, the project provides data-driven insights into the factors affecting students’ well-being such as **study hours, sleep duration, stress levels, and academic performance**.

---

## 🎯 Objectives

- To clean and preprocess the _students_mental_health_processed.csv_ dataset using Python.
- To identify patterns and correlations between academic and lifestyle factors influencing mental health.
- To design an interactive **Tableau dashboard** that displays insights clearly and intuitively.
- To assist educators and institutions in understanding student wellness trends for informed decision-making.

---

## 🧰 Technologies Used

| Category           | Tools / Libraries                        | Purpose                                                     |
| ------------------ | ---------------------------------------- | ----------------------------------------------------------- |
| Data Preprocessing | **Python (NumPy, Pandas)**               | Data cleaning, transformation, and preparation              |
| Data Visualization | **Tableau**                              | Interactive dashboards and analytics visualization          |
| Data Source        | **students_mental_health_processed.csv** | Preprocessed dataset containing student wellness attributes |
| Optional           | **Matplotlib / Seaborn**                 | Exploratory data analysis (EDA) during preprocessing        |

---

## 🧪 Steps Followed

### 1️⃣ Data Preprocessing (Python)

1. Imported necessary libraries (`pandas`, `numpy`).
2. Loaded the dataset:
   ```python
   df = pd.read_csv('students_mental_health_processed.csv')
   ```

## 🧹 Data Preprocessing (Python)

- Cleaned missing values, standardized columns, and created derived metrics.
- Ensured uniform data types for numerical and categorical variables.
- Removed duplicate entries and handled inconsistent values.
- Exported the cleaned dataset for visualization in Tableau.

**Exported File:**  
`students_mental_health_processed.csv`

---

## 📊 Data Visualization (Tableau)

1. **Connected Tableau** to the cleaned dataset:  
   `students_mental_health_processed.csv`

2. **Created Multiple Sheets for:**

   - Sheet 1: Gender-wise Stress Level
   - Sheet 2: Study Hours vs Stress
   - Sheet 3: Sleep Duration vs Academic Performance
   - Dashboard: Students’ Mental Health Analytics

3. **Combined Sheets into an Interactive Dashboard** titled:  
   **“Students’ Mental Health Analytics Dashboard”**

---

## 🧠 Dashboard Features

- 🔹 Dynamic filters by **Gender**, **Age Group**, and **Sleep Duration**
- 🔹 KPIs showing **Average Stress Level** and **Academic Scores**
- 🔹 Trend analysis of lifestyle factors vs performance
- 🔹 Category comparisons and visual drill-downs
- 🔹 Clean, minimal layout optimized for readability and insight discovery

---

## 🚀 Future Improvements

- Integration with **live student feedback data** via APIs or Google Forms
- Addition of **predictive analytics** (Machine Learning models for stress prediction)
- Implementation of **sentiment analysis** using NLP on textual responses
- Deployment on **Tableau Public** or **Tableau Server** for online access
- Automated **report generation** and delivery for institutional stakeholders

---

## 🧩 Conclusion

This project demonstrates how combining **Python’s data manipulation capabilities** with **Tableau’s visualization power** can uncover deep insights into student wellness.

The interactive dashboard effectively:

- Identifies stress patterns among students
- Analyzes the impact of study hours and sleep on performance
- Supports **data-driven decision-making** for mental health improvement in educational institutions

Overall, the _Students’ Mental Health Analytics Dashboard_ is a step toward leveraging **Business Analytics** for promoting academic success and emotional well-being.
