# Data Visualization

> [Back to pathway](Home) | [Awareness](#awareness) | [Working](#working) | [Practitioner](#practitioner) | [Expert](#expert)

Data visualization involves creating visual representations of data to communicate insights, patterns, and findings effectively to diverse audiences. This includes static visualizations, interactive dashboards, and visual design principles.

* **Awareness**: Show understanding of visualization principles, common chart types, and when to use different visualization approaches.
* **Working**: Create effective visualizations using standard tools, select appropriate chart types for data, and design basic dashboards with guidance.
* **Practitioner**: Design comprehensive visualization strategies, create interactive dashboards, optimize visual communication for different audiences, and understand visual design principles deeply.
* **Expert**: Lead visualisation strategy across projects, establish organisational visualisation standards, mentor colleagues, and evaluate emerging visualisation tools and techniques.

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

## Python Visualization Libraries

[Matplotlib Documentation](https://matplotlib.org/) - Foundation for Python plotting.

[Seaborn Documentation](https://seaborn.pydata.org/) - Statistical data visualization built on matplotlib.

[Plotly Documentation](https://plotly.com/python/) - Interactive web-based visualizations.

[Altair Documentation](https://altair-viz.github.io/) - Declarative visualization grammar.

## Visualization Principles

[Article: The Visual Display of Quantitative Information](https://www.edwardtufte.com/tufte/books_vdqi) - Edward Tufte's seminal work (book and resources).

[Article: Storytelling with Data](https://www.storytellingwithdata.com/) - Cole Nussbaumer Knaflic's approach to visual communication.

## Free Visualization Resources

* [Kaggle Learn: Data Visualization](https://www.kaggle.com/learn/data-visualization) - Hands-on lessons using Python for chart selection, seaborn, and interactive visualizations.
* [Datawrapper Academy](https://academy.datawrapper.de/) - Free guidance on chart choice, design, annotation, and publishing accessible charts.
* [From Data to Viz](https://www.data-to-viz.com/) - A decision tree for selecting chart types, with examples and their limitations.
* [Visualization Curriculum](https://github.com/uwdata/visualization-curriculum) - Free open-source materials covering visualization principles and the grammar of graphics.

## ONS-Specific Tools

[GPTables Documentation](https://github.com/ONSdigital/gptables) - ONS tool for creating publication-ready statistical tables and outputs. Essential for presenting statistical findings in ONS-standard format.

[DAPCats Wiki](https://gitlab-app-l-01/DAP_CATS/cdp-guidance-wiki/-/wikis/home) - ONS data platform resources including visualization best practices and tools (requires VPN access).

<a id="awareness"></a>
# 🟦 Awareness

## Visualization Fundamentals

[Article: Data Visualization Best Practices](https://www.tableau.com/about/blog/2016/3/data-visualization-best-practices-0) - Foundational principles.

[YouTube: Visualization Design Principles](https://www.youtube.com/watch?v=kZZkfb0YYdc) - Edward Tufte on effective visualization.

## Common Chart Types and When to Use Them

[Article: Choosing the Right Chart Type](https://www.interaction-design.org/literature/topics/data-visualization) - Matching charts to data characteristics.

[Chart Selection Guide](https://www.interaction-design.org/literature/article/chart-selection) - Visual guide to chart types.

## Avoiding Visualization Mistakes

[Article: Common Visualization Mistakes](https://www.interaction-design.org/literature/article/the-worst-chart-in-the-world) - Pitfalls to avoid.

[YouTube: Misleading Graphs](https://www.youtube.com/watch?v=E91bGT9Z5D8) - Understanding how visualizations can mislead.

<a id="working"></a>
# 🟩 Working

## Static Visualization with Python

[Real Python: Matplotlib Tutorial](https://realpython.com/python-matplotlib-guide/) - Comprehensive matplotlib guide.

[Seaborn Tutorial](https://seaborn.pydata.org/tutorial.html) - Creating statistical graphics.

[YouTube: Python Data Visualization](https://www.youtube.com/watch?v=OC8jVVUCxFE) - Practical walkthrough of visualization libraries.

## Colour Theory and Visual Design

[Article: Color in Data Visualization](https://blog.datawrapper.de/colors-for-data-vis-style-guides/) - Choosing effective colors.

[ColorBrewer](https://colorbrewer2.org/) - Carefully designed color palettes for data visualization.

[Accessible Colors Guide](https://www.interaction-design.org/literature/topics/color-blindness) - Ensuring visualizations are accessible.

## Basic Dashboard Creation

[Learning Hub: Tableau Fundamentals](https://learninghub.ons.gov.uk/course/view.php?id=600) - Introduction to Tableau for ONS staff.

[Plotly Dash Tutorial](https://dash.plotly.com/) - Building web-based dashboards with Python.

[YouTube: Excel Dashboards](https://www.youtube.com/watch?v=ZrINlS6zzfU) - Quick dashboard creation in Excel.

## Telling Stories with Data

[Article: Data Storytelling](https://www.qlik.com/us/en/explore/what-data-storytelling) - Combining data, visualization, and narrative.

[YouTube: Data Storytelling](https://www.youtube.com/watch?v=qrJVUlBISEw) - Technique for effective communication.

<a id="practitioner"></a>
# 🟨 Practitioner

## Interactive Visualization

[Plotly Advanced](https://plotly.com/python/advanced-charts/) - Creating complex interactive visualizations.

[Altair Interactive](https://altair-viz.github.io/gallery/) - Interactive web visualizations with declarative syntax.

[Bokeh Documentation](https://docs.bokeh.org/) - Interactive visualization library with server capabilities.

## Dashboard Design and Architecture

[Article: Dashboard Design Best Practices](https://www.perceptualedge.com/articles/design/dashboard_design_101.pdf) - Comprehensive dashboard design guide.

[Dash by Plotly: Advanced Topics](https://dash.plotly.com/dash-enterprise/callbacks) - Building production dashboards.

[Tableau Best Practices](https://www.tableau.com/about/blog/best-practices) - Expert-level dashboard design.

## Geographic and Spatial Visualization

[Folium Documentation](https://python-visualization.github.io/folium/) - Interactive maps with Python.

[Geopandas Documentation](https://geopandas.org/) - Geospatial data visualization.

[Article: Spatial Data Visualization](https://towardsdatascience.com/5-common-mistakes-in-cartography-that-data-scientists-make-9eea96d29cdb) - Creating effective maps.

## Advanced Visual Analysis

[D3.js Documentation](https://d3js.org/) - Full control over web-based visualizations (requires JavaScript).

[Vega-Lite Specification](https://vega.github.io/vega-lite/) - Grammar of graphics for visualization.

## Performance Optimization

[Article: Optimizing Large Dashboards](https://towardsdatascience.com/dashboard-optimization-techniques-60c8e48c0355) - Handling performance at scale.

[Efficient Data Pipelines for Viz](https://www.simonpcouch.com/blog/performance-r/) - Ensuring fast rendering.

## Accessibility in Visualization

[Article: Accessible Data Visualization](https://blog.datawrapper.de/accessible-data-visualization-colors/) - Making visualizations inclusive.

[WCAG Guidelines](https://www.w3.org/WAI/tutorials/images/decision-tree/) - Web accessibility standards.

<a id="expert"></a>
# 🟪 Expert

## Advanced Interactive Systems

[Observable](https://observablehq.com/) - Notebook environment for interactive visualization.

[Quarto Dashboards](https://quarto.org/docs/dashboards/) - Creating rich, interactive dashboards.

[Article: Advanced Dashboard Architecture](https://towardsdatascience.com/designing-dashboards-that-scale-87f6b42c49f8) - Enterprise visualization systems.

## Custom Visualization Development

[WebGL and Three.js](https://threejs.org/) - 3D visualization for web.

[D3.js Advanced Patterns](https://www.visualization.rocks/) - Advanced interactive visualizations.

## Visual Analytics and Exploration

[Article: Visual Analytics Overview](https://en.wikipedia.org/wiki/Visual_analytics) - Interactive exploration of large datasets.

[Vega Large-Scale Visualization](https://github.com/uwdata/vega-scagnostics) - Working with massive datasets.

## Visualization Research and Innovation

[IEEE Visualization Conference](http://ieeevis.org/) - Latest research in visualization.

[Visualization for Machine Learning](https://towardsdatascience.com/visualization-and-explainability-for-machine-learning-models-10eda4bc23cb) - New approaches in ML explainability.

## Practical Visualization Examples at ONS

Common visualization approaches in ONS context include:
* **Statistical tables with GPTables** - Publication-ready tables for official statistics in structured, accessible format
* **Time series charts** - Showing trends in economic and social data over time with confidence bands where applicable
* **Geographic visualizations** - Regional breakdowns of statistics using choropleth maps or small multiples
* **Interactive dashboards** - Internal decision-support tools for analysts (Tableau, Plotly Dash)
* **Population pyramids** - Age-sex structures for demographic analysis
* **Sampling and response visualizations** - Survey response rates, geographic coverage, demographic representation

All visualizations should be tested for accessibility and clarity with non-expert users.

## Responsible Visualization at ONS

Visualisation work at ONS must follow organisational standards:
* Follow [ONS House Style](https://learninghub.ons.gov.uk/course/view.php?id=833) for consistent branding and visual language
* Use colour schemes accessible to colour-blind users (check with accessibility guidelines)
* Ensure statistical findings are presented accurately without misleading visual manipulation
* Document data sources, confidence intervals, and limitations clearly in accompanying text
* Consider audience and context when choosing visualization type and complexity

## Mentoring and Leadership

Establish visualization excellence through:
* Creating organisational visualisation style guides
* Conducting peer review of dashboards and visualizations
* Teaching visualization design and best practices
* Evaluating new visualization tools and libraries
* Advising on data storytelling strategies
* Establishing accessibility standards
