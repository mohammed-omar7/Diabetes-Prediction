# Diabetes Prediction

Predicts whether a patient has diabetes from eight clinical measurements, using the Pima Indians Diabetes dataset (768 patients, 268 with diabetes).

## Results

Four classifiers on the same 80/20 split (`random_state=2`):

| Model | Train accuracy | Test accuracy |
|---|---|---|
| Logistic Regression | 0.788 | **0.760** |
| k-Nearest Neighbours | 0.798 | 0.727 |
| Decision Tree | 1.000 | 0.708 |
| Random Forest | 1.000 | 0.753 |

Logistic Regression generalises best. Both tree models reach 1.00 on the training data and then drop to 0.71-0.75 on unseen data, which is overfitting.

## Files

- `diabetes_prediction.ipynb` - the analysis, runs end to end
- `diabetes.csv` - the dataset

## How to run

pip install -r requirements.txt
jupyter notebook

Open the notebook and Run All. It takes about five seconds.

## What I would do next

- Replace the zeros in Glucose, BloodPressure, SkinThickness, Insulin and BMI with the column median. Those zeros mean "not recorded" (374 of them in Insulin alone) and the model currently treats them as real measurements.
- Compare the models with 5-fold cross-validation on the training set, then use the test set once at the end for the final number, instead of choosing the model on the test set.
- Report precision, recall and a confusion matrix, not only accuracy, because 500 of the 768 patients are negative.
- Scale the features for k-Nearest Neighbours.
