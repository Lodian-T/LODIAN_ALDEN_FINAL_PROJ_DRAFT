# 📑 Group README Template

Each pair must include a `README.md` file inside their folder. Use this format:

## 1. Group Information
- **Group Name: Group 10**
- **Members: Marasigan, Alden B., Tupas, Lodian B.**
- **Topic: CNC Failure Predictive Maintenance Dataset**
- **Video Link:** [Video Presentation](https://drive.google.com/file/d/1c8z4IDrHmgOwTTFMlUv5G7z4aRCGksVE/view?usp=sharing)

## 2. Dataset
- **Dataset Title:** <p>AI4I 2020 Predictive Maintenance Dataset</p>
- **Source (URL or reference):** [Dataset Source](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset)
- **Where the cleaned file came from:** [Midterm Notebook](https://drive.google.com/file/d/1apnOlXEI-z0M8mT7fBU9EFf-DXkKJA-Z/view?usp=sharing)
- **Number of rows and columns after cleaning:** <p>10,000 Rows and 7 Columns (6 Variable Columns and 1 Target Column)</p>

## 3. The Prediction Problem
- **Target column:** <p>Machine Failure</p>
- **Input columns:** <p>Type (Light-duty, Medium-duty, Heavy-duty), Air Temperature, Process Temperature, Rotational Speed, Torque, and Tool Wear</p>
- **Is this a number or a class?** <p> The expected output of this machine-learning model is a classification-type answer. The value 0 means no failure and the machine is operating optimally. A value of 1 means a failure is detected and the machine has failed</p>

## 4. Model
- **Model used:** <p>Logistic Regression</p>
- **Why this model fits our target column:** <p>The typical output of logistic regression machine-learning model is based on classification. Given that the output of our model classifies whether a machine would fail or maintain optimal performance based on multiple variables. The group has identified that it is possible to sort/classify the target output of the model, and has thus come to the conclusion to use a logistic regression model.</p>
- **Feature scaling used:** yes or no, and why? <p>Yes, feature scaling was used on the model. The values of the features in the dataset have different numerical scales and ranges. So in order to make the values comparable to each other, scaling must be performed. </p>

## 5. Results

 **Metrics:**
|  | Precision | Recall | f1-score | Support | 
|---|---|---|---|---|
| No Failure| 0.99 | 0.81 | 0.89 | 1925 | 
| Failure | 0.15 | 0.84| 0.25 | 75 |
| Accuracy | | | 0.81 | 2000 | 
| Macro Average | 0.57 | 0.82 | 0.57 | 2000 | 
| Weighted Average | 0.96 | 0.81 | 0.87 | 2000 | 

 **What the numbers mean for our topic:** 
 
   These numbers represents the data and computed results of the model based on each respective sections. Focusing on the Confusion matrix results, the calculated precision of 'No Failure' was 0.99, which means that when the model
   predicts that the machine is healthy it is most definitely true. As for its accuracy which has an accumulated 81 percent accuracy, it means that majority of the shared predictions are correct which is approximately 1620/2000 correct        predictions.
   
### Resulting Image
  <p></p>
  <p align="center"><img src="images/METRICS.png" alt="Confusion Matrix" width="500"></p>
  <p align="center"> Confusion Matrix </p>
  <p></p>
  
## 6. Testing on New Data

  In the video presentation, the students used a set of data points that were used for testing. The data points used are seen below.

| Machine | Type | Air Temperature (K) | Process Temperature (K) | Rotational speed (rpm) | Torque (Nm) | Tool wear (min) | Expected Output |
|---|---|---|---|---|---|---|---|
| A | H | 300.3 | 310.2 | 1369 | 48.8 | 36 | 0 (No failure) |
| B | L | 296.9| 308.1 | 1435 | 45.3 | 62 | 0 (No failure) |
| C | L | 302.5 | 310.9 | 1356 | 55.5 | 101 | 1 (Failure) |

### Explanation for each machine outcomes:

| Machine | Explanation |
|---|---|
| Machine A (expected: no failure) = makes sense | Its temperature gap is 9.9 K, which is above the 8.6 K heat limit, and its power, torque and tool wear are all within safe limits. A "no failure" prediction therefore makes sense. Its high torque (48.8 Nm) and low speed could still push the model toward a false alarm, which would be a limitation. |
| Machine B (expected: no failure) = makes sense | Every reading is normal, with an 11.2 K temperature gap, safe power and a lightly used tool (62 min). It is the clearest healthy machine, so a "no failure" prediction with a low probability makes sense. If the model flags it, that would be a false alarm. |
| Machine C (expected: failure) = makes sense | Its temperature gap is only 8.4 K which is under 8.6 K and its speed is 1,356 rpm being under 1,380, so the heat dissipation rule makes it fail. A "failure" prediction therefore makes sense. The model can't see the temperature gap, so if it predicts failure it is probably reacting to the high torque and low speed instead, and if it predicts no failure it missed a real failure. |

## 7. Limitations and Responsible Use

- ### What this model should **not** be used for.
  <p> The model should not be used as the only source of information in regards to CNC equipment failure and preventive maintenance. The model is merely a supplement and accompaniment to the engineer's experience in the specified field and       should not be treated as the engineer's replacement. Not only that, do not use this model as a benchmark for the CNC's maximum operating limits, nor should you push the machine to run within that range. Always operate the CNC under safe, controlled conditions that respect the limits of the material, workspace, and equipment. </p>
  
- ### Who could be harmed if the prediction is wrong, and how badly.
  <p> The operators and owners of the CNC machine could be harmed, due to the uncertainty of the predictions, owners may encounter financial and production issues if the preventive maintenance of their machines are delayed or postponed.
  For the operators, their safety will be somewhat at risk, but mainly their systematic production line might be distorted and changed. </p>
  
- ### What in the data could make the model unfair or biased.
  <p>The dataset contains mostly 'No Failure' results (96.25%) and very few 'Failure' outcomes (3.75%), which may lead to hindrances such as biased predictions. This resulted in the students providing an approach to avoid such issues to happen which was to include a code 'class_weight='balanced'.  </p>
  
- ### What you would need before anyone could trust this in a real system.
  <p>The students considers increasing the data with machine failure or breakdowns, this is to avoid biased and imbalance predictions. Expand the dataset entirely with other factors that may affect
  CNC machining operations. Adding the data that includes the type of material of the workpiece that can harm or wear the tools and other machine parts can also be helpful. </p>

## 8. Key Insights
- Using Logistic Regression model in this data reached 81.00% accuracy, catching 63 of 75 failures and raising 368 false alarms.
- On the new data, 3 of 3 predictions matched what we expected.
- The score is NOT good enough to be the only safeguard, it misses 16% of failures and only 15% of its alarms are real. It can serve as a first screening tool.
- Logistic Regression draws a straight-line boundary, while failures often come from combinations such as torque x tool wear, so a tree-based model may do better.

## 9. How to Run
- Open the notebook in Google Colab.
- Install dependencies from `requirements.txt`.
- Upload and load the preprocessed dataset.
- Run the programs according to their respective sections (Section 1 - 13)

## Reflection:
-**Marasigan:**
<p> This project was very interesting since it actually had us students create our own machine learning model. On the subject of the model itself, it could perform even better with an alternative machine learning model like a decision tree or something similar, and a larger dataset with more failure cases. However, the current model is sufficient for our purposes. In the future, I'd like to actually learn more about this subject and hopefully utilize it in my own endeavors. </p>

-**Tupas:** 
<p> Learning how to integrate everything from the start of the semester until this particular project was indeed fulfilling for me. I enjoyed applying what I learned and performed in preprocessing the dataset and using it in creating a machine learning model. As for the model at hand, Logistic regression was used, I was not very familiar with it along with our new dataset, but the project came out great and very interesting. The students were planning on justifying the findings of this project using the decision tree diagram, however, it was out of the students' bounds and understanding. </p>
