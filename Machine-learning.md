# Machine Learning

> [Back to pathway](Home) | [Awareness](#awareness) | [Working](#working) | [Practitioner](#practitioner) | [Expert](#expert)

Machine learning involves developing algorithms and models that learn patterns from data to make predictions, classifications, or recommendations without being explicitly programmed. This includes supervised learning, unsupervised learning, model evaluation, and deployment.

* **Awareness**: Show understanding of machine learning fundamentals, different types of algorithms, and when machine learning is appropriate to use.
* **Working**: Apply standard machine learning algorithms to datasets, perform model training and evaluation, and interpret results with guidance.
* **Practitioner**: Independently design end-to-end machine learning solutions, select and tune appropriate algorithms, evaluate model performance rigorously, and understand trade-offs between approaches.
* **Expert**: Lead complex machine learning projects, advance machine learning practices within the organisation, mentor colleagues, and evaluate emerging techniques and architectures.

The table below shows which skill level each grade should be working at within three to six months of starting a new role.

| GDD role level | Trainee | Associate | Data scientist | Principal | Lead | Head |
| --- | --- | --- | --- | --- | --- | --- |
| Typical skill level | Awareness | Working | Practitioner | Practitioner | Expert | Expert |

```mermaid
flowchart LR
	A[Awareness] --> W[Working] --> P[Practitioner] --> E[Expert]
	classDef awareness fill:#E8F1FF,stroke:#3973B9,color:#17324D
	classDef working fill:#E8F7EE,stroke:#3A8F5B,color:#163B25
	classDef practitioner fill:#FFF4D6,stroke:#C68A00,color:#4A3500
	classDef expert fill:#F5E8F7,stroke:#8B4C99,color:#3A2042
	class A awareness
	class W working
	class P practitioner
	class E expert
```

| Colour | Level | Typical emphasis |
| --- | --- | --- |
| Blue | **Awareness** | Understand the fundamentals |
| Green | **Working** | Apply the skill with support |
| Amber | **Practitioner** | Work independently and share knowledge |
| Purple | **Expert** | Lead, guide, and set best practice |

# General Resources

## Machine Learning Libraries

[Scikit-learn Documentation](https://scikit-learn.org/) - The most widely used Python library for traditional machine learning.

[TensorFlow Documentation](https://www.tensorflow.org/learn) - Deep learning framework from Google.

[PyTorch Documentation](https://pytorch.org/docs/stable/index.html) - Popular deep learning framework.

[XGBoost Documentation](https://xgboost.readthedocs.io/) - Highly effective gradient boosting library.

## Foundational Concepts

[YouTube: Machine Learning Crash Course by Google](https://developers.google.com/machine-learning/crash-course) - Free, comprehensive introduction covering both theory and practice.

[Real Python: Machine Learning Learning Path](https://realpython.com/learning-paths/machine-learning-python/) - Structured progression through ML concepts.

## Free Machine Learning Courses and References

* [Kaggle Learn: Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning) - Short, hands-on lessons covering model fitting, validation, and feature engineering.
* [fast.ai: Practical Deep Learning for Coders](https://course.fast.ai/) - Free project-based deep learning course for learners with programming experience.
* [Interpretable Machine Learning](https://christophm.github.io/interpretable-ml-book/) - Free online book covering model interpretation and explainability.

## Cross-References

Machine Learning builds on foundational skills covered elsewhere in this pathway:
* **[[Statistics]]** - Essential foundation; hypothesis testing, probability, and distributions are critical for understanding ML
* **[[Data Analysis and Synthesis]]** - Data quality, cleaning, and exploratory analysis must precede any ML work
* **[[Experimental Design]]** - ML validation approaches (train/test splits, cross-validation) are experimental techniques
* **[[Programming]]** - Solid Python foundations are prerequisite before learning ML frameworks

<a id="awareness"></a>
# 🟦 Awareness

## Machine Learning Fundamentals

[Article: Machine Learning Basics](https://vas3k.com/blog/machine_learning/) - Illustrated guide to ML concepts with intuitive explanations.

[YouTube: What is Machine Learning?](https://www.youtube.com/watch?v=e8Xvt-VJzKw) - Conceptual overview.

## Types of Machine Learning

[Article: Supervised vs Unsupervised Learning](https://towardsdatascience.com/supervised-vs-unsupervised-learning-14f68888e215) - Fundamental distinction between major ML paradigms.

[YouTube: Classification vs Regression](https://www.youtube.com/watch?v=TJveOYw_OPM) - Key problem types explained.

## Common Algorithms Overview

[Article: Popular Machine Learning Algorithms Explained](https://builtin.com/machine-learning/algorithms) - Quick reference guide to common methods.

[Scikit-learn Algorithm Cheat-sheet](https://scikit-learn.org/stable/tutorial/machine_learning_map/index.html) - Visual guide to selecting appropriate algorithms.

## When NOT to Use Machine Learning

**Important:** Not every problem requires machine learning. Consider simpler approaches if:
* Data volume is small (< 100s of examples) — simpler statistical methods often work better
* Problem is simple enough for rule-based logic — maintenance and interpretability suffer with unnecessary ML
* Explainability is critical to stakeholders — black-box models can damage trust in government context
* You don't have domain expertise in the problem — ML amplifies poor understanding
* Data quality is poor — ML will learn noise instead of patterns
* Business/domain rules are well-established — embed these in code instead
* You can't maintain the model in production — complexity brings maintenance costs
* Stakeholders need interpretable results — tree-based or linear models often preferable

[Article: When Machine Learning Fails](https://martinfowler.com/articles/designingMLsystems.html) - Understanding ML limitations and when simpler approaches are better.

<a id="working"></a>
# 🟩 Working

## Supervised Learning: Classification

[Scikit-learn: Classification Algorithms](https://scikit-learn.org/stable/supervised_learning.html#classification) - Practical guide with examples.

[YouTube: Decision Trees Explained](https://www.youtube.com/watch?v=7VeUAPqcuH8) - Simple but powerful algorithm walkthrough.

[Article: Logistic Regression for Binary Classification](https://realpython.com/logistic-regression-python/) - Fundamental classification technique.

[YouTube: Random Forests](https://www.youtube.com/watch?v=BS4AxQVzYvU) - Ensemble learning method.

## Supervised Learning: Regression

[Article: Linear Regression Tutorial](https://realpython.com/linear-regression-in-python/) - Foundation for prediction tasks.

[Scikit-learn: Regression Algorithms](https://scikit-learn.org/stable/supervised_learning.html#regression) - Multiple regression techniques.

[YouTube: Polynomial Regression](https://www.youtube.com/watch?v=4b4MUYve_U8) - Handling non-linear relationships.

## Unsupervised Learning

[Article: K-Means Clustering](https://scikit-learn.org/stable/modules/clustering.html#k-means) - Most popular unsupervised learning method.

[YouTube: Clustering Explained](https://www.youtube.com/watch?v=5I3Hh2vTpFA) - Overview of clustering methods.

[Article: Dimensionality Reduction Techniques](https://towardsdatascience.com/dimensionality-reduction-techniques-with-python-f605142ca51b) - PCA and t-SNE explained.

## Model Evaluation and Validation

[Real Python: Cross-Validation](https://realpython.com/cross-validation/) - Proper evaluation methodology.

[Article: Understanding Precision, Recall, and F1-Score](https://towardsdatascience.com/beyond-accuracy-precision-and-recall-3da06bea9f6c) - Essential classification metrics.

[Scikit-learn: Model Evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html) - Comprehensive reference for metrics and scoring.

[Article: Confusion Matrix Explained](https://towardsdatascience.com/confusion-matrix-machine-learning-e864effc9a1c) - Understanding classification results.

## Hyperparameter Tuning

[Article: Grid Search and Random Search](https://scikit-learn.org/stable/modules/grid_search.html) - Systematic approaches to hyperparameter optimization.

[YouTube: Hyperparameter Tuning in Python](https://www.youtube.com/watch?v=n3FP6HXSaR8) - Practical tuning strategies.

## Training and Deployment Basics

[Article: Training ML Models](https://github.com/google/eng-practices/blob/master/ml/machine-learning-practices.md) - Google's ML engineering practices.

<a id="practitioner"></a>
# 🟨 Practitioner

## Feature Engineering and Selection

[Article: Feature Engineering for ML](https://machinelearningmastery.com/discover-feature-engineering-how-to-engineer-features-and-how-to-get-good-at-it/) - Comprehensive guide to feature creation.

[Scikit-learn Feature Selection](https://scikit-learn.org/stable/modules/feature_selection.html) - Methods for selecting important features.

[Article: Feature Scaling and Normalization](https://scikit-learn.org/stable/modules/preprocessing.html) - Preparing features for algorithms.

## Ensemble Methods

[Article: Boosting and Bagging Explained](https://towardsdatascience.com/ensemble-methods-bagging-boosting-and-stacking-c9214a02810f) - Advanced ensemble techniques.

[XGBoost Tutorial](https://xgboost.readthedocs.io/en/latest/tutorials/index.html) - Industry-leading gradient boosting library.

[LightGBM Documentation](https://lightgbm.readthedocs.io/) - Fast, scalable gradient boosting.

## Deep Learning Fundamentals

[Fast.ai: Practical Deep Learning for Coders](https://course.fast.ai/) - Top-down approach to deep learning.

[TensorFlow: Beginners Guide](https://www.tensorflow.org/tutorials) - Structured deep learning tutorials.

[YouTube: Neural Networks Explained](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_LFPM5gQa) - 3Blue1Brown's excellent series.

## Model Validation and Testing

[Article: Training vs Validation vs Test Sets](https://towardsdatascience.com/train-validation-and-test-sets-72cb40cba9e7) - Proper data splitting strategy.

[Article: Cross-Validation Techniques](https://towardsdatascience.com/cross-validation-explained-evaluating-estimator-performance-e51e5430ff85) - Advanced validation methods.

[Scikit-learn: Validation Curves](https://scikit-learn.org/stable/modules/learning_curves.html) - Diagnosing bias and variance.

## Model Interpretability

[SHAP Documentation](https://shap.readthedocs.io/) - Explaining model predictions using game theory.

[LIME: Local Interpretable Model-agnostic Explanations](https://github.com/marcotcr/lime) - Understanding individual predictions.

[Article: Feature Importance Techniques](https://towardsdatascience.com/explaining-feature-importance-by-example-of-a-random-forest-d9166011959e) - Understanding what models learn.

## Production ML Pipelines

[MLflow Documentation](https://mlflow.org/) - Platform for managing ML lifecycle.

[Kubeflow Documentation](https://www.kubeflow.org/) - Kubernetes-based ML workflows.

[Article: ML System Design](https://ml-system-design-pattern.readthedocs.io/) - Designing production ML systems.

<a id="expert"></a>
# 🟪 Expert

## Advanced Deep Learning Architectures

[Stanford CS231n: CNNs for Visual Recognition](http://cs231n.stanford.edu/) - Convolutional neural networks for computer vision.

[Stanford CS224n: NLP with Deep Learning](https://cs224n.stanford.edu/) - Natural language processing with deep learning.

[Attention is All You Need (Transformer)](https://arxiv.org/abs/1706.03762) - Foundation of modern language models.

## Transfer Learning and Fine-tuning

[Article: Transfer Learning Explained](https://towardsdatascience.com/transfer-learning-from-pre-trained-models-521cee2b750a) - Leveraging pre-trained models.

[Hugging Face Transformers](https://huggingface.co/transformers/) - Pre-trained models for NLP and vision.

## Reinforcement Learning

[OpenAI Spinning Up](https://spinningup.openai.com/) - Introduction to reinforcement learning.

[YouTube: RL Fundamentals](https://www.youtube.com/watch?v=nAmC5o57sHE&list=PLZBaCkFahf2cNICfnDtXo4V6dN6G8IRBk) - Conceptual foundations.

## Responsible AI and Fairness

[Article: Fairness in Machine Learning](https://towardsdatascience.com/fairness-in-machine-learning-7b0b73fb7b61) - Identifying and mitigating bias.

[Fairness Indicators](https://www.tensorflow.org/responsible_ai/fairness_indicators) - Tools for evaluating model fairness.

[Article: Explainability and Transparency](https://christophm.github.io/interpretable-ml-book/) - Free online book on interpretable ML.

## Model Deployment and Monitoring

[Article: Model Serving Strategies](https://towardsdatascience.com/design-patterns-for-machine-learning-model-serving-1ae5cfe01f1b) - Production deployment patterns.

[Prometheus and Grafana](https://prometheus.io/) - Monitoring ML systems.

[Article: Data Drift and Model Monitoring](https://towardsdatascience.com/monitoring-machine-learning-models-in-production-part-1-a7f5f4d0efc1) - Detecting model degradation.

## Governance and Responsible AI at ONS

All machine learning work at ONS must adhere to organisational governance standards:
* Review ONS AI governance policies and ethical guidelines before implementing models
* Ensure compliance with data protection and security standards
* Document assumptions, limitations, and potential biases in models
* Conduct impact assessments for high-stakes models
* See [Data Knowledge Hub](https://officenationalstatistics.sharepoint.com/sites/onswiki/SitePages/Data-Knowledge-Hub.aspx) for current ONS AI and responsible ML guidance

## Practical ML Examples at ONS

Common machine learning applications in ONS context include:
* **Nowcasting** - Predicting economic indicators before official data is available using alternative data sources
* **Survey methodology** - Modeling response propensity to improve survey targeting and reduce bias
* **Data quality classification** - Automated detection of anomalies or errors in large administrative datasets
* **Population estimation** - Predictive models for small-area population estimation and demographic forecasting
* **Text classification** - Analyzing textual responses in surveys or administrative data (with proper safeguarding)

Ensure all applications document their purpose, performance metrics, and limitations clearly.

## Leading and Mentoring

Establish ML practice through:
* Reviewing model development and validation approaches
* Setting standards for reproducibility and documentation
* Teaching ML concepts and techniques
* Evaluating new ML tools and methodologies
* Advising on appropriate use of ML in business contexts
* Ensuring adherence to responsible AI principles and organisational governance
