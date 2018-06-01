Welcome to the Querying-knowledge-wiki wiki!

Short name: 
Build a knowledge graph for documents.

Short Description:
Use Watson NLU, python NLTK and IBM DSX to build a Knowledge Graph for documents containing tables and free-floating text. 

Introduction:
This composite code pattern aims to use Watson Natural Language Understanding, Python NLTK, Orient DB, Node-RED and IBM Data Science Experience to build a complete analytics solution that generates insights for  analyzing the unstructured text content and correlating the information across various document sources

Author:

    Neha Setia


Code:

    https://github.com/IBM/build-knowledge-base-with-domain-specific-documents/


Demo

Video:

    https://youtu.be/O4_eAFaYanY


Overview:

This composite pattern uses a combination of other individual code patterns to derive insights from unstructured text content across various data sources. It is intended for developers who want a head start to build a complete end to end solution for such insights.
This composite pattern demonstrates a methodology to derive insights with IBM Cloud, Watson services, Python NLTK, Orient DB and IBM Data Science experience using the below code patterns:

    Extend Watson text classification

    Correlate documents


Flow:

    The unstructured text data from the .docx files(HTML tables and free floating text) that need to be analyzed and correlated is extracted from the documents using custom python code.

    The text is classified using NLU and also tagged using the code pattern - Extend Watson text classification

    The text is correlated with other text using the code pattern - Correlate documents

    The results are filtered using custom python code.

    The knowledge graph is constructed.



Included components:

    IBM Data Science Experience: Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

    IBM Cloud Object Storage: An IBM Cloud service that provides an unstructured cloud data store to build and deliver cost-effective apps and services with high reliability and fast speed to market.

    Watson Natural Language Understanding: An IBM Cloud service that can analyze text to extract meta-data from content such as concepts, entities, keywords, categories, sentiment, emotion, relations, semantic roles, using natural language understanding.


Featured Technologies:

    Data Science: Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.

    Natural Language Processing: Application of computational techniques to the analysis and synthesis of natural language and speech.


