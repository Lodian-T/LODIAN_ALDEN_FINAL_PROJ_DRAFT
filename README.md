# 📑 Group README Template

Each pair must include a `README.md` file inside their folder. Use this format:

## 1. Group Information
- **Group Name: Group 10**
- **Members: Marasigan, Alden B., Tupas, Lodian B.**
- **Topic: CNC Failure Predictive Maintenance Dataset**
- **Video Link:**

## 2. Dataset
- **Dataset Title: AI4I 2020 Predictive Maintenance Dataset**
- **Source (URL or reference): https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset **
- **Where the cleaned file came from:** (your midterm folder)
- **Number of rows and columns after cleaning: <p>10,000 Rows and 7 Columns (6 Variable Columns and 1 Target Column)</p>**

## 3. The Prediction Problem
- **Target column: <p>Machine Failure</p>**
- **Input columns: <p>Type (Light-duty, Medium-duty, Heavy-duty), Air Temperature, Process Temperature, Rotational Speed, Torque, and Tool Wear**</p>
- **Is this a number or a class? <p> The expected output of this machine-learning model is a classification-type answer. The value 0 means no failure and the machine is operating optimally. A value of 1 means a failure is detected and the machine has failed</p>**

## 4. Model
- **Model used: Logistic Regression**
- **Why this model fits our target column:** <p>The typical output of logistic regression machine-learning model is based on classification. Given that the output of our model classifies whether a machine would fail or maintain optimal performance based on multiple variables. The group has identified that it is possible to sort/classify the target output of the model, and has thus come to the conclusion to use a logistic regression model.</p>
- **Feature scaling used:** yes or no, and why? <p>Yes, feature scaling was used on the model. The values of the features in the dataset have different numerical scales and ranges. So in order to make the values comparable to each other, scaling must be performed. </p>

## 5. Results
- **Metrics:** (R squared and adjusted R squared, or confusion matrix and accuracy)
- **What the numbers mean for our topic:** (2 or 3 sentences)
- Embed your result images here:
  ```markdown
  ![Confusion Matrix](<img width="576" height="458" alt="METRICS" src="https://github.com/user-attachments/assets/629b0d95-17b7-40ab-9fc5-e4bde71e255d" />)
  ```
## 6. Testing on New Data
- List each new data point, the input values, the prediction, and whether it makes sense.

## 7. Limitations and Responsible Use
- What this model should **not** be used for.
- Who could be harmed if the prediction is wrong, and how badly.
- What in the data could make the model unfair or biased.
- What you would need before anyone could trust this in a real system.

## 8. Key Insights
- 3 to 5 main findings.

## 9. How to Run
- Open the notebook in Google Colab.
- Install dependencies from `requirements.txt`.
