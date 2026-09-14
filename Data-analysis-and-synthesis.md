# Data Analysis and Synthesis

> [Back to pathway](Home) | [Awareness](#awareness) | [Working](#working) | [Practitioner](#practitioner) | [Expert](#expert)

Data analysis and synthesis involves examining, transforming, and interpreting data to uncover patterns, insights, and evidence that inform decision-making. This includes exploratory data analysis, data cleaning, integration of multiple data sources, and communicating findings.

* **Awareness**: Show understanding of data analysis fundamentals, basic data cleaning techniques, and how to interpret simple statistical summaries.
* **Working**: Apply data analysis techniques to explore datasets, identify issues, perform basic transformations, and create summary visualisations with guidance.
* **Practitioner**: Independently conduct comprehensive analyses, design data synthesis strategies across multiple sources, evaluate data quality, and create robust analytical pipelines.
* **Expert**: Lead complex analytical projects, establish organisational data analysis standards, mentor analysts, and advise on data-driven strategy and insights.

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

## Python Data Analysis Libraries

[Pandas Documentation](https://pandas.pydata.org/) - Essential library for data manipulation and analysis.

[Numpy Documentation](https://numpy.org/) - Numerical computing fundamentals.

[Real Python: Pandas Tutorial](https://realpython.com/learning-paths/pandas-data-science/) - Comprehensive guide to pandas for data science.

## ONS-Specific Tools and Resources

[GPTables Documentation](https://github.com/ONSdigital/gptables) - ONS tool for creating publication-ready statistical tables from data analyses. Widely used for statistical output in ONS publications.

[ONSdigital/rdsa-utils](https://github.com/ONSdigital/rdsa-utils) - Open source library providing consistent utilities and patterns for data analysis pipelines at ONS. Includes validation functions, logging, and common data operations to support reproducible analytical work.

[ASAP Wiki: Python Setup Guide](https://gitlab-app-l-01/ASAP/coding-getting-started-guide/-/wikis/home) - Official ONS guide for setting up Python development environment on ONS machines (requires VPN access).

[DAPCats Wiki](https://gitlab-app-l-01/DAP_CATS/cdp-guidance-wiki/-/wikis/home) - ONS data platform and analytics resources, including data quality standards and best practices (requires VPN access).

[Data Knowledge Hub](https://officenationalstatistics.sharepoint.com/sites/onswiki/SitePages/Data-Knowledge-Hub.aspx) - Central resource for data practices, tools, and standards across ONS.

## Exploratory Data Analysis

[Article: A Gentle Introduction to Exploratory Data Analysis](https://towardsdatascience.com/exploratory-data-analysis-8fc1cb20fd15) - Principles and practices of EDA.

[YouTube: Exploratory Data Analysis with Python](https://www.youtube.com/watch?v=6FDqRtEPyQI) - Practical walkthrough of EDA workflow.

<a id="awareness"></a>
# 🟦 Awareness

## Data Fundamentals

[Learning Hub: Introduction to Data](https://learninghub.ons.gov.uk/course/view.php?id=200) - Data concepts and terminology.

[Article: Data Quality Dimensions](https://en.wikipedia.org/wiki/Data_quality) - Understanding accuracy, completeness, consistency, timeliness.

## Basic Data Cleaning

[YouTube: Data Cleaning in Python](https://www.youtube.com/watch?v=HN5Z0TD_CHI) - Fundamental techniques for handling missing values and outliers.

[Article: Common Data Cleaning Mistakes](https://www.kdnuggets.com/2018/04/common-data-cleaning-mistakes.html) - Avoid these pitfalls.

## Simple Exploratory Analysis

[Kaggle: Data Exploration Notebooks](https://www.kaggle.com/learn/data-visualization) - See worked examples of EDA.

[Real Python: Reading and Writing CSV Files](https://realpython.com/python-csv/) - Working with common data formats.

<a id="working"></a>
# 🟩 Working

## SQL Fundamentals for Data Analysis

[Mode Analytics SQL Tutorial](https://mode.com/sql-tutorial/) - Free, practical introduction to SQL.

[Learning Hub: SQL for Data Analysis](https://learninghub.ons.gov.uk/course/view.php?id=500)

[LeetCode SQL Practice](https://leetcode.com/study-plan/sql/) - Practice SQL queries with problems.

## Data Profiling and Quality Assessment

[Article: Data Profiling Overview](https://en.wikipedia.org/wiki/Data_profiling) - Understanding what profiling involves.

[Great Expectations Documentation](https://docs.greatexpectations.io/) - Python library for data validation and profiling.

[Article: Data Quality Frameworks](https://www.talend.com/resources/data-quality-framework/) - Implementing systematic data quality checks.

## Exploratory Data Analysis Workflows

[Real Python: Pandas Pivot Tables](https://realpython.com/pivot-table-python/) - Summarizing data in multiple dimensions.

[Article: Correlation and Covariance](https://en.wikipedia.org/wiki/Correlation) - Understanding relationships between variables.

[YouTube: Statistical Graphics](https://www.youtube.com/watch?v=VhFMdW9ySqE) - Visualizing relationships in data.

## Handling Data at Scale

[Article: Chunking Large Files in Python](https://towardsdatascience.com/why-and-how-to-use-pandas-with-large-datasets-c42ad25ff812) - Processing data larger than memory.

[PySpark Basics](https://spark.apache.org/docs/latest/api/python/) - Distributed data processing.

<a id="practitioner"></a>
# 🟨 Practitioner

## Advanced Data Integration

[Article: Data Integration Patterns](https://en.wikipedia.org/wiki/Data_integration) - Combining data from multiple sources.

[Learning Hub: Data Integration Best Practices](https://learninghub.ons.gov.uk/course/view.php?id=550)

[Splink Documentation](https://moj-analytical-services.github.io/splink/) - Open-source Python library for probabilistic record linkage, useful for linking records across datasets while avoiding the need for unique identifiers. Review data protection, disclosure control, and ONS governance requirements before using it with sensitive data.

[Splink GitHub Repository](https://github.com/moj-analytical-services/splink) - Source code, examples, and issue tracking for the library.

## Complex Data Cleaning Pipelines

[Article: Data Pipelines and Workflows](https://medium.com/swlh/data-pipeline-what-is-it-and-why-you-need-it-3691b89da764) - Building reproducible workflows.

[Pandas Advanced Techniques](https://pandas.pydata.org/docs/user_guide/advanced.html) - Multi-index, groupby operations, memory optimization.

[Article: Handling Messy Data](https://www.coursera.org/learn/data-preparation-analysis) - Real-world data challenges.

## Feature Engineering

[Article: Feature Engineering for Machine Learning](https://machinelearningmastery.com/discover-feature-engineering-how-to-engineer-features-and-how-to-get-good-at-it/) - Creating and selecting features.

[Scikit-learn Feature Engineering](https://scikit-learn.org/stable/modules/feature_extraction.html) - Practical feature extraction methods.

## Statistical Analysis at Scale

[Statsmodels Documentation](https://www.statsmodels.org/) - Statistical models and hypothesis testing.

[PySpark SQL and DataFrame API](https://spark.apache.org/docs/latest/sql-programming-guide.html) - Distributed SQL analysis.

<a id="expert"></a>
# 🟪 Expert

## Building Analytical Products

[Article: Analytical Product Development](https://towardsdatascience.com/building-a-data-product-from-the-ground-up-1e6be5e2fcaa) - End-to-end product thinking for analytics.

## Advanced Data Synthesis

[Article: Data Fusion and Integration Methods](https://en.wikipedia.org/wiki/Information_integration) - Merging disparate data sources.

## Streaming and Real-time Analysis

[Kafka Documentation](https://kafka.apache.org/documentation/) - Event streaming platform.

[Article: Real-time Analytics Architecture](https://www.oreilly.com/radar/real-time-analytics-architectures/) - Building systems for live data.

## Mentoring and Establishing Best Practices

Lead workshops on:
* Data quality frameworks and assessment
* EDA techniques and workflows
* Data integration patterns
* Analytical problem-solving approaches
* Establishing organisational data standards
