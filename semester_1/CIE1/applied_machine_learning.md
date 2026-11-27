# Applied Machine Learning - CIE 1 Study Book

**Scope:** Unit I (complete) and Unit II (complete).
**Course:** MCE315AB, 3 credits. Three tests of 50 marks (two regular, one improvement), reduced to 40. [Syllabus]
**Source:** [MG p. x] = Müller and Guido, *Introduction to Machine Learning with Python*, 1st ed., O'Reilly, 2016, printed page x. The copy is in `resources/applied_machine_learning/`. The syllabus follows MG Ch 1-3 topic by topic. All figures are from MG.
**Formulas and numericals:** Part III, from Tan et al., *Introduction to Data Mining* (prescribed ref. 4), cited [Tan Sec. x, p. N]. Each topic is explained step by step, for a reader with no statistics background.
**Not in syllabus:** kernelized SVMs and neural networks (MG p. 92-119).

| Syllabus topic | Chapter | MG |
|---|---|---|
| Introduction, problems ML can solve | 1 | p. 1-4, 17-23 |
| Classification and regression, generalization, overfitting, underfitting | 2 | p. 25-29 |
| k-NN, linear models, naive Bayes | 3 | p. 35-70 |
| Decision trees, ensembles | 4 | p. 70-92 |
| Uncertainty estimates | 5 | p. 119-128 |
| Unsupervised learning: types, challenges, preprocessing and scaling | 6 | p. 131-140 |
| PCA, NMF, t-SNE | 7 | p. 140-168 |
| k-means, agglomerative, DBSCAN, evaluation | 8 | p. 168-208 |
| Formulas and worked problems (distance, k-NN, naive Bayes, tree splits, ensembles, regression, PCA, clustering) | 9-19 | Tan Ch 2, 4, 5, 8, App. B, D |

---

# Part I - Unit I: Supervised Learning

## 1. Introduction to Machine Learning

### 1.1 What ML is and why we use it

**Machine learning** is about **extracting knowledge from data**. It sits at the meeting point of statistics, AI and computer science. Other names are **predictive analytics** and **statistical learning**. Examples: recommendations on shopping and video sites, face recognition in photos, and science (finding planets, analyzing DNA, personalized cancer treatment). [MG p. 1]

Early "intelligent" systems used **hand-coded if/else rules**. Example: a spam filter with a blacklist of words. Hand-coded rules have **two disadvantages**: [MG p. 2]
1. The logic is **specific to one domain and task**. A small change in the task can need a rewrite of the whole system.
2. Designing rules needs a **deep understanding of how a human expert decides**.

**Face detection** shows where rules fail. A computer "sees" pixels very differently from how a human sees a face, so no human can write good rules for it. Face detection was unsolved until **2001**. With ML, we show the algorithm many face images, and it finds the characteristics itself. [MG p. 2]

### 1.2 Problems ML can solve

**Supervised learning** automates decisions by **generalizing from known examples**. The user gives the algorithm **pairs of inputs and desired outputs**. The algorithm learns to produce the output for an input it has **never seen**, with no help from a human. It is "supervised" because a **teacher** gives the desired output for each example. Building the dataset is often laborious and manual, but supervised algorithms are well understood and their performance is easy to measure. [MG p. 2]

| Supervised task | Input | Output | Data collection |
|---|---|---|---|
| Zip code from handwriting | Scan of handwriting | Digits | Laborious but easy and cheap |
| Benign or malignant tumour | Medical image | Benign or not | Expensive machines, rare expert knowledge, ethics and privacy issues |
| Credit card fraud | Transaction record | Fraud or not | Simple: customers report fraud |

[MG p. 3]

**Unsupervised learning** gets **only the input data**; no output is known. Its results are usually **harder to understand and evaluate**. Examples: [MG p. 3-4]
- **Topics in blog posts:** we do not know the topics or how many exist.
- **Customer segmentation:** groups such as "parents", "bookworms", "gamers" are not known in advance.
- **Abnormal website access:** to find abuse or bugs, when we have no recorded examples of abnormal behavior.

### 1.3 Samples and features

Think of the data as a **table**. Each **row** is a **sample** (data point), for example one email or one customer. Each **column** is a **feature**, a property that describes the sample, for example age or transaction amount. Building a good representation is **feature extraction** or **feature engineering**. No algorithm can predict from information that is not in the data: from a patient's last name only, no algorithm can predict their gender. [MG p. 4]

The most important part of the ML process is to **understand your data and how it relates to the task**. Picking a random algorithm and "throwing data at it" does not work. [MG p. 4]

### 1.4 Training and test data

We **cannot evaluate a model on the data used to build it**, because the model can simply **remember** the training set and always be right there. Remembering does not show whether it **generalizes**. So we split the labelled data: the **training set** builds the model, and the **test set** (hold-out set) measures how well it works. scikit-learn's `train_test_split` puts **75%** in the training set and **25%** in the test set by default, after a shuffle. [MG p. 17]

**Accuracy** = fraction of test samples predicted correctly. In the Iris example, a k-NN model gets a test accuracy of 0.97: it is right for 97% of the irises in the test set. In classification, the possible outputs are **classes**, and the output for one sample is its **label**. [MG p. 22-23]

## 2. Supervised Learning: Core Concepts

### 2.1 Classification and regression

**Classification** predicts a **class label** from a **predefined list**. **Binary classification** has exactly two classes (a yes/no question: "Is this email spam?"). **Multiclass classification** has more than two (iris species, language of a website). In binary classification, the **positive class** is the object of study, not the "good" class: for spam detection, "positive" can mean spam. [MG p. 25-26]

**Regression** predicts a **continuous number** (floating-point). Examples: annual income from education, age and location; corn yield from past yields, weather and staff. [MG p. 26]

**Test to tell them apart:** is there **continuity** in the output? Income $40,000 and $40,001 are practically the same, so income is regression. A website is in English or in French; there is no language "between" them, so language is classification. [MG p. 26]

### 2.2 Generalization, overfitting and underfitting

A model **generalizes** if it predicts accurately on **new, unseen data** that has the same characteristics as the training data. [MG p. 26]

**Boat example.** A novice predicts boat buyers from 12 customer records (Table 2-1). Rule: "If the customer is older than 45, and has less than 3 children or is not divorced, then they want to buy a boat." It is **100% accurate on the 12 records**. But it is complex and supported by very little data: the "or is not divorced" part depends on **one** customer. Many rules fit 12 rows perfectly (for example, "people aged 66, 52, 53 or 58 buy"), but we want rules for **new** customers. [MG p. 27-28]

- The **only measure** of performance on new data is the **test set**. Intuitively (and provably), **simpler models generalize better**. [MG p. 28]
- **Overfitting:** the model fits the **particularities of the training set** too closely. It works well on training data but does not generalize. [MG p. 28]
- **Underfitting:** the model is **too simple** ("everybody who owns a house buys a boat"). It cannot capture the variability in the data and does badly **even on the training set**. [MG p. 28]

As complexity rises, training accuracy rises. Test accuracy first rises, then falls once the model focuses on individual points. The **sweet spot** between them gives the best generalization. [MG p. 28-29]

![MG Figure 2-1](img/aml_fig2_1.png)

### 2.3 Model complexity and dataset size

Model complexity is tied to the **variety of inputs** in the training data. The more varied the data, the more complex a model we can use **without overfitting**. More data usually gives more variety, but **duplicating** points or collecting very similar points does not help. If 10,000 more customers followed the boat rule, we would trust it much more than when it came from 12 rows. "Never underestimate the power of more data." [MG p. 29]

## 3. k-NN, Linear Models and Naive Bayes

### 3.1 k-Nearest Neighbors

**Model building** = **store the training set**. **Prediction**: find the **closest training points** (the "nearest neighbors") to the new point. [MG p. 35]

- **k-NN classification:** with k = 1, predict the label of the single nearest neighbor. With k > 1, use **voting**: predict the **majority class** among the k neighbors. This works for any number of classes. [MG p. 35-36]
- **k-NN regression:** with k = 1, predict the target of the nearest neighbor. With k > 1, predict the **mean** of the k neighbors' targets. [MG p. 40-41]

**Complexity.** A **small k** gives a jagged decision boundary that follows the training data: **high complexity**. A **large k** gives a **smoother** boundary: **low complexity**. If k = number of training points, every prediction is the most frequent class in the training set. On the Breast Cancer data, k = 1 gives perfect training accuracy but lower test accuracy (overfitting); k = 10 is too simple; the best is near k = 6. [MG p. 38-39]

![MG Figure 2-6](img/aml_fig2_6.png)
*MG Figure 2-6 [MG p. 38]: decision boundaries for k = 1, 3, 9. The boundary gets smoother as k grows.*

For regressors, `score` returns **R²** (coefficient of determination). R² = 1 is a perfect prediction; R² = 0 is a constant model that always predicts the mean of the training targets. [MG p. 43]

**Strengths, weaknesses, parameters.** [MG p. 44]

| | k-NN |
|---|---|
| Parameters | Number of neighbors (3 or 5 often works; tune it); distance measure (Euclidean by default) |
| Strengths | Very easy to understand; reasonable performance without much tuning; good **baseline**; fast to build |
| Weaknesses | **Slow prediction** on large training sets; poor with many features (hundreds or more); very bad on **sparse** data (most features 0) |
| Note | **Preprocess (scale)** the data first |

### 3.2 Linear models for regression

A linear model predicts with a **linear function of the features**: [MG p. 45]

```
ŷ = w[0]·x[0] + w[1]·x[1] + ... + w[p]·x[p] + b
```

**w** (weights, coefficients) and **b** (intercept, offset) are **learned**. With one feature, the prediction is a **line**; with two, a **plane**; with more, a **hyperplane**. The assumption that y is a linear combination of features looks strong in one dimension, but with **many features** linear models are very powerful. If there are **more features than training points**, any target can be fit perfectly on the training set. [MG p. 45-47]

Linear regression models differ in **how they learn w and b** and **how they control complexity**. [MG p. 47]

**Linear regression (ordinary least squares, OLS)** finds w and b that **minimize the mean squared error** on the training set. It has **no parameters**, which is a benefit, but it also has **no way to control complexity**. In scikit-learn, learned values end with an underscore: `coef_` (w) and `intercept_` (b). [MG p. 47-48]
- Wave data (1 feature): train R² 0.67, test 0.66. Scores are close → **underfitting**. [MG p. 48]
- Extended Boston Housing (506 samples, 104 features): train 0.95, test 0.61. Big gap → **overfitting**. [MG p. 48-49]

**Ridge regression** uses the same prediction formula, but also wants the **coefficients as small as possible** (close to zero). Each feature then has as little effect as possible while the model still predicts well. This is **regularization**: explicitly restricting a model to avoid overfitting. Ridge uses **L2 regularization** (it penalizes the L2 norm, the Euclidean length of w). [MG p. 49]
- Boston: Ridge train 0.89, test 0.75. Training score falls, **test score rises**. [MG p. 49]
- Parameter **alpha** (default 1.0): **higher alpha** → coefficients nearer zero → simpler model → lower training score, maybe better generalization. alpha = 10: train 0.79, test 0.64. alpha = 0.1: train 0.93, test 0.77. Very small alpha → like LinearRegression. [MG p. 50]
- **Learning curves** (score against dataset size): with little data, Ridge beats linear regression on the test set; below 400 points, linear regression learns nothing. With enough data, **regularization matters less**, and the two converge. Training score of linear regression **falls** as data grows, because more data makes it harder to memorize. [MG p. 52-53]

**Lasso** uses **L1 regularization** (sum of the **absolute values** of the coefficients). Some coefficients become **exactly zero**, so some features are ignored. This is **automatic feature selection**, and it makes the model easier to interpret. [MG p. 53]
- alpha = 1: train 0.29, test 0.21, uses **4 of 105** features → underfitting. [MG p. 53]
- alpha = 0.01: train 0.90, test 0.77, uses **33** features. [MG p. 54]
- alpha = 0.0001: train 0.95, test 0.64, uses **94** features → overfitting. [MG p. 54]
- Lowering alpha needs a higher `max_iter`. [MG p. 53]

**Which one:** Ridge is usually the **first choice**. Use Lasso when you have **many features and expect few to matter**, or when you want an **interpretable** model. **ElasticNet** combines L1 and L2 and works best in practice, at the cost of **two** parameters to tune. [MG p. 55]

### 3.3 Linear models for classification

Binary prediction: [MG p. 56]

```
ŷ = w[0]·x[0] + w[1]·x[1] + ... + w[p]·x[p] + b > 0
```

If the weighted sum is **greater than zero**, predict class +1; otherwise, -1. The **decision boundary** is a linear function of the input: a **line, plane or hyperplane** separates the two classes. [MG p. 56]

Algorithms differ in (1) the **loss function** (how they measure fit to the training data) and (2) **whether and how they regularize**. It is not possible to minimize the number of misclassifications directly, for mathematical reasons. [MG p. 56]

The two most common are **logistic regression** (`LogisticRegression`, a **classification** algorithm despite the name) and **linear support vector machines** (`LinearSVC`). Both use **L2 regularization** by default. [MG p. 56-57]

**Parameter C** sets the regularization strength. **Higher C = less regularization.** High C fits the training set as well as possible and stresses that **each individual point** is classified correctly. Low C makes the model adjust to the **majority** of points and pushes coefficients toward zero. [MG p. 57-58]

![MG Figure 2-15](img/aml_fig2_15.png)
*MG Figure 2-15 [MG p. 57]: LinearSVC and LogisticRegression both separate the classes with a straight line.*

![MG Figure 2-16](img/aml_fig2_16.png)
*MG Figure 2-16 [MG p. 58]: C = 0.01, 1, 100. Low C follows the majority (near-horizontal line); high C tilts the line to fit each point.*

Breast Cancer with logistic regression: [MG p. 59]

| C | Train | Test | Reading |
|---|---|---|---|
| 0.01 | 0.934 | 0.930 | Too regularized, underfit |
| 1 (default) | 0.953 | 0.958 | Scores close → likely underfitting |
| 100 | 0.972 | 0.965 | More complex, better |

**Caution about coefficients:** the coefficient of "mean perimeter" changes **sign** with C. So the coefficient does not reliably tell which class a feature points to. Interpret linear coefficients "with a grain of salt". **L1** penalty (`penalty="l1"`) uses only a few features and gives a more interpretable model. [MG p. 60-62]

### 3.4 Multiclass linear models: one-vs.-rest

Most linear classifiers are binary only (logistic regression is the exception). **One-vs.-rest** extends them: train **one binary model per class** to separate that class from all others. To predict, run **all** binary classifiers; the class whose classifier gives the **highest score** wins. So there is one w and one b **per class**. In the region where all classifiers say "rest", the point goes to the class of the **closest line**. [MG p. 63-65]

### 3.5 Strengths and weaknesses of linear models

[MG p. 67-68]
- **Main parameter:** alpha (regression) or C (LogisticRegression, LinearSVC). Large alpha or small C → simple model. Search on a **logarithmic scale**.
- **L1 or L2:** use **L1** if only a few features matter or for interpretability; otherwise default to **L2**.
- **Strengths:** very **fast** to train and predict; **scale** to very large datasets; work well with **sparse** data; easy to see how a prediction is made; good when **features outnumber samples**. For huge data, use `solver='sag'` or `SGDClassifier` / `SGDRegressor`.
- **Weaknesses:** coefficients can be hard to explain, especially with **correlated features**; in **low dimensions**, other models may generalize better.

### 3.6 Naive Bayes classifiers

Naive Bayes classifiers are similar to linear models but **even faster to train**. The cost is generalization **slightly worse** than LogisticRegression or LinearSVC. They are fast because they **look at each feature individually** and collect **simple per-class statistics** from each feature. [MG p. 68]

| Variant | Data | Statistic per class |
|---|---|---|
| **GaussianNB** | Any continuous data | Mean and standard deviation of each feature |
| **BernoulliNB** | Binary data | How often each feature is **not zero** |
| **MultinomialNB** | Count data (word counts) | Average value of each feature |

[MG p. 69] To predict, the classifier **compares the data point with the statistics of each class** and picks the **best-matching class**. For BernoulliNB and MultinomialNB, the prediction formula has the **same form as a linear model**. [MG p. 69]

**Parameters and use.** [MG p. 70]
- BernoulliNB and MultinomialNB have one parameter, **alpha**. The algorithm adds alpha **virtual data points** with positive values for all features. This **smooths** the statistics. **Large alpha → more smoothing → simpler model.** Performance is fairly robust to alpha.
- **GaussianNB:** mostly for very high-dimensional data. **BernoulliNB, MultinomialNB:** sparse count data such as **text**. MultinomialNB usually beats BernoulliNB on documents with many nonzero features.
- **Strengths:** very fast to train and predict; easy to understand; good on **high-dimensional sparse** data; robust to parameters; great **baseline**; used on very large datasets where even a linear model is too slow.

The formulas (Bayes' theorem with the "naive" assumption that features are **independent given the class**) and a full worked problem are in Sec. 11.

## 4. Decision Trees and Ensembles

### 4.1 Decision trees

A decision tree learns a **hierarchy of if/else questions** that leads to a decision, like the game "20 Questions". Example: separate bears, hawks, penguins and dolphins with "Has feathers?", "Can fly?", "Has fins?". [MG p. 70-71]

![MG Figure 2-22](img/aml_fig2_22.png)

Terms: each **node** is a question or a **leaf** (terminal node with the answer); the top node is the **root** (the whole dataset); **edges** connect answers to the next question. In ML, the questions are called **tests**. On continuous data, a test has the form "**Is feature i larger than value a?**" [MG p. 71]

**Building.** The algorithm **searches over all possible tests** and picks the one **most informative about the target**. It then repeats this in each resulting region. This **recursive** process gives a **binary tree**; each test splits the data **along one axis**, so the decision boundary is made of **axis-parallel** lines. Splitting continues until each leaf is **pure** (all its points have the same target). [MG p. 72-73]

**Prediction.** Traverse from the root, going left or right by each test, to a leaf. **Classification:** predict the **majority class** in the leaf. **Regression:** predict the **mean target** of the training points in the leaf. [MG p. 74]

### 4.2 Controlling complexity: pruning

Growing until all leaves are pure gives a **very complex, overfit** model: **100% training accuracy**, and the boundary bends around single outliers. Two strategies prevent this: [MG p. 74]
- **Pre-pruning:** stop building early. Limit **max_depth**, limit **max_leaf_nodes**, or require **min_samples** in a node to split it.
- **Post-pruning (pruning):** build the tree, then **remove or collapse** nodes that contain little information.

scikit-learn implements **only pre-pruning**. Breast Cancer: full tree → train 1.000, test 0.937. With **max_depth = 4** → train 0.988, test **0.951**. [MG p. 75-76]

![MG Figure 2-25](img/aml_fig2_25.png)
*MG Figure 2-25 [MG p. 73]: a depth-2 tree splits the feature space into axis-parallel rectangles; each leaf is one region.*

![MG Figure 2-27](img/aml_fig2_27.png)
*MG Figure 2-27 [MG p. 76]: the depth-4 tree on Breast Cancer. Each node shows the test, samples, class counts (value) and majority class.*

### 4.3 Analyzing trees: feature importance

A tree can be **visualized** (`export_graphviz`) and explained to non-experts. [MG p. 76-77]

**Feature importance** rates each feature from **0 ("not used")** to **1 ("perfectly predicts the target")**; importances **sum to 1**. On Breast Cancer, "worst radius" (the root split) is by far the most important. [MG p. 77-78]
- A **low importance** does not mean the feature is uninformative; another feature may carry the same information. [MG p. 78]
- Importances are **always positive** and do **not say which class** a feature indicates. The relation can be **non-monotonous**. [MG p. 78-80]

**Trees cannot extrapolate.** Outside the range of the training data, a regression tree keeps predicting the **last known value**. RAM-price example: trained to 2000, the tree predicts the 2000 price for all later years, while a linear model follows the trend. This holds for **all tree-based models**. [MG p. 80-82]

**Strengths, weaknesses, parameters.** [MG p. 82-83]
- **Parameters:** pre-pruning: `max_depth`, `max_leaf_nodes` or `min_samples_leaf`. One is usually enough.
- **Strengths:** easy to **visualize and explain** (small trees); **invariant to scaling**: no normalization needed; works with features on very different scales and with a **mix of binary and continuous** features.
- **Weakness:** **overfits** even with pre-pruning, so generalization is poor. Ensembles usually replace single trees.

### 4.4 Ensembles of decision trees

**Ensembles** combine **many models** into a more powerful one. Two tree ensembles work well on many datasets: **random forests** and **gradient boosted decision trees**. [MG p. 83]

**Random forests.** Idea: build **many trees that each overfit in a different way**, then **average** their results. Averaging reduces overfitting and keeps the predictive power. Two sources of randomness make the trees differ: [MG p. 83-84]
1. **Bootstrap sample:** from n_samples points, draw n_samples times **with replacement**. The new set is as big as the original; about **one third** of the points are missing and some repeat. Example: ['a','b','c','d'] → ['b','d','d','c'].
2. **Random feature subset in each node:** at each split, the algorithm picks a random subset of **max_features** features and finds the best test among them only. The subset is redrawn at **every node**.

**max_features** is critical: [MG p. 84]
- max_features = n_features → no feature randomness; trees are **similar** and fit easily.
- max_features = 1 → no choice of feature; trees are **very different** and may need to be deep.
- **Low max_features → less overfitting.** Rule of thumb: **sqrt(n_features)** for classification and **log2(n_features)** for regression. [MG p. 88]

**Prediction:** regression → **average** of the trees' predictions. Classification → **soft voting**: average the **probabilities** from all trees and predict the class with the highest probability. [MG p. 84-85]

Breast Cancer, 100 trees: train 1.000, test **0.972**, better than linear models or one tree, **without tuning**. Feature importances from a forest are **more reliable** than from one tree and spread over **more features**. [MG p. 86-87]

**Strengths, weaknesses, parameters (RF).** [MG p. 87-88]
- Among the **most widely used** methods; powerful; work well **without heavy tuning**; **no scaling** needed.
- Training **parallelizes** across CPU cores (`n_jobs=-1` uses all cores).
- Results depend on the **random_state**; fix it for reproducible results. More trees → more robust to it.
- **Weaknesses:** hard to **interpret** (hundreds of deep trees); poor on **very high-dimensional sparse** data such as text (use linear models); need more **memory** and are **slower to predict** than linear models.
- **Parameters:** **n_estimators** (**larger is always better**, with diminishing returns; "as many as you have time/memory for"), **max_features**, and pre-pruning such as max_depth.

**Gradient boosted regression trees** (gradient boosting machines) work for **regression and classification**. Trees are built **serially**: **each tree tries to correct the mistakes of the previous ones**. There is **no randomization** by default; instead, **strong pre-pruning** gives **shallow trees** (depth 1 to 5), which are small in memory and fast to predict. Each shallow tree is a **weak learner** that is good on part of the data; adding trees improves performance step by step. [MG p. 88-89]

- **learning_rate:** how strongly each tree corrects the previous ones. Higher → stronger corrections → more complex model. [MG p. 89]
- **n_estimators:** more trees → **more complex** model → **can overfit** (unlike random forests). [MG p. 89, 92]
- Breast Cancer, defaults (100 trees, max_depth 3, learning_rate 0.1): train 1.000, test 0.958 → overfitting. max_depth = 1: train 0.991, test **0.972**. learning_rate = 0.01: train 0.988, test 0.965. Lowering depth helped more. [MG p. 89-90]

**Strategy:** try **random forests first** (robust). If prediction time matters or you need the last bit of accuracy, move to **gradient boosting**. For large problems, consider **xgboost**. [MG p. 91]

**Strengths, weaknesses, parameters (GB).** [MG p. 91-92]
- Among the **most powerful** supervised models; often win ML competitions.
- Work without scaling and on mixed binary and continuous features.
- **Weaknesses:** need **careful tuning**; can take long to train; poor on high-dimensional sparse data.
- **Parameters:** n_estimators and learning_rate are **interconnected**: a lower learning_rate needs more trees. Common practice: set n_estimators by time and memory budget, then search learning_rate. **max_depth** is usually **≤ 5**.

| | Random forest | Gradient boosting |
|---|---|---|
| Tree building | Independent, in parallel | Serial, each corrects the previous |
| Randomness | Bootstrap + random features | None by default |
| Tree depth | Deep | Shallow (1-5) |
| More trees | Always better (less overfitting) | Can overfit |
| Tuning | Little | Careful (learning_rate, n_estimators, depth) |
| Prediction | Slower, more memory | Faster, smaller |
| Accuracy | Very good | Often slightly better |

## 5. Uncertainty Estimates from Classifiers

We often want to know **how certain** the classifier is, not only which class it predicts. Different mistakes have different costs: in a cancer test, a **false positive** leads to extra tests; a **false negative** can leave a serious disease **untreated**. scikit-learn gives two functions: `decision_function` and `predict_proba`. [MG p. 119]

**decision_function.** Binary case: one number per sample, shape (n_samples,). It encodes how strongly the model believes the sample is in the **positive class** (`classes_[1]`). **Positive** value → positive class; **negative** → negative class (`classes_[0]`). The **sign** gives the prediction. The **range is arbitrary** (for example -7.69 to 4.29), so the values are **hard to interpret**. [MG p. 120-121]

**predict_proba.** A **probability for each class**, shape (n_samples, 2) in the binary case. Values are between 0 and 1 and **sum to 1** per row, so exactly one class is above 50%; that class is predicted. [MG p. 122-123]
- An **overfit** model makes **more certain** predictions, even when wrong. A less complex model has more uncertainty. [MG p. 123]
- A model is **calibrated** if its reported uncertainty matches its correctness: predictions made with 70% certainty are right 70% of the time. [MG p. 123]

**Multiclass.** Both functions return shape (n_samples, n_classes). The prediction is the **argmax** across columns. If classes are strings or non-consecutive integers, map the argmax back with the **`classes_`** attribute. [MG p. 124-127]

### 5.1 When to use which model

[MG p. 127-128]

| Model | Use when |
|---|---|
| Nearest neighbors | Small datasets; baseline; easy to explain |
| Linear models | First algorithm to try; very large or very high-dimensional data |
| Naive Bayes | Classification only; even faster than linear; large, high-dimensional data; often less accurate |
| Decision trees | Very fast; no scaling; can be visualized and explained |
| Random forests | Nearly always better than one tree; robust; no scaling; not for high-dimensional sparse data |
| Gradient boosted trees | Often slightly more accurate than RF; slower to train, faster to predict, smaller; more tuning |

Start with a **simple model** (linear, naive Bayes or k-NN). Move to RF or gradient boosting after you understand the data. [MG p. 128]

### Exam practice - Unit I

1. Why do hand-coded rules fail for tasks such as face detection? Give two disadvantages of rule-based systems. (5)
2. Distinguish classification and regression with two examples each. How do you decide which one a problem is? (5)
3. Explain overfitting and underfitting with the boat-buyer example and the model-complexity curve. (6)
4. Explain k-NN classification and regression. How does k control model complexity? List its strengths and weaknesses. (8)
5. Compare OLS, Ridge and Lasso. Explain the effect of alpha with the Boston Housing results. (8)
6. Explain the parameter C in logistic regression and linear SVM. (4)
7. Explain one-vs.-rest multiclass classification. (4)
8. Compare the three naive Bayes variants. What does alpha do? (5)
9. How is a decision tree built and pruned? Why can trees not extrapolate? (8)
10. How does a random forest make its trees different? Explain max_features and soft voting. (6)
11. Compare random forests and gradient boosted trees. (6)
12. Compare decision_function and predict_proba. What is a calibrated model? (5)

---

# Part II - Unit II: Unsupervised Learning and Preprocessing

## 6. Unsupervised Learning: Types, Challenges, Preprocessing

### 6.1 Types

Unsupervised learning covers all ML with **no known output** and **no teacher**. The algorithm sees only the input data and must extract knowledge from it. Two kinds: [MG p. 131]

- **Unsupervised transformations** create a **new representation** that is easier for humans or other algorithms to understand. Uses: **dimensionality reduction** (many features → few features that keep the essential characteristics, for example 2 features for visualization), and finding the **parts or components** that make up the data, for example **topic extraction** from documents.
- **Clustering** partitions the data into **groups of similar items**. Example: a photo site groups photos of the same person without knowing who is in them or how many people there are. [MG p. 131-132]

### 6.2 Challenges

The **main challenge** is to **evaluate whether the algorithm learned something useful**. There are no labels, so we do not know the right output. A face-clustering algorithm might group **profile views vs front views** instead of people. We cannot tell the algorithm what we want, and often the **only evaluation is manual inspection**. [MG p. 132]

So unsupervised algorithms are used mostly in an **exploratory** setting (to understand the data), and as a **preprocessing step** for supervised algorithms: a new representation can raise accuracy or cut memory and time. Scaling methods are also unsupervised, because they do not use the labels. [MG p. 132]

### 6.3 Preprocessing and scaling

Some algorithms (neural networks, SVMs, k-NN) are **very sensitive to feature scaling**. A per-feature rescale and shift fixes this. [MG p. 132]

| Scaler | What it does | Note |
|---|---|---|
| **StandardScaler** | Each feature: **mean 0, variance 1** | No fixed min or max |
| **RobustScaler** | Uses **median and quartiles** instead of mean and variance | **Ignores outliers** |
| **MinMaxScaler** | Shifts each feature to exactly **[0, 1]** | Data fits in the unit rectangle |
| **Normalizer** | Scales **each data point** to Euclidean length 1 | Projects points onto the unit circle/sphere; use when only **direction (angle)** matters |

[MG p. 133-134] The **median** has half the numbers below it; the **lower quartile** has one quarter below it; the **upper quartile** has one quarter above it. [MG p. 133]

**fit and transform.** `fit` learns the statistics (for MinMaxScaler: the **min and max of each feature on the training set**) and uses only X, not y. `transform` applies the rescaling. `fit_transform` does both on the training set. [MG p. 134-138]

**Scale training and test data the same way.** Fit the scaler on the **training set only**, then transform **both** sets with it. After this, test features can fall **outside [0, 1]**; that is correct. If we scale the test set separately with its own min and range, the test points **move relative to the training points**, and the data arrangement changes arbitrarily. Think of a test set with one point: it cannot be scaled by itself. [MG p. 136-138]

**Effect.** Kernel SVM on Breast Cancer: unscaled test accuracy **0.63**; with MinMaxScaler, **0.97**; with StandardScaler, 0.96. [MG p. 138-140]

## 7. Dimensionality Reduction, Feature Extraction, Manifold Learning

Motivations: **visualization**, **compressing** the data, and finding a **more informative representation** for further processing. [MG p. 140]

### 7.1 Principal Component Analysis (PCA)

PCA **rotates the dataset** so that the rotated features are **statistically uncorrelated**. Then it often **keeps only a subset** of the new features, ordered by how much of the data they explain. [MG p. 140]

Steps (Figure 3-3): [MG p. 140-142]
1. Find the **direction of maximum variance**: **Component 1**. This direction holds the most information; along it the features are most correlated.
2. Find the direction of maximum variance that is **orthogonal** (at a right angle) to the first: Component 2. Continue.
3. These directions are the **principal components**. There are **as many components as original features**. The sign (head or tail of the arrow) does not matter.
4. **Subtract the mean** and **rotate** so component 1 lies on the x-axis. The new axes are uncorrelated: the correlation matrix is zero except on the diagonal.
5. **Dimensionality reduction:** keep only the first k components (for example, drop component 2 → 1-D data). This keeps the most interesting **direction**, not one of the original features.
6. Optional: **undo the rotation** and add the mean back. The points return to the original space but keep only the information of the kept components. This can **remove noise**.

![MG Figure 3-3](img/aml_fig3_3.png)

**PCA for visualization.** The Breast Cancer data has 30 features, which would need 420 pair scatter plots. Steps: **scale** with StandardScaler (unit variance), fit PCA with **n_components = 2**, plot. The two classes **separate well** in 2-D, so even a linear classifier could do well. PCA is **unsupervised**: it uses no class information, only correlations. [MG p. 142-146]

**Downside:** the axes are **hard to interpret**. Each component is a combination of **all** original features (`components_` has shape (n_components, n_features)). In the cancer data, component 1 has the **same sign for all features** (they are generally correlated); component 2 has mixed signs. [MG p. 146-147]

**Eigenfaces (feature extraction).** Labeled Faces in the Wild: 3,023 images, 87 x 65 pixels, 62 people (limited to 50 images each to reduce skew). A **1-nearest-neighbor** classifier on raw pixels gets **26.6%** accuracy (random guessing: 1/62 = 1.5%). Pixel distance is a poor measure of face similarity: a one-pixel shift changes the representation drastically. With **PCA (100 components, whitening)** + 1-NN: **35.7%**. **Whitening** rescales the components to the same scale (like StandardScaler after the rotation). [MG p. 147-151]

- The first components capture **contrast between face and background** and **lighting differences** between left and right halves. Humans judge faces by age, gender, expression and hair, which pixels do not show directly. [MG p. 152]
- PCA writes each point as a **weighted sum of components**; the weights are the new features. [MG p. 153]
- **Reconstruction** with 10 components keeps only orientation and lighting; more components keep more detail; as many components as pixels gives a perfect reconstruction. [MG p. 154-155]
- A 2-component scatter of faces is a single **blob** with no class separation. [MG p. 155]

### 7.2 Non-Negative Matrix Factorization (NMF)

NMF also writes each point as a **weighted sum of components**, but it requires **components and coefficients ≥ 0**. So it works only on **non-negative data**. [MG p. 156]

- Best for data made by **adding independent sources**: an audio track of several speakers, music with many instruments, gene expression, text. NMF can recover the original parts. [MG p. 156, 161]
- **More interpretable** than PCA: PCA components have positive and negative parts that cancel, and their sign is arbitrary. NMF face components look like **face prototypes** (for example, a face turned right, a face turned left). [MG p. 156, 159-161]
- Data position relative to the origin matters; components are directions **from (0, 0) toward the data**. [MG p. 156]
- With 2 components on 2-D data, the components point to the **extremes** of the data; with 1 component, it points to the **mean**. Reducing the number of components gives an **entirely different set**, not a subset. Components have **no order**. [MG p. 157]
- Uses **random initialization**, so results can depend on the seed. [MG p. 157]
- Reconstruction is slightly worse than PCA, because PCA finds the optimal directions for reconstruction. NMF is used mainly to **find interesting patterns**. [MG p. 158]
- **Signal example:** three sources, observed only as mixtures by 100 devices. NMF recovers the sources well; **PCA fails**, using its first component for most of the variation. [MG p. 161-163]

| | PCA | NMF |
|---|---|---|
| Constraint | Components orthogonal, max variance | Components and coefficients ≥ 0 |
| Data | Any | Non-negative only |
| Component order | Ordered by importance | No order |
| Fewer components | A subset of the same components | A different set |
| Reconstruction | Optimal | Slightly worse |
| Interpretability | Low (sign cancellation) | Higher (additive parts) |
| Determinism | Deterministic | Random initialization |

### 7.3 Manifold learning with t-SNE

PCA is only a **rotation plus dropping directions**, which limits its use for visualization. **Manifold learning** algorithms allow **more complex mappings** and often give better visualizations. **t-SNE** is a useful one. [MG p. 163]

- Aimed at **visualization**; rarely gives more than 2 features. [MG p. 164]
- t-SNE computes a representation of the **training data only**; it **cannot transform new data** (no `transform` method, only `fit_transform`). So it is for **exploratory analysis**, rarely when the final goal is supervised learning. [MG p. 164, 166]
- **Idea:** find a 2-D representation that **preserves distances** as well as possible. Start with a random 2-D layout; move points that are **close in the original space closer**, and far points farther. It **emphasizes nearby points**: it preserves **which points are neighbors**. [MG p. 164]
- **Digits example** (8 x 8 images): PCA separates only 0, 6 and 4 partly; **t-SNE separates nearly all classes**, without using the labels. [MG p. 164-168]
- Parameters: **perplexity** and **early_exaggeration**; defaults usually work, effects are minor. [MG p. 168]

## 8. Clustering

**Clustering** partitions the data into **clusters**: points within a cluster are **very similar**, points in different clusters are **different**. Like classification, it assigns a number to each point; unlike classification, there is **no ground truth**, so the labels have **no a priori meaning**. [MG p. 168, 171]

### 8.1 k-means

k-means finds **cluster centers** that represent regions of the data. It alternates two steps: [MG p. 168-169]
1. **Initialize:** pick k data points at random as cluster centers.
2. **Assign** each point to the **closest center**.
3. **Recompute** each center as the **mean** of its assigned points.
4. Repeat 2-3 until the **assignment no longer changes**.

![MG Figure 3-23](img/aml_fig3_23.png)

New points are assigned to the closest center (`predict`); the model does not change. The cluster number is arbitrary and can change between runs. [MG p. 169-171]

**Failure cases.** [MG p. 173-176]
- Each cluster is defined only by its center, so clusters are **convex**; k-means captures only **simple shapes**.
- It assumes all clusters have the **same "diameter"**: the boundary is always **midway between centers**. Clusters of **different density** are split wrongly.
- It assumes **all directions are equally important**; it fails on **stretched (non-spherical)** clusters.
- It fails on **complex shapes** such as two_moons.

![MG Figure 3-28](img/aml_fig3_28.png)
*MG Figure 3-28 [MG p. 175]: k-means fails on stretched (non-spherical) clusters.*

![MG Figure 3-29](img/aml_fig3_29.png)
*MG Figure 3-29 [MG p. 176]: k-means fails on two_moons; the two clusters cut across the moons.*

**Vector quantization.** k-means can be seen as a **decomposition** where each point is represented by **one component: its cluster center**. PCA and NMF use sums of components. Unlike them, k-means can use **more clusters than input dimensions**: 10 clusters on 2-D two_moons give a 10-feature representation in which a **linear model can separate** the moons. Distances to all centers (`transform`) give an even richer representation. [MG p. 176-181]

**Strengths and weaknesses.** [MG p. 181]
- Easy to understand and implement; **fast**; scales to large data (`MiniBatchKMeans` for very large data).
- Depends on **random initialization**; scikit-learn runs **10 initializations** and keeps the best (smallest sum of cluster variances).
- Restrictive assumptions about **cluster shape**.
- You must **specify the number of clusters**, which is often unknown.

### 8.2 Agglomerative clustering

Start with **each point as its own cluster**. **Merge the two most similar clusters** repeatedly until a stopping criterion; in scikit-learn the criterion is the **number of clusters**. [MG p. 182]

**Linkage** criteria (how "most similar" is measured between two clusters): [MG p. 182]
- **ward** (default): merge the two clusters that **increase the within-cluster variance the least**. Gives clusters of fairly **equal size**. Works on most datasets.
- **average:** merge the two clusters with the **smallest average distance** between all their points.
- **complete** (maximum linkage): merge the two clusters with the **smallest maximum distance** between their points.
- Use average or complete when cluster sizes are **very unequal**.

Agglomerative clustering **cannot predict for new points** (no `predict`; use `fit_predict`). [MG p. 183]

**Hierarchical clustering and dendrograms.** Every intermediate step is a clustering with a different number of clusters, so the result is a **hierarchy**. A **dendrogram** shows it for data of any dimension: the points are **leaves** at the bottom; each merge adds a **parent node**. The **y-axis** shows **how far apart** the merged clusters were; **long branches** mean a merge of far-apart clusters, so a **horizontal cut** across long branches suggests a natural number of clusters. scikit-learn cannot draw dendrograms; **SciPy** can (`ward`, `dendrogram`). [MG p. 184-187]

![MG Figure 3-36](img/aml_fig3_36.png)

In Figure 3-36, the longest branches are crossed by the "three clusters" line, so going from three to two clusters merges far-apart points. Agglomerative clustering still **fails on two_moons**. [MG p. 187]

### 8.3 DBSCAN

**DBSCAN** = density-based spatial clustering of applications with noise. **Benefits:** no need to set the **number of clusters**; finds **complex shapes**; finds points that belong to **no cluster** (noise). It is slower than k-means and agglomerative but still scales to large data. [MG p. 187]

Idea: clusters are **dense regions** separated by relatively empty regions. Two parameters: **min_samples** and **eps**. [MG p. 187]
- **Core sample:** has **at least min_samples** points within distance **eps**.
- Core samples closer than eps are put in the **same cluster**.

Algorithm: [MG p. 187]
1. Pick an arbitrary unvisited point. Find all points within eps.
2. If fewer than min_samples, label it **noise**.
3. Otherwise, it is a **core sample**; give it a **new cluster label**. Visit all its neighbors within eps; give unlabelled ones the same label. If a neighbor is also a core sample, visit its neighbors in turn.
4. The cluster grows until no more core samples lie within eps. Then pick another unvisited point and repeat.

Three kinds of points: **core points**, **boundary points** (within eps of a core point, but not core), and **noise** (label **-1**). Core and noise labels are the same on every run; a **boundary point** near two clusters can depend on the **visiting order**, but there are few such points. [MG p. 188]

**Parameters.** [MG p. 189-190]
- **eps** is more important: it decides what "close" means. **Very small eps** → no core samples, **all noise**. **Very large eps** → **one cluster**. eps controls the number of clusters implicitly.
- **min_samples** sets the **minimum cluster size**: groups smaller than min_samples become noise. Increasing min_samples gives more noise.
- **Scaling** (StandardScaler, MinMaxScaler) makes eps easier to choose.
- two_moons with default eps = 0.5 finds the **two half-moons**; eps = 0.2 gives 8 clusters; eps = 0.7 gives 1.
- Be careful: label -1 can cause errors when used as an array index.

![MG Figure 3-37](img/aml_fig3_37.png)

### 8.4 Comparing and evaluating clustering

**With ground truth.** Use **adjusted rand index (ARI)** or **normalized mutual information (NMI)**: scores between 0 (random) and 1 (perfect agreement). On two_moons, DBSCAN gets ARI = 1. **Do not use accuracy**: cluster labels are arbitrary, so [0,0,1,1,0] and [1,1,0,0,1] get accuracy 0.00 but ARI **1.00**. [MG p. 191-193]

**Without ground truth.** Ground truth is usually missing (if we had it, we would build a classifier), so ARI and NMI help mostly when **developing algorithms**. The **silhouette coefficient** needs no ground truth: it measures **compactness**, higher is better, maximum **1**. But compactness does not allow complex shapes: on two_moons, **k-means gets a higher silhouette than DBSCAN**, though DBSCAN's result is the one we want. **Robustness-based** metrics (re-run with noise or different parameters and compare) are better, but not in scikit-learn. Even a robust clustering may not match the concept we care about; **manual analysis** is the only way to know. [MG p. 193-195]

**Faces dataset comparison (eigenface representation).** [MG p. 195-207]
- **DBSCAN:** defaults → all noise. eps = 15, min_samples = 3 → one cluster of 2,036 and **27 noise** images (hats, drinking, hands, odd crops). Finding "the odd one out" is **outlier detection**. eps = 7 → many small clusters of very distinct faces (e.g. same person, same pose). There is **never more than one large cluster**: faces are all about equally similar.
- **k-means (10 clusters):** sizes 64 to 386, fairly even. Centers are **smooth average faces**; clusters reflect **orientation, expression** (smiling) and **shirt collars**. k-means has **no noise concept**, so atypical points are assigned somewhat arbitrarily.
- **Agglomerative (10 clusters, ward):** sizes 26 to 623. ARI with k-means = **0.13**: little in common. The dendrogram shows **no natural cut-off**. With 40 clusters, some clusters are semantic ("smiling woman", "collared shirt", "high forehead").

### 8.5 Summary of clustering methods

[MG p. 207]

| | k-means | Agglomerative | DBSCAN |
|---|---|---|---|
| Number of clusters | Must set | Must set (or read dendrogram) | Found from data (via eps) |
| Cluster shape | Convex, similar size | Depends on linkage; fails on complex shapes | **Any shape** |
| Noise points | No | No | **Yes (-1)** |
| Predict new points | Yes | No | No |
| Special strength | Cluster means describe clusters; vector quantization | **Hierarchy**, dendrogram | Noise detection; finds number of clusters |
| Cluster sizes | Even | Fairly even | Can be very different |
| Granularity control | n_clusters | n_clusters | eps |

### Exam practice - Unit II

1. Explain the two types of unsupervised learning with examples. What is the main challenge, and how are unsupervised algorithms used in practice? (6)
2. Compare StandardScaler, RobustScaler, MinMaxScaler and Normalizer. (6)
3. Why must the training and test sets be scaled with the same transformation? (4)
4. Explain PCA step by step with a neat figure. How is it used for visualization and for feature extraction (eigenfaces)? (10)
5. Compare PCA and NMF. When is NMF preferred? (6)
6. What is manifold learning? Explain t-SNE and its limitation. (5)
7. Explain the k-means algorithm. List four cases where it fails. (8)
8. Explain agglomerative clustering with the three linkage criteria. How is a dendrogram read? (8)
9. Explain DBSCAN: core, boundary and noise points, and the effect of eps and min_samples. (8)
10. How do we evaluate clustering with and without ground truth? Why is accuracy wrong for clustering? (6)
11. Compare k-means, agglomerative clustering and DBSCAN. (6)

---

# Part III - Formulas and Worked Problems (Tan)

**Source:** [Tan Sec. x, p. N] = Tan, Steinbach and Kumar, *Introduction to Data Mining*, 1st ed., Pearson, 2014 edition (ISBN 978-1-292-02615-2), printed page N. The copy is in `resources/applied_machine_learning/`. All problems below are worked examples or exercises from Tan. A script checked every number. Where the book prints a wrong digit, the text says so.

**How to read this part.** Each topic has four steps: (1) the idea in plain words, (2) the formula, with every symbol explained, (3) a worked problem, step by step, (4) what to write in the exam. You do not need any earlier knowledge of statistics.

## 9. Distance and Scaling

### 9.1 Idea

Many methods (k-NN, k-means, hierarchical clustering, DBSCAN) ask "how far apart are two data points?" A data point is a list of numbers (its features). The **distance** turns two such lists into one number: small means similar, large means different.

### 9.2 Formulas

For two points x = (x1, ..., xn) and y = (y1, ..., yn) with n features: [Tan Sec. 2.4.3, p. 69-70]

```
Euclidean (L2):    d(x, y) = √( Σ (xk - yk)² )          straight-line distance
Manhattan (L1):    d(x, y) = Σ |xk - yk|                 "city block": walk along the grid
Supremum (L∞):     d(x, y) = max |xk - yk|               the largest single difference
Minkowski:         d(x, y) = ( Σ |xk - yk|^r )^(1/r)     r = 1 → L1, r = 2 → L2, r → ∞ → L∞
```

Note: r is a parameter, not the number of features. [Tan Sec. 2.4.3, p. 70]

### 9.3 Worked problem (Tan Tables 2.8-2.11)

Points: p1 = (0, 2), p2 = (2, 0), p3 = (3, 1), p4 = (5, 1). [Tan p. 70]

Example: p1 and p4. Differences: x: |0 - 5| = 5; y: |2 - 1| = 1.
- Euclidean = √(5² + 1²) = √26 = **5.1**
- Manhattan = 5 + 1 = **6**
- Supremum = max(5, 1) = **5**

| Pair | L2 | L1 | L∞ |
|---|---|---|---|
| p1-p2 | 2.8 | 4 | 2 |
| p1-p3 | 3.2 | 4 | 3 |
| p1-p4 | 5.1 | 6 | 5 |
| p2-p3 | 1.4 | 2 | 1 |
| p2-p4 | 3.2 | 4 | 3 |
| p3-p4 | 2.0 | 2 | 2 |

### 9.4 Why we scale first

Compare people by **age** and **income**. Income differences are in thousands; age differences are under 150. Without scaling, the distance is almost only income. **Standardization** fixes this: [Tan Sec. 2.3.7, p. 64]

```
x' = (x - x̄) / s        x̄ = mean of the feature, s = standard deviation
```

The new feature has **mean 0 and standard deviation 1**. Because the mean and standard deviation react strongly to outliers, a robust version uses the **median** instead of the mean, and the **absolute standard deviation** instead of s. [Tan p. 65] This matches StandardScaler and RobustScaler in MG (Sec. 6.3). MinMaxScaler maps each feature to [0, 1]: x' = (x - min) / (max - min). [MG p. 133]

**k-NN warning from Tan:** height in metres (1.5 to 1.85) and weight in pounds (90 to 250): without scaling, weight decides the distance alone. [Tan Sec. 5.2.2, p. 227]

## 10. k-Nearest Neighbors

### 10.1 Idea

"If it walks like a duck, quacks like a duck, and looks like a duck, then it is probably a duck." To classify a new point, find the **k training points closest** to it and let them **vote**. k-NN is a **lazy learner**: it builds no model; all work happens at prediction time. A decision tree is an **eager learner**: it builds the model first. [Tan Sec. 5.2, p. 223-224]

### 10.2 Formulas

[Tan Sec. 5.2.1, p. 226]

```
Majority voting:          y' = argmax over class v of  Σ I(v = yi)
Distance-weighted voting: y' = argmax over class v of  Σ wi · I(v = yi),   wi = 1 / d(x', xi)²
```

- The sum runs over the k nearest neighbors (xi, yi).
- I(·) is 1 if the condition is true, else 0. So majority voting just **counts votes per class**.
- In weighted voting, a **near neighbor has a big vote** and a far one a small vote.

**Choice of k:** too small → sensitive to **noise** (overfitting). Too large → far-away points join the vote and can give the wrong class. [Tan p. 224-225]

### 10.3 Worked problem (Tan Exercise 5.13)

Training data (one feature): [Tan p. 322]

| x | 0.5 | 3.0 | 4.5 | 4.6 | 4.9 | 5.2 | 5.3 | 5.5 | 7.0 | 9.5 |
|---|---|---|---|---|---|---|---|---|---|---|
| y | - | - | + | + | + | - | - | + | - | - |

Classify **x = 5.0** with k = 1, 3, 5, 9: (a) majority vote, (b) distance-weighted vote.

**Step 1: distance from 5.0 to each point, sorted.**

| Rank | x | Class | Distance | Weight 1/d² |
|---|---|---|---|---|
| 1 | 4.9 | + | 0.1 | 100 |
| 2 | 5.2 | - | 0.2 | 25 |
| 3 | 5.3 | - | 0.3 | 11.11 |
| 4 | 4.6 | + | 0.4 | 6.25 |
| 5 | 4.5 | + | 0.5 | 4 |
| 6 | 5.5 | + | 0.5 | 4 |
| 7 | 3.0 | - | 2.0 | 0.25 |
| 8 | 7.0 | - | 2.0 | 0.25 |
| 9 | 0.5 | - | 4.5 | 0.049 |
| 10 | 9.5 | - | 4.5 | 0.049 |

4.5 and 5.5 are both at distance 0.5, so rank 5 is a tie. Either one gives the same answer below, because both are "+".

**Step 2: count votes.**

| k | Majority votes | Answer (a) | Weighted sums | Answer (b) |
|---|---|---|---|---|
| 1 | + 1 | **+** | + 100 | **+** |
| 3 | + 1, - 2 | **-** | + 100, - 36.1 | **+** |
| 5 | + 3, - 2 | **+** | + 110.25, - 36.1 | **+** |
| 9 | + 4, - 5 | **-** | + 114.25, - 36.7 | **+** |

For k = 9, the 9 neighbors are ranks 1 to 9 (all points except 9.5).

**Lesson:** with majority voting, the answer **flips with k**. With weighted voting, the very close point 4.9 dominates, and the answer is **stable**. [Tan p. 226: weighting "reduces the impact of k"]

## 11. Naive Bayes

### 11.1 Idea

We want "given what I see (X), how likely is each class (Y)?" Bayes' theorem turns this around: it uses **how often X appears inside each class**, which we can count from training data.

### 11.2 Bayes' theorem

[Tan Sec. 5.3.1, p. 228]

```
P(Y | X) = P(X | Y) · P(Y) / P(X)
```

| Term | Name | Plain meaning |
|---|---|---|
| P(Y) | **Prior** | How common the class is before we look at X |
| P(X \| Y) | **Class-conditional** (likelihood) | How often X appears in class Y |
| P(X) | **Evidence** | How common X is overall; the same for every class |
| P(Y \| X) | **Posterior** | What we want: the class probability after seeing X |

**Worked problem (Tan, football).** Team 0 wins 65% of matches. Of Team 0's wins, 30% are at Team 1's ground. Of Team 1's wins, 75% are at home. Team 1 hosts the next match. Who will most likely win? [Tan p. 228-229]

Let X = 1 mean "Team 1 hosts" and Y = winner.
- P(Y=0) = 0.65, P(Y=1) = 0.35, P(X=1 | Y=1) = 0.75, P(X=1 | Y=0) = 0.30.
- P(Y=1 | X=1) = (0.75 × 0.35) / (0.75 × 0.35 + 0.30 × 0.65) = 0.2625 / 0.4575 = **0.5738**.
- P(Y=0 | X=1) = 1 - 0.5738 = 0.4262.
- **Team 1** is more likely to win.

The denominator uses the **law of total probability**: P(X) = P(X | Y=1)P(Y=1) + P(X | Y=0)P(Y=0).

### 11.3 The naive Bayes classifier

Estimating P(X | Y) for **all combinations** of features needs a huge dataset. Naive Bayes makes one simplifying ("naive") assumption: **features are independent of each other once the class is known**. Then: [Tan Sec. 5.3.3, p. 231-232]

```
P(X | Y = y) = P(X1 | y) · P(X2 | y) · ... · P(Xd | y)

Choose the class y that maximizes   P(y) · Π P(Xi | y)
```

We drop P(X), because it is the same for every class.

**Conditional independence, plain example:** arm length and reading skill look related (children have short arms and read less). If we fix **age**, the link disappears. So the two are independent **given** age. [Tan p. 231]

**How to estimate each piece:** [Tan p. 232-233]
- **Categorical feature:** P(Xi = v | y) = (number of class-y records with Xi = v) / (number of class-y records).
- **Continuous feature:** either cut it into intervals (discretize), or assume a **Gaussian (normal) curve** per class:

```
P(Xi = x | y) = 1 / (√(2π) · σ) · exp( -(x - µ)² / (2σ²) )
µ = mean of Xi in class y,  σ² = sample variance of Xi in class y (divide by n - 1)
```

### 11.4 Worked problem (Tan loan default, Fig. 5.9 and 5.10)

[Tan p. 230, 233-235]

| Tid | Home Owner | Marital Status | Annual Income | Defaulted |
|---|---|---|---|---|
| 1 | Yes | Single | 125K | No |
| 2 | No | Married | 100K | No |
| 3 | No | Single | 70K | No |
| 4 | Yes | Married | 120K | No |
| 5 | No | Divorced | 95K | Yes |
| 6 | No | Married | 60K | No |
| 7 | Yes | Divorced | 220K | No |
| 8 | No | Single | 85K | Yes |
| 9 | No | Married | 75K | No |
| 10 | No | Single | 90K | Yes |

**Test record:** X = (Home Owner = No, Marital Status = Married, Income = 120K).

**Step 1: priors.** 7 No, 3 Yes → P(No) = 0.7, P(Yes) = 0.3.

**Step 2: categorical probabilities (count inside each class).**
- P(Home Owner = No | No) = 4/7; P(Home Owner = No | Yes) = 3/3 = 1.
- P(Married | No) = 4/7; P(Married | Yes) = 0/3 = 0.

**Step 3: income (Gaussian).**
- Class No incomes: 125, 100, 70, 120, 60, 220, 75 → mean = 770/7 = **110**; variance = Σ(x - 110)²/6 = **2975**; s = 54.54.
- P(Income = 120 | No) = 1/(√(2π) × 54.54) × exp(-(120 - 110)²/(2 × 2975)) = **0.0072**.
- Class Yes incomes: 95, 85, 90 → mean **90**, variance **25**. P(Income = 120 | Yes) = 1.2 × 10⁻⁹ (120 is far from 90).

**Step 4: multiply.**
- P(X | No) = 4/7 × 4/7 × 0.0072 = **0.0024**.
- P(X | Yes) = 1 × 0 × 1.2 × 10⁻⁹ = **0**.

**Step 5: compare.** P(No | X) ∝ 0.7 × 0.0024 = 0.0016α; P(Yes | X) = 0. **Prediction: No.** (α = 1/P(X), the same for both.)

### 11.5 The zero problem and the m-estimate

One zero count (Married | Yes = 0) makes the whole product **zero**, whatever the other features say. If both classes get zero, the classifier cannot decide. The **m-estimate** fixes this: [Tan p. 236]

```
P(xi | yj) = (nc + m·p) / (n + m)
n  = number of training records in class yj
nc = number of those records with value xi
p  = a prior guess for the probability (user-chosen)
m  = "equivalent sample size": how much we trust p compared with the data
```

If n = 0, the estimate is just p. MG's alpha smoothing (Sec. 3.6) uses the same idea: add "virtual" records.

**Tan's example:** P(Married | Yes) with m = 3, p = 1/3: (0 + 3 × 1/3)/(3 + 3) = **1/6** instead of 0. With p = 1/3 for class Yes and p = 2/3 for class No: [Tan p. 236-237]
- P(X | No) = 6/10 × 6/10 × 0.0072 = 0.0026 → P(No | X) ∝ 0.7 × 0.0026 = **0.0018α**.
- P(X | Yes) = 4/6 × 1/6 × 1.2 × 10⁻⁹ = 1.3 × 10⁻¹⁰ → P(Yes | X) ∝ **4.0 × 10⁻¹¹α**.
- Still **No**, but no probability is zero now.

### 11.6 Worked problem (Tan Exercise 5.7)

[Tan p. 318]

| Record | A | B | C | Class |
|---|---|---|---|---|
| 1 | 0 | 0 | 0 | + |
| 2 | 0 | 0 | 1 | - |
| 3 | 0 | 1 | 1 | - |
| 4 | 0 | 1 | 1 | - |
| 5 | 0 | 0 | 1 | + |
| 6 | 1 | 0 | 1 | + |
| 7 | 1 | 0 | 1 | - |
| 8 | 1 | 0 | 1 | - |
| 9 | 1 | 1 | 1 | + |
| 10 | 1 | 0 | 1 | + |

**(a) Conditional probabilities** (5 records in each class; count the 1s):
- Class +: records 1, 5, 6, 9, 10. P(A=1|+) = 3/5 = **0.6**; P(B=1|+) = 1/5 = **0.2**; P(C=1|+) = 4/5 = **0.8**.
- Class -: records 2, 3, 4, 7, 8. P(A=1|-) = 2/5 = **0.4**; P(B=1|-) = 2/5 = **0.4**; P(C=1|-) = 5/5 = **1.0**.

**(b) Predict (A=0, B=1, C=0).** P(+) = P(-) = 0.5.
- Class +: P(A=0|+) × P(B=1|+) × P(C=0|+) = 0.4 × 0.2 × 0.2 = 0.016 → × 0.5 = **0.008**.
- Class -: 0.6 × 0.4 × 0.0 = 0 → **0**.
- **Prediction: +.**

**(c) m-estimate with p = 1/2, m = 4:** P = (nc + 2)/(5 + 4) = (nc + 2)/9.
- Class +: P(A=0|+) = (2+2)/9 = 4/9; P(B=1|+) = (1+2)/9 = 3/9; P(C=0|+) = (1+2)/9 = 3/9.
- Class -: P(A=0|-) = (3+2)/9 = 5/9; P(B=1|-) = (2+2)/9 = 4/9; P(C=0|-) = (0+2)/9 = 2/9.

**(d) Predict again.**
- Class +: 4/9 × 3/9 × 3/9 = 0.0494 → × 0.5 = **0.0247**.
- Class -: 5/9 × 4/9 × 2/9 = 0.0549 → × 0.5 = **0.0274**.
- **Prediction: -.** The answer changes.

**(e) Which is better?** The m-estimate. In (b), one zero count (no "-" record has C = 0) decided the result alone and ignored A and B. With only 5 records per class, a zero count is very likely by chance, so the m-estimate is more robust. [Tan p. 236-237]

### 11.7 Characteristics

[Tan p. 237-238]
- **Robust to isolated noise** (averaged out) and to **irrelevant features** (their P(Xi | Y) is nearly uniform, so it does not change the decision). Missing values: ignore them.
- **Correlated features hurt**: the independence assumption breaks. Tan's example: A and B identical in class 0. Naive Bayes multiplies 0.4 × 0.4 = 0.16 and wrongly picks class 1; the true value is 0.4.

## 12. Decision Tree Splits

### 12.1 Idea

A tree asks one question per node. A good question splits the records into groups that are **as pure as possible** (mostly one class). We need a number for "how mixed is this group": the **impurity**. Pure group → 0; 50/50 mix (two classes) → maximum.

### 12.2 Impurity formulas

p(i|t) = fraction of records of class i at node t; c = number of classes. [Tan Sec. 4.3.4, p. 158]

```
Entropy(t)              = - Σ p(i|t) · log2 p(i|t)       (use 0·log2 0 = 0)
Gini(t)                 = 1 - Σ [p(i|t)]²
Classification error(t) = 1 - max p(i|t)
```

For two classes, all three are 0 at p = 0 or 1, and maximum at p = 0.5 (entropy 1, Gini 0.5, error 0.5). [Tan Fig. 4.13, p. 159]

**Tan's node examples** (6 records each): [Tan p. 159]

| Node | Class 0 | Class 1 | Gini | Entropy | Error |
|---|---|---|---|---|---|
| N1 | 0 | 6 | 1 - 0² - 1² = **0** | **0** | **0** |
| N2 | 1 | 5 | 1 - (1/6)² - (5/6)² = **0.278** | **0.650** | 1 - 5/6 = **0.167** |
| N3 | 3 | 3 | 1 - 0.25 - 0.25 = **0.5** | **1** | **0.5** |

Entropy of N2 step by step: -(1/6)log2(1/6) - (5/6)log2(5/6) = 0.431 + 0.219 = 0.650.

### 12.3 Gain of a split

[Tan p. 160]

```
Δ = I(parent) - Σ  N(vj)/N · I(vj)
I    = impurity measure (entropy, Gini or error)
N    = records at the parent;  N(vj) = records in child j
```

In words: **impurity before** minus the **weighted average impurity after**. Bigger Δ = better split. With entropy, Δ is the **information gain**, Δinfo. Since I(parent) is the same for all candidate splits, "maximize gain" = "minimize the weighted child impurity".

### 12.4 Worked problems from Tan Sec. 4.3.4

**(a) Binary attributes (Fig. 4.14).** Parent: 6 C0, 6 C1 → Gini 0.5. [Tan p. 160-161]
- Attribute A: N1 = (4 C0, 3 C1), N2 = (2, 3). Gini(N1) = 1 - (4/7)² - (3/7)² = 0.4898; Gini(N2) = 1 - (2/5)² - (3/5)² = 0.480. Weighted = 7/12 × 0.4898 + 5/12 × 0.480 = **0.486**.
- Attribute B: N1 = (1, 4), N2 = (5, 2). Gini(N1) = 0.32; Gini(N2) = 0.408. Weighted = 5/12 × 0.32 + 7/12 × 0.408 = **0.371**. (The book prints 0.375; the exact value is 0.371. The conclusion is the same.)
- **B is better** (lower weighted Gini).

**(b) Nominal attribute, Car Type (Fig. 4.15).** 20 records. [Tan p. 161-162]

| Split | Groups (C0, C1) | Weighted Gini |
|---|---|---|
| {Sports, Luxury} vs {Family} | (9, 7), (1, 3) | 16/20 × 0.4922 + 4/20 × 0.375 = **0.468** |
| {Sports} vs {Family, Luxury} | (8, 0), (2, 10) | **0.167** |
| Multiway: Family, Sports, Luxury | (1, 3), (8, 0), (1, 7) | 4/20 × 0.375 + 8/20 × 0 + 8/20 × 0.219 = **0.163** |

The multiway split is purest: a binary split **merges** some outcomes, so its groups are less pure.

**(c) Continuous attribute, Annual Income (Fig. 4.16).** Test "Income ≤ v". [Tan p. 162-163]
1. **Sort** the values: 60, 70, 75, 85, 90, 95, 100, 120, 125, 220 (classes No, No, No, Yes, Yes, Yes, No, No, No, No).
2. **Candidate v** = midpoints: 55, 65, 72, 80, 87, 92, 97, 110, 122, 172, 230.
3. For each v, count classes on each side and compute the weighted Gini. Moving v one step changes **only one record's side**, so each update is cheap.

| v | 55 | 65 | 72 | 80 | 87 | 92 | **97** | 110 | 122 | 172 | 230 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Gini | 0.420 | 0.400 | 0.375 | 0.343 | 0.417 | 0.400 | **0.300** | 0.343 | 0.375 | 0.400 | 0.420 |

Example, v = 97: left (≤ 97) = 3 Yes, 3 No → Gini 0.5; right = 0 Yes, 4 No → Gini 0. Weighted = 6/10 × 0.5 + 4/10 × 0 = **0.300**. Best split: **Income ≤ 97**.
- Brute force costs O(N²); sorting first costs O(N log N), then each candidate is O(1).
- **Shortcut:** check only midpoints between neighbors with **different classes** (here 80 and 97). This cuts 11 candidates to 2.

### 12.5 Gain ratio

Impurity measures **favor attributes with many values**. Extreme case: Customer ID gives one record per child, so every child is pure, but the attribute cannot predict new customers. Two fixes: allow only **binary splits** (CART), or use the **gain ratio** (C4.5): [Tan p. 163-164]

```
Gain ratio = Δinfo / Split Info,      Split Info = - Σ P(vi) · log2 P(vi)
P(vi) = fraction of records in child i,  k = number of children
```

If k children have equal size, Split Info = log2 k. Many children → large Split Info → **smaller** gain ratio.

### 12.6 Worked problem (Tan Exercise 4.2)

[Tan p. 198-199] 20 customers, 10 in class C0 and 10 in C1.

| ID | Gender | Car Type | Shirt Size | Class | | ID | Gender | Car Type | Shirt Size | Class |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | M | Family | Small | C0 | | 11 | M | Family | Large | C1 |
| 2 | M | Sports | Medium | C0 | | 12 | M | Family | Extra Large | C1 |
| 3 | M | Sports | Medium | C0 | | 13 | M | Family | Medium | C1 |
| 4 | M | Sports | Large | C0 | | 14 | M | Luxury | Extra Large | C1 |
| 5 | M | Sports | Extra Large | C0 | | 15 | F | Luxury | Small | C1 |
| 6 | M | Sports | Extra Large | C0 | | 16 | F | Luxury | Small | C1 |
| 7 | F | Sports | Small | C0 | | 17 | F | Luxury | Medium | C1 |
| 8 | F | Sports | Small | C0 | | 18 | F | Luxury | Medium | C1 |
| 9 | F | Sports | Medium | C0 | | 19 | F | Luxury | Medium | C1 |
| 10 | F | Luxury | Large | C0 | | 20 | F | Luxury | Large | C1 |

**(a) Overall Gini:** 1 - (10/20)² - (10/20)² = **0.5**.

**(b) Customer ID:** 20 children with one record each; each child is pure → Gini **0**.

**(c) Gender:** M = (6 C0, 4 C1) → 1 - 0.36 - 0.16 = 0.48; F = (4, 6) → 0.48. Weighted = 0.5 × 0.48 + 0.5 × 0.48 = **0.48**.

**(d) Car Type (multiway):** Family = (1, 3) → 0.375; Sports = (8, 0) → 0; Luxury = (1, 7) → 0.2188. Weighted = 4/20 × 0.375 + 8/20 × 0 + 8/20 × 0.2188 = **0.1625**.

**(e) Shirt Size (multiway):** Small = (3, 2) → 0.48; Medium = (3, 4) → 0.4898; Large = (2, 2) → 0.5; Extra Large = (2, 2) → 0.5. Weighted = 5/20 × 0.48 + 7/20 × 0.4898 + 4/20 × 0.5 + 4/20 × 0.5 = **0.4914**.

**(f) Best:** **Car Type** (0.1625, lowest among Gender, Car Type, Shirt Size).

**(g) Why not Customer ID:** its Gini is 0 only because every child has **one** record. A new customer has a new ID, so the split predicts nothing. This is exactly the problem that the gain ratio solves.

### 12.7 Worked problem (Tan Exercise 4.3)

[Tan p. 199-200] Nine records, 4 "+" and 5 "-".

| # | a1 | a2 | a3 | Class |
|---|---|---|---|---|
| 1 | T | T | 1.0 | + |
| 2 | T | T | 6.0 | + |
| 3 | T | F | 5.0 | - |
| 4 | F | F | 4.0 | + |
| 5 | F | T | 7.0 | - |
| 6 | F | T | 3.0 | - |
| 7 | F | F | 8.0 | - |
| 8 | T | F | 7.0 | + |
| 9 | F | T | 5.0 | - |

**(a) Entropy of the whole set:** -(4/9)log2(4/9) - (5/9)log2(5/9) = **0.9911**.

**(b) Information gain of a1 and a2.**
- a1: T = (3+, 1-) → entropy 0.8113; F = (1+, 4-) → 0.7219. Weighted = 4/9 × 0.8113 + 5/9 × 0.7219 = 0.7616. Gain = 0.9911 - 0.7616 = **0.2294**.
- a2: T = (2+, 3-) → 0.9710; F = (2+, 2-) → 1. Weighted = 5/9 × 0.9710 + 4/9 × 1 = 0.9839. Gain = **0.0072**.

**(c) a3, every split.** Sorted values: 1, 3, 4, 5, 5, 6, 7, 7, 8. Split points are midpoints:

| Split at | Left (+, -) | Right (+, -) | Information gain |
|---|---|---|---|
| 2.0 | (1, 0) | (3, 5) | **0.1427** |
| 3.5 | (1, 1) | (3, 4) | 0.0026 |
| 4.5 | (2, 1) | (2, 4) | 0.0728 |
| 5.5 | (2, 3) | (2, 2) | 0.0072 |
| 6.5 | (3, 3) | (1, 2) | 0.0183 |
| 7.5 | (4, 4) | (0, 1) | 0.1022 |

**(d) Best by information gain:** **a1** (0.2294 > 0.1427 > 0.0072).

**(e) By classification error:** parent error = 1 - 5/9 = 0.444. a1: T error 1/4, F error 1/5 → weighted = 4/9 × 0.25 + 5/9 × 0.2 = **0.222**. a2: 5/9 × 0.4 + 4/9 × 0.5 = **0.444**. **a1 is better.**

**(f) By Gini:** a1: T = 0.375, F = 0.32 → weighted **0.344**. a2: T = 0.48, F = 0.5 → weighted **0.489**. **a1 is better.**

## 13. Ensemble Methods

### 13.1 Idea: why many models beat one

Ask 25 independent people a yes/no question; each is wrong 35% of the time. The **majority** is wrong only if **13 or more** are wrong at once, which is rare. [Tan Sec. 5.6.1, p. 277]

```
e_ensemble = Σ (i = 13 to 25)  C(25, i) · ε^i · (1 - ε)^(25 - i)
           = 0.06   for ε = 0.35
```

C(25, i) = number of ways to choose which i of the 25 are wrong. Two **conditions** for an ensemble to help: (1) the base classifiers are **independent** (their errors are not correlated), and (2) each is **better than random guessing** (ε < 0.5). If ε > 0.5, the ensemble is **worse** than one model. [Tan p. 277]

### 13.2 Bagging (bootstrap aggregating)

**Idea:** build each model on a **bootstrap sample** (N records drawn **with replacement** from N), then take a **majority vote**. [Tan Sec. 5.6.4, p. 283-284]

```
P(a given record is in a bootstrap sample) = 1 - (1 - 1/N)^N  →  1 - 1/e ≈ 0.632  (large N)
```

So each sample holds about **63%** of the distinct records; the rest appear twice or more.

**Worked problem (Tan Table 5.4).** One feature x; the model is a **decision stump** (a one-level tree "x ≤ k"). [Tan p. 284-287]

| x | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 0.8 | 0.9 | 1.0 |
|---|---|---|---|---|---|---|---|---|---|---|
| y | 1 | 1 | 1 | -1 | -1 | -1 | -1 | 1 | 1 | 1 |

A single stump cannot fit "1, then -1, then 1": its best accuracy is **70%** (split at 0.35 or 0.75). With 10 bagging rounds, the 10 stumps learned are: [Tan Fig. 5.35]

| Rounds | Stump learned |
|---|---|
| 1, 3, 5 | x ≤ 0.35 → 1, else -1 |
| 4 | x ≤ 0.3 → 1, else -1 |
| 2 | always 1 (split 0.65, both sides 1) |
| 6, 7, 8, 9 | x ≤ 0.75 → -1, else 1 |
| 10 | x ≤ 0.05 → -1, else 1 (all 1 for the data) |

Each record's vote = sum of the 10 predictions; the sign is the answer: [Tan Fig. 5.36]

| x | 0.1-0.3 | 0.4-0.7 | 0.8-1.0 |
|---|---|---|---|
| Sum | 2 | -6 | 2 |
| Sign | 1 | -1 | 1 |
| True | 1 | -1 | 1 |

The ensemble classifies **all ten correctly**: the stumps together act like a depth-2 tree.

**When bagging helps:** it **reduces variance**, so it helps **unstable** models (deep trees). For a **stable** model, the error is mostly **bias**, so bagging helps little, and it may hurt because each sample has about 37% fewer distinct records. Every record has the same chance of selection, so bagging does not focus on noisy records and **does not overfit them easily**. [Tan p. 285]

### 13.3 Boosting and AdaBoost

**Idea:** train models **one after another**. After each round, **raise the weight of the records it got wrong** and lower the weight of the ones it got right, so the next model focuses on the hard records. [Tan Sec. 5.6.5, p. 285-287]

AdaBoost formulas: [Tan p. 288-290]

```
Weighted error (as printed in Tan, Eq. 5.68):  εi = (1/N) Σ wj · I(Ci(xj) ≠ yj)
Importance of model i:                        αi = ½ ln( (1 - εi) / εi )
Weight update:   wj(new) = wj / Z × exp(-α)   if record j was classified correctly
                 wj(new) = wj / Z × exp(+α)   if it was classified wrongly
                 Z = normalizing factor so the new weights sum to 1
Final answer:    C*(x) = argmax over y of  Σ αj · I(Cj(x) = y)    (weighted vote)
```

- Small error → large positive α → the model gets a **strong vote**. Error near 1 → large negative α.
- If any round has error > 0.5, **reset** all weights to 1/N and resample.
- Note: Tan's Eq. 5.68 includes the factor 1/N. Many other texts define ε = Σ wj · I(...) without it. The worked example below uses Tan's version, and the numbers match the book.

**Worked problem (same data, 3 rounds).** [Tan Fig. 5.38-5.39, p. 291-292] Start: all weights 0.1 (N = 10).

| Round | Stump | Wrong records | ε (Tan) | α |
|---|---|---|---|---|
| 1 | x ≤ 0.75 → -1, else 1 | x = 0.1, 0.2, 0.3 | (1/10) × 0.3 = 0.03 | ½ ln(0.97/0.03) = **1.738** |
| 2 | x ≤ 0.05 → 1, else 1 (always 1) | x = 0.4 to 0.7 | 0.00385 | **2.7784** |
| 3 | x ≤ 0.3 → 1, else -1 | x = 0.8, 0.9, 1.0 | 0.00026 | **4.1195** |

Weights after round 1: the 3 wrong records become **0.311** each; the 7 correct ones become **0.01**. So round 2 sees mostly x = 0.1 to 0.3. Weights for round 3: **0.029** (x = 0.1-0.3), **0.228** (x = 0.4-0.7), 0.001 (x = 0.8-1.0). (The book prints 0.009 for the last group; recomputing gives 0.001. The α values match the book either way.)

Final weighted vote, for example x = 0.1: -1.738 + 2.7784 + 4.1195 = **5.16** → +1.

| x | 0.1-0.3 | 0.4-0.7 | 0.8-1.0 |
|---|---|---|---|
| Σ α × prediction | 5.16 | -3.08 | 0.397 |
| Sign | 1 | -1 | 1 |

**AdaBoost classifies all ten correctly.** Training-error bound: e_ensemble ≤ Π √(εi(1 - εi)); if each εi = 0.5 - γi, the bound is ≤ exp(-2 Σ γi²), so the training error **falls exponentially**. Because it focuses on misclassified records, boosting **can overfit** noisy data. [Tan p. 289-290]

### 13.4 Random forests

A random forest combines many decision trees, each built from an **independent random vector**: random **bootstrap samples** and/or random **feature choices** at each split. Bagging with trees is a special case. The probability distribution is **fixed** (unlike AdaBoost, which changes it). For many trees, the generalization error is bounded by **ρ(1 - s²)/s²**, where ρ = average **correlation** between trees and s = average **strength** (accuracy margin) of the trees. **Less correlated, stronger trees → lower error.** [Tan Sec. 5.6.6, p. 290-291]

| | Bagging | Boosting (AdaBoost) | Random forest |
|---|---|---|---|
| Models built | Independently | One after another | Independently |
| Sampling | Uniform, with replacement | Weighted; wrong records gain weight | Uniform + random features |
| Vote | Equal | Weighted by α | Equal |
| Main effect | Reduces variance | Focuses on hard records | Low correlation between trees lowers error |
| Risk | Little gain for stable models | Can overfit noise | - |

## 14. Linear Regression by Least Squares

### 14.1 Idea

Draw the straight line through a cloud of points so that the **total squared vertical gap** between the points and the line is as small as possible. Squaring makes all gaps positive and punishes big gaps more.

### 14.2 Formulas

Model: f(x) = w1·x + w0 (w1 = slope, w0 = intercept). [Tan Sec. D.2.1, p. 705]

```
SSE = Σ [yi - w1·xi - w0]²                          (to minimize)

Normal equations:   N·w0 + (Σxi)·w1  = Σyi
                    (Σxi)·w0 + (Σxi²)·w1 = Σxi·yi

Closed form:  w1 = σxy / σxx,    w0 = ȳ - w1·x̄
              σxy = Σ (xi - x̄)(yi - ȳ),   σxx = Σ (xi - x̄)²,   σyy = Σ (yi - ȳ)²
```

[Tan p. 705-706] The normal equations come from setting the partial derivatives of SSE with respect to w0 and w1 to zero.

**Goodness of fit:** [Tan Sec. D.2.2-D.2.3, p. 708-709]

```
SST = Σ (yi - ȳ)²       total variation (error if we always predict the mean)
SSM = Σ (f(xi) - ȳ)²    variation explained by the model
SST = SSE + SSM
R²  = SSM / SST = σxy² / (σxx · σyy)       between 0 and 1; near 1 = good fit
Adjusted R² = 1 - (N - 1)/(N - d) · (1 - R²)   corrects for d explanatory variables
```

R² always rises when we add more variables, so adjusted R² is used to compare models with different numbers of variables. The correlation coefficient r = σxy/√(σxx·σyy) is the square root of R² (with the sign of the slope). [Tan p. 709]

### 14.3 Worked problem (Tan heat-flux data)

Predict skin temperature (y) from heat flux (x); N = 39 measurements. [Tan p. 704-706]

Given sums: Σxi = 229.9, Σxi² = 1569.2, Σyi = 1242.9, Σxi·yi = 7279.7.

Normal equations:

```
39·w0    + 229.9·w1  = 1242.9
229.9·w0 + 1569.2·w1 = 7279.7
```

Solving (Tan uses the inverse matrix): **w0 = 33.17, w1 = -0.2208**. The model:

```
Skin temperature = 33.17 - 0.22 × Heat flux
```

Interpretation: each extra unit of heat flux lowers the predicted skin temperature by 0.22 degrees.

**How to solve the 2 x 2 system by hand:** from the closed form, x̄ = 229.9/39 = 5.895 and ȳ = 1242.9/39 = 31.869. σxx = Σx² - N·x̄² and σxy = Σxy - N·x̄·ȳ. Then w1 = σxy/σxx and w0 = ȳ - w1·x̄. Keep many decimals in σxx and σxy, because they are small differences of large numbers. [Tan Eq. D.7]

### 14.4 Why squared error?

Minimizing squared error assumes the noise is **normal (Gaussian)**; the best constant prediction is then the **mean**. Minimizing absolute error assumes **Laplacian** noise; the best constant is then the **median**. [Tan Sec. D.2.2, p. 707-708]

## 15. Principal Component Analysis (math)

### 15.1 Idea

Find new axes for the data. The first axis points where the data **spreads most**; the second is at a right angle to it and catches the most of what is left; and so on. Keep the first few axes and drop the rest. [Tan Sec. B.1.1, p. 685]

### 15.2 Steps and formulas

[Tan p. 686-687]
1. **Center** the data: subtract each attribute's mean (data matrix D, m rows = objects, n columns = attributes).
2. **Covariance matrix** S (n x n): sij = covariance of attribute i and attribute j. On the diagonal, sii = variance of attribute i. After centering, S = DᵀD (up to the factor 1/(m - 1)).
3. **Eigen-decomposition** of S: eigenvalues λ1 ≥ λ2 ≥ ... ≥ λn ≥ 0, with eigenvectors u1, ..., un (U = [u1 ... un]).
4. **Transform:** D' = D·U. Column i of D' is the i-th **principal component**.

Facts to write in the exam:
- Each new attribute is a **linear combination** of the original attributes; the weights are the entries of the eigenvector.
- **Variance of the i-th component = λi.** The fraction of variance kept by the first k components = (λ1 + ... + λk)/(λ1 + ... + λn).
- **Total variance is preserved**: the sum of the original variances = the sum of the λi.
- New attributes have **zero covariance** (uncorrelated), and are ordered by the variance they capture.
- PCA = a **rotation** of the axes to line up with the variability. Benefits: finds the strongest patterns; a few components often hold most of the variance; dropping weak components removes noise. [Tan p. 686-687]

## 16. k-means: SSE and Centroids

### 16.1 Formulas

[Tan Sec. 8.2.1, p. 497-500]

```
Algorithm:  1. Select K points as initial centroids.
            2. repeat: assign each point to its closest centroid;
                       recompute each centroid as the mean of its points
            3. until the centroids do not change.

SSE = Σ (over clusters i) Σ (over points x in Ci)  dist(ci, x)²
ci  = (1/mi) Σ x       (mean of the mi points in cluster Ci)
```

- The **mean** is the centroid that minimizes SSE. For example, the centroid of (1, 1), (2, 3), (6, 2) = ((1+2+6)/3, (1+3+2)/3) = **(3, 2)**. [Tan p. 500]
- With Manhattan (L1) distance, the best centroid is the **median**. [Tan Table 8.2, p. 501]
- k-means reaches only a **local minimum** of SSE. Different starting centroids give different SSE; we keep the run with the **lowest SSE**. Better starts: pick centroids from a hierarchical clustering of a sample, or pick each new centroid as the point **farthest** from those already chosen. [Tan p. 501-503]
- Often the stop rule is relaxed to "until only 1% of points change clusters". [Tan p. 498]

### 16.2 Worked problem (Tan Exercise 8.17)

Points: {6, 12, 18, 24, 30, 42, 48}. Make two clusters. [Tan p. 563]

**(a)(i) Initial centroids {18, 45}.** Each point goes to the nearer centroid (the midpoint between 18 and 45 is 31.5):
- Cluster 1 = {6, 12, 18, 24, 30}, mean 18. SSE = 12² + 6² + 0 + 6² + 12² = 144 + 36 + 0 + 36 + 144 = **360**.
- Cluster 2 = {42, 48}, mean 45. SSE = 3² + 3² = **18**.
- Total SSE = **378**.

**(a)(ii) Initial centroids {15, 40}** (midpoint 27.5):
- Cluster 1 = {6, 12, 18, 24}, mean 15. SSE = 81 + 9 + 9 + 81 = **180**.
- Cluster 2 = {30, 42, 48}, mean 40. SSE = 100 + 4 + 64 = **168**.
- Total SSE = **348**.

**(b) Stable?** Yes, both. In each case the new means (18 and 45; 15 and 40) equal the starting centroids, so k-means stops immediately.

**(c) Single link, two clusters.** Gaps between neighbors: 6, 6, 6, 6, **12**, 6. Single link merges the smallest gaps first, so the last split is at the biggest gap: **{6, 12, 18, 24, 30} and {42, 48}**.

**(d) Most natural?** The data has an even spacing of 6 and one wide gap of 12, so the natural split is at the gap: the single-link result. k-means with the lowest SSE (348) cuts **inside** the evenly spaced run instead.

**(e) Type of cluster:** the single-link result matches **contiguity-based** (and well-separated) clusters: each point is closer to its neighbor in the same cluster than to any point in the other. [Tan Sec. 8.1.3]

**(f) Why k-means does this:** k-means minimizes SSE, so it prefers **compact, similar-sized, globular** clusters. A long cluster such as {6, ..., 30} has a high SSE, so k-means splits it, even when a gap marks the natural boundary.

## 17. Agglomerative Hierarchical Clustering: Worked Problems

### 17.1 Formulas

[Tan Sec. 8.3, p. 515-524]

```
Algorithm:  compute the proximity matrix
            repeat: merge the two closest clusters; update the matrix
            until one cluster remains

Single link (MIN):     d(Ci, Cj) = min  d(x, y),  x in Ci, y in Cj
Complete link (MAX):   d(Ci, Cj) = max  d(x, y)
Group average:         d(Ci, Cj) = Σ d(x, y) / (mi · mj)
Ward:                  increase in SSE caused by merging Ci and Cj
Centroid method:       distance between the two centroids
```

| Method | Behavior |
|---|---|
| Single link | Handles **non-elliptical** shapes; **sensitive to noise and outliers** |
| Complete link | **Less sensitive to noise**; can break large clusters; favors **globular** shapes |
| Group average | In between single and complete |
| Ward | Same objective as k-means (SSE); similar to group average with squared distances |
| Centroid | Can produce **inversions** (a later merge at a smaller distance) |

**Cost:** space **O(m²)** for the proximity matrix; time **O(m³)** with linear search, or **O(m² log m)** with sorted lists or heaps. Merges are **final**: a wrong early merge cannot be undone. [Tan p. 518, 524-526]

**Lance-Williams formula:** after A and B merge into R, the distance from R to any cluster Q is p(R, Q) = αA·p(A, Q) + αB·p(B, Q) + β·p(A, B) + γ·|p(A, Q) - p(B, Q)|. Single link uses αA = αB = ½, β = 0, γ = -½ (this gives the minimum); complete link uses γ = +½ (this gives the maximum). So the matrix can be updated without the original points. [Tan Sec. 8.3.3, p. 524]

### 17.2 Worked problem: Tan's six points (Tables 8.3-8.4)

[Tan p. 519]

| | p1 | p2 | p3 | p4 | p5 | p6 |
|---|---|---|---|---|---|---|
| p1 | 0 | 0.24 | 0.22 | 0.37 | 0.34 | 0.23 |
| p2 | 0.24 | 0 | 0.15 | 0.20 | 0.14 | 0.25 |
| p3 | 0.22 | 0.15 | 0 | 0.15 | 0.28 | 0.11 |
| p4 | 0.37 | 0.20 | 0.15 | 0 | 0.29 | 0.22 |
| p5 | 0.34 | 0.14 | 0.28 | 0.29 | 0 | 0.39 |
| p6 | 0.23 | 0.25 | 0.11 | 0.22 | 0.39 | 0 |

**Every method starts the same:** the smallest distance is p3-p6 = **0.11** → merge {3, 6}. The next is p2-p5 = **0.14** → merge {2, 5}.

**Single link (MIN).** [Tan Example 8.4, p. 519-520]
- d({3,6}, {2,5}) = min(0.15, 0.25, 0.28, 0.39) = **0.15**.
- d({3,6}, {4}) = min(0.15, 0.22) = **0.15** (a tie).
- Merges: {3,6} 0.11 → {2,5} 0.14 → {3,6} with {2,5} at 0.15 and {4} at 0.15 → {1} last at **0.22** (its nearest point is p3 at 0.22).
- Dendrogram leaf order (Tan Fig. 8.16): 3 6 2 5 4 1.

**Complete link (MAX).** [Tan Example 8.5, p. 520-521]
- d({3,6}, {4}) = max(0.15, 0.22) = **0.22**.
- d({3,6}, {2,5}) = max(0.15, 0.25, 0.28, 0.39) = 0.39.
- d({3,6}, {1}) = max(0.22, 0.23) = 0.23.
- Smallest = 0.22 → merge **{3,6,4}**.
- Next: d({2,5}, {1}) = max(0.24, 0.34) = **0.34** → merge {2,5,1}.
- Last: d({3,6,4}, {2,5,1}) = **0.39**.
- Leaf order (Fig. 8.17): 3 6 4 1 2 5.

**Group average.** [Tan Example 8.6, p. 521-522]
- d({3,6}, {4}) = (0.15 + 0.22)/2 = **0.185** → merge {3,6,4} (third stage).
- d({3,6,4}, {1}) = (0.22 + 0.37 + 0.23)/(3 × 1) = **0.28**.
- d({2,5}, {1}) = (0.2357 + 0.3421)/(2 × 1) = **0.2889**.
- d({3,6,4}, {2,5}) = (0.15 + 0.28 + 0.25 + 0.39 + 0.20 + 0.29)/(3 × 2) = **0.26** → smallest → merge {3,6,4,2,5} (fourth stage).
- Last: {1} joins.
- Leaf order (Fig. 8.18): 3 6 4 2 5 1.

**Ward.** The order is {3,6}, {2,5}, {3,6,4}, then {1} with {3,6,4}, then {2,5} joins: different from all three above. [Tan Example 8.7, Fig. 8.19, p. 523]

### 17.3 Worked problem (Tan Exercise 8.16): similarities

This table holds **similarities** (higher = closer), so merge the **largest** value. Single link uses the **maximum** similarity between members; complete link uses the **minimum**. [Tan p. 563]

| | p1 | p2 | p3 | p4 | p5 |
|---|---|---|---|---|---|
| p1 | 1.00 | 0.10 | 0.41 | 0.55 | 0.35 |
| p2 | 0.10 | 1.00 | 0.64 | 0.47 | 0.98 |
| p3 | 0.41 | 0.64 | 1.00 | 0.44 | 0.85 |
| p4 | 0.55 | 0.47 | 0.44 | 1.00 | 0.76 |
| p5 | 0.35 | 0.98 | 0.85 | 0.76 | 1.00 |

**Single link:**
1. Largest = p2-p5 **0.98** → {2,5}.
2. sim({2,5}, 3) = max(0.64, 0.85) = **0.85**; sim({2,5}, 4) = max(0.47, 0.76) = 0.76; sim({2,5}, 1) = 0.35; sim(1, 4) = 0.55 → merge **{2,5,3}** at 0.85.
3. sim({2,5,3}, 4) = max(0.47, 0.76, 0.44) = **0.76**; sim(…, 1) = 0.41; sim(1, 4) = 0.55 → merge **{2,5,3,4}** at 0.76.
4. Last: p1 joins at max(0.10, 0.35, 0.41, 0.55) = **0.55**.

**Complete link:**
1. {2,5} at **0.98**.
2. sim({2,5}, 3) = min(0.64, 0.85) = **0.64**; sim({2,5}, 4) = min(0.47, 0.76) = 0.47; sim({2,5}, 1) = 0.10; sim(1, 4) = 0.55; sim(1, 3) = 0.41; sim(3, 4) = 0.44 → merge **{2,5,3}** at 0.64.
3. sim({2,5,3}, 4) = min(0.47, 0.76, 0.44) = 0.44; sim({2,5,3}, 1) = 0.10; sim(1, 4) = **0.55** → merge **{1,4}** at 0.55.
4. Last: {2,5,3} and {1,4} at min of all cross values = **0.10**.

Draw the dendrograms with the similarity on the vertical axis, **decreasing upward**, and merges at the heights above.

## 18. DBSCAN: Definitions and Complexity

[Tan Sec. 8.4, p. 526-530]

**Density at a point** = number of points within radius **Eps**, **including the point itself**. In Tan Fig. 8.20, point A has 7 points within Eps.

| Point type | Rule |
|---|---|
| **Core** | Its Eps-neighborhood holds at least **MinPts** points (Tan: A is core if MinPts ≤ 7) |
| **Border** | Not core, but **within Eps of a core point** |
| **Noise** | Neither core nor border |

**Algorithm (Tan Alg. 8.4):**
1. Label every point core, border or noise.
2. Remove noise points.
3. Put an edge between core points within Eps of each other.
4. Each connected group of core points = one cluster.
5. Assign each border point to the cluster of one of its core points (break ties).

**Complexity:** time O(m × time to find the Eps-neighbors): **O(m²)** worst case, **O(m log m)** with kd-trees in low dimensions. Space **O(m)**. [Tan p. 528-529]

**Choosing Eps and MinPts:** compute each point's distance to its **k-th nearest neighbor** (k-dist), sort the values, and plot them. The plot shows a **sharp rise** (a knee); take Eps there and MinPts = k. **k = 4** is a reasonable default for 2-D data. Tan's example: 3000 points, MinPts = 4, **Eps = 10**. [Tan p. 529-530]

**Strengths and weaknesses:** resistant to noise; finds **any shape and size**. It has trouble when cluster **densities vary widely**. [Tan p. 529-530]

## 19. Cluster Evaluation: Cohesion, Separation, Silhouette

[Tan Sec. 8.5.2, p. 536-542]

**Cohesion** = how close the points of a cluster are to each other. **Separation** = how far apart the clusters are.

```
Prototype-based cohesion:    cohesion(Ci) = Σ (x in Ci) proximity(x, ci)     (= cluster SSE with squared distance)
Separation of two clusters:  proximity(ci, cj)
Total SSB (between groups):  SSB = Σ mi · dist(ci, c)²      (c = overall mean)
Key identity:                TSS = SSE + SSB                (TSS = Σ dist(x, c)², a constant)
```

Because TSS is fixed for a dataset, **minimizing SSE (cohesion) is the same as maximizing SSB (separation)**. [Tan p. 539-540]

**Silhouette coefficient** of point i (uses both ideas): [Tan p. 541]
1. **ai** = average distance from i to the **other points in its own cluster**.
2. **bi** = for every other cluster, the average distance from i to its points; take the **minimum** of these averages.
3. **si = (bi - ai) / max(ai, bi)**.

- Range **-1 to 1**. Near 1 = good (ai small, close to its own cluster). Negative = bad (i is closer to another cluster than to its own).
- Cluster silhouette = average of its points; whole clustering = average over all points. [Tan p. 542]

---

# Appendix: Revision Notes

**Ch 1:** ML = extracting knowledge from data. Rules fail: domain-specific, need expert logic (face detection). Supervised = input/output pairs, teacher; unsupervised = inputs only, hard to evaluate. Sample = row, feature = column. Train/test split 75/25; never test on training data.

**Generalization:** overfit = fits training particularities, poor on new data; underfit = too simple, poor even on training. Sweet spot. More varied data → more complex model allowed.

**k-NN:** store data; vote (classification) or mean (regression). Small k = complex. Scale data. Slow prediction, bad on many or sparse features.

**Linear:** ŷ = w·x + b. OLS: no parameters, no complexity control. Ridge: L2, alpha↑ → simpler. Lasso: L1, zeros, feature selection. ElasticNet = both. Classification: w·x + b > 0; logistic regression, LinearSVC; C↑ → less regularization. One-vs.-rest: one model per class, highest score wins.

**Naive Bayes:** per-feature per-class statistics; Gaussian (continuous), Bernoulli (binary), Multinomial (counts); alpha = smoothing. Fast, baseline, text.

**Trees:** if/else tests "x_i > a"; most informative test; pure leaves overfit; pre-pruning (max_depth, max_leaf_nodes, min_samples_leaf); no scaling; cannot extrapolate; feature importance 0-1, sums to 1.

**RF:** bootstrap + random max_features per node; average / soft voting; more trees better; no tuning needed; not for sparse data. **GB:** serial, shallow trees, learning_rate, more trees can overfit; tune carefully.

**Uncertainty:** decision_function (sign, arbitrary range), predict_proba (0-1, sums to 1); calibrated = confidence matches accuracy.

**Unsupervised:** transformations vs clustering; evaluation is hard; exploratory or preprocessing. Scalers: Standard (mean 0, var 1), Robust (median, quartiles), MinMax [0,1], Normalizer (length 1). Fit on train, transform both.

**PCA:** max-variance orthogonal directions; rotate, keep top k; unsupervised; scale first; components hard to interpret; whitening; eigenfaces 26.6% → 35.7%. **NMF:** non-negative, additive parts, no order, random init. **t-SNE:** 2-D visualization, keeps neighbors, no transform for new data.

**k-means:** assign → recompute mean → repeat; convex, equal-size, spherical clusters only; must set k; random init (10 runs). **Agglomerative:** merge closest clusters; ward / average / complete; dendrogram; no predict. **DBSCAN:** eps, min_samples; core, boundary, noise (-1); any shape; no k. **Evaluation:** ARI, NMI (with ground truth); silhouette (without, favors compact shapes); never accuracy.

**Formula sheet (Tan):**

```
Euclidean  √Σ(xk-yk)²      Manhattan  Σ|xk-yk|      Supremum  max|xk-yk|
z-score    (x - x̄)/s       min-max    (x - min)/(max - min)
k-NN weight  w = 1/d²
Bayes      P(Y|X) = P(X|Y)P(Y)/P(X);  naive: pick y maximizing P(y)·Π P(xi|y)
Gaussian   P(x|y) = exp(-(x-µ)²/(2σ²)) / (√(2π)σ)
m-estimate (nc + m·p)/(n + m)
Entropy    -Σ p log2 p     Gini  1 - Σ p²     Error  1 - max p
Gain       Δ = I(parent) - Σ (Nj/N)·I(child j)    Gain ratio = Δinfo / (-Σ P(vi) log2 P(vi))
Bootstrap  1 - (1 - 1/N)^N → 0.632
AdaBoost   α = ½ ln((1-ε)/ε);  wrong: w·e^α, right: w·e^-α, then normalize
Regression w1 = σxy/σxx,  w0 = ȳ - w1·x̄;  SST = SSE + SSM;  R² = SSM/SST
PCA        S = covariance; eigenvalues λ = variance of each component
k-means    SSE = ΣΣ dist(ci, x)²;  ci = mean of cluster
Linkage    single = min,  complete = max,  average = Σd/(mi·mj),  Ward = SSE increase
Silhouette s = (b - a)/max(a, b);   TSS = SSE + SSB
```

