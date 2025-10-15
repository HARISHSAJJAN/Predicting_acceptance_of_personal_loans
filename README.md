# Bank Personal Loan Modelling Project

## Overview

This project focuses on predicting personal loan acceptance for Thera Bank customers using various machine learning algorithms. The bank's management wants to explore ways of converting liability customers to personal loan customers while retaining them as depositors. A previous campaign showed a healthy conversion rate of over 9% success, encouraging the retail marketing department to devise better-targeted campaigns.

## Dataset Information

- **Source**: Kaggle
- **Dataset**: Bank Personal Loan Modelling Dataset
- **Size**: 5,000 customers
- **Target Variable**: Personal Loan acceptance (binary classification)
- **Success Rate**: 480 customers (9.6%) accepted personal loans in the previous campaign
- **Data Quality**: No missing values (NaN) in the dataset
- **Data Types**: Mix of numerical and categorical attributes (categorical data represented with numbers)
- **Data Characteristics**: Some predictor variables are heavily skewed (long-tailed)

### Dataset Features
The dataset includes:
- Customer demographic information (age, income, etc.)
- Customer's relationship with the bank (mortgage, securities account, etc.)
- Customer response to the last personal loan campaign (Personal Loan)

## Project Structure

```
Bank_Personal_Loan_Modelling/
├── MLProject.ipynb                    # Main Jupyter notebook with complete analysis
├── Bank_Personal_Loan_Modelling.csv   # Dataset file (download from Kaggle)
└── README.md                          # This file
```

## Models Implemented

This project implements and compares five different machine learning algorithms:

### 1. Perceptron
- **Type**: Linear classifier
- **Implementation**: Custom implementation with learning rate optimization
- **Performance**: AUC = 0.643 (exceeded paper benchmark of 0.61)

### 2. Logistic Regression
- **Type**: Linear classifier with sigmoid activation
- **Features**: 
  - Custom implementation with regularization
  - Class weight balancing for imbalanced dataset
  - MinMax scaling for feature normalization
- **Performance**: AUC = 0.940 (exceeded paper benchmark of 0.81)

### 3. Multi-Layer Perceptron (MLP)
- **Type**: Deep neural network
- **Architecture**: 
  - Hidden layers: (100,)
  - Activation: ReLU with Leaky ReLU variant
  - Optimizer: Adam with learning rate decay
  - Regularization: L2 penalty and dropout
  - Batch processing for efficiency
- **Performance**: AUC = 0.996 (exceeded paper benchmark of 0.99)

### 4. K-Means Clustering
- **Type**: Unsupervised learning adapted for classification
- **Features**:
  - StandardScaler for feature normalization
  - Random under-sampling to handle class imbalance
  - Cluster purity-based classification
- **Performance**: AUC = 0.893 (exceeded paper benchmark of 0.75)

### 5. Support Vector Machine (SVM)
- **Type**: Kernel-based classifier
- **Features**:
  - RBF kernel with hyperparameter tuning
  - GridSearchCV for optimal parameter selection
  - Random under-sampling for class balance
- **Performance**: AUC = 0.990 (exceeded paper benchmark of 0.94)

## Key Features

### Data Preprocessing
- **Train-Test Split**: 80% training, 20% testing with stratified sampling
- **Feature Engineering**: Removal of ID and ZIP Code columns
- **Class Imbalance Handling**: Random under-sampling and class weight balancing
- **Feature Scaling**: MinMaxScaler and StandardScaler for different models

### Model Evaluation
- **Metrics**: Accuracy, AUC-ROC, Confusion Matrix
- **Visualization**: ROC curves comparison, Confusion matrices heatmaps
- **Benchmarking**: Comparison against research paper results

## Results Summary

| Model | Our AUC | Paper AUC | Status |
|-------|---------|-----------|--------|
| Perceptron | 0.643 | 0.61 | ✅ EXCEEDED |
| Logistic Regression | 0.940 | 0.81 | ✅ EXCEEDED |
| MLP | 0.996 | 0.99 | ✅ EXCEEDED |
| K-Means | 0.893 | 0.75 | ✅ EXCEEDED |
| SVM | 0.990 | 0.94 | ✅ EXCEEDED |

**Best Performing Model**: Multi-Layer Perceptron (MLP) with AUC = 0.996

## Installation and Setup

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn imbalanced-learn
```

### Running the Project
1. Download the dataset `Bank_Personal_Loan_Modelling.csv` from Kaggle
2. Place the dataset in the project directory
3. Open and run `MLProject.ipynb` in Jupyter Notebook

## Usage

The notebook is structured to run sequentially:
1. **Data Loading and Preprocessing**: Load dataset and prepare train/test splits
2. **Model Definitions**: Custom implementations of all five algorithms
3. **Training and Evaluation**: Train all models and evaluate performance
4. **Visualization**: Generate ROC curves and confusion matrices
5. **Results Comparison**: Compare against benchmark results

## Technical Highlights

### Advanced MLP Implementation
- **Adam Optimizer**: With momentum and adaptive learning rates
- **Dropout Regularization**: Prevents overfitting
- **Early Stopping**: Based on AUC improvement
- **Class Weight Balancing**: Handles imbalanced dataset
- **Batch Processing**: Efficient training with mini-batches

### Robust Evaluation Framework
- **Cross-validation**: For hyperparameter tuning
- **Multiple Metrics**: Comprehensive performance assessment
- **Visual Analysis**: ROC curves and confusion matrices
- **Statistical Comparison**: Against research benchmarks

## Business Impact

This project demonstrates the potential for:
- **Improved Targeting**: Better identification of likely loan acceptors
- **Cost Reduction**: More efficient marketing campaigns
- **Higher Conversion**: Increased success rate beyond the current 9.6%
- **Risk Management**: Better understanding of customer loan acceptance patterns

## Future Enhancements

- Feature engineering and selection optimization
- Ensemble methods implementation
- Hyperparameter tuning with more sophisticated techniques
- Real-time prediction pipeline development
- A/B testing framework for campaign validation

## Contributing

This is an academic project demonstrating various machine learning techniques for binary classification in the banking domain.

## License

This project is for educational purposes. Please ensure you have proper permissions to use the dataset from Kaggle.

---

**Note**: All models exceeded their respective research paper benchmarks, demonstrating the effectiveness of the implemented algorithms and preprocessing techniques for this specific banking dataset.
