Testing involves ensuring that requirements have been fully met by using appropriate tools and techniques to verify that a product or service works. 

> [Back to pathway](Home) | [Awareness](#awareness) | [Working](#working) | [Practitioner](#practitioner) | [Expert](#expert)

[Awareness](#awareness): Understand that testing of code is required to ensure accuracy.

[Working](#working): Define testing conditions and tests, along with executing them.

[Practitioner](#practitioner): Manage the planning of system and tests, co-ordinating both functional and non-functional specifications
provide advice and guidance on test planning. Identify process improvements and contribute to the definition of best practice.

<a id="expert"></a>
[Expert](#expert): Set guidance and advice on testing, including testing methodologies and paradigms.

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

# General resources

[PyTest](https://docs.pytest.org/en/stable/) is a commonly used testing library used in the ONS. There are plenty of how to guides and information on their website. 

[Writing good unit tests in Python with Ease](https://mitches-got-glitches.medium.com/writing-good-unit-tests-in-python-with-ease-5fb6d7aa2b77) - starts with “why test”, then goes into details.

## Free Testing and Code Quality Resources

* [Python Testing with pytest](https://docs.pytest.org/en/stable/getting-started.html) - Official getting-started guide and reference for the testing framework used at ONS.
* [Real Python: Testing in Python](https://realpython.com/python-testing/) - Free practical tutorials covering pytest, test design, fixtures, and test-driven development.
* [Cosmic Python](https://www.cosmicpython.com/book/preface.html) - Free online book showing how architecture and testability work together in Python systems.

Test driven development (TDD) is the fundamental testing paradigm employed throughout the ONS. There are lots of resources out there for TDD [IBM](https://developer.ibm.com/articles/5-steps-of-test-driven-development/).
## ONS-Specific Testing Resources

[ONSdigital/ons-python-template](https://github.com/ONSdigital/ons-python-template) - Official ONS Python project template includes testing examples and pytest configuration following ONS standards.

[GitHub: Ed's PyTest Examples](https://github.com/EdCussONS/pytest_examples) - Practical examples of pytest usage at ONS, including parameterized testing patterns.
<a id="awareness"></a>
# 🟦 Awareness

There are many different ways to classify tests, with Unit tests forming a fundamental building block. Here are some blog posts that describe [different types of testing in Python](https://www.bitecode.dev/p/testing-with-python-part-5-the-different). At awareness level you should be able to run tests and recognise different kinds of tests, whilst learning how to write unit tests.

<a id="working"></a>
# 🟩 Working

CS50P has been mentioned elsewhere in this learning roadmap. See [CS50P: Week 5 Unit Tests](https://cs50.harvard.edu/python/2022/weeks/5/) for an overview of error handling and PyTest.

[YouTube: How to Write Unit Tests in Python](https://www.youtube.com/watch?v=YbpKMIUjvK8)

[Learning Hub: Introduction to Unit Testing](https://learninghub.ons.gov.uk/course/view.php?id=1171)

[Real Python: Getting started with testing in Python (PyTest)](https://realpython.com/python-testing/).

You can categorise unit tests in different ways. One way is [positive vs negative testing](https://www.geeksforgeeks.org/software-engineering/difference-between-positive-testing-and-negative-testing/). 

## Getting the right information when Pytest runs

Useful [PyTest command line options](https://adamj.eu/tech/2019/10/03/my-most-used-pytest-commandline-flags/)

Coverage reports with [pytest-cov](https://pytest-cov.readthedocs.io/en/latest/reporting.html)

<a id="practitioner"></a>
# 🟨 Practitioner

[Article: Five Advanced PyTest Fixture Patterns](https://www.inspiredpython.com/article/five-advanced-pytest-fixture-patterns)

Ed's helpful demo of [PyTest Examples](https://github.com/EdCussONS/pytest_examples) is especially useful if you are interested in parameterised testing. 

[Book: Cosmic python](https://www.cosmicpython.com/book/preface.html) - this has some really useful concepts around repository patterns and testability.

[Video: Stop using mocks (for a while)](https://www.youtube.com/watch?v=rk-f3B-eMkI) Pycon talk by the author of obey testing goat and cosmic python.

[Video: Stop mocking start testing](https://www.youtube.com/watch?v=Xu5EhKVZdV8) - Talk by some google engineers about mocks and testing.
