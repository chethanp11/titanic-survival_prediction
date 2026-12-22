# Titanic survival prediction

How do logistic regression and a random forest perform on the same passenger data? These Python examples use the Titanic dataset to explore feature preparation, classification and prediction.

## Compare the models

| Script | Model | Prediction file |
| --- | --- | --- |
| [Logistic regression](build/titanic-survival_prediction_Log_reg.py) | A linear baseline for survival probability | `output.csv` |
| [Random forest](build/titanic-survival_prediction_Rand_For.py) | A collection of decision trees that can capture interactions | `output_RF.csv` |

Both examples start from [train.csv](data/train.csv), fill in missing ages, encode categories and hold out 40% of the labeled rows for evaluation. Compare the confusion matrices on that split. The separate [test.csv](data/test.csv) is for generating predictions.

## Before running

Use Python with pandas, NumPy, seaborn, Matplotlib and scikit-learn. Point `os.chdir` in each script to a local copy of the [data directory](data/). The scripts write prediction files there and may overwrite an earlier run. Newer seaborn releases may require keyword arguments such as `x="Survived"` for count plots.
