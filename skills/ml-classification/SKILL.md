---
name: ml-classification
description: Apply machine learning classification knowledge when working on supervised learning, neural networks, feature engineering, model evaluation, class imbalance, scikit-learn pipelines, MLP classifiers, cross-validation, permutation importance, or ML visualization. Triggers on questions about training classifiers, choosing models for small datasets, overfitting prevention, confusion matrices, F1 scores, or integrating ML predictions into rule-based pipelines.
---

# Machine Learning Classification Knowledge Base

Domain knowledge for building, training, evaluating, and deploying supervised classifiers --
with emphasis on small-dataset regimes (<5000 samples) typical of engineering and aerospace
applications. Grounded in practical experience with small-dataset multi-class MLP pipelines
(scikit-learn).

Data as of **March 2026**. Update this file as new techniques are applied or lessons learned.

---

## Table of Contents

- [Model Selection for Small Datasets](#model-selection-for-small-datasets)
- [scikit-learn MLP Classifier](#scikit-learn-mlp-classifier)
- [Feature Engineering Patterns](#feature-engineering-patterns)
- [Training Pipeline Design](#training-pipeline-design)
- [Class Imbalance Handling](#class-imbalance-handling)
- [Evaluation Metrics](#evaluation-metrics)
- [Interpretability and Visualization](#interpretability-and-visualization)
- [Integration Patterns](#integration-patterns)
- [Common Pitfalls](#common-pitfalls)
- [Worked Example: Small-Dataset Multi-Class Classifier](#worked-example-small-dataset-multi-class-classifier)
- [Key References](#key-references)
- [How to Update This Skill](#how-to-update-this-skill)

---

## Model Selection for Small Datasets

When N < 5000 labeled samples, model choice matters more than architecture complexity.
The decision tree:

| N samples | Classes | Recommended | Why |
|-----------|---------|-------------|-----|
| < 100 | 2-3 | Logistic regression, SVM (linear) | Not enough data for nonlinear models |
| 100-500 | 2-5 | MLP (1-2 hidden layers), Random Forest, Gradient Boosting | Enough for shallow networks; tree ensembles are strong baselines |
| 500-2000 | 2-10 | MLP (2-3 hidden layers), XGBoost, LightGBM | Nonlinear patterns learnable with regularization |
| 2000-5000 | any | Same as above + fine-tuned embeddings | Embeddings become viable without catastrophic overfitting |
| > 5000 | any | Deep learning, transformers, CNN (if spatial) | Standard deep learning regime |

**Key principle:** For N < 2000, hand-engineered features + simple models almost always beat
end-to-end deep learning. The feature engineering encodes domain knowledge that the model
cannot learn from limited data.

**Framework selection:**

| Framework | Best for | Overhead |
|-----------|----------|----------|
| scikit-learn | < 5000 samples, tabular data, educational use, full weight visibility | Minimal -- `pip install scikit-learn` |
| XGBoost / LightGBM | Tabular data at any scale, competitions, production | Low -- single package |
| TensorFlow / Keras | > 10K samples, custom architectures, GPU required | High -- CUDA setup, model serving |
| PyTorch | Research, custom training loops, dynamic computation graphs | High -- similar to TF |
| sentence-transformers | Text classification with pre-trained embeddings | Medium -- downloads 100MB+ models |

**When NOT to use a neural network:**

- Linear separability is sufficient (test with logistic regression first)
- Features are mostly categorical with few interactions (tree models dominate)
- Interpretability is a hard requirement with no room for post-hoc explanation
- Training data is < 50 samples per class

---

## scikit-learn MLP Classifier

### Architecture Sizing Rules of Thumb

For `MLPClassifier(hidden_layer_sizes=...)`:

- **Width:** Start with 2x the input feature count for the first hidden layer, halve for subsequent layers. Cap at 128-256 for small datasets.
- **Depth:** 1-2 hidden layers for N < 1000. 3 layers rarely helps below 5000 samples.
- **Parameter budget:** Total trainable parameters should not exceed 10x the number of training samples. Formula: `params = (n_input * h1) + (h1 * h2) + ... + (hN * n_classes) + biases`.

Example sizing for 60 features, 5 classes, 500 samples:

```python
# (64, 32) = 60*64 + 64*32 + 32*5 + biases = 3840 + 2048 + 160 + 101 = ~6,150 params
# Ratio: 6150 / 500 = 12.3 -- slightly over 10x, acceptable with regularization
MLPClassifier(hidden_layer_sizes=(64, 32))
```

### Critical Hyperparameters

| Parameter | Default | Guidance |
|-----------|---------|----------|
| `alpha` | 0.0001 | L2 regularization. Increase to 0.001-0.01 for small datasets. Higher = more regularization. |
| `learning_rate_init` | 0.001 | Rarely needs changing. Decrease to 0.0001 if loss oscillates. |
| `learning_rate` | `'constant'` | Use `'adaptive'` -- reduces LR when loss plateaus. Always better than constant for small data. |
| `early_stopping` | False | **Always set True** for small datasets. Prevents overfitting to training set. |
| `validation_fraction` | 0.1 | 0.15 is better for small datasets -- gives more reliable validation signal. |
| `n_iter_no_change` | 10 | Patience. 20 is good for small data -- avoids premature stopping. |
| `max_iter` | 200 | Set to 500+. Early stopping will halt before this if convergence is achieved. |
| `solver` | `'adam'` | Adam is the default and best general choice. SGD requires careful LR scheduling. |
| `activation` | `'relu'` | ReLU is standard. `'tanh'` occasionally works better for very small networks. |
| `random_state` | None | **Always set** for reproducibility. |

### Training Pattern

```python
from sklearn.neural_network import MLPClassifier
from sklearn.preprocessing import StandardScaler

# StandardScaler is MANDATORY for MLP -- without it, features on different
# scales will dominate and the network may fail to converge
scaler = StandardScaler()
xScaled = scaler.fit_transform(xTrain)

model = MLPClassifier(
    hidden_layer_sizes=(64, 32),
    activation='relu',
    solver='adam',
    alpha=0.001,
    learning_rate='adaptive',
    learning_rate_init=0.001,
    max_iter=500,
    early_stopping=True,
    validation_fraction=0.15,
    n_iter_no_change=20,
    random_state=42,
)

model.fit(xScaled, yTrain)

# Access internals
model.coefs_       # list of weight matrices [W1, W2, ...]
model.intercepts_  # list of bias vectors [b1, b2, ...]
model.loss_curve_  # training loss per epoch
model.n_iter_      # actual number of epochs trained
model.classes_     # class labels
```

### Convergence Diagnostics

- `model.loss_curve_` should decrease monotonically and flatten
- If it oscillates: reduce `learning_rate_init`
- If it's still decreasing steeply at `max_iter`: increase `max_iter`
- If final loss is very low but CV accuracy is poor: overfitting -- increase `alpha`
- If loss barely decreases: learning rate too low, or features are insufficient

---

## Feature Engineering Patterns

### Design Principles for Small Datasets

1. **Encode domain knowledge explicitly.** Every feature should represent something a human expert would consider relevant. The model's job is to learn the weights, not discover the features.
2. **Keep feature count proportional to sample count.** Rule of thumb: N_features < N_samples / 5. More features than this and the model overfits.
3. **Normalize before feeding to MLP.** Binary features (0/1) are fine as-is. Continuous features should be manually scaled to a [0, 1] range during extraction, then `StandardScaler` normalizes everything to zero-mean unit-variance.
4. **Handle missing data explicitly.** Use sentinel values (e.g., -0.05 for missing YoE) plus a binary has_data flag. Do not impute with mean -- the missingness itself is informative.
5. **Group features logically.** Organize features into named groups for interpretability. Track feature names alongside the matrix.

### Common Feature Types

| Type | Encoding | Example |
|------|----------|---------|
| **Keyword flags** | Binary 0/1 per keyword | `'senior' in title -> 1.0` |
| **Categorical (low cardinality)** | One-hot encoding | Company -> [0,0,1,0,...,0] |
| **Categorical (high cardinality)** | Frequency-based top-N + 'other' bucket | Top 10 companies get slots, rest -> 'other' |
| **Continuous (bounded)** | Divide by known max | `salary / 200000` |
| **Continuous (unbounded)** | Log transform then scale | `log1p(salary) / log1p(maxSalary)` |
| **Count** | Divide by reasonable max | `wordCount / 10` |
| **Boolean presence** | 0.0 / 1.0 | `hasExperience = 1.0 if notNaN else 0.0` |

### One-Hot Encoding for Small Datasets

For categorical features with many unique values, full one-hot encoding creates too many
sparse features. Use frequency-based encoding:

```python
def buildEncoder(df: pd.DataFrame, col: str, maxSlots: int = 10) -> dict:
    counts = df[col].value_counts()
    topValues = counts.head(maxSlots).index.tolist()
    return {val: idx for idx, val in enumerate(topValues)}
    # Unknown values map to an 'other' slot at index maxSlots
```

---

## Training Pipeline Design

### Stratified K-Fold Cross-Validation

**Always use stratified folds** for imbalanced classification. Regular K-fold can produce
folds where minority classes have zero samples.

```python
from sklearn.model_selection import StratifiedKFold

skf = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
for trainIdx, valIdx in skf.split(X, y):
    xTrain, xVal = X[trainIdx], X[valIdx]
    yTrain, yVal = y[trainIdx], y[valIdx]
    # ... train and evaluate
```

**Why not just train/test split?** With 500 samples, a single 80/20 split gives only 100
validation samples. The variance of accuracy estimates from a single split is too high to
be useful. 5-fold CV gives 5 estimates, each on ~100 samples, and uses all data for both
training and validation.

### Pipeline Order

1. Split into folds (stratified)
2. Oversample minority classes **in training fold only** (never validation)
3. Fit scaler on training fold, transform both folds
4. Train model on scaled training data
5. Predict on scaled validation data
6. Aggregate metrics across all folds
7. Train final model on ALL data (oversampled + scaled) for production use

**Critical:** Scaler must be fit on training data only. Fitting on all data leaks
information from the validation set.

---

## Class Imbalance Handling

### When Imbalance Matters

Class imbalance becomes a problem when the minority class has < 20% of the samples.
Below 5%, the model will effectively ignore the minority class without intervention.

### Strategies (ranked by preference for small datasets)

| Strategy | When to Use | Implementation |
|----------|-------------|----------------|
| **Random oversampling** | N < 1000, high-dimensional features | Duplicate minority samples to match majority count |
| **Class weights** | Quick fix, supported by most sklearn estimators | `class_weight='balanced'` parameter |
| **SMOTE** | N > 1000, low-dimensional continuous features | Creates synthetic samples by interpolating between neighbors |
| **Undersampling** | Large datasets where majority class is expendable | Randomly drop majority samples |
| **Focal loss** | Custom training loops (PyTorch/TF) | Down-weights easy examples, focuses on hard cases |

**Why random oversampling over SMOTE for small, high-dimensional data:**

SMOTE creates synthetic samples by interpolating between nearest neighbors in feature space.
With 60 features and 16 minority samples, the "nearest neighbors" may be far apart in
feature space, producing implausible synthetic examples (e.g., a job listing that is both
'junior' and 'principal'). Random oversampling duplicates real examples, which is less
creative but cannot produce impossible feature combinations.

```python
from sklearn.utils import resample

def oversampleMinority(X, y, randomState=42):
    classes, counts = np.unique(y, return_counts=True)
    maxCount = counts.max()
    parts = []
    for cls in classes:
        mask = y == cls
        xCls, yCls = X[mask], y[mask]
        if len(yCls) < maxCount:
            xR, yR = resample(xCls, yCls, replace=True,
                              n_samples=maxCount, random_state=randomState)
            parts.append((xR, yR))
        else:
            parts.append((xCls, yCls))
    return np.vstack([p[0] for p in parts]), np.concatenate([p[1] for p in parts])
```

---

## Evaluation Metrics

### Metric Selection Guide

| Metric | When to Use | Interpretation |
|--------|-------------|----------------|
| **Accuracy** | Balanced classes only | Fraction correct. Misleading when classes are imbalanced. |
| **Macro F1** | Imbalanced classes (default choice) | Unweighted average of per-class F1. Penalizes poor minority performance. |
| **Weighted F1** | When majority class performance matters more | Weighted by class support. Less sensitive to minority failures. |
| **Per-class precision/recall** | Diagnostic -- always compute alongside aggregate metrics | Shows exactly where the model fails. |
| **Confusion matrix** | Always | The most informative single artifact. Shows all error patterns. |
| **ROC AUC (macro)** | Binary or probabilistic evaluation | Threshold-independent. Less useful for multi-class with hard predictions. |

### Interpreting a Confusion Matrix

```txt
              Predicted
              L1   L2   L3   L4   L5
Actual L1  [ 39    8    5    2    0 ]   <- L1 recall = 39/54 = 72%
       L2  [ 18   71   38   14    0 ]   <- L2 recall = 71/141 = 50%
       L3  [  8   21  122   18    1 ]   <- L3 recall = 122/170 = 72%
       L4  [  8   11   14   76    9 ]   <- L4 recall = 76/118 = 64%
       L5  [  3    2    0    4    9 ]   <- L5 recall = 9/16 = 56%
```

- **Diagonal** = correct predictions
- **Off-diagonal** = errors. Read row-wise for recall (what the model misses),
  column-wise for precision (what the model gets wrong when it predicts a class)
- **Adjacent class confusion** (L2<->L3, L3<->L4) is expected -- these are inherently
  similar categories

### What Good Looks Like (benchmarks by dataset size)

| N samples | Classes | Good Accuracy | Good Macro F1 |
|-----------|---------|---------------|---------------|
| 100-500 | 5 | 55-70% | 0.50-0.65 |
| 500-2000 | 5 | 65-80% | 0.60-0.75 |
| 2000-10000 | 5 | 75-90% | 0.70-0.85 |

These are rough benchmarks for tabular classification with hand-engineered features.
Actual performance depends heavily on class separability.

---

## Interpretability and Visualization

### Permutation Feature Importance

The gold standard for model-agnostic feature importance. For each feature:
1. Shuffle that feature's values randomly
2. Measure the drop in accuracy
3. Features causing the biggest drop are most important

```python
from sklearn.inspection import permutation_importance

result = permutation_importance(model, xScaled, y, n_repeats=10,
                                random_state=42, scoring='accuracy')
# result.importances_mean -- mean accuracy drop per feature
# result.importances_std  -- standard deviation across repeats
```

**Interpretation notes:**

- Negative importance means shuffling *improved* accuracy -- the feature is noise
- Correlated features split importance between them (both appear less important than they are)
- Always run on held-out data, not training data, to avoid inflated importance from overfitting

### MLP Weight Inspection

scikit-learn exposes full weight matrices:

```python
weights = model.coefs_    # [W_input_to_h1, W_h1_to_h2, W_h2_to_output]
biases = model.intercepts_ # [b_h1, b_h2, b_output]

# W_input_to_h1 shape: (n_features, h1_size)
# Each column is a hidden neuron's weight vector over all input features
```

Visualize as heatmaps to see which features each neuron responds to. A neuron with
strong positive weights on salary features and negative weights on 'junior' keywords
has learned to detect senior-level roles.

### PCA for Decision Boundary Visualization

Project high-dimensional feature space to 2D for visual inspection:

```python
from sklearn.decomposition import PCA

pca = PCA(n_components=2)
xPca = pca.fit_transform(xScaled)
# pca.explained_variance_ratio_ tells you how much info is captured

# Plot: color by true class, marker by correct/incorrect
# Circles = correctly classified, X markers = misclassified
```

**Caveat:** PCA captures variance, not class separability. Classes that overlap in the 2D
projection may still be separable in the full 60D space. Low explained variance ratio
(< 30% combined) means the projection is a very lossy view.

### Visualization Suite

Nine standard visualizations for classifier inspection:

1. **Network architecture** -- node-and-edge diagram showing topology and weight magnitudes
2. **Weight heatmaps** -- per-layer weight matrices as color grids
3. **Feature importance** -- horizontal bar chart from permutation importance
4. **Confusion matrix** -- annotated heatmap with counts and percentages
5. **Confidence distribution** -- histograms of max-class probability by predicted class
6. **Decision boundary (2D)** -- PCA scatter with correct/incorrect markers
7. **Before/after comparison** -- grouped bar chart showing impact of model integration
8. **Training loss curve** -- convergence diagnostic
9. **Prediction explainer** -- per-sample feature activation + class probability breakdown

---

## Integration Patterns

### Additive Signal (Weighted Voting)

When integrating ML predictions into an existing rule-based pipeline, treat the model
as one signal among several rather than a replacement:

```python
def computeLevel(yoeLevel, titleLevel, salaryLevel, nnLevel=None):
    if nnLevel is not None:
        if yoeLevel is not None:
            # 4 signals available
            weights = {'yoe': 0.40, 'title': 0.20, 'salary': 0.10, 'nn': 0.30}
        else:
            # 3 signals (no YoE)
            weights = {'title': 0.35, 'salary': 0.25, 'nn': 0.40}
    else:
        # Fallback: original behavior
        weights = {'yoe': 0.55, 'title': 0.35, 'salary': 0.10}

    # Weighted voting across signals...
```

**Advantages:**

- Graceful degradation when model is unavailable
- Human-tunable weights
- Existing rules provide a floor of quality; model provides uplift
- Easy to A/B test by toggling the NN weight

### Lazy Model Loading

Load the model only when first needed, not at import time:

```python
_classifier = None
_loadAttempted = False

def _getClassifier():
    global _classifier, _loadAttempted
    if not _loadAttempted:
        _loadAttempted = True
        clf = BucketClassifier()
        if clf.load():
            _classifier = clf
    return _classifier
```

This prevents import-time errors when the model cache doesn't exist and avoids
loading the model in code paths that don't need it.

### Model Persistence

Save three artifacts:

1. **Model** (`joblib.dump`) -- the trained sklearn estimator
2. **Scaler** (`joblib.dump`) -- the fitted StandardScaler (must match training data)
3. **Metadata** (JSON) -- feature names, encoder mappings, hyperparameters, CV metrics

All three are required to reconstruct predictions. The metadata enables loading without
re-accessing training data.

---

## Common Pitfalls

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| **No feature scaling** | MLP fails to converge or gives random predictions | Always `StandardScaler` before MLP |
| **Leaking validation data** | Inflated CV metrics, poor production performance | Fit scaler/oversampler on training fold only |
| **Oversampling before splitting** | Duplicated samples appear in both train and val | Always split first, then oversample training fold |
| **Too many features** | Overfitting, permutation importance is noisy | Keep features < samples / 5 |
| **SMOTE on sparse binary features** | Synthetic samples with impossible feature combos | Use random oversampling instead |
| **Evaluating on training data** | 95%+ accuracy that doesn't generalize | Always use held-out data or CV |
| **Single train/test split** | High variance accuracy estimate | Use K-fold CV (k=5 minimum) |
| **Ignoring class imbalance** | Model predicts majority class for everything | Check per-class metrics, not just accuracy |
| **Macro-averaging without checking per-class** | Aggregate metric hides a failing class | Always examine the confusion matrix |

---

## Worked Example: Small-Dataset Multi-Class Classifier

A representative end-to-end pipeline that ties together the patterns in this skill. The
specifics below are illustrative of a typical small-dataset, tabular, multi-class problem —
adjust them to the problem at hand.

- **Modules:** separate `featureEngineering`, `neuralClassifier`, and `visualizations` modules
- **Training data:** a few hundred labeled records, ~5 classes
- **Features:** tens of hand-engineered dimensions organized into logical groups (see
  [Feature Engineering Patterns](#feature-engineering-patterns))
- **Architecture:** MLP with two hidden layers, ReLU, Adam, L2 regularization, early stopping
  (see [scikit-learn MLP Classifier](#scikit-learn-mlp-classifier) for sizing rules)
- **Evaluation:** stratified k-fold CV, reporting accuracy and macro F1 (see
  [Evaluation Metrics](#evaluation-metrics))
- **Integration:** the model can serve as one weighted signal in a larger rule-based pipeline,
  lazy-loaded from a local model cache (see [Integration Patterns](#integration-patterns))
- **Typical weak spot:** the smallest-support class is usually the worst performer — examine
  its per-class F1 and confusion-matrix row rather than trusting the aggregate metric

This worked example is the connective tissue for the rest of the skill; each bullet points to
the section that explains the underlying technique in detail.

---

## Key References

### Software

- **scikit-learn MLPClassifier:** https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html
- **scikit-learn StandardScaler:** https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html
- **scikit-learn StratifiedKFold:** https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedKFold.html
- **scikit-learn permutation_importance:** https://scikit-learn.org/stable/modules/permutation_importance.html

### Literature

- Pedregosa, F. et al. (2011). *Scikit-learn: Machine Learning in Python.* JMLR 12, 2825-2830.
- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning.* Ch. 5: Neural Networks. Springer.
- Kingma, D. P. & Ba, J. (2015). *Adam: A Method for Stochastic Optimization.* ICLR 2015.
- He, H. & Garcia, E. A. (2009). *Learning from Imbalanced Data.* IEEE TKDE 21(9), 1263-1284.
- Breiman, L. (2001). *Random Forests.* Machine Learning 45, 5-32. (Permutation importance concept.)
- Jolliffe, I. T. (2002). *Principal Component Analysis.* 2nd ed. Springer. (PCA for visualization.)

---

## How to Update This Skill

When applying ML classification to a new problem or learning something new:

1. Add patterns, rules of thumb, or pitfalls to the appropriate section
2. Update the benchmarks table if new dataset sizes / class counts are tested
3. Add new integration patterns if a different voting/ensemble approach is used
4. Update the worked-example section if a different reference pipeline becomes more representative
5. Add new references for any techniques not already cited

Primary sources: scikit-learn docs, JMLR, IEEE TKDE, NeurIPS/ICML proceedings.
