# Stroke Prediction with Logistic Regression

This project uses a stroke dataset to practice a complete binary classification workflow. I explored the data, prepared it for modelling, trained a Logistic Regression model, and compared different prediction thresholds.

## What I did

1. **Loaded the data**  
   I read `stroke_dataset.csv` with pandas and checked the columns, data types, and summary statistics.

2. **Explored the data**  
   I plotted the numeric and categorical columns to get a better sense of their distributions. I also checked the target, `stroke`, and saw that the classes are imbalanced: most records are non-stroke cases.

3. **Prepared the data**  
   Some BMI values were missing, so I filled them with the median BMI. I converted the categorical columns into numeric indicator columns and saved the prepared data to `encoded_dataset.xlsx`.

4. **Split and scaled the data**  
   I separated the features from the `stroke` target and removed the `id` column. I split the data into training and test sets, keeping the stroke proportions similar in both sets. I standardized `age`, `avg_glucose_level`, and `bmi`; the scaler was fitted on the training data and then applied to the test data.

5. **Trained and evaluated the model**  
   I trained a Logistic Regression classifier with `class_weight="balanced"` to account for the class imbalance. I evaluated it using a confusion matrix, precision, recall, and ROC-AUC.

6. **Compared prediction thresholds**  
   Logistic Regression produces a probability for each case. I tested thresholds from `0.1` to `0.5` to see how they affect precision and recall. For example, at threshold `0.3`, recall was about `0.92` and precision about `0.10`. This catches more positive cases, but also gives more false positives.

## Files

- `main.ipynb` — notebook with the analysis and model
- `stroke_dataset.csv` — original dataset
- `stroke_dataset.xlsx` and `encoded_dataset.xlsx` — spreadsheet exports
- `num_cols_plt/`, `cat_cols_plt/`, and `target_plt/` — saved plots

## Run the notebook

Open `main.ipynb` in Jupyter Notebook or VS Code and run the cells in order. The dataset CSV should be in the same folder as the notebook.

> This is a learning project using the supplied dataset. Its model and results are not intended for medical diagnosis or clinical decisions.
