# Data Science Learning Pathway
> A curated guide to the technical skills, resources, and practical experience expected of data scientists at the ONS.

### Pathway at a glance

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
| 🟦 Blue | **Awareness** | Understand the fundamentals |
| 🟩 Green | **Working** | Apply the skill with support |
| 🟨 Amber | **Practitioner** | Work independently and share knowledge |
| 🟪 Purple | **Expert** | Lead, guide, and set best practice |

## On this page
* [How to use this pathway](Home#how-to-use-this-pathway)
* [Data Science Network](Home#data-science-network)
* [Core skills](Home#core-skills)
* [GDD capability alignment](Home#gdd-capability-alignment)
* [Free resources by proficiency level](Home#curated-free-resources-by-proficiency-level)
* [Shared skills with other professions](Home#shared-skills-with-other-professions)
* [Key ONS resources](Home#key-ons-resources)

---

## About this pathway

This learning pathway brings together resources for learning core data science skills. It provides a baseline of knowledge for each grade in the Data Science profession. If you have a useful alternative resource, please add it.

This pathway is:

* **Curated** - a reviewed set of useful and relevant resources, rather than a catalogue of every possible course.
* **Not project-specific** - project training should be managed by your team separately from this pathway.
* **Connected** - it complements wider resources such as [DAPCats Wiki](https://gitlab-app-l-01/DAP_CATS/cdp-guidance-wiki/-/wikis/home), [Data Knowledge Hub](https://officenationalstatistics.sharepoint.com/sites/onswiki/SitePages/Data-Knowledge-Hub.aspx), [roadmap.sh](https://roadmap.sh/), [r/dataengineering](https://dataengineering.wiki/Learning+Resources), and [Cloud Skills Boost](https://www.cloudskillsboost.google/paths/16).

<a id="data-science-network"></a>
## Data Science Network

The [ONS Data Science Network](https://officenationalstatistics.sharepoint.com/sites/onswiki/SitePages/ONS-Data-Science-network.aspx) is the community of practice for data scientists. It is a place to find network activities and further learning opportunities, including conferences, seminars, and other events.

Join the [General channel of the ONS Data Science Network team](https://teams.microsoft.com/l/team/19%3AOkr-FR44FeAhurLNz_Hn_yBAi9LuUEHIgHpejzdXods1%40thread.tacv2/conversations?groupId=2570cdfe-25ac-46d4-acd0-d6fef44d5864&tenantId=078807bf-ce82-4688-bce0-0d811684dc46) for announcements, discussion, and information about upcoming activities.

<a id="how-to-use-this-pathway"></a>
## How to use this pathway

## Remember the 70:20:10 split
The 70-20-10 Model for Learning and Development is a commonly used formula to describe the sources of learning in the workplace.

* 70% of learning should come from on-the-job experience,
* 20% should come from relationships (e.g. coaching, feedback, performance discussions),
* 10% should come from formal training (e.g. structured learning, eLearning, classes).

## Structure of the pathway
The pathway is structured according to the [GDD role description for a data science](https://ddat-capability-framework.service.gov.uk/role/data-scientist).

Given this model, the pathway provides suggested learning for approximately 10% of your technical development. It covers technical skills and does not cover Civil Service behaviours.

The different levels of expertise are:

| Level | What this means |
| --- | --- |
| **Awareness** | Describe the fundamentals of the skill and demonstrate basic knowledge of some tools and techniques. |
| **Working** | Apply the skill with some support and adopt appropriate tools and techniques. |
| **Practitioner** | Apply the skill independently, select appropriate tools and techniques, and share knowledge and experience. |
| **Expert** | Lead and guide a team or organisation in best practice and teach advanced tools and techniques. |

It is not enough to just do the training courses. To be an expert, for example, you would have to have led a team to complete a project where that skill was used. Working knowledge would require you to have used the skill in a work project.

There are some [Pluralsight](https://app.pluralsight.com/library/) courses recommended on this roadmap. GDD has a limited number of licences available to colleagues and if you would like one please speak to the Data Science Network chair.

## Keep a CPD log

A requirement for being part of the Government Digital and Data profession is to maintain your Continuous Professional Development (CPD). Keeping a log of this is a great way to ensure you’re fulfilling this. A CPD log can be a great basis for development chats in check-ins and is a great way to track progress towards your [personal development plan](https://learninghub.ons.gov.uk/course/view.php?id=1292). You can find a template [here](https://officenationalstatistics.sharepoint.com/:u:/r/sites/didatehu/SitePages/Government-Digital-and-Data-Continuous-Professional-Development-(CPD).aspx?csf=1&web=1&e=gWfnbP).

> **Tip:** If you are looking to upskill to Practitioner level, do not only use the Practitioner section on the relevant page. The General Resources section usually contains useful material too.

<a id="core-skills"></a>
## Core Skills

The pathway is structured around core data science skills, organised by proficiency level.

### Foundational and technical skills

| Skill | Focus |
| --- | --- |
| [Communication](Communication) | Conveying technical and non-technical information to diverse stakeholders |
| [Programming](Programming) | Writing, testing, and maintaining code for data analysis |
| [Testing](Testing) | Ensuring the accuracy and quality of code and analysis |
| [Statistics](Statistics) | Applying mathematical and probabilistic methods to understand data |

### Data work skills

| Skill | Focus |
| --- | --- |
| [Data Analysis and Synthesis](Data-analysis-and-synthesis) | Examining, transforming, and interpreting data to uncover insights |
| [Data Visualization](Data-visualization) | Creating visual representations to communicate findings effectively |
| [Problem Resolution (Data)](Problem-resolution-(data)) | Identifying and solving data-related challenges, including Agile working |

### Advanced analysis and emerging topics

| Skill | Focus |
| --- | --- |
| [Machine Learning](Machine-learning) | Developing algorithms and models for prediction and pattern discovery |
| [Experimental Design](Experimental-design) | Planning and conducting rigorous experiments to test hypotheses and evaluate impact |
| [Agentic Programming](Agentic-programming) | Emerging specialist topic: developing autonomous AI systems and agents using large language models |

<a id="gdd-capability-alignment"></a>
## GDD Capability Alignment

The pathway is organised around the current [GDD data scientist profile](https://ddat-capability-framework.service.gov.uk/role/data-scientist). The table below shows where each GDD capability is covered. The additional topic pages provide focused learning, while the existing technical pages provide supporting depth.

| GDD capability | Pathway coverage |
| --- | --- |
| Applied maths, statistics and scientific practices | [Statistics](Statistics), [Data Analysis and Synthesis](Data-analysis-and-synthesis), [Data Visualization](Data-visualization), and [Experimental Design](Experimental-design) |
| Data engineering | [Data Engineering](Data-engineering) |
| Data ethics and privacy | [Data Ethics and Privacy](Data-ethics-and-privacy) |
| Data science innovation | [Data Visualization](Data-visualization), [Machine Learning](Machine-learning), and [Agentic Programming](Agentic-programming) |
| Delivering business impact | [Delivering Business Impact](Delivering-business-impact) |
| Developing data science capability | [Developing Data Science Capability](Developing-data-science-capability) |
| Programming and build (data science) | [Programming](Programming) and [Testing](Testing) |
| Understanding product delivery | [Understanding Product Delivery](Understanding-product-delivery) and [Problem Resolution (Data)](Problem-resolution-(data)) |

<a id="curated-free-resources-by-proficiency-level"></a>
## Curated Free Resources by Proficiency Level

Use these as starting points for the formal-learning part of the pathway. They complement ONS-specific training and should be combined with supervised project work, code review, and feedback.

| Level | Suggested starting resources |
| --- | --- |
| **Awareness** | [Programming](Programming): [Python Tutorial](https://docs.python.org/3/tutorial/) and [GitHub Skills](https://skills.github.com/); [Statistics](Statistics): [Khan Academy Statistics and Probability](https://www.khanacademy.org/math/statistics-probability) and [Seeing Theory](https://seeing-theory.brown.edu/); [Data Visualization](Data-visualization): [From Data to Viz](https://www.data-to-viz.com/) |
| **Working** | [Programming](Programming): [CS50P](https://cs50.harvard.edu/python/2022/) and [freeCodeCamp Scientific Computing with Python](https://www.freecodecamp.org/learn/scientific-computing-with-python/); [Testing](Testing): [Real Python Testing](https://realpython.com/python-testing/); [Data Visualization](Data-visualization): [Kaggle Data Visualization](https://www.kaggle.com/learn/data-visualization) |
| **Practitioner** | [Data Analysis and Synthesis](Data-analysis-and-synthesis): [Kaggle Data Cleaning](https://www.kaggle.com/learn/data-cleaning) and [Splink](https://moj-analytical-services.github.io/splink/); [Machine Learning](Machine-learning): [Kaggle Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning) and [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html); [Experimental Design](Experimental-design): [Causal Inference: The Mixtape](https://mixtape.scunning.com/) |
| **Expert** | [Machine Learning](Machine-learning): [fast.ai](https://course.fast.ai/) and [Interpretable Machine Learning](https://christophm.github.io/interpretable-ml-book/); [Statistics](Statistics): [Forecasting: Principles and Practice](https://otexts.com/fpp3/); [Data Visualization](Data-visualization): [Visualization Curriculum](https://github.com/uwdata/visualization-curriculum) |

Resource links are reviewed recommendations rather than requirements. Check accessibility, licensing, data-handling, and ONS policy requirements before using external platforms or uploading any work data.

<a id="shared-skills-with-other-professions"></a>
## Shared Skills with Other Professions

Several of these skills overlap with other data and digital professions. As such, some resources on this pathway have been taken from or aligned with other learning pathways:

* **Communication** - Shared with data architects, data engineers, and other technical roles
* **Programming** - Core to data engineering, software development, and many technical roles
* **Testing** - Essential across data engineering, software development, and quality assurance
* **Data Analysis and Synthesis** - Shared foundational skill with data engineering and analytics
* **Problem Resolution** - Relevant across all technical professions

If you are interested in related professions, please see the [Data Engineering Learning Pathway](../data%20engineering/data_engineer_learning_pathway.wiki/Home.md) and other professional development resources linked in the introduction above.

<a id="key-ons-resources"></a>
## Key ONS Resources

The following ONS-specific resources are referenced throughout this pathway and are essential for all data scientists:

* **[Data Knowledge Hub](https://officenationalstatistics.sharepoint.com/sites/onswiki/SitePages/Data-Knowledge-Hub.aspx)** - Central repository for data practices, tools, governance, and best practices across ONS. Start here for organisational context.
* **[DAPCats Wiki](https://gitlab-app-l-01/DAP_CATS/cdp-guidance-wiki/-/wikis/home)** - Technical guidance for data analysis, platforms, and tools used at ONS (requires VPN access).
* **[ASAP Wiki](https://gitlab-app-l-01/ASAP/coding-getting-started-guide/-/wikis/home)** - Setup guide for Python and development environments on ONS machines (requires VPN access).
* **[Learning Hub](https://learninghub.ons.gov.uk/)** - ONS platform for courses, training, and professional development. Many courses referenced in this pathway are available here.
* **[GitHub: ONSdigital](https://github.com/ONSdigital)** - Official ONS code repositories including templates, utilities, and tools used across data science and engineering.

For questions about ONS-specific policies, tools, or governance related to data science work, contact the Data Science Network chair or the Capability Team in RDSA, SIA.