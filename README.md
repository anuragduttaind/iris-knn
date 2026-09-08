In this project, the K-Nearest Neighbors (KNN) algorithm was implemented to classify Iris flowers into three different species: Iris-setosa, Iris-versicolor, and Iris-virginica. The dataset was first explored and checked for missing values. The ID column was removed, and the remaining numerical features were standardized using StandardScaler. Different K values were tested to understand their effect on model performance. Using K = 7, the model achieved approximately 96.67% accuracy on the test dataset. The confusion matrix showed that only one test sample was incorrectly classified. Overall, KNN performed very well for this Iris classification problem.
🌸 Iris Species Classification Using KNN
1. Project Objective
The main objective of the project was to classify iris flowers into three different species using the K-Nearest Neighbors (KNN) machine learning algorithm.
The prediction was based on four measurements:
Sepal Length
Sepal Width
Petal Length
Petal Widt
The three possible species were Iris-setosa, Iris-versicolor, and Iris-virginica.
So, this is a supervised machine learning, multiclass classification project.
2. Understanding the Dataset

First, I used the Iris dataset.
The dataset contained:
150 flower records
4 input features
1 target variable
1 ID column
The ID column was only used to identify each flower, while the four measurements were used as features for prediction.
Dataset structure
Input:
Sepal Length, Sepal Width, Petal Length, Petal Width
Output:
Iris-setosa / Iris-versicolor / Iris-virginica

3. Loading and Exploring the Data
After loading the dataset, I first inspected the data to understand its structure.
checked:
Number of rows
Number of columns
Column names
Data types
First few records
Missing values
The dataset had 150 rows and 6 columns.
This initial exploration is important because before building any machine learning model, we need to understand what type of data we are working with.

4. Checking Missing Values
Next, I checked whether any values were missing.
The result showed:
There were no missing values in the dataset.
Therefore, there was no need to perform mean, median, or other missing-value imputation.
Tis made the dataset ready for the next preprocessing step.

5. Selecting Features and Target
ext, I separated the dataset into:
Features — X
The four flower measurements:
Sepal Length
Sepal Width
Petal Length
Petal Width
Target — y
The flower species:
Iris-setosa
Iris-versicolor
Iris-virginica
I also removed the ID column because it doesn't describe the characteristics of the flower and should not influence the prediction.

6. Splitting the Dataset
after selecting the features and target, I divided the dataset into two parts:
Training data
80%→ 120 records
This data was used to train the KNN model.
Testing data
20% → 30 records
This data was kept separate and used to check how well the trained model performs on unseen data.
Why do we split the data?
Because if we test the model using the same data that it learned from, we cannot properly determine whether it can make predictions on new data.

7. Feature Standardization
This was an important preprocessing step.
KNN works by calculating the distance between data points.
The four features can have different numerical ranges. If one feature has a larger scale, it can have more influence on the distance calculation.
Therefore, I standardized the features using StandardScaler.
Simple example
Imagine:
Feature A ranges from 1–10
while:
Feature B ranges from 100–1000.
Feature B could dominate the distance calculation.
Standardization puts the features on a comparable scale.
Importantly, I fitted the scaler using the training data and then applied that transformation to the testing data. This avoids data leakage.

8. Understanding KNN
Now comes the main machine learning algorithm: K-Nearest Neighbors.
KNN works based on the idea:
Similar data points tend to belong to the same class.
Suppose a new flower needs to be classified.
If I choose:
K = 5
KNN finds the 5 closest flowers from the training dataset.
For example:
3 are Iris-versicolor
2 are Iris-virginica
Since Iris-versicolor has the majority vote, the new flower is classified as:
Iris-versicolor
So KNN doesn't create a complicated mathematical model in the traditional sense. Instead, it uses the nearest examples and majority voting to make a classification.

9. Training the KNN Model
Initially, I selected:
K = 5
The KNN model was trained using the standardized training data.
At this stage, the model learned the relationship between:
Flower measurements → Flower species
10. Making Predictions

After training the model, I gave it the 30 test records.
The model predicted a species for each test flower.
For example, predictions could be:
Iris-setosa
Iris-setosa
Iris-virginica
Iris-versicolor
etc.
These predictions were then compared with the actual species in the testing dataset.
11. Evaluating the Model with Accuracy

The first evaluation metric I used was accuracy.
Accuracy tells us:
How many predictions were correct out of all predictions.
With:
K = 5
the model achieved:
93.33% accuracy
This means the model correctly classified approximately 93% of the test flowers.

12. Experimenting with Different K Values
One of the important requirements of the project was to experiment with different K values.
I tested:
K = 1
K = 3
K = 5
K = 7
K = 9
The results were:
K Value	Accuracy
1	96.67%
3	93.33%
5	93.33%
7	96.67%
9	96.67%
These results show that changing K can affect the model's performance.
For this particular train/test split, K = 7 and K = 9 achieved the highest accuracy among the tested values.

13. Selecting the Final K

Based on the experiment, I selected:
K = 7
because it achieved:
96.67% accuracy
Then I trained the final KNN model using K = 7 and generated the final predictions.

14. Confusion Matrix
After accuracy, I used a confusion matrix to understand the predictions in more detail.
The confusion matrix was:
10   0   0
0   10   0
0    1   9

hat does this mean?
For Iris-setosa:
1 were correctly classified.
For Iris-versicolor:
10 were correctly classified.
For Iris-virginica:

9 were correctly classified.
Ad:
1 Iris-virginica was incorrectly classified as Iris-versicolor.
Therefore:
29 correct predictions out of 30
which gives
96.67% accuracy
15. Classification Report

I also evaluated the model using:

precision
Recall
F1-score
Support
The overall accuracy was approximately:
97%
he model performed very well for all three Iris species.
Why use a classification report?
Accuracy alone doesn't tell us how the model performs for each individual class
The classification report allows us to understand the performance of:
Setosa
Versicolor
Virginica
individually.
16. Visualizing K Values and Accuracy

Next, I visualized how accuracy changed when the K value changed.
The graph had:
X-axis → K Value
Y-axis → Accuracy
This allowed me to visually understand which K values performed better.
This is useful because instead of only looking at numbers, we can visually compare the performance of different K values.

17. Decision Boundary Visualization

Finally, I created a decision boundary visualization.
Since the original dataset has four features, directly visualizing all four dimensions is difficult.
Therefore, I selected two features:
Petal Length and Petal Width
and created a 2D representation.
The visualization shows different regions where KNN predicts:
Iris-setosa
Iris-versicolor
Iris-virginica
In simple terms:
The decision boundary shows how KNN divides the feature space into different species region

🔄 Complete Project Flow
You can remember your whole project using this flow:
Iris Dataset
↓

Understand the Data

↓

Check Missing Values

↓

Remove ID Column

↓

Separate Features and Target

↓

Train-Test Split

↓

Feature Standardization

↓

Apply KNN

↓

Test Different K Values

↓

Select Best K

↓

Make Predictions

↓

Evaluate Accuracy

↓

Confusion Matrix

↓

Classification Report

↓

Accuracy/K Visualization

↓

Decision Boundary

↓

Final Conclusion
