# Machine learning from scratch

*Team coursework · Python, NumPy, scikit-learn*

How closely can a custom optimizer reproduce a library model? We implemented linear and ridge regression, logistic regression, softmax classification, and support vector machines. We used reference models to check both predictions and the optimization process.

## Checking a linear SVM

On the Wisconsin breast cancer dataset, we compared a custom linear SVM with a linear scikit-learn SVC. We standardized inputs using training statistics and matched the regularization settings.

| Check | Observed result |
| --- | ---: |
| Custom objective after 20,000 iterations | 0.060450 |
| Reference objective | 0.060437 |
| Cosine similarity of weight vectors | 0.9997 |
| Agreement on test predictions | 100% |

The two models assigned the same labels to the test examples. Agreement measures consistency between implementations. Both can still make the same classification errors.

## Analyzing digit classification errors

On the Digits dataset, the custom softmax classifier reached **95.28% test accuracy**. Recall for digit 1 was only **80.56%**. Looking at individual classes exposed a weakness that overall accuracy obscured.

We also compared regularization strengths and inspected misclassified images alongside the learned class weights.
