# Titanic survival prediction

A notebook experiment that uses passenger features to predict survival. The repository includes training and test data plus a sample submission under `Dataset/`.

## Run the notebook

Open `Titanic.ipynb`. Replace the original Colab Drive paths with `Dataset/train.csv` and `Dataset/test.csv` when working from this repository. Follow the preprocessing and TensorFlow training cells in order.

The notebook exports `predictions.csv`. Compare its column names and row order with `Dataset/gender_submission.csv`. Keep PassengerId for the export and Survived as the training target. Before reporting a score, record the validation split and how missing values were handled.
