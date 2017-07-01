# Short Name

Uncover insights from Facebook with PixieDust and a cognitive Jupyter notebook

# Short Description

Enrich unstructured data from Facebook using a Jupyter notebook with visual recognition, natural language understanding and tone analyzer, and then use PixieDust to explore the results and uncover hidden insights.

# Offering Type

Cognitive

# Introduction

This developer journey showcases the combined power of Data Science Experience's Jupyter notebooks and Watson's cognitive services to glean insights from a vast body of unstructured data. For this journey, unstructured data from a Facebook Analytics export is enriched with Watson’s Natural Language Understanding (NLU) and Tone Analyzer to help answer questions like “What sentiment is most prevalent in the posts with the highest engagement performance?” and “What are the relationships between social tone of article text, the main article entity, and engagement performance?”. These types of insights are especially beneficial for marketing analysts who are interested in understanding and improving brand perception, product performance, customer satisfaction, and ways to engage their audiences.

This journey is meant to be demonstrated as a guided experiment, rather than an application with one set output. The standard Facebook Analytics export features text from posts, articles, and thumbnails, along with standard Facebook performance metrics such as likes, shares, and impressions. This unstructured content is then enriched with Watson APIs to extract keywords, entities, sentiment, and tone.

After data is enriched with Watson APIs, there are several different types of ways to analyze it. Jupyter notebooks with PixieDust provide a robust, yet flexible method of exploring the unstructured, enriched Facebook content. This journey provides mock Facebook data and a notebook that includes 3 pre-built visualizations to jump start you with uncovering hidden insights.

# Authors

Mark Sturdevant

# Code

* https://github.com/IBM/pixiedust-facebook-analysis

# Demo

* N/A

# Video

* https://www.youtube.com/watch?v=UIkjFo9o3vI

# Overview

In this developer journey, we will use a Jupyter notebook to glean insights from a vast body of unstructured data.

We'll start with data exported from Facebook Analytics. We'll enrich the data with Watson’s Natural Language Understanding (NLU) and Tone Analyzer.

We'll use the enriched data to answer questions like:

> What sentiment is most prevalent in the posts with the highest engagement performance?

> What are the relationships between social tone of article text, the main article entity, and engagement performance?

These types of insights are especially beneficial for marketing analysts who are interested in understanding and improving brand perception, product performance, customer satisfaction, and ways to engage their audiences.

It is important to note that this journey is meant to be used as a guided experiment, rather than an application with one set output. The standard Facebook Analytics export features text from posts, articles, and thumbnails, along with standard Facebook performance metrics such as likes, shares, and impressions. This unstructured content was then enriched with Watson APIs to extract keywords, entities, sentiment, and tone.

After data is enriched with Watson APIs, there are several different types of ways to analyze it. The Data Science Experience provides a robust, yet flexible method of exploring the unstructured, enriched Facebook content.

This journey provides mock Facebook data, a notebook, and comes with 3 pre-built visualizations to jump start you with uncovering hidden insights. It also comes with a DSX Notebook Viewer as an example asset of the type of dashboard you can create as an output to share with the broader management team.

When the reader has completed this journey, they will understand how to:

 * Read external data in to a DSX Jupyter notebook via DSX Object Storage and pandas DataFrames
 * Use a Jupyter notebook and Watson APIs to enrich data unstructured data using:
     * Visual Recognition
     * Natural Language Understanding
     * Tone Analyzer
 * Use PixieDust to explore data and visualize insights

# Included components

* [IBM Data Science Experience](https://www.ibm.com/bs-en/marketplace/data-science-experience): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.
* [Bluemix Object Storage](https://console.ng.bluemix.net/catalog/services/object-storage/?cm_sp=dw-bluemix-_-code-_-devcenter): A Bluemix service that provides an unstructured cloud data store to build and deliver cost effective apps and services with high reliability and fast speed to market.
* [Watson Tone Analyzer](https://www.ibm.com/watson/developercloud/tone-analyzer.html): Uses linguistic analysis to detect communication tones in written text.
* [Watson Natural Language Understanding](https://www.ibm.com/watson/developercloud/natural-language-understanding.html): Natural language processing for advanced text analysis.
* [Visual Recognition](https://www.ibm.com/watson/developercloud/visual-recognition.html): Understand image content.

# Featured technologies

* [Jupyter Notebooks](http://jupyter.org/): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.
* [PixieDust](https://github.com/ibm-cds-labs/pixiedust): PixieDust is an open source helper library that works as an add-on to Jupyter notebooks to improve the user experience of working with data.
* [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/): Beautiful Soup is a Python library for pulling data out of HTML and XML files.
* [Data Science](https://developer.ibm.com/code/technologies/data-science/): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.
* [Cognitive](https://developer.ibm.com/watson/): Watson is a cognitive technology that can think like a human.
* [Analytics](https://developer.ibm.com/code/technologies/analytics/): Analytics delivers the value of data for the enterprise.
* [Python](https://www.python.org/): Python is a programming language that lets you work more quickly and integrate your systems more effectively.

# Links

* [Facebook Analytics Developer Docs](https://developers.facebook.com/docs/analytics)
* [A Robot Befriends Classic Monsters Using Watson APIs](https://medium.com/ibm-developer-advocacy/a-robot-befriends-classic-monsters-using-watson-apis-part-1-76b1cc64957e)

# Blog

* http://developer.ibm.com/code/?p=17677&preview=1&_ppp=df731e279c