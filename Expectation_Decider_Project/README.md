 <div align="center">

# 📊 Expectation Decider — Probability & Statistical Analysis

### *Student Performance Analysis Using Probability and Statistical Techniques*

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Statistical%20Computing-013243?style=for-the-badge&logo=numpy)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge)](https://matplotlib.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)

<br/>

Explanation video link: https://drive.google.com/file/d/1J17KLFzC1WUlCjvunyCZ0wmyuLfvHmWO/view?usp=sharing
> *"Behind every student result, there is a pattern waiting to be discovered through data."*

</div>

---

## 📋 Table of Contents

- 📌 Overview
- 🎯 Problem Statement
- ✨ Key Features
- 🏗️ Project Structure
- 🔄 Project Workflow
- 📚 Part A — Understanding Probability
- 📊 Part B — Types of Probability Events
- 🎲 Part C — Random Variables & Probability Distribution
- 🔵 Part D — Venn Diagram Analysis
- 📈 Part E — Contingency Table & Probability Calculations
- 🔍 Part F — Understanding Relationships
- 🧮 Part G — Bayes' Theorem Application
- 🛠️ Tech Stack
- 📈 Results & Insights
- 🏆 Advantages
- 🚀 How to Run the Project
- 📄 License
- 👤 Author
- 🙏 Acknowledgements

---

## 📌 Overview

**Expectation Decider** is a probability and statistical analysis project designed to understand the relationship between students' academic habits and their chances of passing a competitive mathematics examination.

The project uses a synthetic dataset containing information about **200 students**, including weekly study hours, attendance percentage, group discussion participation, previous test scores, and final examination results.

Using Python and statistical techniques, the project explores probability patterns and identifies meaningful insights from student performance data.

This project is designed to:

- Understand basic probability concepts and terminology.
- Calculate empirical and theoretical probability.
- Analyze random variables and probability distributions.
- Visualize overlapping conditions using a Venn diagram.
- Create contingency tables for categorical variables.
- Calculate joint, marginal, and conditional probabilities.
- Understand relationships between events.
- Apply Bayes' Theorem to academic performance scenarios.

**Note:** The dataset is synthetically generated for educational purposes and does not represent actual student records.

---

## 🎯 Problem Statement

> **Objective:** Analyze student performance data and understand how different academic factors are associated with the probability of passing a competitive mathematics examination.

An educational research institute wants to understand whether students' study habits, lecture attendance, group discussion participation, and previous test performance are associated with their final examination results.

As a Junior Data Analyst, the task is to analyze the available dataset using appropriate statistical and probability techniques.

### Dataset Description

| Field | Description |
|---|---|
| student_id | Unique identification number of each student |
| study_hours | Number of hours studied per week |
| attendance | Percentage attendance in lectures |
| group_discussion | Participation in group discussions (Yes/No) |
| previous_test_score | Marks obtained in the previous internal test |
| final_exam_pass | Final examination result (Pass/Fail) |

**Dataset Size:** 200 Students

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 📊 Probability Analysis | Understands basic probability concepts |
| 🎯 Empirical Probability | Calculates probability using observed data |
| 🧮 Theoretical Probability | Calculates probability using equally likely outcomes |
| 🎲 Random Variable | Defines the number of students passing out of three selected students |
| 📈 Probability Distribution | Constructs probability distribution tables |
| 🔵 Venn Diagram | Visualizes study hours and attendance conditions |
| 📋 Contingency Table | Compares group discussion participation with exam results |
| 🔗 Conditional Probability | Calculates probability based on given conditions |
| 🧠 Bayes' Theorem | Estimates passing probability using attendance information |
| 📉 Statistical Analysis | Analyzes student performance patterns |

---

## 🏗️ Project Structure

```text
📦 Expectation_Decider_Complete_Project
│
├── 📂 Asset
│
├── 📄 Expectation_Decider_Theory_Report.pdf
│
├── 📓 Expectation_Decider_Analysis.ipynb
│
├── 📊 expectation_decider_dataset.csv
│
├── 📄 README.md
│
└── 🎥 Project_Explanation_Video.mp4
```

---

## 🔄 Project Workflow

```text
              Project Start
                    |
                    ▼
          Generate Student Dataset
                    |
                    ▼
             Load CSV Dataset
                    |
                    ▼
         Data Understanding & Checks
                    |
                    ▼
           Basic Probability Analysis
                    |
                    ▼
       Empirical & Theoretical Probability
                    |
                    ▼
       Random Variable & Distribution
                    |
                    ▼
              Venn Diagram
                    |
                    ▼
          Contingency Table Analysis
                    |
                    ▼
          Conditional Probability
                    |
                    ▼
              Bayes' Theorem
                    |
                    ▼
          Final Results & Insights
                    |
                    ▼
             Project Complete
```

---

## 📚 Part A — Understanding Probability

### 📝 1. What is Probability?

Probability is a mathematical concept used to measure the likelihood of an event occurring.

Its value ranges from 0 to 1:

- 0 means an event is impossible.
- 0.5 means an event has an equal chance of occurring or not occurring.
- 1 means an event is certain.

**Formula:**

\[
P(A)=\frac{\text{Favourable Outcomes}}{\text{Total Outcomes}}
\]

### 🔍 2. Key Probability Terminology

| Term | Meaning |
|---|---|
| Experiment | An activity that produces an outcome |
| Sample Space | Set of all possible outcomes |
| Event | A particular outcome or group of outcomes |
| Outcome | A possible result of an experiment |
| Complement | An event not occurring |
| Independent Events | Events that do not affect each other's probabilities |
| Dependent Events | Events where one event affects the probability of another |

### 📌 3. Probability Event Examples

Examples from the student dataset:

1. A randomly selected student passes the final examination.
2. A student has attendance greater than 80%.
3. A student participates in group discussions.

---

## 📊 Part B — Types of Probability Events

### 1. Empirical Probability

Empirical probability is calculated using actual observations from the dataset.

**Formula:**

\[
P(A)=\frac{\text{Number of times event occurs}}{\text{Total observations}}
\]

Example:

The probability of selecting a student who passed the final examination:

\[
P(\text{Pass})=\frac{\text{Number of students who passed}}{200}
\]

### 2. Theoretical Probability

Theoretical probability is calculated using equally likely possible outcomes.

**Formula:**

\[
P(A)=\frac{\text{Favourable outcomes}}{\text{Total equally likely outcomes}}
\]

Example:

If a fair coin is tossed, the probability of getting heads is:

\[
P(H)=\frac{1}{2}=0.5
\]

---

## 🎲 Part C — Random Variable & Probability Distribution

### 1. Defining a Random Variable

Let X represent the number of students who pass the final examination out of three randomly selected students.

Possible values:

\[
X=0,1,2,3
\]

### 2. Probability Distribution

Assuming independent selections with replacement and using the dataset's observed pass probability \(p\):

\[
P(X=x)=\binom{3}{x}p^x(1-p)^{3-x}
\]

| X | Meaning |
|---|---|
| 0 | No student passes |
| 1 | One student passes |
| 2 | Two students pass |
| 3 | All three students pass |

The probabilities are calculated using the observed pass rate from the dataset.

### 3. Mean and Variance

**Mean:**

\[
E(X)=3p
\]

**Variance:**

\[
Var(X)=3p(1-p)
\]

---

## 🔵 Part D — Venn Diagram Analysis

A Venn diagram is used to visualize the relationship between two events.

### Conditions

- **Event A:** Students who study more than 10 hours per week.
- **Event B:** Students who attend more than 80% of classes.
- **Intersection:** Students satisfying both conditions.

Based on the generated dataset:

| Region | Number of Students |
|---|---:|
| Only A | 61 |
| Only B | 39 |
| Both A and B | 81 |
| Neither A nor B | 19 |
| **Total** | **200** |

### Probability of Both Conditions

\[
P(A\cap B)=\frac{81}{200}=0.405
\]

**Interpretation:** 40.5% of students satisfy both conditions.

---

## 📈 Part E — Contingency Table & Probability Calculations

A contingency table helps analyze the relationship between two categorical variables.

### Variables

- Group Discussion: Yes / No
- Final Exam Result: Pass / Fail

### 1. Joint Probability

Probability that a student participates in group discussions and passes the exam:

\[
P(A\cap B)=\frac{\text{Group Discussion Yes and Pass}}{200}
\]

### 2. Marginal Probability

Probability that a randomly selected student passes:

\[
P(B)=\frac{\text{Total Pass Students}}{200}
\]

### 3. Conditional Probability

Probability of passing the examination given that the student participates in group discussions:

\[
P(B|A)=\frac{P(A\cap B)}{P(A)}
\]

Where:

- A = Participates in group discussion.
- B = Passes the final examination.

---

## 🔍 Part F — Understanding Relationships

### 1. Interpretation of Conditional Probability

Conditional probability helps us understand how the likelihood of one event changes when another event is already known.

For example, the probability of passing among students who participate in group discussions may be different from the overall passing probability.

### 2. Event Relationships

The project examines whether group discussion participation and passing the final examination are:

- **Independent Events:** One event does not change the probability of the other.
- **Dependent Events:** The probability of one event changes when the other event occurs.
- **Mutually Exclusive Events:** Both events cannot happen together.

Two events are independent when:

\[
P(A\cap B)=P(A)\times P(B)
\]

The calculated probabilities are compared to determine whether the events appear independent or dependent.

---

## 🧮 Part G — Bayes' Theorem Application

Bayes' Theorem is used to calculate the probability of an event based on previously known information.

### Given Information

- 70% of students who pass have high attendance.
- 40% of students who fail also have high attendance.
- 60% of all students have high attendance.

### Objective

Find the probability that a student passed the examination given that they had high attendance.

### Formula

\[
P(Pass|High)=
\frac{P(High|Pass)\times P(Pass)}
{P(High)}
\]

First, calculate the overall passing probability using:

\[
0.60=0.70P(Pass)+0.40(1-P(Pass))
\]

\[
P(Pass)=\frac{2}{3}
\]

Now substitute:

\[
P(Pass|High)=
\frac{0.70\times 0.6667}{0.60}
\]

\[
P(Pass|High)=0.7778
\]

**Final Result:**

\[
\boxed{77.78\%}
\]

**Interpretation:** According to the given hypothetical information, a student with high attendance has a 77.78% probability of passing the examination.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| 🐍 Python 3.12 | Programming language |
| 🐼 Pandas | Data manipulation and analysis |
| 🔢 NumPy | Numerical and mathematical calculations |
| 📊 Matplotlib | Data visualization |
| 🔵 Matplotlib-Venn | Venn diagram visualization |
| 📓 Jupyter Notebook | Interactive analysis environment |
| 📁 CSV | Dataset storage |
| 💻 VS Code | Development environment |
| 🌐 GitHub | Project version control and hosting |

---

## 📈 Results & Insights

The project explores several important probability patterns from the student dataset.

Key observations include:

- Students' study hours can be analyzed alongside attendance.
- Venn diagram analysis identifies students satisfying both academic conditions.
- Contingency tables help compare group discussion participation with final examination results.
- Conditional probability explains the likelihood of passing under a specific condition.
- Bayes' Theorem demonstrates how prior information can be used to update probability estimates.
- Probability distributions help understand the possible number of passing students in a group of three.

**Note:** The actual results are based on the generated dataset. These observations describe statistical associations and do not establish cause and effect.

---

## 🏆 Advantages

| Advantage | Description |
|---|---|
| 🎓 Educational | Improves understanding of probability and statistics |
| 📊 Data-Driven | Uses a structured dataset for analysis |
| 🧮 Mathematical | Applies probability formulas and calculations |
| 📈 Visualization | Presents results through tables and diagrams |
| 🧠 Analytical Thinking | Develops statistical reasoning skills |
| 🐍 Python-Based | Demonstrates practical Python applications |
| 📚 Practical Learning | Connects theoretical concepts with real-world-style scenarios |
| 🔍 Insight Generation | Helps identify patterns in academic performance |

---

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### Step 2: Open the Project Folder

```bash
cd Expectation_Decider_Complete_Project
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib matplotlib-venn
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Analysis

1. Open `Expectation_Decider_Analysis.ipynb`.
2. Select the Python kernel.
3. Click **Run All**.
4. Check all outputs, calculations, tables, and visualizations.

---

# IMG

## discussion_vs_result

<img src="Asset/discussion_vs_result.png" width="70%">

---
## exam_outcomes
<img src="Asset/exam_outcomes.png" width="70%">

---
## study_hours_distribution
<img src="Asset/study_hours_distribution.png" width="70%">

---
## venn_diagram
<img src="Asset/venn_diagram.png" width="70%">

## 📄 License

This project is created for educational and academic purposes.

---

## 👤 Author

<div align="center">

### Krinal Dholakiya

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/krinaldholakiya)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/krinal-dholakiya-42920541a/)

**🎓 Role:** Junior Data Analyst  
**📍 Location:** Surat, Gujarat, India  
**🛠️ Skills:** Python · SQL · Excel · Power BI · Data Analytics

> *"Turning data into meaningful insights, one analysis at a time."*

</div>

---

## 🙏 Acknowledgements

Special thanks to the following learning resources:

- [Python Official Documentation](https://docs.python.org/3/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [NumPy Documentation](https://numpy.org/doc/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)
- [Jupyter Documentation](https://docs.jupyter.org/)
- [Khan Academy — Probability](https://www.khanacademy.org/math/statistics-probability)

---

<div align="center">

**Made with ❤️ using Python and Statistical Analysis**

*Expectation Decider — Probability & Statistical Analysis*

</div>
