<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Search](#search)
  - [Introduction](#introduction)
  - [Apache Solr](#apache-solr)
  - [API](#api)
  - [User Interface](#user-interface)
  - [Conclusion](#conclusion)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Search

### Introduction

Users of the site would probably want to be able to look for a particular game without having to look through an entire database for it. Therefore, a search was implemented as part of Phase 3. This section discusses the tools and techniques that the 4Play team used when creating the search mechanism for this web application. The explanation will begin with how the tool Solr, developed by Apache, was set up and used and how that contributed to 4Play’s search engine in the API and in the user interface. The explanation will conclude with a description of how this feature enhances our site.


### Apache Solr

The starting point for implementing a search feature was the tool called Solr, by Apache. This tool indexed the json files that provided data for the database models and created a mapping between words and documents. With this, it was possible to simply use Solr’s querying feature to query words and find the respective documents that matched this query. The query will hit on a document if the name or description contains the word or words that were searched for. This query feature was very useful in the development of the search capability in our API.


### API

For the search feature in our API, a search API call would make a HTTP request to Solr to get the data. We have configured this to return relevant results under each data model and the fields that this would return consists of the name, the id, and the description of the relevant document. The Solr data would in turn be converted into JSON data that consists of the list of 10 results and this data would be fed back to the developer making the API call. Indexing is supported so that a developer making an API call can get a certain subset of the results. In addition, an offset is provided to give a developer a starting point from which they can obtain data. This feature is useful in the API calls, as well as for the different lists displayed in the user interface.


### User Interface

The search feature in the user interface runs similarly to the functionality of the search feature for the API call. When a user types into the search bar and hits enter, a request to Solr is made and JSON data is returned that is similar to the data returned in an API call. From here, this data is output in a list of clickable links that will open the page that contains that specific document. With this implementation, our search feature is very easy to use and provides relevant data immediately for a user.


### Conclusion

Through the use of Apache Solr, 4Play has developed its search functionality to be relevant and simple to use. Our API consists of a clean URL scheme that can be easily used by developers of all programming levels. The search feature in the user interface consists of prompt and relevant results that are easily visible and navigable, allowing users of all levels of technological experience to be able to maneuver through the 4Play site. Now there no longer exists the problem of having to do manual searches. With these mechanisms, the search features have opened up the 4Play web application to a wider range of uses that push it towards the goal that we set for ourselves when we began this project in phase 1.
