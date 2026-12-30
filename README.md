# quantum-vs-classical-svm-htru2
Quantum vs. Classical Machine Learning for Pulsar Classification

An independent research project investigating the application of quantum machine learning to pulsar candidate classification using the HTRU2 dataset.

This project compares a quantum Support Vector Machine (QSVM) approach with a classical Support Vector Machine (SVM) to evaluate their classification performance on an imbalanced astronomical dataset.

## Dataset

This project uses the HTRU2 dataset, which contains candidate observations collected during the High Time Resolution Universe (HTRU) survey.

The dataset consists of 17,898 observations, each represented by eight numerical features derived from pulsar candidate measurements.

**Class distribution:**
- Non-pulsar candidates (Class 0): 16,259
- Pulsar candidates (Class 1): 1,639

The dataset is imbalanced, with pulsar candidates representing a smaller proportion of the observations.

The eight features describe statistical properties of the integrated pulse profile and the dispersion measure curve.
