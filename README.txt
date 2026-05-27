List of files:

1. subtaskI:
    - preprocess: preprocess the data for the whole project.
    - Decision_tree: Trains a separate decision tree for each label and returns both the ensemble model and an array
     of per-label positive-class probabilities.
    - Baseline: Preprocesses data, fits per-label decision trees at multiple depths, predicts on a test split, and
     saves both predictions and true labels to CSV.
    - BoostedMetastasisNN: Trains a dropout-regularized feedforward NN on the decision-tree probability features using
     Adam and binary cross-entropy.
    - CSV files for train\test.
    - Predicting_Metastasis: Main.

2. subtaskII:
    - part2_baseline: the baseline of this part - uses XGB.
    - part2: the model itself; NN that uses the XGB.
    - - CSV files for train\test.

3. subtaskIII:
    - project: includes the whole report for the hackathon and the specific report for part 3.
    - Data_analysis: first direction (explanation in project.pdf).

