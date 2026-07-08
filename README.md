# Naive Bayes Theorem

A small static demo and explanation of the Naive Bayes theorem. This repository contains a simple HTML page (`index.html`) that explains the theorem, shows the core formula, and includes a minimal interactive/example demonstration.

## Files

- `index.html` — demo and explanation page
- `LICENSE` — project license

## Quick start

Open `index.html` directly in your browser, or serve the folder with a simple HTTP server (recommended):

```bash
# from the project root
python3 -m http.server 8000
# then open http://localhost:8000 in your browser
```

## About

The Naive Bayes theorem is a probabilistic classifier based on Bayes' theorem with the "naive" assumption of conditional independence between features. The core formula is:

$$
P(C\mid X) = \frac{P(X\mid C)\,P(C)}{P(X)}
$$

Where:
- $P(C\mid X)$ is the posterior probability of class $C$ given features $X$.
- $P(X\mid C)$ is the likelihood of features given class $C$.
- $P(C)$ is the prior probability of class $C$.
- $P(X)$ is the evidence (normalizing constant).

Common use cases include spam detection, document classification, and simple probabilistic inference tasks.

## Contributing

Suggestions, fixes, and improvements are welcome. Please open an issue or submit a pull request.

## License

See the `LICENSE` file for licensing details.

## Author

MAqeel151214
