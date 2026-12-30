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

## Research Objectives

The primary objectives of this project are:

1. To implement a Quantum Support Vector Machine (QSVM) for pulsar candidate classification using a quantum fidelity-based kernel.
2. To develop a classical Support Vector Machine (SVM) model using an RBF kernel as a baseline.
3. To compare the classification performance of quantum and classical approaches using appropriate evaluation metrics.
4. To investigate whether the quantum approach demonstrates any performance advantage over its classical counterpart.
5. To examine the limitations and practical considerations of applying quantum machine learning to astronomical data classification.


## Methodology

The project follows a comparative experimental approach to evaluate quantum and classical machine learning models for binary pulsar candidate classification.

### 1. Data Preparation
- Loaded and examined the HTRU2 dataset.
- Used stratified sampling to preserve the class distribution.
- Split the data into training (80%) and testing (20%) sets.
- Selected a reduced subset of 1,000 training samples and 500 testing samples for experimentation.

### 2. Feature Selection and Preprocessing
- Applied SelectKBest for feature selection.
- Selected two features: Excess_Kurtosis_IP and Skewness_IP.
- Scaled the selected features using MinMaxScaler.
- For the quantum model, mapped the scaled feature values to the range [0, π].

### 3. Quantum Model
- Implemented a quantum fidelity-based kernel using PennyLane.
- Used a two-qubit quantum circuit with rotation gates and entanglement operations.
- Constructed a precomputed quantum kernel matrix.
- Trained a Support Vector Classifier (SVC) using the quantum kernel.

### 4. Classical Model
- Implemented a classical Support Vector Machine using the Radial Basis Function (RBF) kernel.
- Optimized model hyperparameters through cross-validation.

### 5. Model Evaluation
- Used stratified five-fold cross-validation for model evaluation and hyperparameter selection.
- Evaluated the final models on the held-out test dataset.
- Compared performance using accuracy, precision, recall, F1-score, ROC-AUC, and Average Precision (AP).

## Technologies and Libraries

The project was developed using Python and the following libraries:

- **Python 3.12** – Primary programming language.
- **PennyLane** – Quantum circuit implementation and quantum fidelity kernel construction.
- **Scikit-learn** – Machine learning models, feature selection, preprocessing, cross-validation, and performance evaluation.
- **NumPy** – Numerical computations and array operations.
- **SciPy** – Scientific computing.
- **Pandas** – Dataset loading and manipulation.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical data visualization.

### Development Environment
- macOS
- Jupyter Notebook / Python environment
- PennyLane default.qubit simulator


## Experimental Results

Both quantum and classical SVM models were evaluated on the same held-out test dataset of 500 observations.

### 1. Cross-Validation Results

| Model | Mean Average Precision (AP) | Standard Deviation |
|---|---:|---:|
| Quantum SVM | 0.942548 | 0.044869 |
| Classical SVM | 0.942697 | 0.044785 |

### 2. Test Set Performance

| Evaluation Metric | Quantum SVM | Classical SVM |
|---|---:|---:|
| Accuracy | 0.9760 | 0.9760 |
| Precision | 0.8269 | 0.8269 |
| Recall | 0.9348 | 0.9348 |
| F1-score | 0.8776 | 0.8776 |
| ROC-AUC | 0.9658 | 0.9689 |
| Average Precision | 0.9222 | 0.9313 |

### 3. Observations

- Both models achieved an accuracy of 97.6% on the test dataset.
- The quantum model achieved a recall of approximately 93.48% for pulsar candidates.
- The classical SVM achieved slightly higher ROC-AUC and Average Precision scores.
- Cross-validation results were very similar for both approaches.
- The experiments did not demonstrate a clear performance advantage for the quantum approach over the classical baseline.

These findings highlight the importance of evaluating quantum machine learning approaches against strong classical baselines.


## Conclusion

This project investigated the application of quantum machine learning to pulsar candidate classification and compared its performance with a classical Support Vector Machine.

The experimental results showed that both approaches achieved comparable classification performance on the HTRU2 dataset subset. Although the quantum model demonstrated competitive results, the classical SVM achieved slightly higher ROC-AUC and Average Precision scores.

The findings did not establish a quantum advantage in classification performance. Instead, they highlight the potential of quantum kernel methods as an area for further investigation in machine learning applications involving astronomical data.

## Limitations

The experiments have several limitations:

- **Reduced Dataset:** Model training and testing were performed using subsets of the original HTRU2 dataset rather than the complete dataset.
- **Quantum Simulation:** The quantum circuit was executed using PennyLane's default.qubit simulator rather than physical quantum hardware.
- **Computational Cost:** The computational runtime and scalability of the quantum and classical approaches were not systematically benchmarked.
- **Feature Selection:** Only two features were selected for the quantum model, limiting the representation of the original dataset.
- **Class Imbalance:** The dataset contains substantially fewer pulsar candidates than non-pulsar candidates, which presents challenges for classification.

Further research could investigate larger datasets, alternative quantum feature maps, additional feature-selection strategies, and execution on quantum hardware.


## Model Configuration

### Quantum SVM
- Quantum simulator: PennyLane default.qubit
- Number of qubits: 2
- Quantum gates: RY rotation gates and CNOT entanglement gate
- Kernel: Quantum fidelity-based kernel
- SVC kernel: Precomputed
- Selected regularization parameter (C): 100

### Classical SVM
- Kernel: Radial Basis Function (RBF)
- Selected regularization parameter (C): 100
- Selected gamma: 0.01

### Validation Strategy
- Cross-validation: Stratified 5-fold
- Shuffling: Enabled
- Random state: 42
- Hyperparameter selection: Cross-validation using Average Precision (AP)
