# Feature Requests

## Multi-modal model

Suggested in https://github.com/microsoft/FLAML/discussions/279. It'll be good to have a concrete use case.

## Multivariate time series forecasting

Requested in https://github.com/microsoft/FLAML/issues/204. Multivariate time series forecasting is enabled since v0.7 with some limitations.
There is ongoing work to address these limitations.

## Fix certain hyperparameter values during search

Asked in https://github.com/microsoft/FLAML/discussions/271, and also on [gitter](https://gitter.im/FLAMLer/community). Right now the solution is to use a derived estimator. We can make it easier by adding an argument in `AutoML.fit()`.

## Prediction quality

Requested in https://github.com/microsoft/FLAML/issues/214. Inactive.

## R library

Requested in https://github.com/microsoft/FLAML/issues/15. Inactive.

## Imbalance

Throw a warning and let the user know about class imbalance before training. If imbalance is detected, wrap the classifiers with BalancedBaggingClassifier etc. to overcome imbalance. Source: https://github.com/microsoft/FLAML/discussions/27. Inactive.