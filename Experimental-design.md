# Experimental Design

> [Back to pathway](Home) | [Awareness](#awareness) | [Working](#working) | [Practitioner](#practitioner) | [Expert](#expert)

Experimental design involves planning and conducting experiments—including A/B tests, randomized controlled trials, and causal inference studies—to rigorously test hypotheses and evaluate the impact of changes. This includes designing experiments, analyzing results, and drawing valid conclusions.

## Cross-References

Experimental design builds on and connects to other key skills:
* **[[Statistics]]** - Hypothesis testing, power analysis, and result interpretation directly from statistics
* **[[Machine Learning]]** - Experimental validation techniques (train/test splits, cross-validation) applied to ML
* **[[Problem Resolution (Data)]]** - Systematic approaches to testing hypotheses and validating changes

* **Awareness**: Show understanding of experimental principles, the difference between observational and experimental studies, and common experimental designs.
* **Working**: Design simple experiments, conduct A/B tests, analyze experimental results, and interpret findings with guidance.
* **Practitioner**: Design complex experimental studies, balance statistical rigor with practical constraints, analyze complex experimental data, and communicate results to stakeholders.
* **Expert**: Lead experimental strategy across projects, establish organisational experimental standards, mentor colleagues on experimental design, and evaluate novel methodologies.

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

## Experimental Design Fundamentals

[Article: Experimental Design Basics](https://en.wikipedia.org/wiki/Design_of_experiments) - Overview of key concepts.

[YouTube: A/B Testing Fundamentals](https://www.youtube.com/watch?v=SkBuHjQDXWY) - Introduction to experimentation.

[Book: Design of Experiments by William Navidi](https://www.amazon.com/Design-Experiments-William-Navidi/dp/0073137928) - Comprehensive textbook on experimental design.

## Statistical Foundations

[Article: Type I and Type II Errors](https://www.scribbr.com/statistics/type-i-and-type-ii-errors/) - Understanding false positives and false negatives.

[Article: Statistical Power](https://www.rackham.umich.edu/research-support/articles/statistical-power) - Why sample size matters.

## Responsible Experimentation at ONS

All experiments at ONS must be designed and conducted ethically:
* Ensure transparency about experimental methods and findings
* Consider potential harms or unintended consequences of experiments
* Comply with ONS and civil service ethical guidelines
* Document assumptions, limitations, and conflicts of interest
* See [Data Knowledge Hub](https://officenationalstatistics.sharepoint.com/sites/onswiki/SitePages/Data-Knowledge-Hub.aspx) for current ONS experimental governance guidance

<a id="awareness"></a>
# 🟦 Awareness

## Observational vs Experimental Studies

[Article: Observational vs Experimental Studies](https://www.khanacademy.org/math/ap-statistics/ap-study-design/experimental-design-ap/a/experiments) - Fundamental distinction and trade-offs.

[YouTube: Experimental Design Overview](https://www.youtube.com/watch?v=9xLLiL36qxc) - Conceptual walkthrough.

## Common Experimental Designs

[Article: Randomized Controlled Trials](https://en.wikipedia.org/wiki/Randomized_controlled_trial) - Gold standard experimental approach.

[Article: A/B Testing Explained](https://www.optimizely.com/optimization-glossary/ab-testing/) - Basic A/B test concepts.

[Article: Factorial Designs](https://www.investopedia.com/terms/f/factorial.asp) - Testing multiple factors simultaneously.

## Why Experiments Matter

[Article: The Value of Experimentation](https://hbr.harvard.edu/2018/03/the-value-of-experimentation) - Business case for rigorous experimentation.

## Real-World Challenges

[Article: Common Experimental Pitfalls](https://www.khanacademy.org/math/ap-statistics/ap-study-design/experimental-design-ap/a/experimental-design-scenarios) - Mistakes to avoid.

<a id="working"></a>
# 🟩 Working

## Designing A/B Tests

[Article: A/B Test Design Best Practices](https://www.bookshop.org/p/books/trustworthy-online-controlled-experiments-practical-lessons-from-running-ab-tests-at-scale-ronny-kohavi/14844197) - Comprehensive guide (book recommended).

[YouTube: A/B Test Design](https://www.youtube.com/watch?v=PoxRBsJHqKU) - Practical walkthrough.

[Article: Sample Size and Statistical Power](https://towardsdatascience.com/ab-testing-sample-size-and-statistical-power-an-intuitive-approach-ff80056c5c2b) - How many users do you need?

## Hypothesis Testing

[Article: Setting Up Hypotheses](https://www.jmp.com/en_us/statistics-knowledge-center/articles/setting-up-hypothesis-tests.html) - Null and alternative hypotheses.

[YouTube: Hypothesis Testing Explained](https://www.youtube.com/watch?v=0oc49DyA3hU) - Step-by-step walkthrough.

[Learning Hub: Hypothesis Testing](https://learninghub.ons.gov.uk/course/view.php?id=1350)

## Analyzing A/B Test Results

[Article: Interpreting A/B Test Results](https://www.optimizely.com/optimization-glossary/statistical-significance/) - Understanding test outcomes.

[Python Scipy Stats for Testing](https://docs.scipy.org/doc/scipy/reference/stats.html) - Statistical testing in Python.

[Article: Multiple Testing Problem](https://www.scribbr.com/statistics/multiple-comparisons/) - When you run multiple tests.

## Sample Size Calculations

[Tool: Power Analysis Calculator](https://www.evanmiller.org/ab-testing/sample-size.html) - Interactive sample size tool.

[Statsmodels Power Analysis](https://www.statsmodels.org/stable/generated/statsmodels.stats.power.tt_solve_power.html) - Calculate power in Python.

[Article: Power Analysis Guide](https://towardsdatascience.com/statistical-power-and-sample-sizes-5d31c6a9a5de) - Understanding and calculating power.

## Key Metrics and KPIs

[Article: Choosing Metrics for Experiments](https://towardsdatascience.com/designing-effective-metrics-for-a-b-testing-c1a8b80f2e8f) - Selecting what to measure.

[Article: Metrics That Matter](https://www.reforge.com/blog/product-metrics-guide) - Thinking strategically about metrics.

## Communicating Results

[Article: How to Report A/B Test Results](https://www.optimizely.com/optimization-glossary/ab-test-report/) - Effective communication of findings.

<a id="practitioner"></a>
# 🟨 Practitioner

## Advanced Experimental Designs

[Article: Factorial Experiments](https://www.youtube.com/watch?v=kzIZjXpg0GE) - Testing multiple factors at once.

[Article: Multi-armed Bandits](https://towardsdatascience.com/the-multi-armed-bandit-problem-and-its-solutions-3123aaad640) - Adaptive experimentation.

[Thompson Sampling](https://en.wikipedia.org/wiki/Thompson_sampling) - Bayesian approach to adaptive testing.

## Sequential Testing and Continuous Monitoring

[Article: Sequential Testing](https://www.optimizely.com/optimization-glossary/sequential-testing/) - Monitoring tests as data arrives.

[Evan Miller's Sequential Testing](https://www.evanmiller.org/sequential-testing.html) - Practical guide and tools.

[Article: When to Stop an A/B Test](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) - Avoiding peeking bias.

## Causal Inference from Observational Data

[Article: Causal Inference Overview](https://towardsdatascience.com/causal-inference-using-synthetic-controls-and-machine-learning-1e0e19a51f5) - Methods for observational studies.

[DoWhy Library Documentation](https://microsoft.github.io/DoWhy/) - Python tools for causal inference.

[Article: Propensity Score Matching](https://towardsdatascience.com/propensity-score-matching-and-linear-regression-9e2e0612b0c3) - Reducing bias in observational studies.

## Interaction Effects and Heterogeneous Treatment Effects

[Article: Understanding Interactions](https://towardsdatascience.com/interaction-effects-in-linear-regression-how-to-interpret-them-a65eb26e8e8) - When effects vary by segment.

[CausalML Library](https://causalml.readthedocs.io/) - Machine learning for heterogeneous treatment effects.

## Network Effects and Interference

[Article: Network Interference in Experiments](https://towardsdatascience.com/network-effects-in-experiments-9a4b2a57d1d9) - When users affect each other.

## Field Experiments and Practical Considerations

[Article: Field Experiments Best Practices](https://hbr.harvard.edu/2018/03/the-value-of-experimentation) - Running experiments in real-world settings.

[Learning Hub: Real-world Experimentation](https://learninghub.ons.gov.uk/course/view.php?id=1450)

## Power Analysis and Sample Size at Scale

[Statsmodels Effect Size](https://www.statsmodels.org/stable/stats.html#effect-size) - Computing effect sizes.

[Article: Power Analysis for Complex Designs](https://towardsdatascience.com/power-analysis-for-research-design-73d9845b1fe5) - Advanced power calculations.

<a id="expert"></a>
# 🟪 Expert

## Advanced Causal Methods

[Book: Causal Inference: The Mixtape](https://mixtape.scunning.com/) - Free online book on causal inference.

[Causal Forest and Double Machine Learning](https://arxiv.org/abs/1610.03470) - Advanced methods for heterogeneous effects.

[Econometrics Resources](https://en.wikipedia.org/wiki/Causal_inference#Econometric_methods) - Using econometric tools.

## Experimental Design at Scale

[Article: Large-Scale Experimentation at Tech Companies](https://engineering.linkedin.com/blog/2017/05/designing-experiments-for-heterogeneous-treatment-effects) - LinkedIn's approach to experiments.

[Article: Scaling Experimentation Culture](https://hbr.harvard.edu/2018/03/the-value-of-experimentation) - Building experimentation into organisations.

## Bayesian Experimental Design

[Article: Bayesian A/B Testing](https://www.evanmiller.org/bayesian-ab-testing.html) - Bayesian approach to testing.

[PyMC for Bayesian Experiments](https://www.pymc.io/projects/examples/en/latest/gallery/index.html) - Bayesian experimental analysis.

## Novel and Emerging Methods

[Article: Synthetic Control Methods](https://en.wikipedia.org/wiki/Synthetic_control_method) - Design alternative for some causal questions.

[Reinforcement Learning for Optimization](https://towardsdatascience.com/reinforcement-learning-and-ab-testing-2d6e0c4d63a7) - Advanced adaptive approaches.

## Establishing Experimentation Standards

Develop organisational practice through:
* Creating experimentation guidelines and playbooks
* Establishing statistical standards and power requirements
* Teaching experimental design principles
* Reviewing experimental designs before launch
* Building tools and platforms for experimentation
* Advising on experimentation strategy and governance
* Contributing to experimental methodology research
