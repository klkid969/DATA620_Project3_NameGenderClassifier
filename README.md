# DATA 620 - Project 3: Name Gender Classifier

This project builds a name gender classifier using the NLTK names corpus. The goal was to classify names as male or female by applying and improving a Naive Bayes classifier.

## Approach
I started with a simple baseline model using the last letter of each name. From there, I incrementally improved the model by adding additional features such as the last two letters, the first letter, and the name length. These features helped the model better capture patterns in the structure of names.

## Results
The final model achieved:
- Dev-test accuracy: 0.786  
- Test accuracy: 0.754  

The slight decrease in performance on the test set was expected, since the model was tuned using the dev-test set and the test set represents unseen data.

## Reflection
This project reinforced the importance of feature selection in building a classifier. Small changes, such as focusing on name endings, had a noticeable impact on performance. It also helped me better understand how training, dev-test, and test sets are used to build and evaluate models in a structured way.
