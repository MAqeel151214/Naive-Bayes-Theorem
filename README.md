# Naive Bayes Classifiers

This project contains classification demos built around the Naive Bayes theorem. It includes Jupyter notebooks for the model workflows (email spam classification and movie sentiment analysis), a CSV dataset for experimentation, and a simple HTML page that explains the idea behind the classifier.

## Contents

- **Email Spam Classification:**
  - [email_classification_using_NaiveBayes.ipynb](email_classification_using_NaiveBayes.ipynb) - notebook with the email classification workflow
  - [email_spam_dataset.csv](email_spam_dataset.csv) - dataset used for training and testing
- **Movie Sentiment Analysis:**
  - [Movie Sentiment Analysis Using Naive Bayes/](Movie%20Sentiment%20Analysis%20Using%20Naive%20Bayes) - contains the [movie_review_sentiment_analysis_naive_bayes.ipynb](Movie%20Sentiment%20Analysis%20Using%20Naive%20Bayes/movie_review_sentiment_analysis_naive_bayes.ipynb) notebook
- **Other:**
  - [index.html](index.html) - lightweight theorem/demo page
  - [LICENSE](LICENSE) - project license

## How to use

Open the notebooks in Jupyter or VS Code to run the classification workflows step by step. Datasets are either included or handled within the notebooks.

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
