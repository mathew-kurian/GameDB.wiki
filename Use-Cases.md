<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Cases](#cases)
  - [Basic User](#basic-user)
  - [Advanced User](#advanced-user)
  - [User Stories](#user-stories)
  - [Developer](#developer)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Cases

4Play aims to allow the average user access to information on various aspects of the video games industry, as well as to provide developers with additional options regarding this data. We expect the user to execute the following actions, based on the experience level of the user.

### Basic User

The basic user can:
* Navigate through the website, using the navbar or as hyperlinks on the pages
* Browse through the complete database on each of the homepages of the models, reached through the navbar
* Sort the database in order of any of the attributes
* Access pages dedicated to a particular element (a video game, a company, or a platform)
* Be presented with images and videos related to that element
* Move from one model to a related model through links
* Search for a particular entity
* Access the site through a variety of platforms, such as desktop or mobile.

### Advanced User

In addition, the more interested or advanced user can:
* Learn more about the team through the About page
* Learn about the process through which the webpage was created, also on the About page
* Find out the sources from which the data on the site was collected from
* Use the RESTful API to obtain the data for their own use
* Read more about the API through the documentation on Apiary

### User Stories

After some deliberation, the team was able to come up with 12 user stories and the estimated time (in hours) to implement the features listed in each story. The stories, estimated times (with group consensus), actual completion times, and assumptions made are listed below:
- As a user, I want to search the game database for a specific game.  From there, I want to see the details regarding the game's developers.

    **Estimated Time:** 5  
    **Actual Time:** 10, in conjunction with other similar user stories  
    **Assumptions:** Users would want to be able to search for a particular entity they're looking for. The infrastructure for connecting the models can probably be done using additional models that store that information.

* As a user, I want to search the game database for a specific game.  From there, I want to see the details regarding the game's publishers.

    **Estimated Time:** 5  
    **Actual Time:** 10, in conjunction with other similar user stories  
    **Assumptions:** Users would want to be able to search for a particular entity they're looking for. The infrastructure for connecting the models can probably be done using additional models that store that information.

* As a user, I want to search the game database for a specific game.  From there, I want to see the details regarding the game's supported platforms.

    **Estimated Time:** 3  
    **Actual Time:** 10, in conjunction with other similar user stories  
    **Assumptions:** Users would want to be able to search for a particular entity they're looking for. The infrastructure for connecting the models can probably be done using additional models that store that information.

* As a user, I want to search the company database for a specific company.  From there, I want to see the details for every game they have published.

    **Estimated Time:** 5  
    **Actual Time:** 10, in conjunction with other similar user stories  
    **Assumptions:** Users would want to be able to search for a particular entity they're looking for. The infrastructure for connecting the models can probably be done using additional models that store that information.

* As a user, I want to search the company database for a specific company.  From there, I want to see the details for every game they have developed.

    **Estimated Time:** 5  
    **Actual Time:** 10, in conjunction with other similar user stories  
    **Assumptions:** Users would want to be able to search for a particular entity they're looking for. The infrastructure for connecting the models can probably be done using additional models that store that information.

* As a user, I want to search the company database for a specific company.  From there, I want to see the details for every platform they have developed or published for.

    **Estimated Time:** 3  
    **Actual Time:** 10, in conjunction with other similar user stories  
    **Assumptions:** Users would want to be able to search for a particular entity they're looking for. The infrastructure for connecting the models can probably be done using additional models that store that information.

*  As a user, I am very impressed by the website and would like to learn more about the developers of this web project.

    **Estimated Time:** 1/2  
    **Actual Time:** 3  
    **Assumptions:** The graders probably need an easy way to find out who the members of the team and their contributions are.

* As a user, I want to search the game database for a specific game and view the details for that game.

    **Estimated Time:** 2  
    **Actual Time:** 2  
    **Assumptions:** Users would want more information and be able to look for it, and the information can be scraped from third party APIs.

* As a user, I want to search the company database for a specific company and view the details for that company.

    **Estimated Time:** 2  
    **Actual Time:** 2  
    **Assumptions:** Users would want more information and be able to look for it, and the information can be scraped from third party APIs.

* As a user, I want to search the platform database for a specific platform and view the details for that platform.

    **Estimated Time:** 2  
    **Actual Time:** 2  
    **Assumptions:** Users would want more information and be able to look for it, and the information can be scraped from third party APIs.

### Developer

While using the API, the user can:
* Use an ID to identify the entries
* Use the relational models to identify relationships
* Use basic database verbs to manipulate the obtained database
