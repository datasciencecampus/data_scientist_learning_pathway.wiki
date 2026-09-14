# Statistics

> [Back to pathway](Home) | [Awareness](#awareness) | [Working](#working) | [Practitioner](#practitioner) | [Expert](#expert)

Statistics involves applying mathematical and probabilistic methods to data to understand patterns, make inferences, and validate hypotheses about populations based on samples.

## Cross-References

Statistics is foundational to many other data science skills:
* **[[Experimental Design]]** - Relies directly on statistical testing and hypothesis evaluation
* **[[Machine Learning]]** - Understanding probability, distributions, and statistical foundations critical for model evaluation
* **[[Data Analysis and Synthesis]]** - Statistical summaries and inference are core data analysis techniques
* **[[Problem Resolution (Data)]]** - Statistical troubleshooting helps diagnose data quality and pipeline issues

* **Awareness**: Show understanding of fundamental statistical concepts, probability distributions, and the difference between descriptive and inferential statistics.
* **Working**: Apply statistical methods to test hypotheses, perform descriptive analysis, and interpret results with guidance from more experienced practitioners.
* **Practitioner**: Independently design and conduct rigorous statistical analyses, select appropriate methods for different data scenarios, and advise others on statistical approaches.
* **Expert**: Lead statistical strategy across projects, mentor colleagues, advance statistical understanding within the organisation, and evaluate novel statistical methodologies.

The table below shows which skill level each grade should be working at within three to six months of starting a new role.

| GDD role level | Trainee | Associate | Data scientist | Principal | Lead | Head |
| --- | --- | --- | --- | --- | --- | --- |
| Typical skill level | Awareness | Working | Practitioner | Expert | Expert | Expert |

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

## Foundational Statistics Concepts

[Khan Academy: Statistics and Probability](https://www.khanacademy.org/math/statistics-probability) - Comprehensive, free, interactive introduction to statistics fundamentals.

[YouTube: StatQuest with Josh Starmer](https://www.youtube.com/c/joshstarmer) - Excellent visual explanations of statistical concepts using animations. Highly recommended for intuition-building.

[Brilliant: Statistics Fundamentals](https://brilliant.org/courses/statistics/) - Interactive course with problem-solving approach.

## Key Topics Across All Levels

[Learning Hub: Introduction to Statistics and Data Analysis](https://learninghub.ons.gov.uk/course/view.php?id=1300)

[Real Python: Statistics Module](https://realpython.com/python-statistics/) - Brief introduction to Python's built-in statistics module.

## Free Statistics and Causal Inference Resources

* [OpenIntro Statistics](https://www.openintro.org/book/os/) - Free textbook with exercises covering introductory statistics and inference.
* [Seeing Theory](https://seeing-theory.brown.edu/) - Interactive visual explanations of probability, distributions, inference, and regression.
* [Causal Inference: The Mixtape](https://mixtape.scunning.com/) - Free online book introducing causal inference concepts and methods.

## Responsible Use of Statistics at ONS

Statistical work at ONS must adhere to organisational standards and ethical principles:
* Follow [Code of Practice for Statistics](https://www.statisticsauthority.gov.uk/code-of-practice/) from the UK Statistics Authority
* Ensure transparency about data sources, methods, and limitations
* Document assumptions and potential biases in analyses
* Consider impacts of statistical findings on different groups
* See [Data Knowledge Hub](https://officenationalstatistics.sharepoint.com/sites/onswiki/SitePages/Data-Knowledge-Hub.aspx) for ONS-specific statistical governance

<a id="awareness"></a>
# 🟦 Awareness

## Basic Probability and Distributions

Understanding probability and common distributions is essential for all statistical work.

[YouTube: Probability Explained](https://www.youtube.com/watch?v=r14VY8It_gY) - 3Blue1Brown's gentle introduction to probability.

[Article: Normal Distribution Explained](https://www.statisticshowto.com/probability-and-statistics/normal-distribution/) - Clear explanation with practical examples.

[Seeing Theory: Probability Distributions](https://seeing-theory.brown.edu/probability-distribution/index.html) - Interactive visualizations of key distributions.

## Descriptive Statistics

[YouTube: Descriptive Statistics Overview](https://www.youtube.com/watch?v=nxqC1sBVEF0) - Mean, median, mode, variance, and standard deviation explained.

[Article: Exploratory Data Analysis](https://en.wikipedia.org/wiki/Exploratory_data_analysis) - Overview of EDA concepts.

<a id="working"></a>
# 🟩 Working

## Hypothesis Testing

[Real Python: Hypothesis Testing in Python](https://realpython.com/python-hypothesis/) - Using hypothesis testing for software validation and statistical testing.

[YouTube: Hypothesis Testing Explained](https://www.youtube.com/watch?v=0oc49DyA3hU) - Clear walkthrough of t-tests and p-values.

[Article: A/B Testing and Statistical Significance](https://www.optimizely.com/optimization-glossary/ab-testing/) - Practical guide to common hypothesis testing scenarios.

## Linear Regression and Correlation

[Learning Hub: Introduction to Regression Analysis](https://learninghub.ons.gov.uk/course/view.php?id=1350)

[Scikitlearn: Linear Regression](https://scikit-learn.org/stable/modules/linear_model.html#ordinary-least-squares) - Practical implementation guide.

[YouTube: Linear Regression Explained](https://www.youtube.com/watch?v=E4MisSqVAZg&list=PLblh5JKOoLUIRGVZV-Nlf5-90ark0grHq) - StatQuest's comprehensive series on regression.

## Statistical Testing in Python

[Scipy.stats Documentation](https://docs.scipy.org/doc/scipy/reference/stats.html) - Comprehensive reference for statistical functions.

[Article: Parametric vs Non-parametric Tests](https://www.scribbr.com/statistics/parametric-tests/) - When to use which test.

<a id="practitioner"></a>
# 🟨 Practitioner

## Bayesian Statistics

[YouTube: Bayesian Statistics Explained](https://www.youtube.com/watch?v=Wy0OfPUfulA) - Introduction to Bayesian thinking vs frequentist approaches.

[PyMC Documentation](https://www.pymc.io/) - Practical Bayesian modeling in Python.

[Article: Bayesian Methods in A/B Testing](https://blog.conversion.ai/bayesian-ab-testing/) - Real-world application of Bayesian approaches.

## Multivariate Analysis

[Article: Principal Component Analysis (PCA)](https://scikit-learn.org/stable/modules/decomposition.html#pca) - Dimensionality reduction technique.

[Learning Hub: Multivariate Statistical Analysis](https://learninghub.ons.gov.uk/course/view.php?id=1400)

[YouTube: Factor Analysis and Latent Variable Models](https://www.youtube.com/watch?v=gSQkF_EF7Yg)

## Statistical Modeling and Validation

[Article: Cross-validation techniques](https://scikit-learn.org/stable/modules/cross_validation.html) - How to properly validate statistical models.

[Statsmodels Documentation](https://www.statsmodels.org/) - Statistical modeling in Python.

<a id="expert"></a>
# 🟪 Expert

## Advanced Statistical Topics

[Article: Time Series Analysis and Forecasting](https://otexts.com/fpp3/) - Comprehensive free textbook on forecasting methods.

[PyTorch Time Series](https://pytorch.org/tutorials/beginner/hybrid_frontend/intro_to_hybrid_computation_and_ir.html) - Advanced modeling approaches.

## Causal Inference

[Article: Introduction to Causal Inference](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/) - Free online textbook on causal methods.

[YouTube: Causal Inference Playlist](https://www.youtube.com/playlist?list=PLwJRxp3blEvZyQBTTOMFRP_TDlKwTw_Sf) - Technical but comprehensive series.

[DoWhy Library](https://microsoft.github.io/DoWhy/) - Python library for causal inference.

## Leading and Mentoring

Share your expertise through:
* Teaching workshops on statistical methods
* Peer review of statistical analyses
* Developing guidelines for statistical practice at ONS
* Contributing to statistical discussions at professional conferences
