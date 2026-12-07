# AI for Engineers - CIE 1 Study Book

M.Tech CSE · Semester 1 · Course MCS216TB (2 credits)
**CIE 1 scope:** Unit I (complete): AI and ML foundations, evolution of AI, intelligent agents and problem solving, ML paradigms, feature engineering, training, validation and testing, evaluation metrics, overfitting, underfitting and regularization; deep learning: ANN review, backpropagation and optimization, CNN, RNN, LSTM and GRU, transfer learning, introduction to attention.

## Sources

| Tag | Source | Type |
|---|---|---|
| [PPT Sx] | facilitator slides "PGAIF unit 1 - Edited" (Mekhala V Purohit, RVCE), slide x; `resources/ai_for_engineers/` | Facilitator |
| [AIMA Sec. x] | S. Russell, P. Norvig, *Artificial Intelligence: A Modern Approach*, 4th ed., Pearson 2020 (syllabus ref. 1); section numbers checked against aima.cs.berkeley.edu/contents.html | Textbook |
| [GBC Sec. x] | I. Goodfellow, Y. Bengio, A. Courville, *Deep Learning*, MIT Press 2016 (syllabus ref. 4); free HTML at deeplearningbook.org | Textbook |
| [Vaswani 2017] | A. Vaswani et al., "Attention Is All You Need", NeurIPS 2017, arXiv:1706.03762 | Paper |

All figures are from the facilitator slides. The worked numericals are the slides' own examples, recomputed by script.

## Contents

- Part A - AI Foundations
  - [1. What AI is and how it evolved](#1-what-ai-is-and-how-it-evolved) · [2. Intelligent agents and problem solving](#2-intelligent-agents-and-problem-solving)
- Part B - Machine Learning Foundations
  - [3. Machine learning paradigms](#3-machine-learning-paradigms) · [4. Features, training, validation and testing](#4-features-training-validation-and-testing) · [5. Model evaluation and performance metrics](#5-model-evaluation-and-performance-metrics) · [6. Overfitting, underfitting and regularization](#6-overfitting-underfitting-and-regularization)
- Part C - Deep Learning
  - [7. Neural networks, backpropagation and optimization](#7-neural-networks-backpropagation-and-optimization) · [8. Convolutional neural networks](#8-convolutional-neural-networks) · [9. RNN, LSTM, GRU](#9-recurrent-networks-rnn-lstm-gru) · [10. Transfer learning and attention](#10-transfer-learning-and-attention)
- [CIE practice paper](#cie-practice-paper) · [Revision appendix](#revision-appendix)

## Coverage map

| Syllabus topic | Sec. | Textbook | Slides |
|---|---|---|---|
| AI and ML foundations; evolution of AI | 1 | AIMA Ch 1 | S3-S19 |
| Intelligent agents and problem solving | 2 | AIMA Ch 2, Sec. 3.1 | S23-S58 |
| ML paradigms | 3 | AIMA Sec. 19.1; GBC Sec. 5.7-5.8 | S59-S83 |
| Feature engineering; training, validation, testing | 4 | AIMA Sec. 19.4, 19.9; GBC Sec. 5.3 | S84-S97 |
| Model evaluation and metrics | 5 | - | S98-S105 |
| Overfitting, underfitting, regularization | 6 | GBC Sec. 5.2, 5.4, Ch 7 | S106-S120 |
| ANN review, backpropagation, optimization | 7 | GBC Ch 6, 8 | S121-S140 |
| CNN | 8 | GBC Ch 9 | S141-S149 |
| RNN, LSTM, GRU | 9 | GBC Ch 10; AIMA Sec. 21.6 | S150-S166 |
| Transfer learning; attention | 10 | AIMA Sec. 21.7.2; GBC Sec. 10.4 | S167-S175 |

---

# Part A - AI Foundations

## 1. What AI Is and How It Evolved

> **Key idea:** AI builds systems that perceive, reason and act toward goals. The field moved from hand-written rules (classical AI) to systems that learn from data (modern AI).

### 1.1 Definitions

**Artificial Intelligence (AI)** uses computers and machines to copy the **problem-solving and decision-making** abilities of humans. **John McCarthy**, who named the field in **1956**, defined AI as "the science and engineering of making intelligent machines, especially intelligent computer programs". A simplified IEEE definition: AI is the ability of a system to **interpret external data, learn from it, and use that knowledge to achieve goals**. [PPT S3-S4]

AI definitions differ on two dimensions: is AI about **thinking** (reasoning) or **acting** (behaviour)? Is success measured against **human performance** or against **rationality** (doing the "right thing" with the information available)? This gives **four approaches**. [AIMA Sec. 1.1]

| | Human-like | Rational |
|---|---|---|
| **Thinking** | thinking humanly: cognitive modelling | thinking rationally: "laws of thought" |
| **Acting** | acting humanly: Turing test | acting rationally: rational agent |

A **rational** AI system consistently takes actions that are **optimal or near-optimal** for its objectives, given its data and rules. [PPT S3]

### 1.2 Acting humanly: the Turing test

**Alan Turing (1950)** proposed the **Turing test**: a human **interrogator** asks written questions; the computer **passes** if the interrogator cannot tell whether a computer or a human answered. [AIMA Sec. 1.1.1; PPT S10-S11]

| Test | Capabilities needed |
|---|---|
| **Turing test** | **natural language processing** (communicate), **knowledge representation** (store what it knows), **automated reasoning** (answer and conclude), **machine learning** (adapt, detect patterns) |
| **Total Turing test** (adds a video signal and a hatch for objects) | all of the above + **computer vision** (perceive objects) + **robotics** (manipulate objects) |

These six capabilities make up most of AI. [PPT S11-S12]

### 1.3 Thinking humanly: cognitive modelling

To claim that a program thinks like a human, we must first know how humans think: by **introspection** (catching our own thoughts), **psychological experiments** (watching a person act) and **brain imaging** (watching the brain). If a program's **input/output and timing behaviour match a human's**, some of its mechanisms may also work in humans. **Cognitive science** joins AI models with psychology experiments to build testable theories of the mind. [AIMA Sec. 1.1.2; PPT S13-S14]

### 1.4 Thinking rationally: the laws of thought

This approach uses **formal logic**. By **1965**, programs could in principle solve any problem written in logical notation. The **logicist** tradition has two obstacles: [AIMA Sec. 1.1.3; PPT S15-S16]
1. It is **hard to write informal knowledge** in formal logic, especially when it is not 100% certain.
2. Solving a problem **in principle** differs from solving it **in practice**: a few dozen facts can use up the computer if the program has no guidance on which step to try first.

### 1.5 Acting rationally: the rational agent

An **agent** perceives and acts. A **rational agent** acts to achieve the **best outcome**, or the best **expected** outcome under uncertainty. Most of modern AI follows this approach. [AIMA Sec. 1.1.4; PPT S17]

It is **more general** than the laws-of-thought approach: correct inference is one way to act rationally, but not the only way. Sometimes no provably correct action exists, yet the agent must act; and some rational actions need no inference: pulling a hand away from a hot stove is a **reflex** that works better than slow deliberation. **Perfect rationality** is impossible in complex worlds (too much computation); **limited rationality** means acting appropriately when there is not enough time to compute everything. [PPT S18]

### 1.6 Foundations of AI

| Discipline | What AI took from it [AIMA Sec. 1.2; PPT S19] |
|---|---|
| philosophy | theories of reasoning and learning; the mind as a physical system |
| mathematics | formal logic, probability, computation |
| economics | decision making, utility |
| neuroscience | how the brain processes information |
| psychology | methods to study the mind |
| computer engineering | the hardware |
| control theory, cybernetics | systems that act on feedback |
| linguistics | structure and meaning of language |

### 1.7 Evolution: classical AI to modern AI

AI moved from **symbolic** methods → **knowledge-based** methods → **probabilistic** methods → **data-driven** methods (machine learning and deep learning). [PPT S6]

| Era | Period | Focus | Example |
|---|---|---|---|
| early AI | 1940-1956 | foundations | Turing test |
| golden years | 1956-1973 | general problem solving | GPS (General Problem Solver) |
| first AI winter | 1974-1980 | funding drop | Lighthill Report |
| expert systems | 1980-1987 | knowledge-based systems | MYCIN |
| second AI winter | 1987-1993 | decline | collapse of Lisp machines |
| ML era | 1993-2011 | learning from data | Deep Blue |
| deep learning | 2012-now | neural networks | AlphaGo, ChatGPT |

[PPT S5] AIMA dates the eras with overlaps, e.g. "expert systems (1969-1986)", "deep learning (2011-present)". [AIMA Sec. 1.3]

| | Classical (symbolic) AI | Modern (data-driven) AI |
|---|---|---|
| knowledge | written by hand as **rules and logic** | **learned from large data** |
| strengths | explainable; needs little data | handles images, speech, text |
| weaknesses | brittle; does not scale to messy real data | needs much data and compute; harder to explain |

**State of the art** [AIMA Sec. 1.4; PPT S6-S7]: systems beat humans at **Go, chess, Jeopardy!** and some speech, vision and diagnosis tasks; **Waymo** autonomous vehicles; legged robots (**Atlas, BigDog**); NASA **Remote Agent**; machine translation in 100+ languages; game AI from **Deep Blue → AlphaGo → AlphaZero** (self-play reinforcement learning).

| Benefits | Risks |
|---|---|
| amplified human intelligence | lethal autonomous weapons |
| automation of dull or dangerous work | surveillance and persuasion |
| faster scientific discovery | biased decision-making |
| economic growth, better healthcare | job loss, more inequality |
| climate and environment solutions | failures in safety-critical systems; AI cyberattacks |

[AIMA Sec. 1.5; PPT S8-S9]

---

## 2. Intelligent Agents and Problem Solving

> **Key idea:** every AI system is an agent: it senses, decides and acts. Agents differ in how much they remember, plan, compare outcomes and learn.

### 2.1 Agents and environments

An **agent** perceives its **environment** through **sensors** and acts on it through **actuators**. A **percept** is what it senses at one instant; the **percept sequence** is everything it has sensed so far. The **agent function** maps a percept sequence to an action; the **agent program** implements it on real hardware. [AIMA Sec. 2.1; PPT S23]

![Fig 2.1 - Agent and environment](img/aie_agent_env.png)
*Fig. 2.1 - An agent interacts with its environment through sensors and actuators. Source: slide [PPT S23].*

**How to read it:** percepts flow from the environment into the agent through its **sensors**; the agent program (the "?" box) chooses an action; **actuators** carry the action back into the environment. The loop then repeats.

- **Human agent:** eyes and ears are sensors; hands, legs and mouth are actuators.
- **Robotic agent:** cameras and infrared range finders are sensors; motors are actuators.
- **Vacuum-cleaner world:** two squares A and B, each clean or dirty; the agent senses its location and whether the square is dirty, and acts **Left, Right or Suck**. [PPT S24]

### 2.2 Rationality and the performance measure

A **performance measure** scores the sequence of environment states that the agent causes. It must measure **what we want in the environment**, not how we think the agent should behave. A **rational agent** selects, for each percept sequence, the action expected to **maximize** the performance measure, given its percepts and built-in knowledge. [AIMA Sec. 2.2.1-2.2.2]

Rational ≠ **omniscient**: an omniscient agent knows the actual outcome; a rational agent maximizes the **expected** outcome. A rational agent also **gathers information** and **learns**; an agent that relies only on its designer's knowledge lacks **autonomy**. [AIMA Sec. 2.2.3]

### 2.3 Task environment: PEAS

The first design step is to describe the **task environment**: **P**erformance measure, **E**nvironment, **A**ctuators, **S**ensors. [AIMA Sec. 2.3.1; PPT S25]

| Agent | Performance | Environment | Actuators | Sensors |
|---|---|---|---|---|
| automated taxi | safe, fast, legal, comfortable trip; maximum profit | roads, traffic, pedestrians, customers | steering, accelerator, brake, signal, horn, display | camera, sonar, speedometer, GPS, odometer, engine sensors, keyboard |
| medical diagnosis | healthy patient, lower costs and lawsuits | patient, hospital, staff | display of questions, tests, diagnoses, treatments, referrals | keyboard entry of symptoms, findings, answers |
| part-picking robot | percentage of parts in correct bins | conveyor belt with parts, bins | jointed arm and hand | camera, joint-angle sensors |
| refinery controller | purity, yield, safety | refinery, operators | valves, pumps, heaters, displays | temperature, pressure, chemical sensors |
| English tutor | student's test score | students, testing agency | display of exercises, suggestions, corrections | keyboard entry |
| social-media recommender | time on platform, clicks, likes, shares | users, devices, content feeds | content ranking, feed updates, notifications | interaction logs, click-through rate, scroll behaviour |

[PPT S25-S29]

### 2.4 Properties of task environments

| Property | Meaning | Example |
|---|---|---|
| **fully vs partially observable** | sensors give the complete relevant state, or not | chess (full) vs taxi (partial) |
| **single vs multi-agent** | one agent, or other agents act too | crossword (single) vs chess (multi, competitive) |
| **deterministic vs nondeterministic** | next state fully set by current state + action, or not | crossword vs taxi |
| **episodic vs sequential** | each decision independent, or decisions affect the future | part-picking (episodic) vs chess (sequential) |
| **static vs dynamic** | the world waits while the agent thinks, or not | crossword vs taxi |
| **discrete vs continuous** | finite states and actions, or continuous values | chess vs taxi |
| **known vs unknown** | the agent knows the outcomes of its actions, or not | - |

[AIMA Sec. 2.3.2] The **hardest** case is partially observable, multi-agent, nondeterministic, sequential, dynamic, continuous and unknown: taxi driving has most of these.

### 2.5 The five agent types

Each type adds one ability to the one before it. [AIMA Sec. 2.4.2-2.4.6; PPT S31]

**1. Simple reflex agent.** Chooses an action from the **current percept only**, with **condition-action (if-then) rules**. Fast, no memory. Works only if the environment is **fully observable**; in a partially observable world it can loop for ever (a vacuum agent that cannot sense its location may move Left for ever). Examples: thermostat, automatic door, smoke detector. [AIMA Sec. 2.4.2; PPT S32-S35]

```
function REFLEX-VACUUM-AGENT([location, status]) returns an action
    if status = Dirty then return Suck
    else if location = A then return Right
    else if location = B then return Left
```

![Fig 2.2 - Simple reflex agent](img/aie_simple_reflex.png)
*Fig. 2.2 - Simple reflex agent. Source: slide [PPT S32].*

**How to read it:** sensors tell the agent "what the world is like now"; the condition-action rules map that straight to "what action I should do now". There is no memory box: the past is ignored.

**2. Model-based reflex agent.** Keeps an **internal state** built from the percept history, so it can track parts of the world it cannot see now. To update the state it needs a **model of the world**: **how the world changes by itself** and **how its own actions change it**. It works in **partially observable** worlds but still uses rules and plans little. Examples: smart thermostat, simple self-driving functions, autonomous drone. [AIMA Sec. 2.4.3; PPT S36-S39]

![Fig 2.3 - Model-based reflex agent](img/aie_model_based.png)
*Fig. 2.3 - Model-based reflex agent. Source: slide [PPT S37].*

**How to read it:** compared with Fig. 2.2, a **state** box and two model boxes ("how the world evolves", "what my actions do") are added. The agent combines the new percept with its stored state to estimate the current world, then applies its rules.

**3. Goal-based agent.** Knowing the current state is not enough; it also needs **goal information** (desirable states). It asks "**what will happen if I do action A?**" and uses **search and planning** to find an action sequence that reaches the goal. It is **flexible**: change the goal and the behaviour changes without new rules. It costs more computation. Examples: path-finding robot, chess program. [AIMA Sec. 2.4.4; PPT S40-S45]

![Fig 2.4 - Goal-based agent](img/aie_goal_based.png)
*Fig. 2.4 - Goal-based agent. Source: slide [PPT S41].*

**How to read it:** the rules box is replaced by "what it will be like if I do action A" and a **goals** box: the agent predicts the result of each action and picks the one that leads toward the goal.

**4. Utility-based agent.** Goals only separate "happy" from "unhappy" states. A **utility function** gives each state a **number** (how desirable it is), and the agent picks the action with the highest **expected utility**. Utility matters when goals **conflict** (speed vs safety) or are **uncertain**. Examples: autonomous car trading off time, safety and fuel; stock-trading agent; smart-home energy manager. [AIMA Sec. 2.4.5; PPT S46-S50]

![Fig 2.5 - Utility-based agent](img/aie_utility_based.png)
*Fig. 2.5 - Utility-based agent. Source: slide [PPT S47].*

**How to read it:** the goals box becomes "**how happy I will be in such a state**": every predicted state gets a utility score, and the best-scoring action is chosen.

**5. Learning agent.** Starts with basic knowledge and **improves through experience**. [AIMA Sec. 2.4.6; PPT S51-S57]

| Part | Job |
|---|---|
| **performance element** | chooses external actions (the whole agent in types 1 to 4) |
| **critic** | compares results with a fixed **performance standard** and gives feedback |
| **learning element** | uses the feedback to **improve** the performance element |
| **problem generator** | suggests **exploratory** actions that give new, informative experience |

It balances **exploration** (try new actions to learn) with **exploitation** (use actions known to work). Examples: recommender systems, Mars rovers, spam filters, voice assistants. Limits: needs much data and compute; can **overfit** to past experience.

![Fig 2.6 - Learning agent](img/aie_learning_agent.png)
*Fig. 2.6 - Learning agent. Source: slide [PPT S52].*

**How to read it:** the critic watches the sensors against the performance standard and sends **feedback** to the learning element; the learning element **changes** the performance element and sets **learning goals** for the problem generator, which proposes experiments for the actuators to try.

| Agent | Uses history? | Uses goal? | Ranks outcomes? | Learns? |
|---|---|---|---|---|
| simple reflex | no | no | no | no |
| model-based | yes (internal state) | no | no | no |
| goal-based | yes | yes | no | no |
| utility-based | yes | yes | yes (utility) | no |
| learning | yes | yes | yes | yes |

### 2.6 Problem-solving agents and search

When the right action is not obvious, the agent must **plan ahead**: find a sequence of actions that forms a **path to a goal state**. Such an agent is a **problem-solving agent** (a kind of goal-based agent), and its computation is **search**. [AIMA Sec. 3.1; PPT S58]

```
Problem-solving phases                                          [AIMA Sec. 3.1]
goal formulation → problem formulation → search (in a model, before acting) → execution

A search problem has
  states (state space) · initial state · goal state(s) · actions in each state ·
  transition model (result of an action) · action cost function
```

| Term | Meaning [PPT S58] |
|---|---|
| search tree | tree form of the problem: **root** = initial state, **edges** = actions, **leaves** = nodes not yet expanded |
| path cost | numeric cost of a path |
| solution | action sequence from the start to a goal |
| optimal solution | the solution with the **lowest path cost** |

```
SCENARIO 2.1   (design an agent for a real task)                [AIMA Ch 2; PPT S25-S57]
A warehouse robot must bring parcels from shelves to a loading bay. Other robots
and people move in the same aisles; its camera cannot see behind shelves; the
manager wants fast delivery but never a collision; parcel locations change daily.

PEAS     P: parcels delivered per hour, zero collisions, battery use
         E: warehouse aisles, shelves, other robots, people, loading bay
         A: wheels/motors, lifting arm, warning light and sound
         S: cameras, lidar, wheel encoders, barcode scanner, battery sensor
Env.     partially observable (behind shelves), multi-agent, nondeterministic,
         sequential, dynamic, continuous
Type     simple reflex fails (cannot see everything → needs internal state);
         goal-based needed to plan routes; speed vs safety CONFLICT → utility-based;
         layouts change daily → add a LEARNING element
Answer   a utility-based learning agent with a world model; its route planning is
         search over the warehouse map.
```

---

# Part B - Machine Learning Foundations

## 3. Machine Learning Paradigms

> **Key idea:** a learning system improves at a task from data. The kind of feedback decides the paradigm: correct answers (supervised), no answers (unsupervised), a few answers (semi-supervised), or rewards (reinforcement).

### 3.1 What machine learning is

**Machine learning (ML)** programs computers to **learn from data**, so that they improve at a task **without being explicitly programmed** for every case. ML is a branch of AI. [PPT S60]

```
Arthur Samuel (1959)   "Field of study that gives computers the ability to learn
                        without being explicitly programmed."
Tom Mitchell (1997)    "A computer program is said to learn from experience E with
                        respect to some task T and some performance measure P, if its
                        performance on T, as measured by P, improves with experience E."
```

**Spam filter:** T = classify email as spam or **ham**; E = previously labelled emails; P = classification accuracy. Merely **storing** a lot of data is **not** ML: the system must **improve** at the task. [PPT S61-S62]

**Why ML** [PPT S62-S64]: it replaces long lists of hand-written rules; solves problems with no known algorithm; **adapts** to new data; finds hidden patterns in large data (**data mining**).

**Traditional programming vs ML** [PPT S123]: a rule-based cancer detector uses rules such as "if tumour size > 5 cm and CA-125 > 35 then likely cancer", but symptoms vary too much for complete rules. An ML model **learns** the pattern from many patients' images, blood markers, age and known diagnosis, then predicts for a new patient.

### 3.2 Supervised learning

The training data has **inputs with their desired outputs (labels)**. The algorithm learns the input → output mapping and predicts outputs for **new, unseen** inputs. Steps: collect labelled data → train → build a predictive model → predict → evaluate. [GBC Sec. 5.7; PPT S66-S70]

![Fig 3.1 - A labelled training set](img/aie_supervised_set.png)
*Fig. 3.1 - A labelled training set for supervised learning (spam classification). Source: slide [PPT S67].*

**How to read it:** every email in the training set carries a **label** (spam or ham, shown by the tick or cross). The model learns from these labelled **instances**, then assigns a label to the **new instance** on the right.

| Task | Predicts | Example |
|---|---|---|
| **classification** | a **category** | spam or ham |
| **regression** | a **number** from input features (**predictors**) | the price of a car |

![Fig 3.2 - Classification and regression](img/aie_class_vs_reg.png)
*Fig. 3.2 - Classification (left) and regression (right). Source: slide [PPT S71].*

**How to read it:** left, two clouds of points of two classes and a straight **decision boundary** between them: classification puts each new point on one side. Right, scattered points and a fitted **regression line**: regression predicts a number on the y-axis for each x.

### 3.3 Unsupervised learning

The data has **no labels**. The algorithm finds **hidden structure** by itself: similarities, groups, relations. Example: a company does not know which customer groups exist; a clustering algorithm finds groups of similar customers. [GBC Sec. 5.8; PPT S72-S77]

| Task | What it does | Example | Algorithms [PPT S77] |
|---|---|---|---|
| **clustering** | groups similar instances | customer segments | k-Means, DBSCAN, hierarchical cluster analysis (HCA) |
| **anomaly / novelty detection** | finds unusual instances | credit-card fraud | one-class SVM, Isolation Forest |
| **visualization, dimensionality reduction** | fewer features, same key information; 2-D/3-D plots | merge car mileage and age into "wear" | PCA, kernel PCA, LLE, t-SNE |
| **association rule learning** | finds relations between attributes | products bought together | Apriori, Eclat |

### 3.4 Semi-supervised learning

The data has **a few labelled** and **many unlabelled** instances: labels are expensive, raw data is cheap. The unlabelled data shows the **structure**; the few labels **name** it. Example: a photo service clusters the same face across photos; you label one photo and it labels the rest. [PPT S78-S79]

![Fig 3.3 - Semi-supervised learning](img/aie_semi_supervised.png)
*Fig. 3.3 - Semi-supervised learning with two features. Source: slide [PPT S79].*

**How to read it:** grey dots are unlabelled; only a few points carry a class (triangles, squares). The new point "×" sits in a dense group of unlabelled points that also holds triangles, so it is classed as a triangle, although its single nearest labelled point might be a square: the unlabelled data revealed the group.

### 3.5 Reinforcement learning

An **agent** interacts with an **environment**: it observes the **state**, takes an **action**, and receives a **reward** (or a **penalty** = negative reward). It learns a **policy** (which action to take in each state) that **maximizes the total reward over time**, not just the immediate reward. Examples: a robot learning to walk; **AlphaGo**. [AIMA Sec. 19.1; PPT S80-S83]

![Fig 3.4 - Reinforcement learning loop](img/aie_rl_loop.png)
*Fig. 3.4 - The reinforcement learning loop. Source: slide [PPT S83].*

**How to read it:** the agent sends an **action** to the environment; the environment responds with the next **state and a reward**; the agent uses them to improve its **policy**, and the loop continues.

| | Supervised | Unsupervised | Reinforcement |
|---|---|---|---|
| data | labelled (x, y) | unlabelled x | experience the agent generates |
| feedback | correct answer per input | none | delayed scalar reward |
| goal | predict y for new x | find structure | maximize long-term reward |
| tasks | classification, regression | clustering, dimensionality reduction | control, games, robotics |
| example | spam filter | customer segments | robot walking, AlphaGo |

```
SCENARIO 3.1   (pick the paradigm)                              [PPT S65-S83]
(a) A bank has 2 million past transactions, each marked fraud or genuine, and
    wants to flag new fraud.
(b) A bank has transactions with NO fraud labels and wants to find odd ones.
(c) An e-commerce site wants to group shoppers for targeted offers.
(d) A drone must learn to hover in wind by trying and failing.
(e) A hospital has 100 labelled X-rays and 50,000 unlabelled ones.

(a) labels exist, output is a category → SUPERVISED classification
(b) no labels, find unusual items → UNSUPERVISED anomaly detection
(c) no labels, find groups → UNSUPERVISED clustering
(d) trial, reward (stays level) / penalty (drifts) → REINFORCEMENT learning
(e) few labels, many unlabelled → SEMI-SUPERVISED learning
```

---

## 4. Features, Training, Validation and Testing

> **Key idea:** a model is only as good as its inputs and as honest as its test. Train on one part of the data, tune on a second part, and judge once on a third part it has never seen.

### 4.1 Feature engineering and representation

A **feature** is a measurable property (age, tumour size, pixel value). **Feature engineering** turns **raw data into useful input features**: a suitable format, keep features that affect the target, create new ones, remove irrelevant or redundant ones, improve accuracy, cut training time. [AIMA Sec. 19.9.2; PPT S85]

**Feature representation**: each record is a tuple **(x, y)**: **x** = attribute set (input features), **y** = class label (target). Classification learns a **target function f: X → Y**. [PPT S86]

```
Feature engineering process                                     [PPT S87]
1. collect raw data
2. handle missing, wrong or inconsistent values
3. transform features            (e.g. log of a skewed value)
4. create new features            (e.g. BMI from height and weight)
5. select relevant features, remove others
6. encode categories (one-hot) and scale numbers (standardization: mean 0, sd 1)
7. feed the prepared data to the algorithm
```

Classical ML needs **manual** feature engineering; deep learning **learns features automatically** from raw data (pixels, words). This is a main difference between them. [PPT S124-S126]

### 4.2 Induction and deduction

A **learning algorithm** finds the model that best fits the relation between attributes and labels. **Induction** = learning a general model from specific training examples. **Deduction** = applying the model to new records to predict their labels. [PPT S89]

### 4.3 Training, validation and test sets

[GBC Sec. 5.3; AIMA Sec. 19.4.1; PPT S90-S93]
- **Training:** the algorithm predicts, computes the **error (loss)**, and adjusts its **parameters** (weights) to reduce it; repeated until a stopping rule.
- **Validation:** checks the model during development on data **not used to fit the parameters**: selects **hyperparameters** (settings learning does not set, such as tree depth or learning rate), compares models, detects **overfitting**.
- **Testing:** measures the **final** model **once**, on data used **neither for training nor for selection**: an estimate of **generalization**.

| | Training | Validation | Testing |
|---|---|---|---|
| purpose | learn parameters | tune and select the model | final performance estimate |
| learns parameters? | yes | no | no |
| selects hyperparameters? | (candidates trained here) | yes | no |
| when | during training | during development | after model selection |
| output | trained model | best configuration | final score |

> **Trap:** if you tune on the test set, the test score becomes **optimistic**, because the test data has already influenced the model. The test set must stay unseen until the end.

### 4.4 Evaluation methods

| Method | How | Weakness / note [PPT S95-S97; AIMA Sec. 19.4.1] |
|---|---|---|
| **holdout** | split into two **disjoint** sets, e.g. **2/3 train, 1/3 test** | depends on one random split; less data to train |
| **random subsampling** | repeat holdout **k** times with new random splits; **average** | records may be tested many times or never |
| **k-fold cross-validation** | split into **k equal folds**; k rounds: train on **k − 1** folds, test on the remaining one; **average** the k scores | each record tested **exactly once**; k = 5 or 10 common |
| **leave-one-out** | k-fold with **k = n** (one record per fold) | most data for training; n rounds of training |

```
SCENARIO 4.1   (an honest evaluation plan)                      [PPT S90-S97]
You have 5,000 labelled MRI scans and must report how well a tumour classifier
will work in a new hospital. You also need to choose the network depth.

Step 1   set aside a TEST set (e.g. 20% = 1,000 scans); do not touch it
Step 2   on the other 4,000: 5-fold cross-validation to compare depths
         (each depth is trained 5 times; average validation score per depth)
Step 3   choose the best depth; retrain on all 4,000 scans
Step 4   evaluate ONCE on the 1,000 test scans → report this score
Why      tuning on folds avoids touching the test set; the single final test
         gives an unbiased estimate of performance on unseen data
```

---

## 5. Model Evaluation and Performance Metrics

> **Key idea:** accuracy is not always the right score. Ask which mistake is more costly, a false alarm or a missed case, and choose the metric that measures that mistake.

**Model evaluation** measures how well a trained model does its task, especially on **unseen data**. Its objectives: measure prediction accuracy; estimate **generalization**; identify correct and incorrect predictions; compare algorithms; check that the model meets application requirements; detect **overfitting and underfitting**. [PPT S99]

| Task | Metrics [PPT S100] |
|---|---|
| classification | accuracy, precision, recall, F1-score, ROC-AUC |
| regression | MAE, MSE, RMSE, R² |
| clustering | silhouette score, Davies-Bouldin index |

### 5.1 Confusion matrix

A **confusion matrix** compares **actual** classes with **predicted** classes. [PPT S101-S103]

| Actual \ Predicted | Positive | Negative |
|---|---|---|
| **Positive** | **TP** (true positive) | **FN** (false negative) |
| **Negative** | **FP** (false positive) | **TN** (true negative) |

Disease test: **TP** = sick, predicted sick; **TN** = healthy, predicted healthy; **FP** = healthy, predicted sick (**false alarm**); **FN** = sick, predicted healthy (**missed detection**). [PPT S103]

### 5.2 Formulas

```
Accuracy    = (TP + TN) / (TP + TN + FP + FN)       overall correctness
Precision   = TP / (TP + FP)        of the cases PREDICTED positive, how many are positive
Recall      = TP / (TP + FN)        of the ACTUAL positives, how many were found
                                    (sensitivity, true positive rate)
F1-score    = 2 × Precision × Recall / (Precision + Recall)     harmonic mean
Specificity = TN / (TN + FP)        true negative rate
```

| Symbol | Meaning |
|---|---|
| TP, TN | correct positive / correct negative predictions |
| FP | false alarm (predicted positive, actually negative) |
| FN | miss (predicted negative, actually positive) |

[PPT S104-S105]

**Why the harmonic mean in F1:** it is low if **either** precision or recall is low, so a model cannot hide a terrible recall behind a perfect precision.

**ROC-AUC:** the area under the curve of true positive rate against false positive rate over all decision thresholds; 1.0 = perfect, 0.5 = random guessing.

### 5.3 Choosing the metric

| Situation | Costly error | Metric |
|---|---|---|
| cancer screening | **missing** a sick patient (FN) | **recall** |
| spam filter | **hiding a real email** (FP) | **precision** |
| both errors matter | - | **F1** |
| balanced classes, equal costs | - | accuracy |

> **Trap:** accuracy misleads on **imbalanced** data. If 99% of emails are ham, a model that always says "ham" scores 99% accuracy but catches no spam: its recall for spam is 0.

### 5.4 Regression metrics

```
MAE  = (1/n) Σ |y − ŷ|                 average absolute error
MSE  = (1/n) Σ (y − ŷ)²                squares errors: punishes large errors more
RMSE = √MSE                            same unit as y
R²   = 1 − Σ(y − ŷ)² / Σ(y − ȳ)²       1 = perfect; 0 = no better than predicting the mean
```

| Symbol | Meaning |
|---|---|
| y, ŷ | actual and predicted value |
| ȳ | mean of the actual values |
| n | number of records |

```
SCENARIO 5.1   (choose the metric)                              [PPT S100-S105]
(a) Airport screening for a rare explosive: 1 bag in 100,000 is dangerous.
(b) An app recommends restaurants; showing a bad one annoys users but missing a
    good one costs little.
(c) A model predicts house prices in rupees.

(a) extreme imbalance → accuracy is useless (always "safe" = 99.999%);
    a missed explosive (FN) is catastrophic → maximize RECALL, accept more false alarms
(b) a bad recommendation is a FALSE POSITIVE → maximize PRECISION
(c) numeric target → regression metrics: RMSE (in rupees, punishes big misses)
    and R² (fraction of price variation explained)
```

---

## 6. Overfitting, Underfitting and Regularization

> **Key idea:** a model should learn the pattern, not the noise. Too simple a model misses the pattern (underfitting); too flexible a model memorizes the noise (overfitting). Regularization pulls a flexible model back toward simplicity.

### 6.1 Generalization and capacity

**Generalization** = predicting well on **new, unseen data**. The **capacity** of a model is its ability to fit many different functions. Two errors matter: **training error** and **test (generalization) error**. [GBC Sec. 5.2; PPT S107]

- **Underfitting:** the model cannot get the **training error** low enough; **capacity is too low**. Example: a straight line through curved data. [PPT S108-S109]
- **Overfitting:** the **gap** between training and test error is **too large**; **capacity is too high**, so the model learns **noise**. Example: a decision tree grown until every training record is correct. [PPT S110-S111]

![Fig 6.1 - Underfitting, good fit, overfitting](img/aie_fit_compare.png)
*Fig. 6.1 - Underfitting, good fit and overfitting on the same data. Source: slide [PPT S113].*

**How to read it:** the dots follow a hill shape. Left, a flat line misses the hill (**too simple**). Middle, a smooth curve follows the hill (**learns the pattern**). Right, a wiggly curve passes through every dot, including the random scatter (**too complex**): it will predict badly between and beyond the dots.

![Fig 6.2 - Underfitting](img/aie_underfit.png)
*Fig. 6.2 - An underfitted model: the straight line fails to capture the curved relationship. Source: slide [PPT S109].*

**How to read it:** the blue dots rise and fall like a hill; the red straight line cuts through them and misses the shape, so the error stays high even on the training points.

![Fig 6.3 - Overfitting](img/aie_overfit.png)
*Fig. 6.3 - An overfitted model fits every training observation, including random variation. Source: slide [PPT S111].*

**How to read it:** the red curve bends to pass through every blue dot, including the random scatter; between the dots it swings wildly, so it will predict new points badly.

| | Underfitting | Good fit | Overfitting |
|---|---|---|---|
| model complexity | too low | right | too high |
| training error | high | low | very low |
| test error | high | low | high |
| bias | high | balanced | low |
| variance | low | balanced | high |
| learns | too little | the pattern | the noise too |

[PPT S112]

### 6.2 Bias and variance

- **Bias:** systematic error from the model's **simplifying assumptions**. High bias → too simple → **underfits**.
- **Variance:** how much the predictions **change when the training data changes**. High variance → too sensitive → **overfits**. [GBC Sec. 5.4; PPT S114]

```
Mean squared error of an estimator = bias² + variance           [GBC Sec. 5.4]
As capacity rises:  bias ↓,  variance ↑  →  test error is U-shaped;
the best capacity is at the bottom of the U (the bias-variance trade-off)
```

**Why the U shape** (the hard part): imagine retraining the same model on many different samples of the data. A very simple model gives almost the **same** wrong curve every time (high bias, low variance). A very flexible model gives a **different** wiggly curve every time, each one chasing its own sample's noise (low bias, high variance). Test error adds both, so it is high at both ends and lowest in between.

| Problem | Fixes [PPT S120] |
|---|---|
| underfitting | more complex model, better features, train longer |
| overfitting | **more data**, **regularization**, pruning (trees), **early stopping**, **dropout**, fewer features |

### 6.3 Regularization

**Regularization** is any change to a learning algorithm meant to **reduce the test error, not the training error**. The common form adds a complexity **penalty** to the loss: [GBC Ch 7; PPT S115]

```
Regularized loss = original loss + λ × penalty(weights)

L1 (Lasso):          penalty = Σ |wᵢ|        → some weights become EXACTLY 0
L2 (Ridge, weight decay): penalty = Σ wᵢ²    → all weights shrink, rarely to 0
```

| Symbol | Meaning |
|---|---|
| λ (lambda) | regularization strength (hyperparameter): 0 = none; large = forces small weights, can underfit |
| wᵢ | model weights |

**Why L1 gives zeros and L2 does not** (the hard part): the L2 penalty w² is very flat near zero, so once a weight is small, pushing it further saves almost nothing; weights shrink but stop short of zero. The L1 penalty |w| charges the **same price per unit** all the way down to zero, so for a weak feature it is cheaper to set the weight exactly to 0. That is why **L1 does feature selection** and gives a **sparse** model. [GBC Sec. 7.1; PPT S116-S119]

| Feature | Original weight | After L1 | After L2 |
|---|---|---|---|
| 1 | 5.0 | 3.8 | 3.5 |
| 2 | 3.0 | 2.1 | 2.0 |
| 3 | 0.8 | **0** | 0.5 |
| 4 | 0.5 | **0** | 0.2 |

[PPT S117, S119] Use **L1 (Lasso** = Least Absolute Shrinkage and Selection Operator) when many features are irrelevant; **L2** when most features contribute.

- **Early stopping:** track the validation error during training; stop when it **starts to rise**, and keep the weights with the lowest validation error. [GBC Sec. 7.8]
- **Dropout:** during training, **randomly switch off** a fraction of neurons at each step, so the network cannot rely on any single neuron and learns more robust features; at test time all neurons are used. [GBC Sec. 7.12]

```
SCENARIO 6.1   (diagnose from the learning numbers)             [PPT S107-S120; GBC Ch 7]
(a) Training accuracy 99%, validation accuracy 71%.
(b) Training accuracy 62%, validation accuracy 60%, on a task where humans get 95%.
(c) Validation loss falls for 20 epochs, then rises while training loss keeps falling.

(a) big train-validation gap → OVERFITTING (high variance)
    → more data, L2 / dropout, smaller model, data augmentation of the same kind
(b) both low and close → UNDERFITTING (high bias)
    → bigger model, better features, train longer, less regularization
(c) the model starts memorizing after epoch 20 → EARLY STOPPING: keep the
    epoch-20 weights
```

---

# Part C - Deep Learning

## 7. Neural Networks, Backpropagation and Optimization

> **Key idea:** a neural network is layers of simple units, each computing a weighted sum and a non-linear activation. Backpropagation tells every weight how much it contributed to the error, and gradient descent nudges it to reduce that error.

### 7.1 Deep learning

**Deep learning (DL)** uses **multi-layer neural networks**. AI ⊃ ML ⊃ DL. Classical ML needs **hand-made features** (tumour size, CA-125, age) fed to a model such as logistic regression; DL takes **raw data** (the ultrasound image) and **learns the features in its layers**. DL needs more data and compute. [PPT S124-S126]

### 7.2 Biological and artificial neuron

A neural network is a **massively parallel distributed processor** of simple units that stores knowledge from experience. Like the brain, it gains knowledge through a **learning process** and stores it in **synaptic weights** (connection strengths); the procedure that sets the weights is the **learning algorithm**. [PPT S127-S128]

![Fig 7.1 - Biological neuron](img/aie_bio_neuron.png)
*Fig. 7.1 - Functional description of a biological neuron. Source: slide [PPT S127].*

**How to read it:** dendrites receive signals (**inputs**); synapses set their **strengths**; the cell body **sums** them; the axon **transforms** the sum into the neuron's **output** to the next cells. The row of boxes underneath is exactly the artificial neuron: inputs → weights → sum → activation → output.

| Biological neuron | Artificial neuron |
|---|---|
| dendrites | inputs |
| synapse | weight |
| soma (cell body) | net input (weighted sum) |
| axon | output (after activation) |

[PPT S129-S131]

```
y_in = b + Σ xᵢ wᵢ          net input (weighted sum + bias)
y    = f(y_in)              output after the activation function f
```

| Symbol | Meaning |
|---|---|
| xᵢ | input i |
| wᵢ | weight of input i |
| b | bias: a weight on a constant input of 1; **shifts** the decision boundary so the neuron can fire even when all inputs are 0 |
| f | activation function |

```
PROBLEM 7.1   (net input)                                       [PPT S132]
x = (0.3, 0.5, 0.6),  w = (0.2, 0.1, −0.3),  no bias.

y_in = 0.3(0.2) + 0.5(0.1) + 0.6(−0.3) = 0.06 + 0.05 − 0.18 = −0.07
```

```
PROBLEM 7.2   (effect of bias)                                  [PPT S132]
x = (0.2, 0.6),  w = (0.3, 0.7).  Find y_in without bias and with b = 0.45.

→ no bias:     y_in = 0.2(0.3) + 0.6(0.7) = 0.06 + 0.42 = 0.48
→ b = 0.45:    y_in = 0.45 + 0.48 = 0.93
Meaning  the bias raises the net input by 0.45 for EVERY input pattern. With a
         firing threshold of, say, 0.5, the neuron fires only with the bias.
```

![Fig 7.2 - Net input problems](img/aie_net_input_q1.jpg)
*Fig. 7.2 - Network for Problem 7.1. Source: slide [PPT S132].*

**How to read it:** three inputs X₁, X₂, X₃ with values 0.3, 0.5, 0.6 feed the output neuron Y through weights 0.2, 0.1 and −0.3; Y adds the three products.

![Fig 7.3 - Net input with bias](img/aie_net_input_q2.jpg)
*Fig. 7.3 - Network for Problem 7.2. Source: slide [PPT S132].*

**How to read it:** two inputs (0.2, 0.6) with weights (0.3, 0.7) feed Y; the extra input fixed at 1 with weight b = 0.45 is the bias.

### 7.3 Activation functions

An activation function decides a neuron's output from its net input. A **linear** activation adds no power: a stack of linear layers is still one linear function. **Non-linear** activations let the network learn non-linear relations. For a net input of 5: ReLU → 5, sigmoid → 0.993, linear → 5. [GBC Sec. 6.2-6.3; PPT S133]

| Function | Formula | Range | Use |
|---|---|---|---|
| linear | f(z) = z | (−∞, ∞) | regression output |
| sigmoid | 1 / (1 + e⁻ᶻ) | (0, 1) | binary output (probability) |
| tanh | (eᶻ − e⁻ᶻ) / (eᶻ + e⁻ᶻ) | (−1, 1) | hidden layers, RNN |
| ReLU | max(0, z) | [0, ∞) | default for hidden layers |
| softmax | e^zᵢ / Σⱼ e^zⱼ | (0, 1), sum = 1 | multi-class output |

Sigmoid and tanh **saturate**: for large |z| their slope is nearly zero, which slows learning (the **vanishing gradient**, Sec. 9.2). ReLU has slope 1 for z > 0, so gradients pass through.

### 7.4 Layers

| Layer | Job [PPT S134-S137] |
|---|---|
| **input** | one neuron per feature (e.g. per pixel); **no computation**, passes the data on |
| **hidden** | weights, biases, activation; **most of the computation**; "deep" = many hidden layers |
| **output** | the prediction: neurons = classes (classification) or outputs (regression); activation sigmoid (binary), softmax (multi-class), linear (regression) |

### 7.5 Backpropagation

A **single-layer perceptron** learns only **linearly separable** problems (not XOR). A **multilayer perceptron (MLP)** with hidden layers learns **non-linear** relations, but then we need a way to train the **hidden** weights, whose "correct" values nobody gives us. **Backpropagation** solves this. [GBC Sec. 6.1, 6.5; PPT S138-S139]

**Backpropagation** computes the **gradient of the loss with respect to every weight** with the **chain rule**, from the output layer **back** to the input; **gradient descent** then updates the weights. [GBC Sec. 6.5]

```
Backpropagation                                                 [PPT S140]
1. initialize weights to small random values
2. forward pass: compute each layer's output up to the prediction
3. compute the error, e.g. E = ½ (t − y)²
4. backward pass: send the error from the output layer back to the hidden
   layers, computing ∂E/∂w for each weight
5. update: w ← w − η · ∂E/∂w          (η = learning rate)
6. repeat for many epochs until the error is small
```

**How the error flows back** (the hard part). Take one output neuron with sigmoid activation, net input z = Σ wᵢxᵢ + b, output y = σ(z), target t, loss E = ½(t − y)². A weight wᵢ affects E only through z and then y, so the chain rule multiplies three local slopes:

```
∂E/∂wᵢ = (∂E/∂y) · (∂y/∂z) · (∂z/∂wᵢ)
       = (y − t) · y(1 − y) ·  xᵢ
         ↑ error   ↑ sigmoid   ↑ input that fed this weight
           size      slope

δ = (y − t) · y(1 − y)          "error signal" of the output neuron
wᵢ ← wᵢ − η δ xᵢ                 b ← b − η δ
Hidden neuron j:  δⱼ = (Σₖ δₖ wⱼₖ) · f′(zⱼ)
                  (the δ values of the next layer, weighted by the connecting
                   weights, times this neuron's own activation slope)
```

| Symbol | Meaning |
|---|---|
| t, y | target and actual output |
| σ, f′ | sigmoid; slope of the activation |
| δ | error signal of a neuron |
| η | learning rate |
| wⱼₖ | weight from hidden neuron j to neuron k in the next layer |

Read the hidden-neuron line as: "a hidden neuron is to blame in proportion to how strongly it fed the neurons that made errors". The same δ formula repeats layer by layer back to the input: that is the "propagation" in backpropagation.

### 7.6 Optimization

Training = finding weights that **minimize the loss**. [GBC Ch 8; GBC Sec. 5.9]

| Method | Update after | Note |
|---|---|---|
| **batch gradient descent** | the **whole** training set | stable but slow on big data |
| **stochastic gradient descent (SGD)** | **each** example | fast, noisy; noise can help escape poor regions |
| **mini-batch gradient descent** | a **small batch** (e.g. 32) | the standard; uses GPU parallelism |
| **momentum** | - | adds part of the previous update: faster in a steady direction, damps oscillation |
| **AdaGrad, RMSProp, Adam** | - | a **separate learning rate per weight** from its gradient history; **Adam** = momentum + RMSProp, the common default |

**Learning rate:** too large → the loss oscillates or diverges; too small → training is very slow or stalls. Other difficulties: **local minima**, **saddle points**, **plateaus**, **vanishing or exploding gradients** in deep networks.

---

## 8. Convolutional Neural Networks

> **Key idea:** instead of connecting every pixel to every neuron, a CNN slides a small filter across the image. The same filter detects the same pattern (an edge, a texture) anywhere in the image, with very few weights.

### 8.1 Why CNNs

A **CNN** is a neural network for **grid-like data**, mainly **images**: classification, object detection, segmentation. A fully connected layer on a 128 × 128 image needs 16,384 weights **per neuron**; a convolution uses a small **filter (kernel)** that **slides** over the image. [GBC Ch 9; PPT S142]

| Idea | Meaning [GBC Sec. 9.2] |
|---|---|
| **sparse interactions** | each output depends only on a small local region |
| **parameter sharing** | the same filter weights are used at every position |
| **equivariance to translation** | if the input shifts, the feature map shifts the same way: an edge detector finds an edge anywhere |

Early layers learn **edges and textures**; deeper layers learn **parts and objects**.

### 8.2 Layers of a CNN

![Fig 8.1 - CNN layers](img/aie_cnn_layers.png)
*Fig. 8.1 - Layers of a CNN. Source: slide [PPT S143].*

**How to read it:** an input image (a chest X-ray) passes through convolution + ReLU layers that produce **feature maps** and pooling layers that shrink them; this repeats (**feature extraction**). The maps are then **flattened** and fed to **fully connected** layers, and a **softmax** output gives a probability for each class (**classification**).

| Layer | Job [PPT S143-S145; GBC Sec. 9.1, 9.3] |
|---|---|
| input | image as height × width × channels (3 for RGB) |
| **convolution** | each filter slides over the input; at each position: **element-wise product and sum** → one value of the **feature map** |
| activation | usually **ReLU** on each value |
| **pooling** | **down-samples**: **max pooling** keeps the largest value per window, **average pooling** the mean; smaller maps, less computation, **invariance to small shifts**; **no parameters** |
| fully connected | flattens the maps and combines the features |
| output | softmax (multi-class) or sigmoid (binary) |

### 8.3 Convolution, padding and stride

**Edge detection:** a filter with positive weights on one side and negative on the other gives a large output where pixel values **change sharply** and zero where the region is **uniform**: it marks **edges**. [PPT S145]

```
PROBLEM 8.1   (vertical edge detection)                         [PPT S145]
6 × 6 image                         3 × 3 vertical-edge filter
3 0 1 2 7 4                         1 0 −1
1 5 8 9 3 1                         1 0 −1
2 7 2 5 1 3                         1 0 −1
0 1 3 1 7 8
4 2 1 6 2 8
2 4 5 2 3 9

Step 1   output size = 6 − 3 + 1 = 4  → 4 × 4
Step 2   top-left value: overlay the filter on the top-left 3 × 3 block
         = 3(1) + 1(1) + 2(1) + 0(0) + 5(0) + 7(0) + 1(−1) + 8(−1) + 2(−1)
         = 6 − 11 = −5
Step 3   slide one column right and repeat, then one row down, ...
Answer   −5  −4   0    8
        −10  −2   2    3
          0  −2  −4   −7
         −3  −2  −3  −16
Meaning  large |values| = strong vertical intensity change (an edge)
```

![Fig 8.2 - Vertical edge detection](img/aie_conv_edge.png)
*Fig. 8.2 - Vertical edge detection: the first output value −5. Source: slide [PPT S145] (from Andrew Ng's course).*

**How to read it:** the shaded 3 × 3 block of the image is multiplied cell by cell with the filter, and the nine products are added; the sum (−5) goes into the top-left cell of the 4 × 4 output.

**Padding:** without padding, an n × n input and an f × f filter give an **(n − f + 1) × (n − f + 1)** output. The output **shrinks** every layer, and **border pixels** are covered less often, so border information is lost. **Padding** adds p rows and columns of zeros around the input: "**same**" padding keeps the size (p = (f − 1)/2 at stride 1); "**valid**" = no padding. [GBC Sec. 9.5; PPT S146-S147]

**Stride (s):** the **step size** of the filter, horizontally and vertically; stride 2 roughly halves the output. [PPT S149]

```
Output size = ⌊(n + 2p − f) / s⌋ + 1                           [PPT S147-S148]
Output depth = number of filters
```

| Symbol | Meaning |
|---|---|
| n | input size (n × n) |
| f | filter size (f × f) |
| p | padding (zeros added on each side) |
| s | stride |
| ⌊ ⌋ | round down |

```
PROBLEM 8.2   (output sizes)                                    [PPT S146-S148]
→ n = 6, f = 3, p = 0, s = 1:  (6 − 3)/1 + 1         = 4 → 4 × 4
→ n = 6, f = 3, p = 1, s = 1:  (6 + 2 − 3)/1 + 1     = 6 → 6 × 6 ("same")
→ n = 7, f = 3, p = 0, s = 2:  ⌊(7 − 3)/2⌋ + 1       = 3 → 3 × 3
```

```
PROBLEM 8.3   (strided convolution)                             [PPT S148]
7 × 7 image                         3 × 3 filter, stride 2
2 3 7 4 6 2 9                        3 4 4
6 6 9 8 7 4 3                        1 0 2
3 4 8 3 8 9 7                       −1 0 3
7 8 3 6 6 3 4
4 2 1 8 3 4 6
3 2 4 1 9 8 3
0 1 3 9 2 1 4

Step 1   output size ⌊(7 − 3)/2⌋ + 1 = 3 → 3 × 3
Step 2   top-left: block rows 1-3, cols 1-3
         = 2(3)+3(4)+7(4) + 6(1)+6(0)+9(2) + 3(−1)+4(0)+8(3)
         = 6+12+28 + 6+0+18 − 3+0+24 = 91
Step 3   move 2 columns right → 100; 2 more → 88; then 2 rows down, ...
Answer   91  100   88
         69   91  117
         44   72   74
Note     the slide prints 83 and 127 in two cells; recomputing the products
         with the printed numbers gives 88 and 117.
```

![Fig 8.3 - Strided convolution](img/aie_conv_stride.png)
*Fig. 8.3 - Strided convolution with stride 2. Source: slide [PPT S148].*

**How to read it:** the shaded 3 × 3 block jumps 2 columns at a time (stride 2) across the 7 × 7 image; each position gives one cell of the 3 × 3 output on the right.

---

## 9. Recurrent Networks: RNN, LSTM, GRU

> **Key idea:** for sequences, the network carries a memory (hidden state) from one step to the next. Plain RNNs forget over long sequences; LSTM and GRU add gates that decide what to keep, so the memory survives.

### 9.1 RNN

An **RNN** processes **sequential data where order matters**: text, speech, time series, music, video. A feed-forward network treats each input independently; an RNN has a **loop**: at step t it takes the input xₜ **and** its previous **hidden state** hₜ₋₁, and produces a new hidden state hₜ and an output yₜ. The hidden state is the **memory**, and the **same weights are shared across all time steps**. [GBC Sec. 10.2; PPT S150-S152]

```
hₜ = tanh(W_hh · hₜ₋₁ + W_xh · xₜ + b)
yₜ = W_hy · hₜ + c
```

| Symbol | Meaning |
|---|---|
| xₜ | input at step t (e.g. one word) |
| hₜ | hidden state (memory) after step t |
| W_hh, W_xh, W_hy | recurrent, input and output weight matrices (shared by all steps) |
| b, c | biases |

![Fig 9.1 - RNN vs feed-forward network](img/aie_rnn_vs_ffnn.png)
*Fig. 9.1 - A recurrent network compared with a feed-forward network. Source: slide [PPT S153].*

**How to read it:** the feed-forward network passes information in one direction only. The RNN has a **loop** from the hidden layer back to itself, so the output at each step depends on the current input **and** what the network saw before.

**Unfolding** the loop over time gives a deep feed-forward graph with one layer per step; it is trained by **backpropagation through time (BPTT)**: run the sequence forward, then backpropagate the error through all the steps. [GBC Sec. 10.1-10.2] Uses: language modelling, translation, speech recognition, stock prediction, chatbots. [PPT S151]

### 9.2 The long-term dependency problem

In BPTT, the gradient that reaches an early step is a **product of many factors**, one per step, each containing W_hh and the tanh slope. [GBC Sec. 10.7; PPT S156-S157]

- Factors mostly **< 1** → the product shrinks exponentially (0.9⁵⁰ ≈ 0.005): **vanishing gradient**. The early steps get almost no learning signal, so links between distant words are never learned.
- Factors mostly **> 1** → the product grows exponentially (1.1⁵⁰ ≈ 117): **exploding gradient**; updates become unstable. Fix: **gradient clipping** (cap the gradient norm). [GBC Sec. 10.11]

**Example** [PPT S156]: "I grew up in **France**. ... I speak fluent **French**." To predict "French", the network must keep "France" for many steps; a plain RNN overwrites its hidden state at every step and loses it.

### 9.3 LSTM

**Long Short-Term Memory (LSTM)**, **Hochreiter and Schmidhuber (1997)**, is a **gated RNN** that learns long-term dependencies. Its key part is a **cell state Cₜ**: a memory line that runs through time with only **element-wise** changes. **Gates** (sigmoid layers, output 0 to 1) control what to **forget**, what to **store** and what to **output**. [GBC Sec. 10.10; AIMA Sec. 21.6.2; PPT S154-S155]

![Fig 9.2 - LSTM cell](img/aie_lstm_cell.png)
*Fig. 9.2 - Architecture of an LSTM cell. Source: slide [PPT S158].*

**How to read it:** the horizontal line along the top is the **cell state**: it passes from Cₜ₋₁ to Cₜ with only a multiply (forget) and an add (new memory). Below it, three sigmoid gates (forget, input, output) and one tanh layer read hₜ₋₁ and xₜ and decide how the cell state changes and what part of it becomes the new hidden state hₜ.

```
[hₜ₋₁, xₜ] = joined vector;  ⊙ = element-wise product;  σ = sigmoid

Forget gate:   fₜ = σ(W_f [hₜ₋₁, xₜ] + b_f)          0 = forget, 1 = keep
Input gate:    iₜ = σ(W_i [hₜ₋₁, xₜ] + b_i)          how much new information to write
Candidate:     C̃ₜ = tanh(W_C [hₜ₋₁, xₜ] + b_C)       the new information itself
Cell update:   Cₜ = fₜ ⊙ Cₜ₋₁ + iₜ ⊙ C̃ₜ               keep part of old + add part of new
Output gate:   oₜ = σ(W_o [hₜ₋₁, xₜ] + b_o)          what part of the memory to show
Hidden state:  hₜ = oₜ ⊙ tanh(Cₜ)                    the output at step t
```

**Why the cell state does not vanish** (the hard part): in a plain RNN, memory passes through a tanh and a weight matrix at **every** step, so the gradient is multiplied again and again. In the LSTM, the cell state moves from Cₜ₋₁ to Cₜ by **multiplying by fₜ and adding** new content. If the forget gate stays near 1, the gradient flows back along the cell state almost unchanged across many steps. The network **learns** when to set fₜ near 1 (remember) and when near 0 (reset).

```
WALK-THROUGH   ("I grew up in France ... I speak fluent ___")   [PPT S156, S160-S161]
→ at "France":  input gate ≈ 1 → write "country = France" into the cell state
→ next steps:   forget gate ≈ 1 for that part → "France" is kept, unchanged
                (other parts of the cell can be updated freely)
→ at "speak fluent": output gate opens that part of the memory → hₜ carries
                "France", and the output layer predicts "French"
→ if a NEW subject appears ("My friend Hans ..."), the forget gate can drop the
  old subject so it does not interfere
```

Uses: NLP, speech recognition, machine translation, time-series forecasting, handwriting recognition, sentiment analysis. [PPT S156]

### 9.4 GRU

The **Gated Recurrent Unit (GRU)**, **Cho et al. (2014)**, is a **simpler alternative to LSTM**: **two gates** (update, reset) and **no separate cell state**; the hidden state alone carries the memory. [PPT S163-S165]

![Fig 9.3 - GRU cell](img/aie_gru_cell.jpeg)
*Fig. 9.3 - GRU architecture. Source: slide [PPT S164].*

**How to read it:** hₜ₋₁ enters from the left; the reset gate rₜ decides how much of it feeds the candidate h̃ₜ; the update gate zₜ blends the old state and the candidate into the new state hₜ.

```
Update gate:   zₜ = σ(W_z [hₜ₋₁, xₜ])
Reset gate:    rₜ = σ(W_r [hₜ₋₁, xₜ])
Candidate:     h̃ₜ = tanh(W [rₜ ⊙ hₜ₋₁, xₜ])
New state:     hₜ = (1 − zₜ) ⊙ hₜ₋₁ + zₜ ⊙ h̃ₜ
```

(Some texts swap the roles of zₜ and 1 − zₜ; the idea is the same.)
- **Update gate:** how much of the old state to keep and how much new content to take; it does the job of the LSTM forget and input gates together.
- **Reset gate:** how much of the past to use when making the candidate; lets the unit **ignore irrelevant history**.

| | LSTM | GRU |
|---|---|---|
| gates | 3: forget, input, output | 2: update, reset |
| state | cell state Cₜ and hidden state hₜ | hidden state hₜ only |
| parameters | more (same hidden size) | fewer |
| speed | slower | faster, less memory |
| when | long, complex sequences; large data | smaller data, faster training |

[PPT S166]

---

## 10. Transfer Learning and Attention

> **Key idea:** transfer learning reuses what a big model already learned, so a small dataset is enough. Attention lets a model look back at every input and weigh the relevant parts, instead of squeezing everything into one fixed vector.

### 10.1 Transfer learning

**Transfer learning** **reuses knowledge** from one task (the **source**) to learn a related task (the **target**). Start from a **pretrained model** trained on a large dataset (e.g. ImageNet) instead of random weights. It helps most when the target has **little data, compute or time**. Used in vision, NLP, speech and medical imaging. [AIMA Sec. 21.7.2; PPT S167]

```
Steps                                                           [PPT S168]
1. select a pretrained model for a related task
2. reuse its early layers (general features: edges, shapes, textures, word patterns)
3. replace the output layer with a new task-specific head
4. freeze the pretrained layers (weights do not change)
5. train only the new layers on the target data
6. (optional) fine-tune: unfreeze some upper layers, train with a SMALL learning rate
7. evaluate on unseen target data
```

![Fig 10.1 - Transfer learning](img/aie_transfer.png)
*Fig. 10.1 - Transfer learning: from a pretrained model to an adapted model. Source: slide [PPT S169].*

**How to read it:** top to bottom: a model **pretrained** on a large source dataset → **reuse** its learned features (keep useful layers) → **add task-specific layers** trained on the target data → the **adapted model** is ready; fine-tuning the pretrained layers is optional.

| Type | Pretrained layers | Trained | Use when |
|---|---|---|---|
| **feature extraction** | frozen | new head only | small target data, similar to the source |
| **fine-tuning** | some or all unfrozen | new head + upper layers | more target data, or a less similar task |

[PPT S170] Example: a model trained on thousands of everyday objects is adapted to classify **roses, sunflowers and tulips**: it keeps the feature layers and trains a new classification layer, instead of learning edges and shapes from scratch. [PPT S171]

**Why a small learning rate when fine-tuning:** the pretrained weights are already good; large updates would destroy the general features learned from millions of images before the new head has learned anything useful.

### 10.2 Attention mechanism

**Problem** [GBC Sec. 10.4; PPT S172-S173]: a classic **encoder-decoder** RNN for translation compresses the whole input sentence into **one fixed-length context vector**. For long sentences this vector cannot hold everything, so quality drops.

**Idea** [PPT S172]: **attention** lets the model **focus on the most relevant parts of the input** for each output. Each input position gets a **weight**; the decoder uses a **weighted sum** of all encoder states, **recomputed at every output step**.

| Term | Meaning [PPT S174; Vaswani 2017] |
|---|---|
| **query (Q)** | what the model is looking for now |
| **key (K)** | a label of each input element, used to measure relevance |
| **value (V)** | the information each input element carries |

```
Attention steps                                                 [PPT S174]
1. get a representation of each input token
2. make a QUERY for the current position, a KEY and a VALUE for each input
3. score each input: compare the query with each key (dot product)
4. normalize the scores with softmax → attention weights (positive, sum to 1)
5. context vector = weighted sum of the values
6. use the context vector to produce the output; repeat for each position

Scaled dot-product attention (Transformers, Unit II)            [Vaswani 2017]
Attention(Q, K, V) = softmax( Q Kᵀ / √d_k ) V
```

| Symbol | Meaning |
|---|---|
| Q, K, V | matrices of queries, keys, values |
| d_k | dimension of the keys |
| √d_k | scaling: stops large dot products from pushing softmax into regions with tiny gradients |

![Fig 10.2 - Attention example](img/aie_attention.png)
*Fig. 10.2 - Illustrative attention weights for the word "it". Source: slide [PPT S175] (the slide marks them as hypothetical weights for explanation).*

```
WALK-THROUGH   ("The cat sat on the mat because it was tired")  [PPT S175]
→ processing "it": the QUERY asks "what does 'it' refer to?"
→ each word offers a KEY; "cat" matches the query best (an animal can be tired),
  "mat" less, "the/on/because" hardly at all
→ softmax turns the scores into weights: cat 0.70, mat 0.12, tired 0.09, sat 0.06,
  The 0.03 (slide's illustrative values; they sum to 1)
→ context vector for "it" = 0.70·V(cat) + 0.12·V(mat) + ... → mostly the VALUE of "cat"
→ so the model treats "it" as the cat; with "because it was soft", the
  weights would shift to "mat"
```

**How to read Fig. 10.2:** each bar is the attention weight that "it" gives to one word: The 3%, cat 70%, sat 6%, mat 12%, tired 9%. The weights sum to 100%, and "cat" takes most of them.

Uses: machine translation, summarization, question answering, speech recognition, image captioning, text generation. Attention is the core of **Transformers** (Unit II). [PPT S172, S175]

```
SCENARIO 10.1   (pick the architecture)                         [PPT S142-S175]
(a) Detect cracks in bridge photos; only 400 labelled photos exist.
(b) Forecast hourly electricity demand from the last 2 weeks of readings.
(c) Translate long legal paragraphs from English to Kannada.
(d) Classify short customer reviews as positive or negative, on a laptop.

(a) images → CNN; tiny dataset → TRANSFER LEARNING: pretrained CNN, freeze the
    base, train a new head (feature extraction); fine-tune later if needed
(b) ordered time series with long history → LSTM (or GRU), trained with BPTT
(c) long input → a fixed context vector fails → encoder-decoder WITH ATTENTION
(d) short sequences, little compute → GRU (fewer parameters, faster)
```

---

# CIE Practice Paper

**Max marks 25 · Answer all questions.** Full answers are in the sections named.

| Q | Question | Marks | See |
|---|---|---|---|
| 1a | Explain the four approaches to AI. Why does modern AI prefer the rational agent? | 5 | Sec. 1 |
| 1b | Write PEAS for a part-picking robot, classify its environment, and choose the agent type. | 5 | Sec. 2 |
| 2a | Define precision, recall and F1. Which metric matters most for a spam filter, and why? | 5 | Sec. 5 |
| 2b | Explain overfitting with the bias-variance trade-off, and how L1 and L2 regularization reduce it. | 5 | Sec. 6 |
| 3 | Explain the LSTM cell with its gates and equations. Why does it avoid the vanishing gradient? | 5 | Sec. 9 |

```
Answer hints
1b   part-picking: episodic, partially observable, single-agent, dynamic, continuous
2a   PRECISION: a false positive hides a real email
3    the cell state is updated by multiply-and-add; a forget gate near 1 lets the
     gradient pass back almost unchanged
```

---

# Revision Appendix

## A. Formula sheet

```
Neuron          y_in = b + Σ xᵢwᵢ;   y = f(y_in)
Activations     sigmoid 1/(1+e⁻ᶻ) (0,1); tanh (−1,1); ReLU max(0,z); softmax e^zᵢ/Σe^zⱼ
Backprop        ∂E/∂wᵢ = (y − t)·y(1 − y)·xᵢ;   w ← w − η ∂E/∂w;   δⱼ = (Σ δₖwⱼₖ)·f′(zⱼ)
Metrics         Acc = (TP+TN)/N;  P = TP/(TP+FP);  R = TP/(TP+FN);  F1 = 2PR/(P+R);
                Spec = TN/(TN+FP)
Regression      MAE = mean|y−ŷ|;  MSE = mean(y−ŷ)²;  RMSE = √MSE;  R² = 1 − SSE/SST
Regularization  loss + λΣ|w| (L1, zeros)  or  loss + λΣw² (L2, shrink)
Bias-variance   MSE = bias² + variance
Convolution     output = ⌊(n + 2p − f)/s⌋ + 1;  same padding p = (f − 1)/2 (s = 1)
RNN             hₜ = tanh(W_hh hₜ₋₁ + W_xh xₜ + b)
LSTM            Cₜ = fₜ⊙Cₜ₋₁ + iₜ⊙C̃ₜ;   hₜ = oₜ⊙tanh(Cₜ)
GRU             hₜ = (1 − zₜ)⊙hₜ₋₁ + zₜ⊙h̃ₜ
Attention       softmax(QKᵀ/√d_k)V
```

## B. Key terms

| Term | One-line meaning |
|---|---|
| rational agent | acts to maximize expected performance |
| PEAS | performance, environment, actuators, sensors |
| simple reflex / model-based / goal-based / utility-based / learning agent | rules on current percept / + internal state / + goals and search / + utility score / + improves from experience |
| search problem | states, initial state, goal, actions, transition model, costs |
| supervised / unsupervised / semi-supervised / reinforcement | labels / no labels / few labels / rewards |
| feature engineering | turning raw data into useful inputs |
| hyperparameter | setting chosen by validation, not learned (depth, learning rate) |
| k-fold cross-validation | k rounds, each fold tested once, average score |
| precision / recall | correctness of predicted positives / coverage of actual positives |
| overfitting / underfitting | memorizes noise / misses the pattern |
| bias / variance | error from simplifying assumptions / sensitivity to the training sample |
| L1 / L2 | sparse weights (feature selection) / small weights |
| dropout | randomly switch off neurons in training |
| backpropagation | chain-rule gradients from output back to input |
| Adam | adaptive per-weight learning rate with momentum |
| convolution / pooling | sliding filter dot product / down-sampling |
| padding / stride | zeros around the input / filter step size |
| BPTT | backpropagation through the unfolded time steps |
| vanishing gradient | gradient shrinks over many steps or layers |
| LSTM / GRU | 3 gates + cell state / 2 gates, no cell state |
| transfer learning | reuse a pretrained model for a new task |
| attention | weighted sum over all inputs, weights from query-key match |

## C. Figure index

| Fig. | File | Topic | Slide |
|---|---|---|---|
| 2.1 | `img/aie_agent_env.png` | agent and environment | S23 |
| 2.2-2.6 | `img/aie_simple_reflex.png`, `aie_model_based.png`, `aie_goal_based.png`, `aie_utility_based.png`, `aie_learning_agent.png` | five agent types | S32-S52 |
| 3.1 | `img/aie_supervised_set.png` | labelled training set | S67 |
| 3.2 | `img/aie_class_vs_reg.png` | classification vs regression | S71 |
| 3.3 | `img/aie_semi_supervised.png` | semi-supervised learning | S79 |
| 3.4 | `img/aie_rl_loop.png` | reinforcement learning loop | S83 |
| 6.1-6.3 | `img/aie_fit_compare.png`, `aie_underfit.png`, `aie_overfit.png` | under-, good and overfitting | S109-S113 |
| 7.1 | `img/aie_bio_neuron.png` | biological neuron | S127 |
| 7.2-7.3 | `img/aie_net_input_q1.jpg`, `aie_net_input_q2.jpg` | net input problems | S132 |
| 8.1 | `img/aie_cnn_layers.png` | CNN layers | S143 |
| 8.2 | `img/aie_conv_edge.png` | vertical edge detection | S145 |
| 8.3 | `img/aie_conv_stride.png` | strided convolution | S148 |
| 9.1 | `img/aie_rnn_vs_ffnn.png` | RNN vs feed-forward | S153 |
| 9.2 | `img/aie_lstm_cell.png` | LSTM cell | S158 |
| 9.3 | `img/aie_gru_cell.jpeg` | GRU cell | S164 |
| 10.1 | `img/aie_transfer.png` | transfer learning | S169 |
| 10.2 | `img/aie_attention.png` | attention example | S175 |
