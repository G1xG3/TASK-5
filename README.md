# TASK-5
# Task 5: Decision Trees and Random Forests

Predicts heart disease with a decision tree and a random forest.

**Dataset:** Heart Disease (UCI Cleveland, 13 features), 303 rows; 302 after removing one duplicate.

**Cleaning notes**
- In this copy, target=1 is the healthier group (higher max heart rate, less exercise angina, fewer blocked vessels), so the label was flipped: 1 = heart disease.
- ca=4 and thal=0 are not valid codes, so they were treated as missing and filled with the most frequent value.

## How to run
Install the Graphviz program (https://graphviz.org/download/), then:

    pip install -r requirements.txt
    python trees_random_forest.py

## Results
| Model | Train accuracy | Test accuracy | 5-fold CV accuracy |
|---|---|---|---|
| Full decision tree (depth 10) | 1.000 | 0.754 | 0.731 ± 0.055 |
| Decision tree (depth 5) | 0.925 | 0.738 | 0.748 ± 0.057 |
| Random forest (300 trees) | 1.000 | 0.803 | 0.828 ± 0.041 |

- **Overfitting:** the full tree scores 100% on training data but only 75% on test data.
- **Depth control:** depth 5 had the best cross-validation score on the training data. It improved the CV average slightly, but not the score on this small test set (61 rows), so the gain from pruning is not conclusive.
- **Random forest:** best on both test and cross-validation.

![Depth vs accuracy](outputs/depth_vs_accuracy.png)
![Pruned tree](outputs/tree_pruned.png)

The full tree is in `outputs/tree_full.png`.

## Feature importance
![Feature importance](outputs/feature_importance.png)

Impurity-based importance ranks thal, thalach, cp, oldpeak and ca highest. Permutation importance on the test set ranks ca, cp and exang highest, with most others near zero. ca and cp rank high in both, so they are the most dependable signals. The test set is small, so treat the exact order with caution. Importance does not mean a feature causes disease.

