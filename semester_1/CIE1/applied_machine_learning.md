# Applied Machine Learning - CIE 1 Study Book

M.Tech CSE · Semester 1 · Course MCE315AB (3 credits)
**CIE 1 scope:** Unit I (supervised learning) and Unit II (unsupervised learning and preprocessing), both complete.

## Sources

| Tag | Source | Use |
|---|---|---|
| [MG p. N] | A. Müller, S. Guido, *Introduction to Machine Learning with Python*, 1st ed., O'Reilly, 2016, printed page N | Concepts; the syllabus follows MG Ch 1-3 topic by topic; all MG figures |
| [Tan p. N] | P.-N. Tan, M. Steinbach, V. Kumar, *Introduction to Data Mining*, 1st ed. (Pearson 2014 printing, ISBN 978-1-292-02615-2), printed page N | Formulas, worked examples and exercises (syllabus reference 4) |

Both books are in `resources/applied_machine_learning/`. A script checked every number in the worked problems. Where Tan prints a wrong digit, the text says so. Kernelized SVMs and neural networks (MG p. 92-119) are not in the syllabus and are left out.

## Contents

- Part I - Unit I: Supervised Learning
  - [1. Introduction to machine learning](#1-introduction-to-machine-learning) · [2. Supervised learning: core concepts](#2-supervised-learning-core-concepts) · [3. k-nearest neighbors](#3-k-nearest-neighbors) · [4. Linear models](#4-linear-models) · [5. Naive Bayes classifiers](#5-naive-bayes-classifiers) · [6. Decision trees](#6-decision-trees) · [7. Ensembles of decision trees](#7-ensembles-of-decision-trees) · [8. Uncertainty estimates from classifiers](#8-uncertainty-estimates-from-classifiers)
- Part II - Unit II: Unsupervised Learning and Preprocessing
  - [9. Types and challenges of unsupervised learning](#9-types-and-challenges-of-unsupervised-learning) · [10. Preprocessing and scaling](#10-preprocessing-and-scaling) · [11. Dimensionality reduction, feature extraction, manifold learning](#11-dimensionality-reduction-feature-extraction-manifold-learning) · [12. Clustering](#12-clustering)
- [CIE practice paper](#cie-practice-paper) · [Revision appendix](#revision-appendix)

## Coverage map

| Syllabus topic | Sec. | MG | Tan |
|---|---|---|---|
| Introduction, problems ML can solve | 1 | p. 1-4, 17-23 | - |
| Classification and regression, generalization, overfitting, underfitting | 2 | p. 25-29 | - |
| k-nearest neighbors | 3 | p. 35-44 | Sec. 2.4, 5.2 |
| Linear models | 4 | p. 45-68 | App. D |
| Naive Bayes classifiers | 5 | p. 68-70 | Sec. 5.3 |
| Decision trees | 6 | p. 70-83 | Sec. 4.3 |
| Ensembles of decision trees | 7 | p. 83-92 | Sec. 5.6 |
| Uncertainty estimates from classifiers | 8 | p. 119-128 | - |
| Types and challenges of unsupervised learning | 9 | p. 131-132 | - |
| Preprocessing and scaling | 10 | p. 132-140 | Sec. 2.3.7 |
| PCA, NMF, t-SNE | 11 | p. 140-168 | App. B |
| k-means, agglomerative, DBSCAN, comparing and evaluating | 12 | p. 168-208 | Ch 8 |

---

# Part I - Unit I: Supervised Learning

## 1. Introduction to Machine Learning

> **Key idea:** instead of writing rules by hand, we let an algorithm find the rules from examples.

### 1.1 What ML is and why we use it

**Machine learning** is about **extracting knowledge from data**. It sits where statistics, artificial intelligence and computer science meet. Other names are **predictive analytics** and **statistical learning**. Examples: recommendations on shopping and video sites, face recognition in photos, and science (finding planets, analysing DNA, personalized cancer treatment). [MG p. 1]

Early "intelligent" systems used **hand-coded if/else rules**, for example a spam filter with a blacklist of words. Hand-coded rules have **two disadvantages**: [MG p. 2]
1. The logic is **specific to one domain and task**. A small change in the task can need a rewrite of the whole system.
2. Designing the rules needs a **deep understanding of how a human expert decides**.

**Face detection** shows where rules fail. A computer "sees" pixels very differently from how a human sees a face, so no human can write good rules for it. Face detection stayed unsolved until **2001**. With ML, we show the algorithm many face images, and it finds the characteristics itself. [MG p. 2]

### 1.2 Problems ML can solve

**Supervised learning** automates decisions by **generalizing from known examples**. The user gives the algorithm **pairs of inputs and desired outputs**. The algorithm learns to produce the output for an input it has **never seen**, with no help from a human. It is "supervised" because a **teacher** supplies the desired output for each example. Building the dataset is often laborious and manual, but supervised algorithms are well understood and their performance is easy to measure. [MG p. 2]

| Supervised task | Input | Output | Data collection |
|---|---|---|---|
| zip code from handwriting | scan of handwriting | digits | laborious but easy and cheap |
| benign or malignant tumour | medical image | benign or not | expensive machines, rare expert knowledge, ethics and privacy issues |
| credit card fraud | transaction record | fraud or not | simple: customers report fraud |

[MG p. 3]

**Unsupervised learning** gets **only the input data**; no output is known. Its results are usually **harder to understand and evaluate**. Examples: [MG p. 3-4]
- **Topics in blog posts:** we do not know the topics or how many there are.
- **Customer segmentation:** groups such as "parents", "bookworms" and "gamers" are not known in advance.
- **Abnormal website access:** to find abuse or bugs when there are no recorded examples of abnormal behaviour.

### 1.3 Samples and features

Think of the data as a **table**. Each **row** is a **sample** (data point), for example one email or one customer. Each **column** is a **feature**: a property that describes the sample, for example age or transaction amount. Building a good representation is **feature extraction** or **feature engineering**. [MG p. 4]

> **Trap:** no algorithm can predict from information that is not in the data. From a patient's last name only, no algorithm can predict their gender. The most important part of ML is to **understand your data and how it relates to the task**; picking a random algorithm and "throwing data at it" does not work. [MG p. 4]

### 1.4 Training and test data

We **cannot evaluate a model on the data used to build it**: the model can simply **remember** the training set and always be right there, which tells us nothing about new data. So we split the labelled data: [MG p. 17]
- the **training set** builds the model;
- the **test set** (hold-out set) measures how well it works.

scikit-learn's `train_test_split` shuffles the data and puts **75%** in the training set and **25%** in the test set by default.

```
Accuracy = (number of test samples predicted correctly) / (number of test samples)
```

In the Iris example, a k-NN model gets a test accuracy of 0.97: it is right for 97% of the irises in the test set. In classification, the possible outputs are **classes**, and the output for one sample is its **label**. [MG p. 22-23]

---

## 2. Supervised Learning: Core Concepts

> **Key idea:** a model is useful only if it works on new data. Too simple a model misses the pattern; too complex a model memorizes noise.

### 2.1 Classification and regression

| | Classification | Regression |
|---|---|---|
| predicts | a **class label** from a **predefined list** | a **continuous number** (floating point) |
| kinds | **binary** (two classes: "Is this email spam?"); **multiclass** (more than two: iris species, language of a website) | - |
| examples | spam or not; species of iris | annual income from education, age and location; corn yield from past yields, weather and staff |

[MG p. 25-26]

In binary classification, the **positive class** is the object of study, not the "good" class: for spam detection, "positive" can mean spam. [MG p. 26]

**Test to tell them apart:** is there **continuity** in the output? Income $40,000 and $40,001 are practically the same, so income is regression. A website is in English or in French, with no language "between" them, so language is classification. [MG p. 26]

### 2.2 Generalization, overfitting and underfitting

A model **generalizes** if it predicts accurately on **new, unseen data** with the same characteristics as the training data. The **only measure** of performance on new data is the **test set**. [MG p. 26-28]

```
PROBLEM 2.1   (the boat-buyer example)                          [MG p. 27-28, Table 2-1]
12 customer records. A novice finds the rule:
"If the customer is older than 45, and has less than 3 children or is not
divorced, then they want to buy a boat."

→ the rule is 100% correct on the 12 records
→ but it is complex and rests on very little data:
  the "or is not divorced" part depends on ONE customer
→ many rules fit 12 rows perfectly, for example
  "people aged 66, 52, 53 or 58 buy a boat"
Answer   fitting the training data perfectly is not the goal; predicting for
         NEW customers is. Simpler rules generalize better.
```

| | Overfitting | Underfitting |
|---|---|---|
| model | too complex: fits the **particularities of the training set** | too simple ("everybody who owns a house buys a boat") |
| training score | high | low |
| test score | much lower than training | low |
| cause | learns noise and single points | cannot capture the variability in the data |

[MG p. 28] Intuitively (and provably), **simpler models generalize better**.

![Fig 2.1 - Model complexity trade-off](img/aml_fig2_1.png)
*Fig. 2.1 - Trade-off of model complexity against training and test accuracy. Source: MG Fig. 2-1, p. 29.*

**How to read it:** the x-axis is model complexity; the y-axis is accuracy. The training accuracy keeps rising as complexity rises. The test (generalization) accuracy rises at first, then falls once the model starts to fit single points. The **sweet spot** is the peak of the test curve: left of it is underfitting, right of it is overfitting.

### 2.3 Model complexity and dataset size

Model complexity is tied to the **variety of inputs** in the training data. The more varied the data, the more complex a model we can use **without overfitting**. More data usually brings more variety, but **duplicating** points or collecting very similar points does not help. If 10,000 more customers followed the boat rule, we would trust it far more than when it came from 12 rows. "Never underestimate the power of more data." [MG p. 29]

```
SCENARIO 2.1   (frame the problem)                              [MG p. 25-29]
(a) Predict tomorrow's rainfall in millimetres.
(b) Predict whether a loan applicant will default.
(c) A model scores 100% on training data and 64% on test data.
(d) A model scores 61% on training data and 60% on test data.

(a) continuous output → REGRESSION
(b) yes/no output → BINARY CLASSIFICATION (positive class = default)
(c) large gap → OVERFITTING: simplify (prune, regularize) or get more data
(d) both low and close → UNDERFITTING: a more complex model or better features
```

---

## 3. k-Nearest Neighbors

> **Key idea:** to predict for a new point, look at the training points closest to it and copy their answer. "If it walks like a duck and quacks like a duck, it is probably a duck."

### 3.1 Algorithm

**Model building** = **store the training set**. **Prediction** = find the **closest training points** (the nearest neighbours) to the new point. [MG p. 35]

| Task | k = 1 | k > 1 |
|---|---|---|
| **k-NN classification** | label of the single nearest neighbour | **majority vote** of the k neighbours (works for any number of classes) |
| **k-NN regression** | target of the nearest neighbour | **mean** of the k neighbours' targets |

[MG p. 35-41]

k-NN is a **lazy learner**: it builds no model, and all the work happens at prediction time. A decision tree is an **eager learner**: it builds the model first. [Tan p. 223-224]

### 3.2 Distance measures

"Closest" needs a distance. A data point is a list of feature values; a distance turns two such lists into one number. Small means similar, large means different. [Tan Sec. 2.4.3, p. 69-70]

```
For x = (x1, ..., xn) and y = (y1, ..., yn):

Euclidean (L2):   d(x, y) = √( Σ (xk − yk)² )            straight-line distance
Manhattan (L1):   d(x, y) = Σ |xk − yk|                   city-block distance
Supremum (L∞):    d(x, y) = max |xk − yk|                 largest single difference
Minkowski:        d(x, y) = ( Σ |xk − yk|^r )^(1/r)       r = 1 → L1,  r = 2 → L2,  r → ∞ → L∞
```

| Symbol | Name | Meaning |
|---|---|---|
| n | number of features | length of each point |
| xk, yk | k-th feature value | coordinate k of x and of y |
| r | Minkowski parameter | chooses the distance; NOT the number of features |

```
PROBLEM 3.1   (three distances)                                 [Tan Tables 2.8-2.11, p. 70]
Points p1 = (0, 2), p2 = (2, 0), p3 = (3, 1), p4 = (5, 1).

→ p1-p4: differences |0 − 5| = 5 and |2 − 1| = 1
         L2 = √(5² + 1²) = √26 = 5.1     L1 = 5 + 1 = 6     L∞ = max(5, 1) = 5

Pair     L2     L1    L∞
p1-p2    2.8    4     2
p1-p3    3.2    4     3
p1-p4    5.1    6     5
p2-p3    1.4    2     1
p2-p4    3.2    4     3
p3-p4    2.0    2     2
```

> **Trap:** scale the features before you use a distance. Height in metres (1.5 to 1.85) and weight in pounds (90 to 250): without scaling, weight alone decides the distance. [Tan Sec. 5.2.2, p. 227] (Scalers: Sec. 10.)

### 3.3 Voting rules

```
Majority voting:            y′ = argmax over class v of  Σ I(v = yi)
Distance-weighted voting:   y′ = argmax over class v of  Σ wi · I(v = yi),    wi = 1 / d(x′, xi)²
```

| Symbol | Meaning |
|---|---|
| (xi, yi) | the k nearest training points and their classes |
| I(·) | 1 if the condition is true, else 0: majority voting **counts votes per class** |
| wi | weight of neighbour i: a near neighbour has a big vote, a far one a small vote |

[Tan Sec. 5.2.1, p. 226]

```
PROBLEM 3.2   (k-NN with two voting rules)                      [Tan Exercise 5.13, p. 322]
x :  0.5  3.0  4.5  4.6  4.9  5.2  5.3  5.5  7.0  9.5
y :   −    −    +    +    +    −    −    +    −    −
Classify x = 5.0 with k = 1, 3, 5, 9, by majority vote and by weighted vote.

Step 1   distances from 5.0, sorted (weight = 1/d²)
         rank  x    class  d    weight
         1     4.9  +      0.1  100
         2     5.2  −      0.2  25
         3     5.3  −      0.3  11.11
         4     4.6  +      0.4  6.25
         5     4.5  +      0.5  4          (tie with 5.5: both "+", same answer)
         6     5.5  +      0.5  4
         7     3.0  −      2.0  0.25
         8     7.0  −      2.0  0.25
         9     0.5  −      4.5  0.049
         10    9.5  −      4.5  0.049
Step 2   count votes
         k   majority      answer    weighted sums         answer
         1   + 1           +         + 100                 +
         3   + 1, − 2      −         + 100,    − 36.1      +
         5   + 3, − 2      +         + 110.25, − 36.1      +
         9   + 4, − 5      −         + 114.25, − 36.7      +

Answer   majority: + − + −   ;   weighted: + + + +
Lesson   with majority voting the answer flips with k. With weighted voting,
         the very close point 4.9 dominates and the answer is stable:
         weighting "reduces the impact of k".                   [Tan p. 226]
```

### 3.4 Model complexity and the choice of k

- **Small k** → a jagged decision boundary that follows the training data → **high complexity**, sensitive to **noise** (overfitting).
- **Large k** → a **smoother** boundary → **low complexity**. Too large: far-away points join the vote and can give the wrong class. If k = the number of training points, every prediction is the most frequent class.

[MG p. 38-39; Tan p. 224-225] On the Breast Cancer data, k = 1 gives perfect training accuracy but lower test accuracy (overfitting); k = 10 is too simple; the best is near k = 6. [MG p. 39]

![Fig 3.1 - k-NN decision boundaries](img/aml_fig2_6.png)
*Fig. 3.1 - Decision boundaries of k-NN for k = 1, 3 and 9. Source: MG Fig. 2-6, p. 38.*

**How to read it:** each panel colours the plane by the class that k-NN would predict there. With 1 neighbour the boundary bends around single points. With 3 and then 9 neighbours it becomes smoother: a simpler model.

For regressors, `score` returns **R²** (coefficient of determination): R² = 1 is a perfect prediction; R² = 0 is a constant model that always predicts the mean of the training targets. [MG p. 43]

| | k-NN [MG p. 44] |
|---|---|
| parameters | number of neighbours (3 or 5 often works; tune it); distance measure (Euclidean by default) |
| strengths | very easy to understand; reasonable performance without much tuning; good **baseline**; fast to build |
| weaknesses | **slow prediction** on large training sets; poor with many features (hundreds or more); very bad on **sparse** data (most features 0) |
| note | **scale** the data first |

---

## 4. Linear Models

> **Key idea:** predict with a weighted sum of the features. With one feature this is a line; with many features it is a hyperplane, and it becomes very powerful.

### 4.1 Linear models for regression

```
ŷ = w[0]·x[0] + w[1]·x[1] + ... + w[p]·x[p] + b
```

| Symbol | Name | Meaning |
|---|---|---|
| x[0], ..., x[p] | features | the inputs of one sample |
| w[0], ..., w[p] | weights (coefficients) | learned; `coef_` in scikit-learn |
| b | intercept (offset) | learned; `intercept_` |
| ŷ | prediction | the model's output |

[MG p. 45-48] One feature → a **line**; two → a **plane**; more → a **hyperplane**. The assumption "y is a linear combination of the features" looks strong in one dimension, but with **many features** linear models are very powerful. With **more features than training points**, any target can be fit perfectly on the training set. Linear regression models differ in **how they learn w and b** and **how they control complexity**. [MG p. 45-47]

### 4.2 Ordinary least squares (OLS)

**Linear regression (OLS)** finds w and b that **minimize the squared error** on the training set. It has **no parameters** (a benefit), but also **no way to control complexity**. [MG p. 47-48]

Tan gives the math for one feature, f(x) = w1·x + w0: [Tan Sec. D.2.1, p. 705-706]

```
SSE = Σ [ yi − w1·xi − w0 ]²                          minimize this

Normal equations:   N·w0      + (Σxi)·w1  = Σyi
                    (Σxi)·w0  + (Σxi²)·w1 = Σxi·yi

Closed form:        w1 = σxy / σxx,        w0 = ȳ − w1·x̄
                    σxy = Σ (xi − x̄)(yi − ȳ),   σxx = Σ (xi − x̄)²,   σyy = Σ (yi − ȳ)²
```

| Symbol | Name | Meaning |
|---|---|---|
| w1, w0 | slope, intercept | the fitted line |
| N | number of points | sample size |
| x̄, ȳ | means | average of x and of y |
| σxy, σxx | sums of products / squares | spread measures used by the closed form |

The normal equations come from setting the partial derivatives of SSE with respect to w0 and w1 to zero. Squaring makes every gap positive and punishes big gaps more. Minimizing squared error assumes **Gaussian** noise (the best constant prediction is then the **mean**); minimizing absolute error assumes **Laplacian** noise (the best constant is the **median**). [Tan Sec. D.2.2, p. 707-708]

```
Goodness of fit                                                 [Tan Sec. D.2.2-D.2.3, p. 708-709]
SST = Σ (yi − ȳ)²          total variation (error if we always predict the mean)
SSM = Σ (f(xi) − ȳ)²       variation explained by the model
SST = SSE + SSM
R²  = SSM / SST = σxy² / (σxx · σyy)          0 to 1; near 1 = good fit
Adjusted R² = 1 − (N − 1)/(N − d) · (1 − R²)  d = number of explanatory variables
```

R² always rises when we add variables, so adjusted R² compares models with different numbers of variables. The correlation coefficient r = σxy / √(σxx·σyy) is the square root of R², with the sign of the slope. [Tan p. 709]

```
PROBLEM 4.1   (least squares)                                   [Tan p. 704-706]
Predict skin temperature y from heat flux x; N = 39.
Σxi = 229.9,  Σxi² = 1569.2,  Σyi = 1242.9,  Σxi·yi = 7279.7

Step 1   normal equations
           39·w0    + 229.9·w1  = 1242.9
           229.9·w0 + 1569.2·w1 = 7279.7
Step 2   solve (by hand: x̄ = 229.9/39 = 5.895,  ȳ = 1242.9/39 = 31.869;
         σxx = Σx² − N·x̄²,  σxy = Σxy − N·x̄·ȳ;  w1 = σxy/σxx,  w0 = ȳ − w1·x̄;
         keep many decimals: σxx and σxy are small differences of large numbers)

Answer   w0 = 33.17,  w1 = −0.2208
         skin temperature = 33.17 − 0.22 × heat flux
         each extra unit of heat flux lowers the predicted temperature by 0.22°
```

**OLS on real data** [MG p. 48-49]:
- Wave data (1 feature): train R² 0.67, test 0.66. The scores are close → **underfitting**.
- Extended Boston Housing (506 samples, 104 features): train 0.95, test 0.61. The big gap → **overfitting**.

### 4.3 Ridge and Lasso: regularization

**Regularization** = explicitly restricting a model to avoid overfitting. Both models use the OLS prediction formula but also want the **coefficients small**. [MG p. 49-55]

| | Ridge | Lasso |
|---|---|---|
| penalty | **L2**: the Euclidean length of w | **L1**: the sum of **absolute values** of w |
| effect | all coefficients shrink toward 0 | some coefficients become **exactly 0** → **automatic feature selection** |
| parameter | alpha (default 1.0) | alpha (lower alpha needs higher `max_iter`) |
| use | **first choice** | many features with few expected to matter; interpretable model |

**Higher alpha → coefficients nearer zero → simpler model → lower training score, maybe better generalization.** ElasticNet combines L1 and L2 and works best in practice, at the cost of **two** parameters to tune. [MG p. 50, 55]

```
PROBLEM 4.2   (effect of alpha on Boston Housing)               [MG p. 49-54]
→ OLS                      train 0.95   test 0.61   overfitting
→ Ridge alpha = 1          train 0.89   test 0.75   training falls, test rises
→ Ridge alpha = 10         train 0.79   test 0.64   too simple
→ Ridge alpha = 0.1        train 0.93   test 0.77
→ Lasso alpha = 1          train 0.29   test 0.21   uses 4 of 105 features: underfit
→ Lasso alpha = 0.01       train 0.90   test 0.77   uses 33 features
→ Lasso alpha = 0.0001     train 0.95   test 0.64   uses 94 features: overfit
```

**Learning curves** (score against dataset size): with little data, Ridge beats OLS on the test set; below 400 points OLS learns nothing. With enough data, **regularization matters less** and the two converge. The training score of OLS **falls** as data grows, because more data is harder to memorize. [MG p. 52-53]

### 4.4 Linear models for classification

```
Binary prediction:   ŷ = w[0]·x[0] + w[1]·x[1] + ... + w[p]·x[p] + b > 0
                     weighted sum > 0 → class +1;   otherwise → class −1
```

The **decision boundary** is a linear function of the input: a **line, plane or hyperplane** separates the two classes. [MG p. 56] Algorithms differ in (1) the **loss function** (how they measure fit to the training data) and (2) **whether and how they regularize**. Minimizing the number of misclassifications directly is not possible, for mathematical reasons. [MG p. 56]

The two most common are **logistic regression** (`LogisticRegression`, a **classification** algorithm despite the name) and **linear support vector machines** (`LinearSVC`). Both use **L2 regularization** by default. [MG p. 56-57]

**Parameter C** sets the regularization strength: **higher C = less regularization**. High C fits the training set as well as possible and stresses that **each point** is classified correctly. Low C adjusts to the **majority** of points and pushes the coefficients toward zero. [MG p. 57-58]

![Fig 4.1 - Linear classifiers](img/aml_fig2_15.png)
*Fig. 4.1 - Decision boundaries of LinearSVC and LogisticRegression on the forge data. Source: MG Fig. 2-15, p. 57.*

**How to read it:** both models separate the two classes with a straight line; points on one side are predicted as one class. Both misclassify two points.

![Fig 4.2 - Effect of C](img/aml_fig2_16.png)
*Fig. 4.2 - LinearSVC with C = 0.01, 1 and 100. Source: MG Fig. 2-16, p. 58.*

**How to read it:** with C = 0.01 (strong regularization) the line is nearly horizontal and follows the majority. As C grows, the line tilts to classify more single points correctly; with C = 100 it fits the training points closely and may overfit.

```
PROBLEM 4.3   (C in logistic regression, Breast Cancer)         [MG p. 59]
C       train   test    reading
0.01    0.934   0.930   too regularized: underfit
1       0.953   0.958   scores close → likely underfitting
100     0.972   0.965   more complex, better
```

> **Trap:** the coefficient of "mean perimeter" changes **sign** as C changes. So a coefficient does not reliably say which class a feature points to; interpret linear coefficients "with a grain of salt". An **L1** penalty (`penalty="l1"`) uses only a few features and gives a more interpretable model. [MG p. 60-62]

### 4.5 Multiclass: one-vs.-rest

Most linear classifiers are binary (logistic regression is an exception). **One-vs.-rest** extends them: [MG p. 63-65]
1. Train **one binary model per class**, separating that class from all others → one w and one b **per class**.
2. To predict, run **all** binary classifiers.
3. The class whose classifier gives the **highest score** wins. Where all classifiers say "rest", the point goes to the class of the **closest line**.

### 4.6 Strengths, weaknesses, parameters

[MG p. 67-68]
- **Main parameter:** alpha (regression) or C (LogisticRegression, LinearSVC). Large alpha or small C → simple model. Search on a **logarithmic scale**.
- **L1 or L2:** use **L1** if only a few features matter or for interpretability; otherwise default to **L2**.
- **Strengths:** very **fast** to train and predict; **scale** to very large datasets; work well with **sparse** data; easy to see how a prediction is made; good when **features outnumber samples**. For huge data use `solver='sag'` or `SGDClassifier` / `SGDRegressor`.
- **Weaknesses:** coefficients can be hard to explain, especially with **correlated features**; in **low dimensions** other models may generalize better.

---

## 5. Naive Bayes Classifiers

> **Key idea:** count how often each feature value appears inside each class, then use Bayes' theorem to turn the counts into class probabilities. The "naive" step treats the features as independent within a class.

### 5.1 The three variants

Naive Bayes classifiers are similar to linear models but **even faster to train**; their generalization is **slightly worse** than LogisticRegression or LinearSVC. They are fast because they **look at each feature individually** and collect **simple per-class statistics**. [MG p. 68]

| Variant | Data | Statistic per class |
|---|---|---|
| **GaussianNB** | any continuous data | mean and standard deviation of each feature |
| **BernoulliNB** | binary data | how often each feature is **not zero** |
| **MultinomialNB** | count data (word counts) | average value of each feature |

[MG p. 69] To predict, the classifier **compares the point with the statistics of each class** and picks the **best-matching class**. For BernoulliNB and MultinomialNB the prediction formula has the **same form as a linear model**.

- BernoulliNB and MultinomialNB have one parameter, **alpha**: the algorithm adds alpha **virtual data points** with positive values for all features. This **smooths** the statistics. **Large alpha → more smoothing → simpler model.** Performance is fairly robust to alpha. [MG p. 70]
- **Use:** GaussianNB mostly for very high-dimensional data; BernoulliNB and MultinomialNB for sparse count data such as **text** (MultinomialNB usually wins on documents with many nonzero features). [MG p. 70]
- **Strengths:** very fast to train and predict; easy to understand; good on **high-dimensional sparse** data; robust to parameters; a great **baseline**; used where even a linear model is too slow. [MG p. 70]

### 5.2 Bayes' theorem

```
P(Y | X) = P(X | Y) · P(Y) / P(X)

Law of total probability (two classes):
P(X) = P(X | Y=1)·P(Y=1) + P(X | Y=0)·P(Y=0)
```

| Term | Name | Plain meaning |
|---|---|---|
| P(Y) | **prior** | how common the class is before we look at X |
| P(X \| Y) | **class-conditional** (likelihood) | how often X appears in class Y |
| P(X) | **evidence** | how common X is overall; the same for every class |
| P(Y \| X) | **posterior** | what we want: the class probability after seeing X |

[Tan Sec. 5.3.1, p. 228]

```
PROBLEM 5.1   (Bayes' theorem: football)                        [Tan p. 228-229]
Team 0 wins 65% of matches. Of Team 0's wins, 30% are at Team 1's ground.
Of Team 1's wins, 75% are at home. Team 1 hosts the next match. Who is more
likely to win?

Given    X = 1: "Team 1 hosts";  Y = winner
         P(Y=0) = 0.65,  P(Y=1) = 0.35,  P(X=1 | Y=1) = 0.75,  P(X=1 | Y=0) = 0.30
Step 1   P(Y=1 | X=1) = (0.75 × 0.35) / (0.75 × 0.35 + 0.30 × 0.65)
                      = 0.2625 / 0.4575 = 0.5738
Step 2   P(Y=0 | X=1) = 1 − 0.5738 = 0.4262
Answer   Team 1 is more likely to win.
```

### 5.3 The naive Bayes classifier

Estimating P(X | Y) for **all combinations** of feature values needs a huge dataset. Naive Bayes makes one simplifying ("naive") assumption: **features are independent of each other once the class is known**. [Tan Sec. 5.3.3, p. 231-232]

```
P(X | Y = y) = P(X1 | y) · P(X2 | y) · ... · P(Xd | y)

Predict the class y that maximizes   P(y) · Π P(Xi | y)
(P(X) is dropped: it is the same for every class)
```

**Conditional independence, plain example:** arm length and reading skill look related, because children have short arms and read less. If we fix **age**, the link disappears: the two are independent **given** age. [Tan p. 231]

```
Estimating each factor                                          [Tan p. 232-233]
Categorical:  P(Xi = v | y) = (class-y records with Xi = v) / (class-y records)
Continuous:   discretize into intervals, or assume a Gaussian curve per class:
              P(Xi = x | y) = 1 / (√(2π)·σ) · exp( −(x − µ)² / (2σ²) )
              µ = mean of Xi in class y;  σ² = sample variance of Xi in class y (divide by n − 1)
```

```
PROBLEM 5.2   (naive Bayes with a Gaussian feature)             [Tan p. 230, 233-235, Fig. 5.9-5.10]
Tid  Home Owner  Marital Status  Annual Income  Defaulted
1    Yes         Single          125K           No
2    No          Married         100K           No
3    No          Single           70K           No
4    Yes         Married         120K           No
5    No          Divorced         95K           Yes
6    No          Married          60K           No
7    Yes         Divorced        220K           No
8    No          Single           85K           Yes
9    No          Married          75K           No
10   No          Single           90K           Yes
Classify X = (Home Owner = No, Marital Status = Married, Income = 120K).

Step 1   priors: 7 No, 3 Yes → P(No) = 0.7,  P(Yes) = 0.3
Step 2   categorical factors (count inside each class)
         P(Home = No | No) = 4/7      P(Home = No | Yes) = 3/3 = 1
         P(Married | No)   = 4/7      P(Married | Yes)   = 0/3 = 0
Step 3   income, Gaussian
         class No:  125, 100, 70, 120, 60, 220, 75 → mean 770/7 = 110;
                    variance Σ(x − 110)²/6 = 2975;  s = 54.54
                    P(120 | No) = 1/(√(2π) × 54.54) × exp(−(120 − 110)²/(2 × 2975)) = 0.0072
         class Yes: 95, 85, 90 → mean 90, variance 25
                    P(120 | Yes) = 1.2 × 10⁻⁹   (120 is far from 90)
Step 4   multiply
         P(X | No)  = 4/7 × 4/7 × 0.0072 = 0.0024
         P(X | Yes) = 1 × 0 × 1.2 × 10⁻⁹ = 0
Step 5   compare
         P(No | X)  ∝ 0.7 × 0.0024 = 0.0016α
         P(Yes | X) ∝ 0                          (α = 1/P(X), same for both)
Answer   predict No
```

### 5.4 The zero problem and the m-estimate

One zero count (Married | Yes = 0) makes the whole product **zero**, whatever the other features say. If both classes get a zero, the classifier cannot decide. The **m-estimate** fixes this: [Tan p. 236]

```
P(xi | yj) = (nc + m·p) / (n + m)
```

| Symbol | Meaning |
|---|---|
| n | number of training records in class yj |
| nc | number of those records with value xi |
| p | a prior guess for the probability (chosen by the user) |
| m | "equivalent sample size": how much we trust p compared with the data |

If n = 0 the estimate is just p. MG's alpha smoothing (Sec. 5.1) uses the same idea: add "virtual" records.

```
PROBLEM 5.3   (m-estimate on the loan data)                     [Tan p. 236-237]
m = 3;  p = 1/3 for class Yes and p = 2/3 for class No.

→ P(Married | Yes) = (0 + 3 × 1/3)/(3 + 3) = 1/6         (instead of 0)
→ P(X | No)  = 6/10 × 6/10 × 0.0072 = 0.0026  → P(No | X)  ∝ 0.7 × 0.0026 = 0.0018α
→ P(X | Yes) = 4/6 × 1/6 × 1.2 × 10⁻⁹ = 1.3 × 10⁻¹⁰ → P(Yes | X) ∝ 4.0 × 10⁻¹¹α
Answer   still No, but no probability is zero now
```

```
PROBLEM 5.4   (naive Bayes with and without the m-estimate)     [Tan Exercise 5.7, p. 318]
Record  A  B  C  Class        Record  A  B  C  Class
1       0  0  0  +            6       1  0  1  +
2       0  0  1  −            7       1  0  1  −
3       0  1  1  −            8       1  0  1  −
4       0  1  1  −            9       1  1  1  +
5       0  0  1  +            10      1  0  1  +

(a) Conditional probabilities (5 records per class; count the 1s)
    class + (records 1, 5, 6, 9, 10):  P(A=1|+) = 3/5 = 0.6   P(B=1|+) = 1/5 = 0.2   P(C=1|+) = 4/5 = 0.8
    class − (records 2, 3, 4, 7, 8):   P(A=1|−) = 2/5 = 0.4   P(B=1|−) = 2/5 = 0.4   P(C=1|−) = 5/5 = 1.0
(b) Predict (A=0, B=1, C=0);  P(+) = P(−) = 0.5
    class +:  0.4 × 0.2 × 0.2 = 0.016  → × 0.5 = 0.008
    class −:  0.6 × 0.4 × 0.0 = 0      → 0
    → predict +
(c) m-estimate, p = 1/2, m = 4:  P = (nc + 2)/(5 + 4) = (nc + 2)/9
    class +:  P(A=0|+) = 4/9   P(B=1|+) = 3/9   P(C=0|+) = 3/9
    class −:  P(A=0|−) = 5/9   P(B=1|−) = 4/9   P(C=0|−) = 2/9
(d) Predict again
    class +:  4/9 × 3/9 × 3/9 = 0.0494 → × 0.5 = 0.0247
    class −:  5/9 × 4/9 × 2/9 = 0.0549 → × 0.5 = 0.0274
    → predict −   (the answer changes)
(e) Which is better?  The m-estimate. In (b), one zero count (no "−" record
    has C = 0) decided alone and ignored A and B. With only 5 records per
    class, a zero is very likely by chance.
```

### 5.5 Characteristics

[Tan p. 237-238]
- **Robust to isolated noise** (it averages out) and to **irrelevant features** (their P(Xi | Y) is nearly uniform, so they do not change the decision). Missing values are simply ignored.
- **Correlated features hurt**, because the independence assumption breaks. Tan's example: A and B are identical in class 0. Naive Bayes multiplies 0.4 × 0.4 = 0.16 and wrongly picks class 1; the true value is 0.4.

---

## 6. Decision Trees

> **Key idea:** a tree asks a series of yes/no questions about the features. Each question is chosen to make the groups below it as pure as possible.

### 6.1 Concept

A decision tree learns a **hierarchy of if/else questions** that leads to a decision, like the game "20 Questions". [MG p. 70-71]

![Fig 6.1 - Animal tree](img/aml_fig2_22.png)
*Fig. 6.1 - A tree to tell bears, hawks, penguins and dolphins apart. Source: MG Fig. 2-22, p. 71.*

**How to read it:** start at the top ("Has feathers?"). Follow "True" or "False" to the next question ("Can fly?" or "Has fins?"). Each bottom box (leaf) is an answer.

| Term | Meaning [MG p. 71] |
|---|---|
| node | a question (test) or a leaf |
| leaf | terminal node that holds the answer |
| root | top node; it holds the whole dataset |
| edge | connects an answer to the next question |
| test | on continuous data: "**Is feature i larger than value a?**" |

**Building** [MG p. 72-73]: the algorithm **searches over all possible tests** and picks the one **most informative about the target**, then repeats this in each resulting region. This **recursive** process gives a **binary tree**. Each test splits the data **along one axis**, so the decision boundary is made of **axis-parallel** lines. Splitting continues until each leaf is **pure** (all its points have the same target).

**Prediction** [MG p. 74]: go from the root to a leaf by the tests. **Classification:** the **majority class** in the leaf. **Regression:** the **mean target** of the training points in the leaf.

![Fig 6.2 - Tree regions](img/aml_fig2_25.png)
*Fig. 6.2 - A depth-2 tree and the regions it makes. Source: MG Fig. 2-25, p. 73.*

**How to read it:** each test cuts the plane with a vertical or horizontal line. Two levels of tests make axis-parallel rectangles; each rectangle is one leaf and gets that leaf's majority class.

### 6.2 Choosing the test: impurity

"Most informative" needs a number for **how mixed a group is**: the **impurity**. A pure group → 0; a 50/50 mix of two classes → maximum. [Tan Sec. 4.3.4, p. 158]

```
p(i|t) = fraction of records of class i at node t;  c = number of classes

Entropy(t)               = − Σ p(i|t) · log2 p(i|t)       (use 0 · log2 0 = 0)
Gini(t)                  = 1 − Σ [p(i|t)]²
Classification error(t)  = 1 − max_i p(i|t)
```

![Fig 6.3 - Impurity measures](img/aml_tan_fig4_13.png)
*Fig. 6.3 - Entropy, Gini and misclassification error for two classes. Source: Tan Fig. 4.13, p. 159.*

**How to read it:** p is the fraction of one class. All three curves are 0 at p = 0 and p = 1 (a pure node) and highest at p = 0.5 (a 50/50 mix): entropy reaches 1, Gini and error reach 0.5. They rank nodes in the same order, but Gini and entropy are smooth, while error has a sharp corner.

```
PROBLEM 6.1   (impurity of three nodes, 6 records each)         [Tan p. 159]
Node  C0  C1   Gini                         Entropy   Error
N1    0   6    1 − 0² − 1² = 0              0         1 − 6/6 = 0
N2    1   5    1 − (1/6)² − (5/6)² = 0.278  0.650     1 − 5/6 = 0.167
N3    3   3    1 − 0.25 − 0.25 = 0.5        1         1 − 3/6 = 0.5

Entropy(N2) = −(1/6)·log2(1/6) − (5/6)·log2(5/6) = 0.431 + 0.219 = 0.650
```

```
Gain of a split                                                 [Tan p. 160]
Δ = I(parent) − Σ_j  N(vj)/N · I(vj)
I = impurity (entropy, Gini or error);  N = records at the parent;  N(vj) = records in child j
```

In words: **impurity before** minus the **weighted average impurity after**. Bigger Δ = better split. With entropy, Δ is the **information gain** Δinfo. I(parent) is the same for all candidate splits, so "maximize gain" = "minimize the weighted child impurity".

```
PROBLEM 6.2   (binary attributes)                               [Tan Fig. 4.14, p. 160-161]
Parent: 6 C0, 6 C1 → Gini 0.5.

→ A:  N1 = (4, 3) → 1 − (4/7)² − (3/7)² = 0.4898;  N2 = (2, 3) → 0.480
      weighted = 7/12 × 0.4898 + 5/12 × 0.480 = 0.486
→ B:  N1 = (1, 4) → 0.32;  N2 = (5, 2) → 0.408
      weighted = 5/12 × 0.32 + 7/12 × 0.408 = 0.371
Answer   B is better (lower weighted Gini).
Note     Tan prints 0.375 for B; the exact value is 0.371. The conclusion is the same.
```

```
PROBLEM 6.3   (nominal attribute: Car Type, 20 records)         [Tan Fig. 4.15, p. 161-162]
Split                                   groups (C0, C1)          weighted Gini
{Sports, Luxury} vs {Family}            (9, 7), (1, 3)           16/20 × 0.4922 + 4/20 × 0.375 = 0.468
{Sports} vs {Family, Luxury}            (8, 0), (2, 10)          0.167
multiway: Family, Sports, Luxury        (1, 3), (8, 0), (1, 7)   4/20 × 0.375 + 0 + 8/20 × 0.219 = 0.163
Answer   the multiway split is purest: a binary split MERGES some outcomes,
         so its groups are less pure.
```

```
PROBLEM 6.4   (continuous attribute: Annual Income)             [Tan Fig. 4.16, p. 162-163]
Test "Income ≤ v" on the 10 loan records (Problem 5.2).

Step 1   sort: 60, 70, 75, 85, 90, 95, 100, 120, 125, 220
         class: No, No, No, Yes, Yes, Yes, No, No, No, No
Step 2   candidate v = midpoints: 55, 65, 72, 80, 87, 92, 97, 110, 122, 172, 230
Step 3   weighted Gini for each v (moving v one step changes only one record's side)
         v     55    65    72    80    87    92    97    110   122   172   230
         Gini  .420  .400  .375  .343  .417  .400  .300  .343  .375  .400  .420
Check    v = 97: left = 3 Yes, 3 No → 0.5;  right = 0 Yes, 4 No → 0
         weighted = 6/10 × 0.5 + 4/10 × 0 = 0.300
Answer   best split: Income ≤ 97
Cost     brute force O(N²); sort first → O(N log N), then O(1) per candidate.
Shortcut test only midpoints between neighbours of DIFFERENT classes
         (here 80 and 97): 11 candidates → 2.
```

### 6.3 Gain ratio

Impurity measures **favour attributes with many values**. Extreme case: Customer ID gives one record per child, so every child is pure, but the attribute cannot predict new customers. Two fixes: allow only **binary splits** (CART), or use the **gain ratio** (C4.5). [Tan p. 163-164]

```
Gain ratio = Δinfo / Split Info,      Split Info = − Σ_{i=1}^{k} P(vi) · log2 P(vi)
P(vi) = fraction of records in child i;  k = number of children
k equal children → Split Info = log2 k: many children → large Split Info → smaller ratio
```

```
PROBLEM 6.5   (Gini for four attributes)                        [Tan Exercise 4.2, p. 198-199]
20 customers, 10 C0 and 10 C1.
ID  Gender  Car Type  Shirt Size   Class     ID  Gender  Car Type  Shirt Size   Class
1   M       Family    Small        C0        11  M       Family    Large        C1
2   M       Sports    Medium       C0        12  M       Family    Extra Large  C1
3   M       Sports    Medium       C0        13  M       Family    Medium       C1
4   M       Sports    Large        C0        14  M       Luxury    Extra Large  C1
5   M       Sports    Extra Large  C0        15  F       Luxury    Small        C1
6   M       Sports    Extra Large  C0        16  F       Luxury    Small        C1
7   F       Sports    Small        C0        17  F       Luxury    Medium       C1
8   F       Sports    Small        C0        18  F       Luxury    Medium       C1
9   F       Sports    Medium       C0        19  F       Luxury    Medium       C1
10  F       Luxury    Large        C0        20  F       Luxury    Large        C1

(a) overall:      1 − (10/20)² − (10/20)² = 0.5
(b) Customer ID:  20 children of 1 record, all pure → 0
(c) Gender:       M = (6, 4) → 0.48;  F = (4, 6) → 0.48;  weighted = 0.48
(d) Car Type:     Family (1, 3) → 0.375;  Sports (8, 0) → 0;  Luxury (1, 7) → 0.2188
                  weighted = 4/20 × 0.375 + 8/20 × 0 + 8/20 × 0.2188 = 0.1625
(e) Shirt Size:   Small (3, 2) → 0.48;  Medium (3, 4) → 0.4898;  Large (2, 2) → 0.5;
                  Extra Large (2, 2) → 0.5
                  weighted = 5/20 × 0.48 + 7/20 × 0.4898 + 4/20 × 0.5 + 4/20 × 0.5 = 0.4914
(f) best:         Car Type (0.1625)
(g) why not ID:   Gini 0 only because each child has ONE record; a new customer
                  has a new ID, so the split predicts nothing (the gain ratio fixes this)
```

```
PROBLEM 6.6   (entropy, gain, error and Gini)                   [Tan Exercise 4.3, p. 199-200]
#  a1  a2  a3   Class        #  a1  a2  a3   Class
1  T   T   1.0  +            6  F   T   3.0  −
2  T   T   6.0  +            7  F   F   8.0  −
3  T   F   5.0  −            8  T   F   7.0  +
4  F   F   4.0  +            9  F   T   5.0  −
5  F   T   7.0  −

(a) entropy of the set (4 +, 5 −):  −(4/9)log2(4/9) − (5/9)log2(5/9) = 0.9911
(b) a1:  T = (3+, 1−) → 0.8113;  F = (1+, 4−) → 0.7219
         weighted = 4/9 × 0.8113 + 5/9 × 0.7219 = 0.7616;  gain = 0.2294
    a2:  T = (2+, 3−) → 0.9710;  F = (2+, 2−) → 1
         weighted = 5/9 × 0.9710 + 4/9 × 1 = 0.9839;  gain = 0.0072
(c) a3 (sorted 1, 3, 4, 5, 5, 6, 7, 7, 8), every midpoint
    split  left (+,−)  right (+,−)  gain
    2.0    (1, 0)      (3, 5)       0.1427
    3.5    (1, 1)      (3, 4)       0.0026
    4.5    (2, 1)      (2, 4)       0.0728
    5.5    (2, 3)      (2, 2)       0.0072
    6.5    (3, 3)      (1, 2)       0.0183
    7.5    (4, 4)      (0, 1)       0.1022
(d) best by information gain: a1 (0.2294 > 0.1427 > 0.0072)
(e) by error: parent 1 − 5/9 = 0.444
    a1: 4/9 × 1/4 + 5/9 × 1/5 = 0.222;   a2: 5/9 × 0.4 + 4/9 × 0.5 = 0.444  → a1
(f) by Gini:  a1: T 0.375, F 0.32 → 0.344;   a2: T 0.48, F 0.5 → 0.489    → a1
```

### 6.4 Controlling complexity: pruning

Growing until all leaves are pure gives a **very complex, overfit** model: **100% training accuracy**, with the boundary bending around single outliers. Two strategies prevent this: [MG p. 74]

| Pre-pruning | Post-pruning (pruning) |
|---|---|
| stop building early: limit **max_depth**, limit **max_leaf_nodes**, or require **min_samples** to split a node | build the full tree, then **remove or collapse** nodes with little information |

scikit-learn implements **only pre-pruning**. Breast Cancer: full tree → train 1.000, test 0.937; with **max_depth = 4** → train 0.988, test **0.951**. [MG p. 75-76]

![Fig 6.4 - Depth-4 tree on Breast Cancer](img/aml_fig2_27.png)
*Fig. 6.4 - The depth-4 tree on the Breast Cancer data. Source: MG Fig. 2-27, p. 76.*

**How to read it:** each box shows the test (the root tests "worst radius"), the number of samples, the class counts ("value") and the majority class. The root test splits most samples cleanly; lower boxes handle fewer and fewer samples.

### 6.5 Analysing trees: feature importance and extrapolation

A tree can be **visualized** (`export_graphviz`) and explained to non-experts. [MG p. 76-77]

**Feature importance** rates each feature from **0 ("not used")** to **1 ("perfectly predicts the target")**; the importances **sum to 1**. On Breast Cancer, "worst radius" (the root split) is by far the most important. [MG p. 77-78]
- A **low importance** does not mean the feature is uninformative: another feature may carry the same information.
- Importances are **always positive** and do **not say which class** a feature indicates; the relation can be **non-monotonous**. [MG p. 78-80]

> **Trap: trees cannot extrapolate.** Outside the range of the training data, a regression tree keeps predicting the **last known value**. RAM-price example: trained up to 2000, the tree predicts the 2000 price for all later years, while a linear model follows the trend. This holds for **all tree-based models**. [MG p. 80-82]

| | Decision tree [MG p. 82-83] |
|---|---|
| parameters | pre-pruning: `max_depth`, `max_leaf_nodes` or `min_samples_leaf` (one is usually enough) |
| strengths | easy to **visualize and explain** (small trees); **invariant to scaling**; works with features on very different scales and with a **mix of binary and continuous** features |
| weakness | **overfits** even with pre-pruning → poor generalization; ensembles usually replace single trees |

---

## 7. Ensembles of Decision Trees

> **Key idea:** many imperfect models that make different mistakes, combined by a vote, beat one model. Random forests average independent trees; boosting builds trees that fix each other's errors.

### 7.1 Why an ensemble works

```
25 independent classifiers, each with error ε = 0.35.
The majority vote is wrong only if 13 or more are wrong at once:

e_ensemble = Σ_{i=13}^{25}  C(25, i) · εⁱ · (1 − ε)^(25 − i)  =  0.06
C(25, i) = number of ways to choose which i of the 25 are wrong
```

[Tan Sec. 5.6.1, p. 277] Two **conditions** for an ensemble to help: (1) the base classifiers are **independent** (their errors are not correlated), and (2) each is **better than random guessing** (ε < 0.5). If ε > 0.5 the ensemble is **worse** than one model.

**Ensembles** combine **many models** into a more powerful one. Two tree ensembles work well on many datasets: **random forests** and **gradient boosted decision trees**. [MG p. 83]

### 7.2 Bagging (bootstrap aggregating)

**Idea:** build each model on a **bootstrap sample** (N records drawn **with replacement** from N), then take a **majority vote**. [Tan Sec. 5.6.4, p. 283-284]

```
P(a given record is in one bootstrap sample) = 1 − (1 − 1/N)^N  →  1 − 1/e ≈ 0.632  (large N)
→ each sample holds about 63% of the distinct records; others appear twice or more
```

```
PROBLEM 7.1   (bagging decision stumps)                         [Tan Table 5.4, Fig. 5.35-5.36, p. 284-287]
x :  0.1  0.2  0.3  0.4  0.5  0.6  0.7  0.8  0.9  1.0
y :   1    1    1   −1   −1   −1   −1    1    1    1
Base model: a decision stump "x ≤ k" (a one-level tree).

→ one stump cannot fit 1, −1, 1: its best accuracy is 70% (split at 0.35 or 0.75)
→ 10 bagging rounds learn:
     rounds 1, 3, 5     x ≤ 0.35 → 1,  else −1
     round 4            x ≤ 0.3  → 1,  else −1
     round 2            always 1   (split 0.65, both sides 1)
     rounds 6-9         x ≤ 0.75 → −1, else 1
     round 10           x ≤ 0.05 → −1, else 1   (1 for all the data)
→ sum of the 10 predictions per record:
     x       0.1-0.3   0.4-0.7   0.8-1.0
     sum     2         −6        2
     sign    1         −1        1
     true    1         −1        1
Answer   the ensemble classifies all ten correctly: together the stumps act
         like a depth-2 tree.
```

**When bagging helps:** it **reduces variance**, so it helps **unstable** models (deep trees). For a **stable** model the error is mostly **bias**, so bagging helps little, and it may hurt because each sample has about 37% fewer distinct records. Every record has the same chance of selection, so bagging does not focus on noisy records and **does not overfit them easily**. [Tan p. 285]

### 7.3 Random forests

**Idea:** build **many trees that each overfit in a different way**, then **average** their results. Averaging reduces overfitting and keeps the predictive power. Two sources of randomness make the trees differ: [MG p. 83-84]
1. **Bootstrap sample:** from n_samples points, draw n_samples times **with replacement**. The new set is as big as the original; about **one third** of the points are missing and some repeat. Example: ['a','b','c','d'] → ['b','d','d','c'].
2. **Random feature subset at each node:** at each split, pick a random subset of **max_features** features and find the best test among them only. The subset is redrawn at **every node**.

**max_features** is the key parameter: [MG p. 84, 88]
- max_features = n_features → no feature randomness → trees are **similar**.
- max_features = 1 → no choice of feature → trees are **very different** and may need to be deep.
- **Low max_features → less overfitting.** Rule of thumb: **√n_features** for classification, **log2 n_features** for regression.

**Prediction** [MG p. 84-85]: regression → **average** of the trees' predictions. Classification → **soft voting**: average the **probabilities** from all trees and predict the class with the highest average probability.

Tan's view: a random forest combines trees built from **independent random vectors** (bootstrap samples and/or random features); bagging with trees is a special case. The sampling distribution is **fixed** (unlike AdaBoost). For many trees the generalization error is bounded by: [Tan Sec. 5.6.6, p. 290-291]

```
error ≤ ρ̄ · (1 − s²) / s²
ρ̄ = average correlation between the trees;  s = average strength (margin) of the trees
→ less correlated, stronger trees → lower error
```

Breast Cancer, 100 trees: train 1.000, test **0.972**, better than linear models or one tree, **without tuning**. Feature importances from a forest are **more reliable** than from one tree and are spread over **more features**. [MG p. 86-87]

| | Random forest [MG p. 87-88] |
|---|---|
| strengths | among the **most widely used** methods; powerful; work **without heavy tuning**; **no scaling**; training **parallelizes** (`n_jobs=-1`) |
| weaknesses | hard to **interpret** (hundreds of deep trees); poor on **very high-dimensional sparse** data such as text (use linear models); more **memory**, **slower prediction** than linear models |
| parameters | **n_estimators** (**larger is always better**, with diminishing returns); **max_features**; pre-pruning such as max_depth; fix **random_state** for reproducible results |

### 7.4 Boosting and AdaBoost

**Idea:** train models **one after another**. After each round, **raise the weight of the records the model got wrong** and lower the weight of the ones it got right, so the next model focuses on the hard records. [Tan Sec. 5.6.5, p. 285-287]

```
AdaBoost                                                        [Tan p. 288-290]
Weighted error (Tan, Eq. 5.68):   εi = (1/N) Σ_j wj · I(Ci(xj) ≠ yj)
Importance of model i:            αi = ½ ln( (1 − εi) / εi )
Weight update:                    wj(new) = wj / Z × e^(−α)   if record j was classified correctly
                                  wj(new) = wj / Z × e^(+α)   if it was classified wrongly
                                  Z = normalizing factor (new weights sum to 1)
Final answer:                     C*(x) = argmax_y  Σ_j αj · I(Cj(x) = y)     (weighted vote)
```

| Symbol | Meaning |
|---|---|
| εi | weighted error of model i |
| αi | vote weight of model i: small error → large positive α; error near 1 → large negative α |
| wj | weight of training record j |
| Z | normalizer |

If any round has ε > 0.5, **reset** all weights to 1/N and resample. Tan's Eq. 5.68 includes the factor 1/N; many texts define ε without it. The example below uses Tan's version, and its numbers match the book.

```
PROBLEM 7.2   (AdaBoost, 3 rounds, data of Problem 7.1)         [Tan Fig. 5.38-5.39, p. 291-292]
Start: all weights 0.1 (N = 10).

Round  stump                        wrong records    ε (Tan)                  α
1      x ≤ 0.75 → −1, else 1        x = 0.1-0.3      (1/10) × 0.3 = 0.03      ½ ln(0.97/0.03) = 1.738
2      always 1                     x = 0.4-0.7      0.00385                  2.7784
3      x ≤ 0.3 → 1, else −1         x = 0.8-1.0      0.00026                  4.1195

→ weights after round 1: the 3 wrong records 0.311 each; the 7 correct 0.01
  (round 2 sees mostly x = 0.1-0.3)
→ weights for round 3: 0.029 (x = 0.1-0.3), 0.228 (x = 0.4-0.7), 0.001 (x = 0.8-1.0)
  (Tan prints 0.009 for the last group; recomputing gives 0.001; the α values match)
→ final vote, x = 0.1:  −1.738 + 2.7784 + 4.1195 = 5.16 → +1

         x              0.1-0.3   0.4-0.7   0.8-1.0
         Σ α × pred     5.16      −3.08     0.397
         sign           1         −1        1
Answer   AdaBoost classifies all ten correctly.
```

Training-error bound: e_ensemble ≤ Π √(εi(1 − εi)). If each εi = 0.5 − γi, the bound is ≤ exp(−2 Σ γi²): the training error **falls exponentially**. Because it focuses on misclassified records, boosting **can overfit** noisy data. [Tan p. 289-290]

### 7.5 Gradient boosted regression trees

**Gradient boosted regression trees** (gradient boosting machines) work for **regression and classification**. Trees are built **serially**: **each tree tries to correct the mistakes of the previous ones**. There is **no randomization** by default; instead, **strong pre-pruning** gives **shallow trees** (depth 1 to 5), which are small and fast to predict. Each shallow tree is a **weak learner**, good on part of the data; adding trees improves performance step by step. [MG p. 88-89]

- **learning_rate:** how strongly each tree corrects the previous ones. Higher → stronger corrections → more complex model.
- **n_estimators:** more trees → **more complex** → **can overfit** (unlike random forests). [MG p. 89, 92]

```
PROBLEM 7.3   (tuning gradient boosting, Breast Cancer)         [MG p. 89-90]
→ defaults (100 trees, max_depth 3, learning_rate 0.1):  train 1.000, test 0.958  overfitting
→ max_depth = 1:                                          train 0.991, test 0.972
→ learning_rate = 0.01:                                   train 0.988, test 0.965
Answer   lowering the depth helped more than lowering the learning rate.
```

**Strategy:** try **random forests first** (robust). If prediction time matters or you need the last bit of accuracy, move to **gradient boosting**; for large problems consider **xgboost**. [MG p. 91]

| | Gradient boosting [MG p. 91-92] |
|---|---|
| strengths | among the **most powerful** supervised models; often win ML competitions; no scaling; mixed binary and continuous features |
| weaknesses | need **careful tuning**; can take long to train; poor on high-dimensional sparse data |
| parameters | n_estimators and learning_rate are **linked** (lower learning_rate needs more trees): set n_estimators by time and memory, then search learning_rate; **max_depth** usually **≤ 5** |

| | Random forest | Gradient boosting | Bagging | AdaBoost |
|---|---|---|---|---|
| models built | independently | serially, each corrects the previous | independently | serially |
| randomness / sampling | bootstrap + random features | none by default | uniform bootstrap | weighted: wrong records gain weight |
| trees | deep | shallow (1-5) | any | stumps or small trees |
| vote | equal (soft voting) | sum of corrections | equal | weighted by α |
| more trees | always better | can overfit | - | can overfit noise |
| main effect | low tree correlation lowers error | reduces bias step by step | reduces variance | focuses on hard records |

[MG p. 83-92; Tan Sec. 5.6]

---

## 8. Uncertainty Estimates from Classifiers

> **Key idea:** a prediction is more useful with a confidence. Two functions give it: decision_function (a score) and predict_proba (probabilities).

We often want to know **how certain** the classifier is. Different mistakes have different costs: in a cancer test, a **false positive** leads to extra tests; a **false negative** can leave a serious disease **untreated**. scikit-learn gives `decision_function` and `predict_proba`. [MG p. 119]

| | decision_function | predict_proba |
|---|---|---|
| binary output shape | (n_samples,): one number per sample | (n_samples, 2): one probability per class |
| meaning | how strongly the model believes the sample is in the **positive class** (`classes_[1]`) | probability of each class |
| prediction | the **sign**: positive → `classes_[1]`, negative → `classes_[0]` | the class above 50% |
| range | **arbitrary** (for example −7.69 to 4.29): hard to interpret | 0 to 1, each row **sums to 1** |

[MG p. 120-123]

- An **overfit** model makes **more certain** predictions, even when they are wrong; a simpler model shows more uncertainty. [MG p. 123]
- A model is **calibrated** if its reported uncertainty matches its correctness: predictions made with 70% certainty are right 70% of the time. [MG p. 123]
- **Multiclass:** both functions return shape (n_samples, n_classes); the prediction is the **argmax** across the columns. If the classes are strings or non-consecutive integers, map the argmax back with the **`classes_`** attribute. [MG p. 124-127]

**When to use which model** [MG p. 127-128]:

| Model | Use when |
|---|---|
| nearest neighbours | small datasets; baseline; easy to explain |
| linear models | first algorithm to try; very large or very high-dimensional data |
| naive Bayes | classification only; even faster than linear; large, high-dimensional data; often less accurate |
| decision trees | very fast; no scaling; can be visualized and explained |
| random forests | nearly always better than one tree; robust; no scaling; not for high-dimensional sparse data |
| gradient boosted trees | often slightly more accurate than RF; slower to train, faster to predict, smaller; more tuning |

Start with a **simple model** (linear, naive Bayes or k-NN). Move to random forests or gradient boosting once you understand the data. [MG p. 128]

```
SCENARIO 8.1   (choose the model)                               [MG p. 127-128]
(a) 50,000 product reviews as word counts; classify positive or negative fast.
(b) 2,000 rows of mixed numeric and yes/no patient data; best accuracy with
    little tuning; no need to explain.
(c) A bank must explain each loan decision to the applicant.
(d) A shop must predict demand for prices higher than any seen in the data.

(a) high-dimensional sparse text → MultinomialNB or a LINEAR model
(b) mixed features, no scaling, robust → RANDOM FOREST
(c) explanation needed → a small DECISION TREE (or a linear model)
(d) extrapolation beyond the training range → a LINEAR model; trees cannot
    extrapolate (they repeat the last known value)
```

---

# Part II - Unit II: Unsupervised Learning and Preprocessing

## 9. Types and Challenges of Unsupervised Learning

> **Key idea:** with no labels, the algorithm must find structure by itself, and we cannot easily check whether it found something useful.

Unsupervised learning covers all ML with **no known output** and **no teacher**. The algorithm sees only the input data and must extract knowledge from it. [MG p. 131]

| Type | What it does | Example |
|---|---|---|
| **Unsupervised transformation** | creates a **new representation** that is easier for humans or other algorithms to use: **dimensionality reduction** (many features → few, for example 2 for a plot), or finding the **parts or components** of the data | **topic extraction** from documents |
| **Clustering** | partitions the data into **groups of similar items** | a photo site groups photos of the same person without knowing who or how many |

[MG p. 131-132]

**Main challenge:** to **evaluate whether the algorithm learned something useful**. There are no labels, so we do not know the right output. A face-clustering algorithm might group **profile views versus front views** instead of people. We cannot tell the algorithm what we want, and often the **only evaluation is manual inspection**. [MG p. 132]

So unsupervised algorithms are used mostly in an **exploratory** setting (to understand the data), and as a **preprocessing step** for supervised algorithms: a new representation can raise accuracy or cut memory and time. Scaling methods are also unsupervised, because they do not use the labels. [MG p. 132]

---

## 10. Preprocessing and Scaling

> **Key idea:** many algorithms compare feature values directly. Rescale the features so that no feature dominates only because of its units.

Some algorithms (neural networks, SVMs, k-NN) are **very sensitive to feature scaling**. A per-feature rescale and shift fixes this. [MG p. 132]

| Scaler | What it does | Note |
|---|---|---|
| **StandardScaler** | each feature: **mean 0, variance 1** | no fixed minimum or maximum |
| **RobustScaler** | uses the **median and quartiles** instead of mean and variance | **ignores outliers** |
| **MinMaxScaler** | shifts each feature to exactly **[0, 1]** | the data fits in the unit square |
| **Normalizer** | scales **each data point** to Euclidean length 1 | projects points onto the unit circle/sphere; use when only the **direction (angle)** matters |

[MG p. 133-134] The **median** has half the values below it; the **lower quartile** has one quarter below it; the **upper quartile** has one quarter above it. [MG p. 133]

```
Standardization (z-score)          x′ = (x − x̄) / s           → mean 0, standard deviation 1
Min-max scaling                    x′ = (x − min) / (max − min) → range [0, 1]
Robust version                     use the median instead of x̄ and the absolute
                                   standard deviation instead of s
```

| Symbol | Meaning |
|---|---|
| x̄ | mean of the feature |
| s | standard deviation of the feature |
| min, max | smallest and largest value of the feature in the training set |

[Tan Sec. 2.3.7, p. 64-65; MG p. 133] Tan's example: comparing people by **age** and **income**, the income differences are in thousands and the age differences below 150, so without scaling the distance is almost only income.

**fit and transform** [MG p. 134-138]: `fit` learns the statistics (for MinMaxScaler: the **min and max of each feature on the training set**) and uses only X, not y. `transform` applies the rescaling. `fit_transform` does both on the training set.

> **Trap: scale training and test data the same way.** Fit the scaler on the **training set only**, then transform **both** sets with it. Test features can then fall **outside [0, 1]**; that is correct. If you scale the test set with its own min and range, the test points **move relative to the training points**, and the data arrangement changes arbitrarily. (A test set with one point cannot be scaled by itself.) [MG p. 136-138]

```
PROBLEM 10.1   (effect of scaling)                              [MG p. 138-140]
Kernel SVM on Breast Cancer.
→ unscaled            test accuracy 0.63
→ MinMaxScaler        test accuracy 0.97
→ StandardScaler      test accuracy 0.96
```

---

## 11. Dimensionality Reduction, Feature Extraction, Manifold Learning

> **Key idea:** find a new, smaller set of features that keeps what matters. PCA rotates to the directions of most spread; NMF finds additive parts; t-SNE draws a 2-D map that keeps neighbours together.

Motivations: **visualization**, **compressing** the data, and finding a **more informative representation** for further processing. [MG p. 140]

### 11.1 Principal Component Analysis (PCA)

PCA **rotates the dataset** so that the rotated features are **statistically uncorrelated**. It then often **keeps only a subset** of the new features, ordered by how much of the data they explain. [MG p. 140]

![Fig 11.1 - PCA steps](img/aml_fig3_3.png)
*Fig. 11.1 - Transformation of data with PCA. Source: MG Fig. 3-3, p. 141.*

**How to read it (four panels):**
1. **Original data:** the arrows show component 1 (the **direction of maximum variance**) and component 2 (the direction of maximum variance **orthogonal** to the first). The sign of an arrow does not matter.
2. **Transformed data:** the mean is subtracted and the data rotated so that component 1 lies on the x-axis. The new axes are **uncorrelated** (the correlation matrix is zero off the diagonal).
3. **Transformed data with the second component dropped:** only component 1 remains → 1-D data. This keeps the most interesting **direction**, not one of the original features.
4. **Back-rotation using only the first component:** undo the rotation and add the mean back. The points return to the original space but keep only the information of component 1. This can **remove noise**.

There are **as many components as original features**. [MG p. 140-142]

**The math** [Tan Sec. B.1.1, p. 685-687]:

```
1. Center the data: subtract each attribute's mean
   (D = data matrix: m rows = objects, n columns = attributes)
2. Covariance matrix S (n × n): sij = covariance of attributes i and j;
   sii = variance of attribute i.  After centering, S = DᵀD / (m − 1)
3. Eigen-decomposition of S: eigenvalues λ1 ≥ λ2 ≥ ... ≥ λn ≥ 0,
   eigenvectors u1, ..., un;  U = [u1 ... un]
4. Transform: D′ = D·U.  Column i of D′ is the i-th principal component

Variance of component i                    = λi
Fraction of variance kept by first k       = (λ1 + ... + λk) / (λ1 + ... + λn)
Total variance is preserved:  Σ original variances = Σ λi
```

| Symbol | Meaning |
|---|---|
| S | covariance matrix of the centred data |
| λi | i-th eigenvalue = variance captured by component i |
| ui | i-th eigenvector = direction of component i; its entries are the weights of the original attributes |

Facts: each new attribute is a **linear combination** of the original attributes; the new attributes have **zero covariance** and are ordered by the variance they capture; PCA is a **rotation** of the axes to line up with the variability. A few components often hold most of the variance, and dropping weak components removes noise. [Tan p. 686-687]

**PCA for visualization** [MG p. 142-146]: Breast Cancer has 30 features (a pair plot would need 420 scatter plots). **Scale** with StandardScaler, fit PCA with **n_components = 2**, plot. The two classes **separate well** in 2-D, so even a linear classifier could do well. PCA is **unsupervised**: it uses no class information, only correlations.

> **Trap:** the PCA axes are **hard to interpret**. Each component combines **all** original features (`components_` has shape (n_components, n_features)). In the cancer data, component 1 has the **same sign for all features** (they are generally correlated); component 2 has mixed signs. [MG p. 146-147]

```
PROBLEM 11.1   (eigenfaces: PCA for feature extraction)         [MG p. 147-155]
Labeled Faces in the Wild: 3,023 images, 87 × 65 pixels, 62 people
(at most 50 images per person, to reduce skew).

→ 1-nearest-neighbour on raw pixels:         accuracy 26.6%   (random guess 1/62 = 1.5%)
→ PCA (100 components, whitening) + 1-NN:    accuracy 35.7%
Why      pixel distance is a poor face similarity: a one-pixel shift changes
         the representation drastically. WHITENING rescales the components
         to the same scale (like StandardScaler after the rotation).
Notes    → first components capture face-versus-background contrast and
           left/right lighting, not age, gender or expression
         → each face = weighted sum of components; the weights are the new features
         → reconstruction with 10 components keeps only orientation and
           lighting; more components keep more detail; as many components
           as pixels → perfect reconstruction
         → a 2-component scatter of faces is one blob: no class separation
```

### 11.2 Non-Negative Matrix Factorization (NMF)

NMF also writes each point as a **weighted sum of components**, but it requires **components and coefficients ≥ 0**. So it works only on **non-negative data**. [MG p. 156]

- Best for data made by **adding independent sources**: an audio track with several speakers, music with many instruments, gene expression, text. NMF can recover the original parts. [MG p. 156, 161]
- **More interpretable** than PCA. PCA components have positive and negative parts that cancel, and their sign is arbitrary. NMF face components look like **face prototypes** (a face turned right, a face turned left). [MG p. 156, 159-161]
- Position relative to the origin matters: components point **from (0, 0) toward the data**. With 2 components on 2-D data, the components point to the **extremes** of the data; with 1 component, it points to the **mean**. [MG p. 156-157]
- Fewer components give an **entirely different set**, not a subset. Components have **no order**. NMF uses **random initialization**, so results can depend on the seed. [MG p. 157]
- Reconstruction is slightly worse than PCA (PCA finds the optimal directions for reconstruction); NMF is used mainly to **find interesting patterns**. [MG p. 158]
- **Signal example:** three sources observed only as mixtures by 100 devices. NMF recovers the sources well; **PCA fails**, using its first component for most of the variation. [MG p. 161-163]

| | PCA | NMF |
|---|---|---|
| constraint | components orthogonal, maximum variance | components and coefficients ≥ 0 |
| data | any | non-negative only |
| component order | ordered by importance | no order |
| fewer components | a subset of the same components | a different set |
| reconstruction | optimal | slightly worse |
| interpretability | low (sign cancellation) | higher (additive parts) |
| determinism | deterministic | random initialization |

### 11.3 Manifold learning with t-SNE

PCA is only **a rotation plus dropping directions**, which limits it for visualization. **Manifold learning** algorithms allow **more complex mappings** and often give better visualizations; **t-SNE** is a useful one. [MG p. 163]

- **Idea:** find a 2-D representation that **preserves distances** as well as possible. Start with a random 2-D layout; move points that are **close in the original space closer**, and far points farther. It **emphasizes nearby points**: it preserves **which points are neighbours**. [MG p. 164]
- Aimed at **visualization**; rarely gives more than 2 features. [MG p. 164]
- t-SNE computes a representation of the **training data only**; it **cannot transform new data** (no `transform`, only `fit_transform`). So it is for **exploratory analysis**, rarely when the final goal is supervised learning. [MG p. 164, 166]
- **Digits example** (8 × 8 images): PCA separates only 0, 6 and 4 partly; **t-SNE separates nearly all classes**, without using the labels. [MG p. 164-168]
- Parameters: **perplexity** and **early_exaggeration**; the defaults usually work, and their effects are minor. [MG p. 168]

---

## 12. Clustering

> **Key idea:** group points so that points in one group are similar and points in different groups are not. k-means uses centres, agglomerative merges step by step, DBSCAN follows dense regions.

**Clustering** partitions the data into **clusters**: points in a cluster are **very similar**, points in different clusters are **different**. Like classification it assigns a number to each point; unlike classification there is **no ground truth**, so the labels have **no a priori meaning**. [MG p. 168, 171]

### 12.1 k-means

k-means finds **cluster centres** that represent regions of the data. [MG p. 168-169; Tan Sec. 8.2.1, p. 497-500]

```
1. Initialize: pick k data points at random as cluster centres
2. Assign each point to the CLOSEST centre
3. Recompute each centre as the MEAN of its assigned points
4. Repeat 2-3 until the assignment no longer changes
   (often relaxed to "until only 1% of points change clusters")

SSE = Σ_{clusters i} Σ_{x ∈ Ci} dist(ci, x)²            (what k-means minimizes)
ci  = (1/mi) Σ_{x ∈ Ci} x                               (mean of the mi points in Ci)
```

| Symbol | Meaning |
|---|---|
| k | number of clusters (set by the user) |
| Ci | cluster i; mi = number of its points |
| ci | centroid (centre) of cluster i |
| SSE | sum of squared errors: total squared distance from points to their centroids |

![Fig 12.1 - k-means steps](img/aml_fig3_23.png)
*Fig. 12.1 - Input data and three iterations of k-means. Source: MG Fig. 3-23, p. 169.*

**How to read it:** panel 1 is the raw data. Panel 2 picks three random points as centres (triangles). Each "Assign points" panel colours every point by its nearest centre; each "Recompute centers" panel moves the centres to the mean of their points. After three iterations the assignment stops changing.

- The **mean** is the centroid that minimizes SSE. Example: the centroid of (1, 1), (2, 3), (6, 2) = ((1+2+6)/3, (1+3+2)/3) = **(3, 2)**. With Manhattan (L1) distance the best centroid is the **median**. [Tan p. 500-501]
- k-means reaches only a **local minimum** of SSE. Different starting centres give different SSE; keep the run with the **lowest SSE** (scikit-learn runs **10 initializations**). Better starts: centres from a hierarchical clustering of a sample, or each new centre as the point **farthest** from those already chosen. [Tan p. 501-503; MG p. 181]
- New points are assigned to the closest centre (`predict`); the model does not change. The cluster number is arbitrary and can change between runs. [MG p. 169-171]

```
PROBLEM 12.1   (k-means SSE and single link)                    [Tan Exercise 8.17, p. 563]
Points {6, 12, 18, 24, 30, 42, 48}; two clusters.

(a)(i)  initial centres {18, 45} (boundary 31.5)
        C1 = {6, 12, 18, 24, 30}, mean 18:  SSE = 144 + 36 + 0 + 36 + 144 = 360
        C2 = {42, 48}, mean 45:              SSE = 9 + 9 = 18
        total SSE = 378
(a)(ii) initial centres {15, 40} (boundary 27.5)
        C1 = {6, 12, 18, 24}, mean 15:       SSE = 81 + 9 + 9 + 81 = 180
        C2 = {30, 42, 48}, mean 40:          SSE = 100 + 4 + 64 = 168
        total SSE = 348
(b)     both are stable: the new means equal the starting centres
(c)     single link: gaps 6, 6, 6, 6, 12, 6 → the last split is at the largest
        gap → {6, 12, 18, 24, 30} and {42, 48}
(d)     the natural split is at the wide gap (single link). k-means with the
        lowest SSE (348) cuts INSIDE the evenly spaced run.
(e)     the single-link result matches contiguity-based (well-separated) clusters
(f)     k-means minimizes SSE, so it prefers compact, similar-size, globular
        clusters: a long cluster has a high SSE, so k-means splits it.
```

**Failure cases** [MG p. 173-176]:
- Each cluster is defined only by its centre, so clusters are **convex**: only **simple shapes**.
- It assumes all clusters have the **same "diameter"**: the boundary is always **midway between centres**. Clusters of **different density** are split wrongly.
- It assumes **all directions are equally important**: it fails on **stretched (non-spherical)** clusters.
- It fails on **complex shapes** such as two_moons.

![Fig 12.2 - k-means on stretched clusters](img/aml_fig3_28.png)
*Fig. 12.2 - k-means fails to find non-spherical clusters. Source: MG Fig. 3-28, p. 175.*

**How to read it:** the three groups are long diagonal bands, but k-means draws its boundaries midway between round centres, so each found cluster takes pieces of two bands.

![Fig 12.3 - k-means on two_moons](img/aml_fig3_29.png)
*Fig. 12.3 - k-means fails on the two_moons data. Source: MG Fig. 3-29, p. 176.*

**How to read it:** the true groups are two interlocking half-moons. k-means cuts the plane with one straight boundary, so each cluster holds part of both moons.

**Vector quantization** [MG p. 176-181]: k-means can be seen as a **decomposition** where each point is represented by **one component: its cluster centre** (PCA and NMF use sums of components). k-means can use **more clusters than input dimensions**: 10 clusters on 2-D two_moons give a 10-feature representation in which a **linear model can separate** the moons. Distances to all centres (`transform`) give an even richer representation.

| | k-means [MG p. 181] |
|---|---|
| strengths | easy to understand and implement; **fast**; scales to large data (`MiniBatchKMeans` for very large data) |
| weaknesses | depends on **random initialization**; restrictive assumptions about **cluster shape**; you must **specify k** |

### 12.2 Agglomerative clustering

Start with **each point as its own cluster**. **Merge the two most similar clusters** repeatedly until a stopping criterion; in scikit-learn the criterion is the **number of clusters**. [MG p. 182; Tan Sec. 8.3, p. 515-524]

```
Algorithm:  compute the proximity matrix
            repeat: merge the two closest clusters; update the matrix
            until one cluster remains (or k clusters remain)

Single link (MIN):     d(Ci, Cj) = min d(x, y),   x ∈ Ci, y ∈ Cj
Complete link (MAX):   d(Ci, Cj) = max d(x, y)
Group average:         d(Ci, Cj) = Σ d(x, y) / (mi · mj)
Ward:                  increase in SSE caused by merging Ci and Cj
Centroid method:       distance between the two centroids
```

| Linkage | Behaviour |
|---|---|
| **ward** (scikit-learn default) | merges the pair that **increases within-cluster variance least**; clusters of fairly **equal size**; same objective as k-means (SSE) |
| **average** | smallest average distance between all pairs of points; between single and complete |
| **complete** | smallest maximum distance; **less sensitive to noise**; can break large clusters; favours **globular** shapes |
| **single** | smallest minimum distance; handles **non-elliptical** shapes; **sensitive to noise and outliers** |
| centroid | can produce **inversions** (a later merge at a smaller distance) |

[MG p. 182; Tan p. 518-524] Use average or complete when cluster sizes are **very unequal**. [MG p. 182]

- **Cost:** space **O(m²)** for the proximity matrix; time **O(m³)** with linear search, **O(m² log m)** with sorted lists or heaps. Merges are **final**: a wrong early merge cannot be undone. [Tan p. 518, 524-526]
- **Lance-Williams formula:** after A and B merge into R, p(R, Q) = αA·p(A, Q) + αB·p(B, Q) + β·p(A, B) + γ·|p(A, Q) − p(B, Q)|. Single link: αA = αB = ½, β = 0, γ = −½ (gives the minimum); complete link: γ = +½ (gives the maximum). The matrix is updated without the original points. [Tan Sec. 8.3.3, p. 524]
- Agglomerative clustering **cannot predict for new points** (no `predict`; use `fit_predict`). [MG p. 183]

**Dendrograms** [MG p. 184-187]: every intermediate step is a clustering with a different number of clusters, so the result is a **hierarchy**. A **dendrogram** shows it for data of any dimension. scikit-learn cannot draw dendrograms; **SciPy** can (`ward`, `dendrogram`).

![Fig 12.4 - Dendrogram](img/aml_fig3_36.png)
*Fig. 12.4 - Dendrogram of an agglomerative clustering, with cuts for two and three clusters. Source: MG Fig. 3-36, p. 186.*

**How to read it:** the data points are the **leaves** at the bottom; each merge adds a **parent node** above its two children. The **y-axis** shows **how far apart** the merged clusters were. **Long vertical branches** mean that far-apart clusters were merged; a horizontal cut across the longest branches suggests a natural number of clusters. Here the longest branches are crossed by the "three clusters" line, so going from three to two clusters merges far-apart points. (Agglomerative clustering still fails on two_moons.)

```
PROBLEM 12.2   (single, complete, group average and Ward)       [Tan Tables 8.3-8.4, p. 519-523]
Distance matrix of six points:
      p1    p2    p3    p4    p5    p6
p1    0     0.24  0.22  0.37  0.34  0.23
p2    0.24  0     0.15  0.20  0.14  0.25
p3    0.22  0.15  0     0.15  0.28  0.11
p4    0.37  0.20  0.15  0     0.29  0.22
p5    0.34  0.14  0.28  0.29  0     0.39
p6    0.23  0.25  0.11  0.22  0.39  0

All methods start the same: p3-p6 = 0.11 → {3,6};  p2-p5 = 0.14 → {2,5}

→ Single link (MIN)                                             [Tan Example 8.4]
   d({3,6}, {2,5}) = min(0.15, 0.25, 0.28, 0.39) = 0.15
   d({3,6}, {4})   = min(0.15, 0.22) = 0.15  (a tie)
   merges: {3,6} 0.11 → {2,5} 0.14 → {3,6} with {2,5} and {4} at 0.15 → {1} at 0.22
   dendrogram leaf order: 3 6 2 5 4 1
→ Complete link (MAX)                                           [Tan Example 8.5]
   d({3,6}, {4}) = max(0.15, 0.22) = 0.22;  d({3,6}, {2,5}) = 0.39;  d({3,6}, {1}) = 0.23
   smallest 0.22 → {3,6,4};  then d({2,5}, {1}) = max(0.24, 0.34) = 0.34 → {2,5,1}
   last merge at 0.39;  leaf order: 3 6 4 1 2 5
→ Group average                                                 [Tan Example 8.6]
   d({3,6}, {4}) = (0.15 + 0.22)/2 = 0.185 → {3,6,4}
   d({3,6,4}, {1})   = (0.22 + 0.37 + 0.23)/(3 × 1) = 0.28  (Tan's value; the rounded
                       table entries give 0.273; the order of merges is the same)
   d({2,5}, {1})     = (0.2357 + 0.3421)/(2 × 1) = 0.2889
   d({3,6,4}, {2,5}) = (0.15 + 0.28 + 0.25 + 0.39 + 0.20 + 0.29)/(3 × 2) = 0.26 → merge
   {1} joins last;  leaf order: 3 6 4 2 5 1
→ Ward                                                          [Tan Example 8.7]
   order {3,6}, {2,5}, {3,6,4}, then {1} with {3,6,4}, then {2,5} joins
```

```
PROBLEM 12.3   (single and complete link on SIMILARITIES)       [Tan Exercise 8.16, p. 563]
Higher = closer, so merge the LARGEST value. Single link uses the MAXIMUM
similarity between members; complete link uses the MINIMUM.
      p1    p2    p3    p4    p5
p1    1.00  0.10  0.41  0.55  0.35
p2    0.10  1.00  0.64  0.47  0.98
p3    0.41  0.64  1.00  0.44  0.85
p4    0.55  0.47  0.44  1.00  0.76
p5    0.35  0.98  0.85  0.76  1.00

→ Single link
   1. p2-p5 = 0.98 → {2,5}
   2. sim({2,5}, 3) = max(0.64, 0.85) = 0.85;  ({2,5}, 4) = 0.76;  ({2,5}, 1) = 0.35;
      (1, 4) = 0.55 → {2,5,3} at 0.85
   3. sim({2,5,3}, 4) = max(0.47, 0.76, 0.44) = 0.76;  (…, 1) = 0.41;  (1, 4) = 0.55
      → {2,5,3,4} at 0.76
   4. p1 joins at max(0.10, 0.35, 0.41, 0.55) = 0.55
→ Complete link
   1. {2,5} at 0.98
   2. sim({2,5}, 3) = min(0.64, 0.85) = 0.64;  ({2,5}, 4) = 0.47;  ({2,5}, 1) = 0.10;
      (1, 4) = 0.55;  (1, 3) = 0.41;  (3, 4) = 0.44 → {2,5,3} at 0.64
   3. sim({2,5,3}, 4) = min(0.47, 0.76, 0.44) = 0.44;  ({2,5,3}, 1) = 0.10;
      (1, 4) = 0.55 → {1,4} at 0.55
   4. {2,5,3} and {1,4} merge at 0.10 (minimum of all cross values)
Draw the dendrograms with similarity on the vertical axis, DECREASING upward.
```

### 12.3 DBSCAN

**DBSCAN** = density-based spatial clustering of applications with noise. **Benefits:** no need to set the **number of clusters**; finds clusters of **complex shapes**; finds points that belong to **no cluster** (noise). It is slower than k-means and agglomerative clustering but still scales to large data. [MG p. 187]

Idea: clusters are **dense regions** separated by relatively empty regions. **Density at a point** = number of points within radius **eps**, including the point itself. Two parameters: **min_samples** (Tan: MinPts) and **eps** (Tan: Eps). [MG p. 187; Tan Sec. 8.4, p. 526-528]

| Point type | Rule |
|---|---|
| **Core** | its eps-neighbourhood holds **at least min_samples** points |
| **Border (boundary)** | not core, but **within eps of a core point** |
| **Noise** | neither core nor border; label **−1** in scikit-learn |

![Fig 12.5 - Core, border and noise points](img/aml_tan_fig8_21.png)
*Fig. 12.5 - Core, border and noise points, MinPts = 7. Source: Tan Fig. 8.21, p. 528.*

**How to read it:** each circle has radius Eps around one point. Point A has at least 7 points in its circle, so A is a **core point**. Point B has fewer than 7 points in its own circle but lies inside A's circle, so B is a **border point**. Point C has few points in its circle and lies within Eps of no core point, so C is **noise**.

```
DBSCAN (MG description)                                         [MG p. 187]
1. pick an arbitrary unvisited point; find all points within eps
2. fewer than min_samples → label it noise (it may still become a border point later)
3. otherwise it is a CORE sample → give it a new cluster label;
   visit all its neighbours within eps and give unlabelled ones the same label;
   if a neighbour is also core, visit its neighbours in turn
4. the cluster grows until no more core samples lie within eps;
   pick another unvisited point and repeat

DBSCAN (Tan Alg. 8.4)                                           [Tan p. 528]
1. label all points core, border or noise
2. remove the noise points
3. put an edge between core points within Eps of each other
4. each connected group of core points = one cluster
5. assign each border point to the cluster of one of its core points
```

Core and noise labels are the same on every run; a **border point** near two clusters can depend on the **visiting order**, but such points are few. [MG p. 188]

**Parameters** [MG p. 189-190; Tan p. 529-530]:
- **eps** is more important: it decides what "close" means. **Very small eps** → no core samples, **all noise**. **Very large eps** → **one cluster**. eps sets the number of clusters implicitly.
- **min_samples** sets the **minimum cluster size**: groups smaller than min_samples become noise. Increasing min_samples gives more noise.
- **Scaling** (StandardScaler, MinMaxScaler) makes eps easier to choose.
- **Choosing Eps (Tan):** compute each point's distance to its **k-th nearest neighbour** (k-dist), sort, and plot. Take Eps at the **sharp rise** (knee) and MinPts = k. **k = 4** is a reasonable default for 2-D data. Tan's example: 3000 points, MinPts = 4, Eps = 10.

![Fig 12.6 - DBSCAN with different parameters](img/aml_fig3_37.png)
*Fig. 12.6 - Clusters found by DBSCAN for different min_samples and eps. Source: MG Fig. 3-37, p. 189.*

**How to read it:** rows change min_samples, columns change eps. Coloured points are in clusters; large coloured points are core samples, small ones are border samples, and white points are noise. Small eps (left) leaves most points as noise; larger eps merges points into fewer, larger clusters.

```
PROBLEM 12.4   (eps on two_moons)                               [MG p. 189-190]
→ eps = 0.5 (default)   2 clusters: the two half-moons (correct)
→ eps = 0.2             8 clusters (too fine)
→ eps = 0.7             1 cluster (too coarse)
```

- **Complexity:** time O(m × time to find the eps-neighbours): **O(m²)** worst case, **O(m log m)** with kd-trees in low dimensions. Space **O(m)**. [Tan p. 528-529]
- **Strengths / weakness:** resistant to noise; finds clusters of **any shape and size**. It has trouble when cluster **densities vary widely**. [Tan p. 529-530]

> **Trap:** the label −1 can cause errors when it is used as an array index. [MG p. 190]

### 12.4 Comparing and evaluating clustering

**With ground truth** [MG p. 191-193]: use the **adjusted rand index (ARI)** or **normalized mutual information (NMI)**: scores from 0 (random) to 1 (perfect agreement). On two_moons, DBSCAN gets ARI = 1.

> **Trap: never use accuracy for clustering.** Cluster labels are arbitrary: [0,0,1,1,0] and [1,1,0,0,1] are the same clustering, but their accuracy is 0.00, while their ARI is **1.00**. [MG p. 192]

**Without ground truth** [MG p. 193-195]: ground truth is usually missing (with it we would build a classifier), so ARI and NMI help mostly when **developing algorithms**. The **silhouette coefficient** needs no ground truth: it measures **compactness**; higher is better; the maximum is 1. But compactness does not allow complex shapes: on two_moons, **k-means gets a higher silhouette than DBSCAN**, though DBSCAN's result is the one we want. **Robustness-based** metrics (re-run with noise or other parameters and compare) are better, but are not in scikit-learn. Even a robust clustering may not match the concept we care about: **manual analysis** is the only way to know.

```
Cohesion, separation and silhouette                             [Tan Sec. 8.5.2, p. 536-542]
Cohesion of cluster Ci:     Σ_{x ∈ Ci} proximity(x, ci)        (= cluster SSE with squared distance)
Separation of two clusters: proximity(ci, cj)
Between-group sum:          SSB = Σ_i mi · dist(ci, c)²        (c = overall mean)
Identity:                   TSS = SSE + SSB                    (TSS = Σ dist(x, c)², a constant)
→ minimizing SSE (cohesion) = maximizing SSB (separation)

Silhouette of point i
ai = average distance from i to the other points of its own cluster
bi = minimum, over the other clusters, of the average distance from i to that cluster
si = (bi − ai) / max(ai, bi)          range −1 to 1
```

| si | Meaning |
|---|---|
| near 1 | good: i is much closer to its own cluster |
| near 0 | i lies on the border between two clusters |
| negative | bad: i is closer to another cluster than to its own |

The silhouette of a cluster is the average over its points; the silhouette of a clustering is the average over all points. [Tan p. 541-542]

```
PROBLEM 12.5   (comparing algorithms on faces, eigenface features)   [MG p. 195-207]
→ DBSCAN
   defaults → all noise
   eps = 15, min_samples = 3 → one cluster of 2,036 + 27 noise images (hats,
   drinking, hands, odd crops): finding "the odd one out" = OUTLIER DETECTION
   eps = 7 → many small clusters of very distinct faces (same person, same pose)
   never more than one large cluster: faces are all about equally similar
→ k-means (10 clusters)
   sizes 64 to 386 (fairly even); centres are smooth average faces;
   clusters reflect orientation, expression (smiling) and shirt collars;
   no noise concept: atypical points are assigned somewhat arbitrarily
→ Agglomerative (10 clusters, ward)
   sizes 26 to 623; ARI with k-means = 0.13 (little in common);
   the dendrogram shows no natural cut-off; with 40 clusters some clusters are
   semantic ("smiling woman", "collared shirt", "high forehead")
```

### 12.5 Summary of clustering methods

| | k-means | Agglomerative | DBSCAN |
|---|---|---|---|
| number of clusters | must set | must set (or read the dendrogram) | found from the data (via eps) |
| cluster shape | convex, similar size | depends on linkage; fails on complex shapes | **any shape** |
| noise points | no | no | **yes (−1)** |
| predict new points | yes | no | no |
| special strength | centres describe clusters; vector quantization | **hierarchy**, dendrogram | noise detection; finds the number of clusters |
| cluster sizes | even | fairly even | can be very different |
| granularity control | n_clusters | n_clusters | eps |

[MG p. 207]

```
SCENARIO 12.1   (choose the clustering method)                  [MG p. 168-207; Tan Ch 8]
(a) GPS points of delivery stops: dense areas of odd shape, plus scattered
    one-off stops that should not join any group.
(b) Split 10,000 customers into 5 groups of similar size for marketing.
(c) Biologists want a hierarchy of species groups, not one fixed split.
(d) Features are age (years) and income (rupees).

(a) arbitrary shapes + noise, number of groups unknown → DBSCAN (eps, min_samples)
(b) k known, compact similar-size groups → k-MEANS
(c) a hierarchy → AGGLOMERATIVE clustering; read the DENDROGRAM
(d) income would dominate every distance → SCALE first (StandardScaler) before
    k-means, DBSCAN or agglomerative clustering
```

---

# CIE Practice Paper

**Max marks 50 · Answer all questions.** Full answers are in the sections named.

| Q | Question | Marks | See |
|---|---|---|---|
| 1a | Explain overfitting and underfitting with the boat-buyer example and the model-complexity curve. | 5 | Sec. 2.2 |
| 1b | Classify x = 5.0 with k-NN (k = 1, 3, 5, 9) by majority and by distance-weighted vote on the Tan Exercise 5.13 data. | 5 | Sec. 3.3 |
| 2a | Compare OLS, Ridge and Lasso. Explain the effect of alpha with the Boston Housing results. | 6 | Sec. 4.2-4.3 |
| 2b | Apply naive Bayes to Tan Exercise 5.7, with and without the m-estimate (p = 1/2, m = 4). | 4 | Sec. 5.4 |
| 3a | Define entropy, Gini and classification error. For Tan Exercise 4.3 find the information gain of a1 and a2. | 6 | Sec. 6.2 |
| 3b | How does a random forest make its trees different? Explain max_features and soft voting. | 4 | Sec. 7.3 |
| 4a | Explain PCA step by step with a figure, and its use for eigenfaces. | 6 | Sec. 11.1 |
| 4b | Compare PCA and NMF. | 4 | Sec. 11.2 |
| 5a | Explain the k-means algorithm and its failure cases. Find the SSE for points {6, 12, 18, 24, 30, 42, 48} with initial centres {18, 45} and {15, 40}. | 6 | Sec. 12.1 |
| 5b | Explain DBSCAN: core, border and noise points, and the effect of eps and min_samples. | 4 | Sec. 12.3 |

```
Answer key (short)
1b   majority + − + −;   weighted + + + +
2b   without m-estimate: +;   with m-estimate: −
3a   gain(a1) = 0.2294;   gain(a2) = 0.0072
5a   SSE 378 and 348
```

---

# Revision Appendix

## A. Formula sheet

```
DISTANCE AND SCALING
  Euclidean √Σ(xk − yk)²     Manhattan Σ|xk − yk|     Supremum max|xk − yk|
  Minkowski (Σ|xk − yk|^r)^(1/r)
  z-score (x − x̄)/s          min-max (x − min)/(max − min)

k-NN
  majority argmax Σ I(v = yi);   weighted wi = 1/d²

LINEAR MODELS
  ŷ = Σ w[i]·x[i] + b;   classification: ŷ > 0 → +1
  w1 = σxy/σxx,  w0 = ȳ − w1·x̄;   SST = SSE + SSM;   R² = SSM/SST
  Ridge = L2 (alpha↑ simpler);  Lasso = L1 (zeros);  C↑ = less regularization

NAIVE BAYES
  P(Y|X) = P(X|Y)·P(Y)/P(X);   pick y maximizing P(y)·Π P(xi|y)
  Gaussian P(x|y) = exp(−(x − µ)²/(2σ²)) / (√(2π)·σ)
  m-estimate (nc + m·p)/(n + m)

TREES
  Entropy −Σ p·log2 p     Gini 1 − Σ p²     Error 1 − max p
  Gain Δ = I(parent) − Σ (Nj/N)·I(child j)
  Gain ratio = Δinfo / (−Σ P(vi)·log2 P(vi))

ENSEMBLES
  majority of 25 with ε = 0.35 → error 0.06
  bootstrap: 1 − (1 − 1/N)^N → 0.632
  AdaBoost α = ½ ln((1 − ε)/ε);  wrong: w·e^α, right: w·e^−α, normalize
  RF bound ρ̄(1 − s²)/s²;  max_features √n (classification), log2 n (regression)

PCA
  S = covariance;  eigenvalue λi = variance of component i;  kept = Σ_{i≤k} λi / Σ λi

CLUSTERING
  SSE = ΣΣ dist(ci, x)²;   ci = mean of cluster
  single = min,  complete = max,  average = Σd/(mi·mj),  Ward = SSE increase
  silhouette s = (b − a)/max(a, b);   TSS = SSE + SSB
```

## B. Key terms

| Term | One-line meaning |
|---|---|
| Supervised / unsupervised | with / without known outputs |
| Sample / feature | row / column of the data table |
| Generalization | accuracy on new, unseen data |
| Overfitting / underfitting | too complex / too simple for the data |
| Regularization | restricting a model (small coefficients) to avoid overfitting |
| L1 / L2 penalty | sum of absolute values / Euclidean length of w |
| One-vs.-rest | one binary model per class; highest score wins |
| Conditional independence | features independent once the class is known |
| m-estimate | smoothed probability (nc + m·p)/(n + m) |
| Impurity | how mixed a node is (entropy, Gini, error) |
| Information gain | entropy before minus weighted entropy after a split |
| Pre-pruning | stop growing a tree early |
| Bootstrap sample | N records drawn with replacement from N |
| Bagging / boosting | parallel equal-vote models / serial reweighted models |
| Soft voting | average class probabilities over the trees |
| Calibrated model | stated confidence matches actual accuracy |
| Whitening | rescale PCA components to equal variance |
| Principal component | direction of maximum remaining variance |
| NMF | non-negative additive parts |
| t-SNE | 2-D map that keeps neighbours together |
| Centroid | mean of a cluster |
| Linkage | rule for the distance between two clusters |
| Dendrogram | tree of merges with merge distances |
| Core / border / noise | dense point / near a dense point / neither |
| ARI, NMI | agreement with ground truth, 0 to 1 |
| Silhouette | (b − a)/max(a, b): compactness without ground truth |

## C. Figure index

| Fig. | File | Topic | Source |
|---|---|---|---|
| 2.1 | `img/aml_fig2_1.png` | model complexity trade-off | MG Fig. 2-1 |
| 3.1 | `img/aml_fig2_6.png` | k-NN boundaries, k = 1, 3, 9 | MG Fig. 2-6 |
| 4.1 | `img/aml_fig2_15.png` | LinearSVC vs LogisticRegression | MG Fig. 2-15 |
| 4.2 | `img/aml_fig2_16.png` | effect of C | MG Fig. 2-16 |
| 6.1 | `img/aml_fig2_22.png` | animal decision tree | MG Fig. 2-22 |
| 6.2 | `img/aml_fig2_25.png` | tree regions | MG Fig. 2-25 |
| 6.3 | `img/aml_tan_fig4_13.png` | impurity measures | Tan Fig. 4.13 |
| 6.4 | `img/aml_fig2_27.png` | depth-4 tree, Breast Cancer | MG Fig. 2-27 |
| 11.1 | `img/aml_fig3_3.png` | PCA steps | MG Fig. 3-3 |
| 12.1 | `img/aml_fig3_23.png` | k-means steps | MG Fig. 3-23 |
| 12.2 | `img/aml_fig3_28.png` | k-means on stretched clusters | MG Fig. 3-28 |
| 12.3 | `img/aml_fig3_29.png` | k-means on two_moons | MG Fig. 3-29 |
| 12.4 | `img/aml_fig3_36.png` | dendrogram | MG Fig. 3-36 |
| 12.5 | `img/aml_tan_fig8_21.png` | core, border, noise points | Tan Fig. 8.21 |
| 12.6 | `img/aml_fig3_37.png` | DBSCAN parameters | MG Fig. 3-37 |
