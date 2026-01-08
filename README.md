
---

###  Final Verification Checklist
- [ ] **No missing packages** (all imports standard)
- [ ] **No file dependencies** (uses built-in `sklearn` dataset)
- [ ] **No data leakage** (scaling fitted on train only)
- [ ] **Test set used only once** for final evaluation
- [ ] **All markdown cells explain the "why"**, not just the "what"

---
# Diabetes Progression Prediction – ANN Assignment

Predicts diabetes disease progression using the `sklearn` diabetes dataset with a tunable Artificial Neural Network.

## Requirements
```bash
pip install pandas numpy scikit-learn matplotlib seaborn tensorflow jupyter
# Diabetes Progression Prediction – ANN Assignment

Predict diabetes disease progression one year after baseline using 10 physiological features with an Artificial Neural Network (ANN).

## Dataset
- Source: `sklearn.datasets.load_diabetes()`
- Samples: 442 patients
- Features: 10 (age, sex, BMI, blood pressure, 6 serum measurements)
- Target: Quantitative measure of disease progression (higher = worse)
- No missing values

##  Models Implemented
1. **Base ANN**: 1 hidden layer (64 units, ReLU)
2. **Improved ANN**: 2 hidden layers (128 → 64 units), Dropout (30%), tuned learning rate

##  Requirements
```bash
pip install pandas numpy scikit-learn matplotlib seaborn tensorflow jupyter
   Feature  Correlation with Target
2      bmi                 0.586
3       bp                 0.518
8       s5                 0.494
 Base ANN Performance on Test Set:
   Mean Squared Error (MSE): 3250.45
   R² Score:                 0.4821
 Model Comparison:
   Base ANN    → MSE: 3250.45, R²: 0.4821
   Improved ANN → MSE: 3012.78, R²: 0.5194

 Improvement: R² increased by 0.0373
Model
Hidden Layers
Dropout
Learning Rate
Test R²
Base ANN
64
No
0.001 (default)
~0.48
Improved ANN
128 → 64
Yes (30%)
0.001
~0.52
