---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* M.Kom. in Computer Science, Brawijaya University, 2020
* S.Kom. in Informatic Engineering, Brawijaya University, 2017

Work experience
======
* Samsung Research Indonesia
  * Data Engineer (Jan 2026 - Present)
    * Monitor jobs and pipelines for data sources across AWS, Databricks, Airflow, and other platforms.
    * Manage and resolve job and pipeline alerts to ensure reliable data operations.
    * Develop monitoring tools using AI agents to improve operational efficiency.
    * Build dashboards to monitor model performance and data quality.
    * Design, develop, and maintain scheduled data pipelines to support AI agents.
  * Data Analyst (Jan 2024 - Dec 2025)
    * Project: Analysis of Data Appliances
      * Analyzed Samsung’s Data Appliance usage data using Python and SQL to generate insights for product performance and user behavior.
      * Built XGBoost models to identify key drivers affecting appliance performance, improving feature understanding for product analytics. Applied Word2Vec embeddings to identify semantic similarity between product features.
  * Data Scientist (Aug 2022 - Dec 2023)
    * Project: Research of Recommender System
      * Built end-to-end data pipelines for recommender system training, including automated data ingestion, scheduling, and feature engineering using PyTorch and Tensorflow, and exposed the trained recommender model through a Flask REST API.
      * Developed and fine-tuned machine learning recommender models to improve recommendation accuracy.
      * Evaluated model performance using offline metrics (e.g., precision/recall, ranking metrics) and improved recommendation quality compared to baseline models.
      * Evaluated recommender system performance using metrics such as CTR (Click-Through Rate), conversion rate, and impression analysis.

Skills
======
* Python

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

