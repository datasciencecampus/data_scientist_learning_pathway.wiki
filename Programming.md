The GDD framework describes Awareness, Working, Practitioner, and Expert levels for programming and build (data science).

> [Back to pathway](Home) | [Awareness](#awareness) | [Working](#working) | [Practitioner](#practitioner) | [Expert](#expert)

* [Awareness](#awareness): show a basic understanding of software development principles and can write simple scripts under supervision.
* [Working](#working): write and test scripts, create basic models in one or more languages and collaborate on shared codebases, using a variety of methodologies
* [Practitioner](#practitioner): write moderate to complex programs, scripts and show a good understanding of testing methodologies and how to deploy code.
<a id="expert"></a>
* [Expert](#expert): write complex programs and scripts, seek to make code open source where appropriate, supervise junior analysts and set coding standards for your team
understand software architecture and how to write efficient, optimised code and be able to perform user testing on products prior to launch.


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
* [DAP CATS: Coding as a team](https://officenationalstatistics.sharepoint.com/sites/anstanpi/CATS/Forms/AllItems.aspx?id=%2Fsites%2Fanstanpi%2FCATS%2FTraining%20and%20Guidance%2FRecorded%5Fpresentations%2FSpark%5Fat%5Fthe%5FONS%5FMarch%5F2022%2FCoding%20as%20a%20team%20%2D%20adopting%20best%20practice%20using%20Spark%2C%20R%2C%20Git%20and%20DAP&p=true&ct=1658139978159&or=Teams%2DHL&ga=1)
If you are looking for some beginners tutorials on using Python please have a look at [Data analysis and synthesis](https://github.com/MichaelaLawrenceONS/test_wiki/wiki/Data-analysis-and-synthesis) awareness.

If you are looking for training that leads to [certification on GCP](https://cloud.google.com/learn/certification?hl=en) you may be able to take part in the Google Get Certified Program. 

For some general git training across a range of topics on Git and GitHub please see [GitHub Skills](https://skills.github.com/)

## Free Python and Software Development Resources

* [Python Tutorial](https://docs.python.org/3/tutorial/) - The official introduction to Python syntax, data structures, modules, and virtual environments.
* [freeCodeCamp: Scientific Computing with Python](https://www.freecodecamp.org/learn/scientific-computing-with-python/) - Free, practice-led exercises covering Python fundamentals and object-oriented programming.
* [Real Python Tutorials](https://realpython.com/) - Free articles and examples covering Python programming, packaging, and development practices.
* [Refactoring.Guru](https://refactoring.guru/design-patterns/python) - Free explanations of design patterns and refactoring techniques, useful from Working level onwards.

<a id="awareness"></a>
# 🟦 Awareness

## IDEs

If you are going to want to start writing Python you are going to need something to write it on this is where integrated development environments (IDEs) come in. You will probably be using one or more of these: 
* Visual Studio Code (or VS Code for short). You can install VS Code on your ONS laptop by logging a service desk request for the software and then downloading and installing via the software center. [Here](https://www.youtube.com/watch?v=E9U-EBG8jVk) is some basic introductory training on how to use VS Code to write Python.
* Jupyter Notebooks (or similar notebook type interfaces). These must be installed by requesting Python on the service desk and then follow the [ASAP wiki](https://gitlab-app-l-01/ASAP/coding-getting-started-guide/-/wikis/home). [Learning Hub: Python - Jupyter Notebooks Overview](https://learninghub.ons.gov.uk/course/view.php?id=1225).
* Spyder. As with Jupyter Notebooks you install Spyder using the service desk and the ASAP wiki. [YouTube: basics of Spyder](https://www.youtube.com/watch?v=WV9bm4ey7Cg&list=PLPonohdiDqg9epClEcXoAPUiK0pN5eRoc&index=2)

## Concepts

An overview of the philosophy of Python programming can be found in [PEP 20: The Zen of Python](https://peps.python.org/pep-0020/). See [PEP 8](https://peps.python.org/pep-0008/) for a more detailed style guide. 

The ability to write object oriented code is a key feature of Python. Here is a short video comparing functional programming with object oriented programming, [YouTube: FP vs OOP](https://www.youtube.com/watch?v=08CWw_VD45w).

[Learning Hub: Command line basics](https://learninghub.ons.gov.uk/course/view.php?id=494) you can also use this [list](https://www.geeksforgeeks.org/linux-vs-windows-commands/) if you switch between using Windows and Linux commands often and need to translate. 

## Reproducible Analytical Pipelines


[YouTube: Logging](https://www.youtube.com/watch?v=pxuXaaT1u3k)

[Learning Hub: Introduction to Continuous Integration](https://learninghub.ons.gov.uk/course/view.php?id=568)

At the ONS we use Git, along with GitHub and GitLab for version control. Version control is a part of writing reproducible analytical pipelines (RAPs). 

* [Learning Hub: Packaging and Documentation](https://learninghub.ons.gov.uk/course/view.php?id=1212) 
* [Article: What is Git? Our beginner’s guide to version control](https://github.blog/developer-skills/programming-languages-and-frameworks/what-is-git-our-beginners-guide-to-version-control/)
* [Learning Hub: Introduction to RAP](https://learninghub.ons.gov.uk/course/view.php?id=1236)
* [ONSdigital/rdsa-utils](https://github.com/ONSdigital/rdsa-utils) - Open source library for consistent RAP development at ONS. Provides utilities for logging, validation, and common pipeline operations to support reproducible analytical work.

## ONS GitHub Resources

Several useful code templates and libraries are available in ONS GitHub repositories:

* [ONSdigital/ons-python-template](https://github.com/ONSdigital/ons-python-template) - Official template for Python projects at ONS, following best practices for structure, testing, and documentation
* [ONSdigital/rdsa-utils](https://github.com/ONSdigital/rdsa-utils) - RDSA (Research and Development Sampling and Analytics) utilities library providing consistent patterns and utilities for reproducible analytical pipeline (RAP) development across ONS. Includes functions for common data operations, validation, and logging.
* [ONSdigital/de-utils](https://github.com/ONSdigital/de-utils) - Data engineering utility functions used across projects
* [Data-Linkage/dlh_utils](https://github.com/Data-Linkage/dlh_utils) - Data cleaning and profiling utilities

* [Learning Hub: Loops and Functions](https://learninghub.ons.gov.uk/course/view.php?id=1222)

Unit testing is also an important part of pipeline building with Python. You can find more about this on the [[Testing]] page. 

## GCP

There is a great series of YouTube videos where you can get a quick overview of GCP services called [Cloud Bytes](https://www.youtube.com/watch?v=CFw4peH2UwU&list=PLIivdWyY5sqIQ4_5PwyyXZVdsXr3wYhip). We include some here:
 
* [YouTube: Cloud Storage in a minute](https://www.youtube.com/watch?v=wNOs3LlsH6k&list=PLIivdWyY5sqIQ4_5PwyyXZVdsXr3wYhip&index=6)
* [YouTube: Cloud Functions in a minute](https://www.youtube.com/watch?v=BL4ZlPEamDo) You can also learn more about Cloud Tasks and Cloud Scheduler in this video. 
* [YouTube: Pub/Sub in a minute](https://www.youtube.com/watch?v=jLI-84UjZLE) There will be many data engineers in the ONS who have no need for Pub/Sub because they wont be streaming data.
* [YouTube: BigQuery in a minute](https://www.youtube.com/watch?v=CFw4peH2UwU&pp=ygUVQmlnIFF1ZXJ5IGluICBhbWludXRl)
* [YouTube: BigQuery ML in a minute](https://www.youtube.com/watch?v=0RMT8uEplbM) 
* [YouTube: Cloud IAM in a minute](https://www.youtube.com/watch?v=zd5d9Vv1ZFE&list=PLIivdWyY5sqIQ4_5PwyyXZVdsXr3wYhip&index=34)
* [YouTube: Cloud Logging in a minute](https://www.youtube.com/watch?v=hpUHZixlHiA&list=PLIivdWyY5sqIQ4_5PwyyXZVdsXr3wYhip&index=28)
* [YouTube: Cloud Monitoring in a minute](https://www.youtube.com/watch?v=7BLV24noNGc&list=PLIivdWyY5sqIQ4_5PwyyXZVdsXr3wYhip&index=28)
* [YouTube: Dataproc in a minute](https://www.youtube.com/watch?v=Jj6mp7Sam10)
* [YouTube: Dataplex in a minute](https://www.youtube.com/watch?v=bbFeAt7cw1g)

<a id="working"></a>
# 🟩 Working

## Comprehensive Python Course

[CS50P: Introduction to Computer Science with Python](https://cs50.harvard.edu/python/2022/) - Excellent comprehensive course from Harvard covering fundamental programming concepts, libraries, data structures, and design patterns. All weeks are relevant; Week 5 covers unit testing, Week 8 covers OOP.

## Python Development Patterns and Tools

At working level you may already be familiar with some [Python design patterns](https://python-patterns.guide/) but for all the ones you are not familiar with you can use the link. 

[Learning Hub: DataFrames, Manipulation and Cleaning](https://learninghub.ons.gov.uk/enrol/index.php?id=484)

[Learning Hub: Introduction to Object Orientated Programming in Python](https://learninghub.ons.gov.uk/course/view.php?id=567)

## Pipelines

* [Learning Hub: Introduction to Git](https://learninghub.ons.gov.uk/course/view.php?id=1165) 
* [Presentation: Make Git Happen]([https://josephcrispell.github.io/standalone/gov-uk-rap-materials_make-git-happen.html#1](https://josephcrispell.github.io/standalone/gov-uk-rap-materials_make-git-happen.html))
* [Game: Oh My Git](https://ohmygit.org/) for use on an off-network laptop only. 
* [Cheat Sheet: Git](https://education.github.com/git-cheat-sheet-education.pdf)
* [Learning Hub: Packaging Code with Python](https://learninghub.ons.gov.uk/course/view.php?id=533)

## GCP

[Cloud Skills Boost (10 credits): Dev Apps with Cloud Functions](https://www.cloudskillsboost.google/course_templates/505?catalog_rank=%7B%22rank%22%3A10%2C%22num_filters%22%3A0%2C%22has_search%22%3Atrue%7D&search_id=25614368)

<a id="practitioner"></a>
# 🟨 Practitioner

[DAP CATS: Coding as a team](https://officenationalstatistics.sharepoint.com/sites/anstanpi/CATS/Forms/AllItems.aspx?id=%2Fsites%2Fanstanpi%2FCATS%2FTraining%20and%20Guidance%2FRecorded%5Fpresentations%2FSpark%5Fat%5Fthe%5FONS%5FMarch%5F2022%2FCoding%20as%20a%20team%20%2D%20adopting%20best%20practice%20using%20Spark%2C%20R%2C%20Git%20and%20DAP&p=true&ct=1658139978159&or=Teams%2DHL&ga=1)
 