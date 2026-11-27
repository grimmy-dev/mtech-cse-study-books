# AI for Engineers - CIE 1 Study Book

**Scope:** Unit I (complete): AI and ML foundations, intelligent agents, ML paradigms, model building and evaluation, deep learning up to attention.
**Course:** MCS216TB, 2 credits. Each CIE test is **25 marks**, two tests, reduced to 20 marks. [Syllabus]
**Sources:**
- [AIMA Sec. x] = Russell and Norvig, *Artificial Intelligence: A Modern Approach*, 4th ed., Pearson, 2020 (prescribed ref. 1). Section numbers checked against the authors' contents page (aima.cs.berkeley.edu/contents.html). The book is not free.
- [GBC Sec. x] = Goodfellow, Bengio and Courville, *Deep Learning*, MIT Press, 2016 (prescribed ref. 4). Free to read as HTML at deeplearningbook.org; no PDF is permitted by the publisher contract. Section numbers checked against the book's contents page.
- [PPT Sx] = facilitator slides "PGAIF unit 1 - Edited", slide number x, in `resources/ai_for_engineers/`.
- [Vaswani 2017] = Vaswani et al., "Attention Is All You Need", NeurIPS 2017, arXiv:1706.03762.
- All figures are from the facilitator slides.

| Syllabus topic | Chapter | Textbook |
|---|---|---|
| AI foundations, evolution of AI | 1 | AIMA Ch 1 |
| Intelligent agents and problem solving | 2 | AIMA Ch 2, Sec. 3.1 |
| ML paradigms | 3 | AIMA Sec. 19.1, GBC Sec. 5.7-5.8 |
| Features, training, validation, testing | 4 | AIMA Sec. 19.4, 19.9; GBC Sec. 5.3 |
| Performance metrics | 5 | slides |
| Overfitting, underfitting, regularization | 6 | GBC Sec. 5.2, 5.4, Ch 7 |
| ANN review, backpropagation, optimization | 7 | GBC Ch 6, Ch 8 |
| CNN | 8 | GBC Ch 9, AIMA Sec. 21.3 |
| RNN, LSTM, GRU | 9 | GBC Ch 10, AIMA Sec. 21.6 |
| Transfer learning, attention | 10 | AIMA Sec. 21.7.2, GBC Sec. 10.4 |

---

# Part A - AI Foundations

## 1. What AI Is and How It Evolved

### 1.1 Definitions

**Artificial Intelligence (AI)** uses computers and machines to copy the **problem-solving and decision-making** abilities of humans. John McCarthy, who gave the field its name in **1956**, defined AI as "the science and engineering of making intelligent machines, especially intelligent computer programs". A simplified IEEE definition says AI is the ability of a system to **interpret external data, learn from it, and use that knowledge to achieve goals**. [PPT S3-S4]

AI definitions differ on two dimensions. The first dimension asks whether AI is about **thinking (thought process and reasoning)** or about **acting (behavior)**. The second asks whether we measure success against **human performance** or against **rationality** (doing the "right thing" with the information available). These two dimensions give **four approaches**. [AIMA Sec. 1.1]

| | Human-like | Rational |
|---|---|---|
| **Thinking** | Thinking humanly: cognitive modelling | Thinking rationally: "laws of thought" |
| **Acting** | Acting humanly: Turing test | Acting rationally: rational agent |

A **rational** AI system consistently takes actions that are **optimal or near-optimal** for its objectives, given the data and rules it has. [PPT S3]

### 1.2 Acting humanly: the Turing test

**Alan Turing (1950)** proposed the **Turing test** as an operational definition of intelligence. A human **interrogator** asks written questions through a teletype. The computer **passes** if the interrogator cannot tell whether a computer or a human gives the answers. To pass, the computer needs four capabilities: [AIMA Sec. 1.1.1] [PPT S10-S11]

- **Natural language processing (NLP)**, to communicate in a human language.
- **Knowledge representation**, to store what it knows or hears.
- **Automated reasoning**, to answer questions and draw new conclusions.
- **Machine learning (ML)**, to adapt to new situations and to detect and extrapolate patterns.

The standard test avoids physical contact, because a physical copy of a person is not necessary for intelligence. The **total Turing test** adds a **video signal** (to test perception) and a hatch to pass objects. So it also needs **computer vision** (to perceive objects) and **robotics** (to move and manipulate objects). These six capabilities form most of AI. [PPT S11-S12]

### 1.3 Thinking humanly: cognitive modelling

To say a program thinks like a human, we must first know how humans think. There are three ways: **introspection** (catch our own thoughts as they go by), **psychological experiments** (observe a person in action) and **brain imaging** (observe the brain in action). When a theory of the mind is precise, we can write it as a program. If the program's **input/output and timing behavior match human behavior**, some of its mechanisms may also operate in humans. **Cognitive science** joins computer models from AI with experimental methods from psychology to build testable theories of the mind. [AIMA Sec. 1.1.2] [PPT S13-S14]

### 1.4 Thinking rationally: the laws of thought

This approach uses **formal logic**. Nineteenth-century logicians made a precise notation for statements about objects and their relations. By **1965**, programs could solve any problem stated in logical notation, if a solution existed and time and memory were enough. The **logicist** tradition has two obstacles: [AIMA Sec. 1.1.3] [PPT S15-S16]

1. It is **hard to state informal knowledge** in formal logical terms, especially when the knowledge is not 100% certain.
2. Solving a problem **in principle** differs from solving it **in practice**. A few dozen facts can use all the computer's resources if the program has no guidance on which reasoning step to try first.

### 1.5 Acting rationally: the rational agent

An **agent** is something that **perceives and acts**. A **rational agent** acts to achieve the **best outcome**, or the best expected outcome under uncertainty. This approach is the one AIMA and most of modern AI follow. [AIMA Sec. 1.1.4] [PPT S17]

The rational-agent approach is **more general** than the laws-of-thought approach. Correct inference is one way to act rationally, but it is not the only way. Sometimes no provably correct action exists, but the agent must still act. Some rational actions use no inference at all: pulling a hand away from a hot stove is a **reflex** that works better than a slow, deliberate action. [PPT S18]

**Perfect rationality** (always do the right thing) is not possible in complex environments, because the computation is too large. **Limited rationality** means acting appropriately when there is not enough time to do all the computation. [PPT S18]

### 1.6 Foundations of AI

AI takes ideas from older disciplines: [AIMA Sec. 1.2] [PPT S19]

| Discipline | What AI took from it |
|---|---|
| Philosophy (over 2000 years) | Theories of reasoning and learning; the mind as a physical system |
| Mathematics (over 400 years) | Formal logic, probability, computation |
| Economics | Decision making, utility |
| Neuroscience | How the brain processes information |
| Psychology | Methods to study the human mind |
| Computer engineering | The hardware that makes AI possible |
| Control theory and cybernetics | Systems that act on feedback |
| Linguistics | Structure and meaning of language |

### 1.7 Evolution: classical AI to modern AI

AI moved from **symbolic** methods to **knowledge-based** methods, then to **probabilistic** methods, then to **data-driven** methods (machine learning and deep learning). [PPT S6]

| Era | Period | Focus | Example |
|---|---|---|---|
| Early AI | 1940-1956 | Foundations | Turing test |
| Golden years | 1956-1973 | General problem solving | GPS (General Problem Solver) |
| First AI winter | 1974-1980 | Funding drop | Lighthill Report |
| Expert systems | 1980-1987 | Knowledge-based systems | MYCIN |
| Second AI winter | 1987-1993 | Decline | Collapse of Lisp machines |
| ML era | 1993-2011 | Learning from data | Deep Blue |
| Deep learning | 2012-now | Neural networks | AlphaGo, ChatGPT |

[PPT S5] AIMA dates its eras differently, with overlaps, for example "Expert systems (1969-1986)" and "Deep learning (2011-present)". [AIMA Sec. 1.3]

**Classical AI** (symbolic AI) writes knowledge by hand as **rules and logic** and reasons over it. It is explainable, but it is brittle and does not scale to messy real data. **Modern AI** **learns patterns from large data** with statistical models and neural networks. It handles images, speech and text well, but needs much data and compute and is harder to explain.

### 1.8 State of the art, benefits and risks

Current systems beat humans at **Go, chess, Jeopardy!** and some speech, vision and diagnosis tasks. Examples: **Waymo** autonomous vehicles (10 million miles), legged robots (**Atlas, BigDog**), NASA **Remote Agent** for spacecraft planning, machine translation in 100+ languages, voice assistants near 5% word error rate, recommendation systems, and game AI from **Deep Blue to AlphaGo to AlphaZero** (self-play reinforcement learning). [AIMA Sec. 1.4] [PPT S6-S7]

| Benefits | Risks |
|---|---|
| Amplified human intelligence | Lethal autonomous weapons |
| Automation of dull or dangerous work | Surveillance and persuasion |
| Faster scientific discovery | Biased decision-making |
| Economic growth | Loss of jobs, more inequality |
| Better healthcare | Failures in safety-critical systems |
| Climate and environment solutions | AI-driven cyberattacks |
| Better quality of life | Loss of control, gaps in governance |

[AIMA Sec. 1.5] [PPT S8-S9]

## 2. Intelligent Agents and Problem Solving

### 2.1 Agents and environments

An **agent** perceives its **environment** through **sensors** and acts on it through **actuators** (effectors). A **percept** is what the agent senses at one instant. The **percept sequence** is the full history of what it has sensed. The **agent function** maps any percept sequence to an action; the **agent program** implements this function on a physical system. [AIMA Sec. 2.1, 2.4.1] [PPT S23]

- **Human agent:** eyes and ears are sensors; hands, legs and mouth are actuators.
- **Robotic agent:** cameras and infrared range finders are sensors; motors are actuators.

![Agent and environment](img/aie_agent_env.png)

**Vacuum-cleaner world:** two squares, A and B. Each square is clean or dirty. The agent senses its location and whether the square is dirty. It can move **Left**, **Right** or **Suck**. [PPT S24]

### 2.2 Rationality and the performance measure

A **performance measure** scores the sequence of environment states that the agent's actions cause. It must measure **what we want in the environment**, not how we think the agent should behave. A **rational agent** selects, for each percept sequence, the action that it expects to **maximize its performance measure**, given the percept sequence and its built-in knowledge. Rationality depends on four things: the performance measure, the agent's prior knowledge, the actions available, and the percept sequence to date. [AIMA Sec. 2.2.1-2.2.2]

Rational does not mean **omniscient**. An omniscient agent knows the actual outcome of its actions; a rational agent maximizes **expected** performance. A rational agent also **gathers information** and **learns**. An agent that depends only on its designer's knowledge and not on its own percepts lacks **autonomy**. [AIMA Sec. 2.2.3]

### 2.3 Task environment: PEAS

The first step in agent design is to specify the **task environment** with **PEAS**: **P**erformance measure, **E**nvironment, **A**ctuators, **S**ensors. [AIMA Sec. 2.3.1] [PPT S25]

| Agent | Performance | Environment | Actuators | Sensors |
|---|---|---|---|---|
| Automated taxi | Safe, fast, legal, comfortable trip; maximum profit | Roads, other traffic, pedestrians, customers | Steering, accelerator, brake, signal, horn, display | Camera, sonar, speedometer, GPS, odometer, engine sensors, keyboard |
| Medical diagnosis | Healthy patient, lower costs and lawsuits | Patient, hospital, staff | Display of questions, tests, diagnoses, treatments, referrals | Keyboard entry of symptoms, findings, patient answers |
| Part-picking robot | Percentage of parts in correct bins | Conveyor belt with parts, bins | Jointed arm and hand | Camera, joint angle sensors |
| Refinery controller | Purity, yield, safety | Refinery, operators | Valves, pumps, heaters, displays | Temperature, pressure, chemical sensors |
| English tutor | Student's test score | Students, testing agency | Display of exercises, suggestions, corrections | Keyboard entry |
| Social media recommender | Time on platform, clicks, likes, shares | Users, devices, content feeds | Content ranking, feed updates, push notifications | Interaction logs, click-through rate, scroll behavior |

[PPT S25-S29]

**Practice (AI teacher bot, task: maximize student scores).** One possible answer: **P** = test scores, improvement over time, completion rate; **E** = students, course content, learning platform; **A** = display of lessons and questions, hints, feedback, schedule of revision; **S** = student answers, time per question, quiz results, login activity. [PPT S30 gives the question only]

### 2.4 Properties of task environments

[AIMA Sec. 2.3.2]

| Property | Meaning | Example |
|---|---|---|
| **Fully vs partially observable** | Sensors give the complete relevant state, or not | Chess (full) vs taxi driving (partial) |
| **Single vs multi-agent** | One agent, or other agents also act | Crossword (single) vs chess (multi, competitive) |
| **Deterministic vs nondeterministic (stochastic)** | Next state fully set by current state and action, or not | Crossword vs taxi |
| **Episodic vs sequential** | Each decision is independent, or current decisions affect future ones | Part-picking (episodic) vs chess (sequential) |
| **Static vs dynamic** | Environment does not change, or changes while the agent thinks | Crossword vs taxi |
| **Discrete vs continuous** | Finite distinct states and actions, or continuous values | Chess vs taxi |
| **Known vs unknown** | Agent knows the rules (outcomes of actions), or not | - |

The **hardest case** is partially observable, multi-agent, nondeterministic, sequential, dynamic, continuous and unknown. Taxi driving has most of these properties.

### 2.5 The five agent types

Agent programs differ in how they use percepts and knowledge. There are five basic types, each more capable than the one before. [AIMA Sec. 2.4.2-2.4.6] [PPT S31]

**1. Simple reflex agent.** It selects an action from the **current percept only** and ignores the percept history. It uses **condition-action rules** (if-then). It is fast and needs no memory. It works only if the **environment is fully observable**; in a partially observable world it can loop forever. Examples: thermostat, automatic door, smoke detector. [AIMA Sec. 2.4.2] [PPT S32-S35]

```
function REFLEX-VACUUM-AGENT([location, status]) returns an action
    if status = Dirty then return Suck
    else if location = A then return Right
    else if location = B then return Left
```

![Simple reflex agent](img/aie_simple_reflex.png)

**2. Model-based reflex agent.** It keeps an **internal state** that depends on the percept history, so it tracks the parts of the world it cannot see now. To update the state, it needs a **model of the world**: knowledge of **how the world changes by itself** and **how the agent's actions change it**. This lets it work in **partially observable** environments. It still uses condition-action rules and does little planning. Examples: smart thermostat, simple self-driving functions, autonomous drone. [AIMA Sec. 2.4.3] [PPT S36-S39]

![Model-based reflex agent](img/aie_model_based.png)

**3. Goal-based agent.** Knowing the current state is not always enough to decide what to do. The agent also needs **goal information** that describes desirable states. It considers **future consequences** ("what will happen if I do action A?") and uses **search and planning** to find an action sequence that reaches the goal. It is **flexible**: if the goal changes, the agent does not need new rules. It costs more computation and time. Examples: path-finding robot, chess program. [AIMA Sec. 2.4.4] [PPT S40-S45]

![Goal-based agent](img/aie_goal_based.png)

**4. Utility-based agent.** Goals only separate "happy" from "unhappy" states. A **utility function** gives each state a **number** that measures how desirable it is. The agent selects the action that maximizes **expected utility**. Utility helps when goals **conflict** (speed against safety) and when goals are **uncertain**. Examples: autonomous car that trades off time, safety and fuel; stock trading agent; smart home energy manager. [AIMA Sec. 2.4.5] [PPT S46-S50]

![Utility-based agent](img/aie_utility_based.png)

**5. Learning agent.** It starts with basic knowledge and **improves through experience**. It has four parts: [AIMA Sec. 2.4.6] [PPT S51-S52]

- **Performance element:** selects external actions (this is the whole agent in types 1 to 4).
- **Critic:** compares results against a fixed **performance standard** and gives feedback.
- **Learning element:** uses the critic's feedback to **improve the performance element**.
- **Problem generator:** suggests **exploratory actions** that give new, informative experiences.

The learning agent balances **exploration** (try new actions to learn) against **exploitation** (use known good actions). Examples: recommender systems, Mars rovers, spam filters, voice assistants. Limitations: it needs much data and compute, and it can **overfit** to past experience. [PPT S54-S57]

![Learning agent](img/aie_learning_agent.png)

| Agent | Uses history? | Uses goal? | Ranks outcomes? | Learns? |
|---|---|---|---|---|
| Simple reflex | No | No | No | No |
| Model-based | Yes (internal state) | No | No | No |
| Goal-based | Yes | Yes | No | No |
| Utility-based | Yes | Yes | Yes (utility) | No |
| Learning | Yes | Yes | Yes | Yes |

### 2.6 Problem-solving agents and search

When the correct action is not obvious, the agent must **plan ahead**: consider a sequence of actions that forms a **path to a goal state**. Such an agent is a **problem-solving agent**, a type of **goal-based agent**, and its computation is **search**. [AIMA Sec. 3.1] [PPT S58]

The agent works in four phases: **goal formulation**, **problem formulation** (decide states and actions), **search** (find a sequence of actions in a model before acting), and **execution**. A search problem has: **states** (the state space), an **initial state**, one or more **goal states**, **actions** available in each state, a **transition model** (the result of an action), and an **action cost function**. [AIMA Sec. 3.1.1]

Terms: [PPT S58]
- **Search tree:** tree form of the search problem; the **root** is the initial state; **edges** are actions; **leaf nodes** have no expanded children.
- **Path cost:** a function that gives a numeric cost to each path.
- **Solution:** an action sequence from the start node to a goal node.
- **Optimal solution:** the solution with the **lowest path cost**.

### Exam practice - Part A

1. Explain the four approaches to AI with the 2 x 2 table. Why does modern AI prefer the rational agent approach? (6)
2. List the capabilities needed to pass the Turing test and the total Turing test. (4)
3. Write PEAS for an automated taxi and for a medical diagnosis system. (5)
4. With a diagram, explain the learning agent and its four components. (5)
5. Compare simple reflex and model-based reflex agents. Give one example of each. (5)
6. Classify taxi driving and chess on the six environment properties. (4)

---

# Part B - Machine Learning Foundations

## 3. Machine Learning Paradigms

### 3.1 What machine learning is

**Machine learning (ML)** is the science (and art) of programming computers to **learn from data**, so that they improve on a task **without being explicitly programmed** for every case. ML is a branch of AI. [PPT S60]

- **Arthur Samuel (1959):** "Field of study that gives computers the ability to learn without being explicitly programmed."
- **Tom Mitchell (1997):** "A computer program is said to learn from **experience E** with respect to some **task T** and some **performance measure P**, if its performance on T, as measured by P, improves with experience E."

**Example, spam filter:** T = classify emails as spam or **ham** (not spam); E = previously labelled emails; P = accuracy of classification. Storing a large amount of data is **not** ML; the system must **improve** at a task. [PPT S61-S62]

**Why ML:** it replaces long lists of hand-written rules, solves problems with no known algorithm, **adapts** to new data, and helps humans find hidden patterns in large data (**data mining**). [PPT S62-S64]

**Traditional programming vs ML.** In a rule-based cancer detector, a programmer writes rules such as "if tumour size > 5 cm and CA-125 > 35 then likely cancer". Symptoms vary too much for such rules to be complete. An ML model instead **learns the patterns** from many patients' images, blood markers, age and known diagnosis, then predicts for a new patient. [PPT S123]

### 3.2 Forms of learning

The type of **feedback** decides the form of learning. [AIMA Sec. 19.1] [PPT S65]

**Supervised learning.** The training data has **inputs and their desired outputs**; the outputs are **labels**. The algorithm learns the mapping from input to output, then predicts outputs for **new, unseen** inputs. Steps: collect labelled data, train, build a predictive model, predict, evaluate. Two main tasks: [GBC Sec. 5.7] [PPT S66-S70]

- **Classification:** predict a **category** (spam or ham).
- **Regression:** predict a **number** from input features called **predictors** (price of a car).

**Unsupervised learning.** The data has **no labels**. The algorithm finds **hidden structure** by itself: similarities, groups and relations. Example: a company does not know which customer groups exist; a clustering algorithm finds groups of similar customers. Main tasks: [GBC Sec. 5.8] [PPT S72-S76]

| Task | What it does | Example |
|---|---|---|
| Clustering | Groups similar instances | Customer segments |
| Visualization | Shows high-dimensional data in 2D or 3D | Plot of data groups |
| Dimensionality reduction | Fewer features, same key information | Merge car mileage and age into "wear" |
| Anomaly / novelty detection | Finds unusual instances | Credit card fraud |
| Association rule learning | Finds relations between attributes | Products bought together |

**Semi-supervised learning.** Training data has **a few labelled** and **many unlabelled** instances. Labels are expensive; raw data is cheap. The unlabelled data shows the structure, and the labels name it. Example: a photo service clusters the same face across photos; the user labels one photo and the system labels the rest. [PPT S78]

**Reinforcement learning (RL).** An **agent** interacts with an **environment**. It observes the **state**, selects an **action**, and receives a **reward** (or a **penalty**, a negative reward). It learns a **policy** (which action to select in each state) that **maximizes total reward over time**, not only immediate reward. Examples: a robot learning to walk; **AlphaGo**. [AIMA Sec. 19.1] [PPT S80-S82]

| | Supervised | Unsupervised | Reinforcement |
|---|---|---|---|
| Data | Labelled (x, y) | Unlabelled x | No fixed data set; agent generates experience |
| Feedback | Correct answer for each input | None | Delayed scalar reward |
| Goal | Predict y for new x | Find structure | Maximize long-term reward |
| Tasks | Classification, regression | Clustering, dimensionality reduction | Control, games, robotics |
| Example | Spam filter | Customer segments | Robot walking, AlphaGo |

## 4. Features, Training, Validation and Testing

### 4.1 Feature engineering and representation

A **feature** is a measurable property of an object or event (age, tumour size, pixel value). **Feature engineering** turns **raw data into useful input features**. Its goals are: suitable format for the algorithm, keep the features that affect the target, create new features, remove irrelevant or redundant features, better accuracy, and less training time. [AIMA Sec. 19.9.2] [PPT S85]

**Feature representation** expresses real objects in a structured form. Each record of a classification dataset is a tuple **(x, y)**: **x** is the **attribute set** (input features) and **y** is the **class label** (target). Classification learns a **target function f: X -> Y** that maps an attribute set to one of the class labels. [PPT S86]

Process: [PPT S87]
1. Collect raw data.
2. Handle **missing, wrong or inconsistent values**.
3. **Transform** features (for example, log of a skewed value).
4. **Create** new features with domain knowledge (for example, BMI from height and weight).
5. **Select** relevant features and remove others.
6. **Encode** categories (one-hot encoding) and **scale** numbers (standardization: mean 0, standard deviation 1).
7. Give the prepared data to the algorithm.

Classical ML needs **manual** feature engineering. Deep learning **learns features automatically** from raw data (pixels, words). This is one main difference between the two. [PPT S124-S126]

### 4.2 Building a model: induction and deduction

A **learning algorithm** finds the model that best fits the relation between the attribute set and the class label. **Induction** learns a general model from specific training examples. **Deduction** applies the learned model to new records to predict their labels. [PPT S89]

### 4.3 Training, validation and test sets

[GBC Sec. 5.3] [AIMA Sec. 19.4.1] [PPT S90-S93]

- **Training:** the algorithm sees inputs and targets, makes predictions, computes the **error (loss)**, and adjusts its **parameters** (weights) to reduce the error. It repeats this until a stopping criterion.
- **Validation:** checks the model during development on data **not used to fit the parameters**. We use it to select **hyperparameters** (settings that the learning does not set, for example tree depth or learning rate), compare models, and detect **overfitting**.
- **Testing:** measures the **final** model once, on data used **neither for training nor for selection**. It estimates **generalization** to unseen data.

| | Training | Validation | Testing |
|---|---|---|---|
| Purpose | Learn parameters | Tune and select model | Final performance estimate |
| Learns parameters? | Yes | No | No |
| Selects hyperparameters? | Candidates trained here | Yes | No |
| When | During training | During development | After model selection |
| Output | Trained model | Best configuration | Final score |

If we tune hyperparameters on the test set, the test score becomes **optimistic**, because the test data has influenced the model.

### 4.4 Evaluation methods

**Holdout method.** Split the labelled data into two **disjoint** sets, for example **2/3 training** and **1/3 test**. Train on one, evaluate on the other. Weakness: the result depends on one random split, and less data is left for training. [PPT S95]

**Random subsampling.** Repeat the holdout **k** times with different random splits and **average** the accuracy. [PPT S96]

**k-fold cross-validation.** Split the data into **k equal folds**. In each of k rounds, train on **k - 1 folds** and test on the remaining fold. Each record is used for testing **exactly once**. The final score is the **average** of the k scores. Common values are k = 5 or 10. When k = n (number of records), it is **leave-one-out** cross-validation. Cross-validation uses all data for both training and testing, and it reduces dependence on one split. [AIMA Sec. 19.4.1] [PPT S97]

## 5. Performance Metrics

### 5.1 Metric depends on task

| Task | Metrics |
|---|---|
| Classification | Accuracy, precision, recall, F1-score, ROC-AUC |
| Regression | MAE, MSE, RMSE, R² |
| Clustering | Silhouette score, Davies-Bouldin index |

[PPT S100]

### 5.2 Confusion matrix

A **confusion matrix** compares **actual** classes with **predicted** classes. For a binary problem: [PPT S101-S103]

| Actual \ Predicted | Positive | Negative |
|---|---|---|
| **Positive** | TP (true positive) | FN (false negative) |
| **Negative** | FP (false positive) | TN (true negative) |

Disease example: **TP** = sick, predicted sick. **TN** = healthy, predicted healthy. **FP** = healthy, predicted sick (**false alarm**). **FN** = sick, predicted healthy (**missed detection**).

### 5.3 Formulas

[PPT S104-S105]

```
Accuracy    = (TP + TN) / (TP + TN + FP + FN)
Precision   = TP / (TP + FP)      "of predicted positives, how many are right"
Recall      = TP / (TP + FN)      sensitivity, true positive rate
F1-score    = 2 x Precision x Recall / (Precision + Recall)   harmonic mean
Specificity = TN / (TN + FP)      true negative rate
```

**Which metric when:** accuracy misleads on **imbalanced** data. If 99% of emails are ham, a model that always says "ham" has 99% accuracy and is useless. Use **recall** when a **missed positive is costly** (cancer screening). Use **precision** when a **false alarm is costly** (spam filter that hides real mail). **F1** balances both; the harmonic mean is low if either is low. **ROC-AUC** is the area under the curve of true positive rate against false positive rate over all thresholds; 1.0 is perfect, 0.5 is random guessing.

### 5.4 Regression metrics

For n records with actual y and predicted ŷ, and mean ȳ:

```
MAE  = (1/n) Σ |y - ŷ|
MSE  = (1/n) Σ (y - ŷ)²
RMSE = √MSE                          (same unit as y)
R²   = 1 - Σ(y - ŷ)² / Σ(y - ȳ)²     (1 = perfect, 0 = no better than mean)
```

MSE squares each error, so it punishes large errors more than MAE does.

## 6. Overfitting, Underfitting and Regularization

### 6.1 Generalization and capacity

**Generalization** is the ability to predict well on **new, unseen data**. A good model learns the **underlying pattern**, not the training examples. The **capacity** of a model is its ability to fit many different functions. Two errors matter: **training error** and **test (generalization) error**. [GBC Sec. 5.2] [PPT S107]

- **Underfitting:** the model cannot get the **training error** low enough. Capacity is **too low**. Example: a straight line fitted to curved data. [PPT S108]
- **Overfitting:** the **gap** between training error and test error is **too large**. Capacity is **too high**, so the model learns **noise**. Example: a decision tree that grows until every training record is correct. [PPT S110]

| | Underfitting | Good fit | Overfitting |
|---|---|---|---|
| Model complexity | Too low | Right | Too high |
| Training error | High | Low | Very low |
| Test error | High | Low | High |
| Bias | High | Balanced | Low |
| Variance | Low | Balanced | High |
| Learns | Too little | The pattern | The noise too |

[PPT S112]

![Underfitting](img/aie_underfit.png)

![Overfitting](img/aie_overfit.png)

### 6.2 Bias and variance

**Bias** is the systematic error from the model's **simplifying assumptions**. High bias means the model is too simple, and it **underfits**. **Variance** is how much the predictions **change when the training data changes**. High variance means the model is too sensitive, and it **overfits**. [GBC Sec. 5.4] [PPT S114]

For an estimator, mean squared error = bias² + variance. As capacity increases, bias falls and variance rises. The test error curve is **U-shaped**; the best capacity is at its minimum. This is the **bias-variance trade-off**. [GBC Sec. 5.2, 5.4]

**Fixes:** for underfitting, use a more complex model, better features, or train longer. For overfitting, use **more data**, **regularization**, **pruning** (trees), **early stopping**, **dropout**, or fewer features. [PPT S120]

### 6.3 Regularization

**Regularization** is any change to a learning algorithm that aims to **reduce test error, not training error**. The common form adds a **penalty** for complexity to the loss: [GBC Ch 7] [PPT S115]

```
Regularized loss = Original loss + λ × Penalty(weights)
```

**λ** (lambda) is a hyperparameter. λ = 0 gives no regularization; a large λ forces small weights and can cause underfitting.

**L1 regularization (Lasso).** Penalty = λ Σ |w_i|. It pushes some weights to **exactly zero**, so it does **automatic feature selection** and gives a **sparse** model. Lasso = Least Absolute Shrinkage and Selection Operator. Use it when many features are irrelevant. [GBC Sec. 7.1] [PPT S116-S117]

**L2 regularization (Ridge, weight decay).** Penalty = λ Σ w_i². It **shrinks** all weights toward zero but rarely to exactly zero, so it **keeps all features**. Large weights get a large penalty. Use it when most features contribute. [GBC Sec. 7.1] [PPT S118-S119]

| Feature | Original | After L1 | After L2 |
|---|---|---|---|
| 1 | 5.0 | 3.8 | 3.5 |
| 2 | 3.0 | 2.1 | 2.0 |
| 3 | 0.8 | **0** | 0.5 |
| 4 | 0.5 | **0** | 0.2 |

[PPT S117, S119]

**Early stopping.** Track the validation error during training. Stop when it **starts to rise**, and keep the weights with the lowest validation error. [GBC Sec. 7.8]

**Dropout.** During training, **randomly switch off** a fraction of neurons in each step. The network cannot depend on any single neuron, so it learns more robust features. At test time, all neurons are used. [GBC Sec. 7.12]

### Exam practice - Part B

1. Define ML with Mitchell's definition. Identify T, E and P for a spam filter. (4)
2. Compare supervised, unsupervised and reinforcement learning with one example each. (6)
3. Why do we need separate validation and test sets? Explain k-fold cross-validation. (5)
4. Define the confusion matrix. Give the formulas for accuracy, precision, recall and F1. When does accuracy mislead? (5)
5. Explain overfitting and underfitting with the bias-variance trade-off. (5)
6. Compare L1 and L2 regularization. Which one selects features, and why? (5)

---

# Part C - Deep Learning

## 7. Neural Networks, Backpropagation and Optimization

### 7.1 Deep learning

**Deep learning (DL)** is a family of ML models that use **multi-layer neural networks**. AI contains ML, and ML contains DL. The main difference from classical ML: classical ML needs **hand-made features** (tumour size, CA-125, age) fed to a model such as logistic regression; DL takes **raw data** (the ultrasound image) and **learns the features itself** in its layers. DL needs more data and compute. [PPT S124-S126]

### 7.2 Biological and artificial neuron

A neural network is a **massively parallel distributed processor** of simple units. It stores knowledge from experience. It resembles the brain in two ways: knowledge comes from the environment through a **learning process**, and **synaptic weights** (connection strengths) store the knowledge. The procedure that learns the weights is the **learning algorithm**. [PPT S128]

| Biological neuron | Artificial neuron |
|---|---|
| Dendrites | Inputs with weights (interconnections) |
| Synapse | Weight |
| Soma (cell body) | Net input (weighted sum) |
| Axon | Output |

[PPT S129-S131]

An artificial neuron computes the **net input**, then applies an **activation function** f:

```
y_in = b + Σ x_i w_i        (b = bias)
y    = f(y_in)
```

The **bias** acts like a weight on a constant input of 1. It **shifts** the decision boundary, so the neuron can fire even when all inputs are zero.

**Numerical 1.** Inputs x = (0.3, 0.5, 0.6), weights w = (0.2, 0.1, -0.3), no bias. [PPT S132]

![Net input problem 1](img/aie_net_input_q1.jpg)

```
y_in = 0.3(0.2) + 0.5(0.1) + 0.6(-0.3) = 0.06 + 0.05 - 0.18 = -0.07
```

**Numerical 2.** Inputs x = (0.2, 0.6), weights w = (0.3, 0.7). Find y_in (i) without bias and (ii) with bias b = 0.45. [PPT S132]

![Net input problem 2](img/aie_net_input_q2.jpg)

```
(i)  y_in = 0.2(0.3) + 0.6(0.7) = 0.06 + 0.42 = 0.48
(ii) y_in = 0.45 + 0.48 = 0.93
```

The bias raises the net input by 0.45 for **every** input pattern. With a threshold of, for example, 0.5, the neuron fires only with the bias.

### 7.3 Activation functions

An activation function decides the **output of a neuron** from its net input. A **linear** activation adds no power: a stack of linear layers is still one linear function. **Non-linear** activations let the network learn non-linear relations. For a net input of 5: ReLU gives 5, sigmoid gives 0.993, linear gives 5. [GBC Sec. 6.2-6.3] [PPT S133]

| Function | Formula | Range | Use |
|---|---|---|---|
| Linear | f(z) = z | (-∞, ∞) | Regression output |
| Sigmoid | 1 / (1 + e^-z) | (0, 1) | Binary output (probability) |
| Tanh | (e^z - e^-z)/(e^z + e^-z) | (-1, 1) | Hidden layers, RNN |
| ReLU | max(0, z) | [0, ∞) | Default for hidden layers |
| Softmax | e^z_i / Σ_j e^z_j | (0, 1), sum = 1 | Multi-class output |

Sigmoid and tanh **saturate**: for large |z| their slope is near zero, which slows learning (vanishing gradient). ReLU has slope 1 for z > 0, so gradients flow well.

### 7.4 Layers

A network has one **input layer**, zero or more **hidden layers** and one **output layer**. [PPT S134-S137]
- **Input layer:** one neuron per feature (for example, one per pixel). It does **no computation**; it passes the data on.
- **Hidden layers:** apply weights, biases and an activation. They do **most of the computation**. Their number and size depend on the task. A "deep" network has many hidden layers.
- **Output layer:** gives the prediction. Number of neurons = number of classes (classification) or number of outputs (regression). Its activation depends on the task: sigmoid (binary), softmax (multi-class), linear (regression).

### 7.5 Backpropagation

A **single-layer perceptron** learns only **linearly separable** problems (it cannot learn XOR). A **multilayer perceptron (MLP)** with hidden layers learns **non-linear** relations. To train its hidden weights, we need **backpropagation**. [GBC Sec. 6.1, 6.5] [PPT S139]

**Backpropagation** is a supervised algorithm that computes the **gradient of the loss with respect to every weight** by the **chain rule**, from the output layer **back** to the input layer. **Gradient descent** then uses these gradients to update the weights. [GBC Sec. 6.5]

Steps: [PPT S140]
1. **Initialize** weights to small random values.
2. **Forward pass:** compute each layer's output up to the prediction.
3. **Compute error:** compare prediction and target with a loss (for example E = ½(t - y)²).
4. **Backward pass:** propagate the error from the output layer back to the hidden layers, computing ∂E/∂w for each weight.
5. **Update weights:** w ← w - η ∂E/∂w, where **η** is the **learning rate**.
6. **Repeat** for many **epochs** until the error is small.

For an output neuron with sigmoid activation and E = ½(t - y)², the chain rule gives:

```
∂E/∂w_i = (∂E/∂y)(∂y/∂z)(∂z/∂w_i) = (y - t) · y(1 - y) · x_i
δ = (y - t) · y(1 - y)        so   w_i ← w_i - η δ x_i ,   b ← b - η δ
```

For a hidden neuron, δ is the sum of the δ values of the next layer, weighted by the connecting weights, times its own activation slope. This is how the error "flows back".

### 7.6 Optimization

Training is an **optimization** problem: find weights that minimize the loss. [GBC Ch 8]

- **Batch gradient descent:** gradient over the **whole** training set per update. Stable but slow on big data.
- **Stochastic gradient descent (SGD):** update after **each** example. Fast and noisy; the noise can help escape poor regions. [GBC Sec. 5.9]
- **Mini-batch gradient descent:** update after a **small batch** (for example 32 examples). This is the standard choice; it uses GPU parallelism well.
- **Momentum:** adds a fraction of the previous update to the current one. It speeds movement in a steady direction and damps oscillation.
- **Adaptive methods (AdaGrad, RMSProp, Adam):** give each weight its **own learning rate** from the history of its gradients. **Adam** combines momentum with RMSProp and is a common default.

**Learning rate:** too large → loss oscillates or diverges; too small → training is very slow or stops in a poor region. Other problems: **local minima**, **saddle points**, **plateaus** and **vanishing or exploding gradients** in deep networks.

## 8. Convolutional Neural Networks

### 8.1 Why CNNs

A **convolutional neural network (CNN)** is a neural network for **grid-like data**, mainly **images**. It is used for image classification, object detection and segmentation. A fully connected layer on a 128 x 128 image needs 16384 weights per neuron. A convolution uses a small **filter (kernel)** that **slides over** the image. [GBC Ch 9] [PPT S142]

Three ideas make CNNs efficient: [GBC Sec. 9.2]
- **Sparse interactions:** each output depends only on a small local region.
- **Parameter sharing:** the same filter weights are used at every position.
- **Equivariance to translation:** if the input shifts, the feature map shifts the same way. A filter that detects an edge detects it anywhere.

The first layers learn **edges and textures**; deeper layers learn **parts and objects**.

### 8.2 Layers of a CNN

[PPT S143]

![CNN layers](img/aie_cnn_layers.png)

1. **Input:** image as a matrix (height x width x channels; 3 channels for RGB).
2. **Convolution layer:** each filter slides over the input. At each position it computes an **element-wise product and sum** (dot product), which gives one value of the **feature map**. [GBC Sec. 9.1] [PPT S144-S145]
3. **Activation:** usually **ReLU**, applied to each value.
4. **Pooling layer:** **down-samples** the feature map. **Max pooling** keeps the largest value in each window; **average pooling** keeps the mean. Pooling reduces size and computation and makes the features **invariant to small translations**. [GBC Sec. 9.3]
5. **Fully connected layer:** flattens the maps and combines the features.
6. **Output layer:** softmax (multi-class) or sigmoid (binary).

### 8.3 Convolution, padding and stride

**Edge detection.** A filter with positive weights on one side and negative weights on the other gives a large output where the pixel values change sharply, and zero where the region is uniform. So it marks **edges**. [PPT S145]

**Padding.** Without padding, an n x n input and f x f filter give an **(n - f + 1) x (n - f + 1)** output. The output shrinks at each layer, and border pixels are used less often, so **border information is lost**. **Padding** adds p rows and columns of zeros around the input. "**Same**" padding keeps the size (p = (f - 1)/2 when the stride is 1); "**valid**" means no padding. [GBC Sec. 9.5] [PPT S146-S147]

**Stride (s)** is the **step size** of the filter, horizontally and vertically. A stride of 2 halves the output size. [PPT S149]

**Output size formula:**

```
Output = ⌊(n + 2p - f) / s⌋ + 1
```

[PPT S147-S148]

| n | f | p | s | Output |
|---|---|---|---|---|
| 6 | 3 | 0 | 1 | (6 - 3)/1 + 1 = **4** → 4 x 4 |
| 6 | 3 | 1 | 1 | (6 + 2 - 3)/1 + 1 = **6** → 6 x 6 ("same") |

[PPT S146-S147] The **depth** of the output = number of filters. Pooling layers have **no parameters**.

## 9. Recurrent Networks: RNN, LSTM, GRU

### 9.1 RNN

A **recurrent neural network (RNN)** processes **sequential data where order matters**: text, speech, time series, music, video. A feed-forward network treats each input independently. An RNN has a **loop**: at each time step t it takes the current input x_t **and** its previous **hidden state** h_{t-1}, and it produces a new hidden state h_t and an output y_t. The hidden state acts as **memory**. The **same weights are shared across all time steps**. [GBC Sec. 10.2] [PPT S150-S152]

```
h_t = tanh(W_hh h_{t-1} + W_xh x_t + b)
y_t = W_hy h_t + c
```

![RNN vs feed-forward network](img/aie_rnn_vs_ffnn.png)

**Unfolding** the loop over time gives a deep feed-forward graph with one layer per time step. We train it with **backpropagation through time (BPTT)**: run the sequence forward, then backpropagate the error through all the time steps. [GBC Sec. 10.1-10.2]

Uses: language modelling, translation, speech recognition, stock prediction, chatbots. [PPT S151]

### 9.2 The long-term dependency problem

In BPTT, the gradient for an early time step is a **product of many factors** (one per time step), each with W_hh and the tanh slope. [GBC Sec. 10.7] [PPT S157]

- If the factors are mostly **less than 1**, the product shrinks exponentially: **vanishing gradient**. The network cannot learn links between distant steps.
- If the factors are mostly **greater than 1**, the product grows exponentially: **exploding gradient**. Updates become unstable. **Gradient clipping** (limit the gradient norm) fixes this. [GBC Sec. 10.11]

Example: "I grew up in **France**. ... I speak fluent **French**." To predict "French", the network must keep "France" for many steps. A plain RNN overwrites its hidden state at every step, so it loses such information. [PPT S156]

### 9.3 LSTM

**Long Short-Term Memory (LSTM)** was introduced by **Hochreiter and Schmidhuber (1997)**. It is a **gated RNN** that learns long-term dependencies. Its key idea is a **cell state C_t**: a memory line that runs through time with only **element-wise** changes. **Gates** (sigmoid layers with output 0 to 1) control what to **forget**, what to **store** and what to **output**. Because the cell state updates **additively**, gradients flow back over many steps without vanishing. [GBC Sec. 10.10] [AIMA Sec. 21.6.2] [PPT S155]

![LSTM cell](img/aie_lstm_cell.png)

Equations ([h_{t-1}, x_t] is the joined vector; ⊙ is element-wise product; σ is sigmoid):

```
Forget gate:     f_t = σ(W_f [h_{t-1}, x_t] + b_f)
Input gate:      i_t = σ(W_i [h_{t-1}, x_t] + b_i)
Candidate:       C̃_t = tanh(W_C [h_{t-1}, x_t] + b_C)
Cell update:     C_t = f_t ⊙ C_{t-1} + i_t ⊙ C̃_t
Output gate:     o_t = σ(W_o [h_{t-1}, x_t] + b_o)
Hidden state:    h_t = o_t ⊙ tanh(C_t)
```

Working: [PPT S160-S161]
1. **Input:** x_t, h_{t-1} and C_{t-1} enter the cell.
2. **Forget gate** decides what to discard from C_{t-1} (f_t = 0: forget all; 1: keep all). Example: a new subject appears, so forget the old subject's gender.
3. **Input gate** decides which new values to store; tanh makes the **candidate** values C̃_t.
4. **Cell update:** keep part of the old memory, add part of the new.
5. **Output gate** decides what part of the cell to expose.
6. **Hidden state** h_t = filtered cell content; it is the output at step t.
7. C_t and h_t go to the next time step.

Uses: NLP, speech recognition, machine translation, time-series forecasting, handwriting recognition, sentiment analysis. [PPT S156]

### 9.4 GRU

The **Gated Recurrent Unit (GRU)** was introduced by **Cho et al. (2014)** as a **simpler alternative to LSTM**. It has **two gates** (update and reset) and **no separate cell state**; the hidden state alone carries memory. [PPT S163]

![GRU cell](img/aie_gru_cell.jpeg)

```
Update gate:   z_t = σ(W_z [h_{t-1}, x_t])
Reset gate:    r_t = σ(W_r [h_{t-1}, x_t])
Candidate:     h̃_t = tanh(W [r_t ⊙ h_{t-1}, x_t])
New state:     h_t = (1 - z_t) ⊙ h_{t-1} + z_t ⊙ h̃_t
```

Some texts swap the roles of z_t and 1 - z_t; the idea is the same.

- **Update gate** decides how much of the old state to keep and how much new content to take. It does the job of the LSTM forget and input gates together.
- **Reset gate** decides how much of the past to use when making the candidate. It lets the unit **ignore irrelevant history**.

[PPT S165]

| | LSTM | GRU |
|---|---|---|
| Gates | 3: forget, input, output | 2: update, reset |
| State | Cell state C_t and hidden state h_t | Hidden state h_t only |
| Parameters | More at the same hidden size | Fewer |
| Speed | Slower | Faster, less memory |
| When | Long, complex sequences; large data | Smaller data, faster training |

[PPT S166]

## 10. Transfer Learning and Attention

### 10.1 Transfer learning

**Transfer learning** **reuses knowledge** learned on one task (the **source task**) to improve learning on a related task (the **target task**). We start from a **pretrained model** trained on a large dataset (for example, ImageNet for images) instead of random weights. It helps most when the target task has **little data, little compute or little time**. Used in vision, NLP, speech and medical imaging. [AIMA Sec. 21.7.2] [PPT S167]

Steps: [PPT S168]
1. **Select** a pretrained model for a related task.
2. **Reuse** its early layers, which learned general features (edges, shapes, textures, or word patterns).
3. **Replace** the output layer with a new task-specific head.
4. **Freeze** the pretrained layers so their weights do not change.
5. **Train** only the new layers on the target data.
6. **Fine-tune** (optional): unfreeze some upper layers and train with a **small learning rate**.
7. **Evaluate** on unseen target data.

![Transfer learning](img/aie_transfer.png)

| Type | Pretrained layers | Trained | Use when |
|---|---|---|---|
| **Feature extraction** | Frozen | New head only | Small target data, similar to source |
| **Fine-tuning** | Some or all unfrozen | New head + upper layers | More target data, or task less similar |

[PPT S170]

Example: a model trained on thousands of everyday objects is adapted to classify **roses, sunflowers and tulips**. It keeps the feature-extraction layers and trains a new classification layer on flower images. It does not learn edges and shapes from the beginning. [PPT S171]

### 10.2 Attention mechanism

**Problem.** A classic **encoder-decoder** RNN for translation compresses the whole input sentence into **one fixed-length context vector**. For long sentences, this vector cannot hold all the information, so quality drops. [GBC Sec. 10.4] [PPT S172-S173]

**Idea.** **Attention** lets the model **focus on the most relevant parts of the input** for each output. It gives each input position a **weight**; the decoder uses a **weighted sum** of all encoder states, recomputed at every output step. Words that matter more get more weight. [PPT S172]

**Query, key, value.** [PPT S174] [Vaswani 2017]
- **Query (Q):** what the model is looking for now.
- **Key (K):** a label of each input element, used to measure relevance.
- **Value (V):** the information each input element holds.

Steps:
1. Get a representation of each input token.
2. Make the **query** for the current position, and a **key** and **value** for each input.
3. **Score** each input: compare the query with each key (dot product).
4. **Normalize** the scores with **softmax** to get **attention weights** (positive, sum to 1).
5. **Context vector** = weighted sum of the values.
6. Use the context vector to produce the output.
7. Repeat for each output position.

**Scaled dot-product attention** (used in Transformers, Unit II): [Vaswani 2017]

```
Attention(Q, K, V) = softmax(Q Kᵀ / √d_k) V
```

Division by √d_k (d_k = key dimension) stops large dot products from pushing softmax into regions with tiny gradients.

**Example.** In "The cat sat on the mat because **it** was tired", attention gives "it" a high weight on "**cat**", which resolves the reference. [PPT S175]

![Attention example](img/aie_attention.png)

Uses: machine translation, text summarization, question answering, speech recognition, image captioning, text generation. Attention is the core of **Transformers**. [PPT S172, S175]

### Exam practice - Part C

1. Calculate the net input for x = (0.3, 0.5, 0.6), w = (0.2, 0.1, -0.3). Repeat with bias 0.45 and explain the effect of bias. (4)
2. Explain backpropagation with its steps and the weight update rule. (6)
3. Give the formula for the output size of a convolution. Show the output size for a 6 x 6 input and a 3 x 3 filter, with p = 0 and with p = 1. (4)
4. Explain the layers of a CNN. Why do we need padding and stride? (6)
5. What is the vanishing gradient problem in RNNs? How does LSTM solve it? Draw the LSTM cell. (6)
6. Compare LSTM and GRU. (4)
7. What is transfer learning? Compare feature extraction and fine-tuning. (5)
8. Why is attention needed in encoder-decoder models? Explain query, key and value. (5)

---

# Sample CIE Paper (25 marks)

1. a) Explain the four approaches to AI. (5)
   b) Write PEAS for a part-picking robot and classify its environment. (5)
2. a) Define precision, recall and F1. Which metric matters most for a spam filter, and why? (6)
   b) Explain overfitting and how L1 and L2 regularization reduce it. (4)
3. a) Explain the LSTM cell with its gates and equations. (5)

Hint for 2a: **precision** matters most, because a false positive hides a real email.

---

# Appendix: Revision Notes

**AI approaches:** thinking/acting x human/rational. Turing test needs NLP, knowledge representation, reasoning, ML; total test adds vision and robotics. Rational agent = maximize expected performance; limited rationality when time is short.

**Agents:** agent = sensors + actuators; PEAS. Environment: observable, agents, deterministic, episodic, static, discrete, known. Types: simple reflex (current percept, rules) → model-based (internal state + world model) → goal-based (search, planning) → utility-based (utility number, trade-offs) → learning (performance element, critic, learning element, problem generator). Problem-solving agent = goal-based agent that uses search.

**ML:** Mitchell T, E, P. Supervised (labels; classification, regression), unsupervised (clustering, dimensionality reduction, anomaly, association), semi-supervised (few labels), RL (agent, state, action, reward, policy).

**Data split:** train → parameters; validation → hyperparameters; test → final score once. Holdout 2/3-1/3; random subsampling; k-fold CV (each record tested once).

**Metrics:** Acc = (TP+TN)/N; P = TP/(TP+FP); R = TP/(TP+FN); F1 = 2PR/(P+R); Spec = TN/(TN+FP). Imbalanced data → not accuracy. MAE, MSE, RMSE, R².

**Fit:** underfit = high bias, high train and test error; overfit = high variance, low train error, high test error. L1 (|w|) → zeros, feature selection; L2 (w²) → shrink all. Early stopping, dropout.

**ANN:** y_in = b + Σ x_i w_i; activation sigmoid (0,1), tanh (-1,1), ReLU max(0,z), softmax (multi-class). Backprop: forward, error, backward (chain rule), w ← w - η ∂E/∂w. Optimizers: batch, SGD, mini-batch, momentum, Adam.

**CNN:** conv → ReLU → pool → FC → output. Output = ⌊(n + 2p - f)/s⌋ + 1. Sparse interactions, parameter sharing, translation equivariance.

**RNN:** h_t = tanh(W h_{t-1} + U x_t + b); BPTT; vanishing/exploding gradient. LSTM: 3 gates + cell state, additive update. GRU: 2 gates (update, reset), no cell state.

**Transfer learning:** pretrained model; feature extraction (freeze) vs fine-tuning (unfreeze, small η).

**Attention:** fixed context vector is a bottleneck → weighted sum over all inputs. softmax(QKᵀ/√d_k)V.
