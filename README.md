# Naive Bayes Email Classifier

This project contains a small email spam classification demo built around the Naive Bayes theorem. It includes a Jupyter notebook for the model workflow, a CSV dataset for experimentation, and a simple HTML page that explains the idea behind the classifier.

## Contents

- [email_classification_using_NaiveBayes.ipynb](email_classification_using_NaiveBayes.ipynb) - notebook with the classification workflow
- [email_spam_dataset.csv](email_spam_dataset.csv) - dataset used for training and testing
- [index.html](index.html) - lightweight theorem/demo page
- [LICENSE](LICENSE) - project license

## How to use

Open the notebook in Jupyter or VS Code to run the email classification workflow step by step. The dataset is already included in the repository, so no extra download is needed.

To view the HTML demo, open [index.html](index.html) directly in your browser. You can also serve the folder locally if you prefer:

```bash
# from the project root
python3 -m http.server 8000
# then open http://localhost:8000 in your browser
```

## About Naive Bayes

Naive Bayes is a probabilistic classifier based on Bayes' theorem with the "naive" assumption that features are conditionally independent given the class. The core formula is:

$$
P(C\mid X) = \frac{P(X\mid C)\,P(C)}{P(X)}
$$

Where:

- $P(C\mid X)$ is the posterior probability of class $C$ given features $X$.
- $P(X\mid C)$ is the likelihood of features given class $C$.
- $P(C)$ is the prior probability of class $C$.
- $P(X)$ is the evidence used to normalize the result.

This approach is commonly used for spam detection, document classification, and other text classification problems.

## License

See [LICENSE](LICENSE) for details.

## Author

MAqeel151214
