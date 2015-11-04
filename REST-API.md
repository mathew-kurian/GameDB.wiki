<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Rest API](#rest-api)
  - [Content Addressability](#content-addressability)
  - [Pagination](#pagination)
  - [Searching](#searching)
  - [Specifications](#specifications)
    - [HTTP Protocol](#http-protocol)
    - [URI Scheme](#uri-scheme)
    - [Content Type](#content-type)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Rest API

In the initial phase, a primary focus of the team is to ensure that other developers can access and consume the collected game information. As a result, the team implemented a RESTful API, in order to adhere to project guidelines, as well as for the sake of following a standard that is known by many developers. Optimally the API should also be well-documented, flexible, and easy to use. In the second phase, we actually created the functionality of the API calls, allowing the documented API to assist a developer in obtaining data from our database. In this implementation, we made sure that the functionalities that were promised in the documentation were carried out in an effective manner. The following subsections delineates how the API is designed and implemented and how it adheres to the standards set out by REST.

### Content Addressability

Designing the API begins with the collection of data for the three models from other, preexisting API's from relevant websites. Each entity inside a model is then given an ID number. The ID number allows clients to easily access that specific item by only referencing its ID, ensuring precision of the extracted data. ID’s provide easy access in a programming context, but it is not difficult to see that this style may be more complicated in practice, since the client developer is unlikely to know the ID of the item they are looking for without being previously acquainted with the database. As such, it was necessary to implement mechanisms that allows a developer to access the data without having prior knowledge of its contents. This feature will be discussed in the following section.

### Pagination

The first step of open-ended data extraction is to allow the developers the ability to grab a portion of a model of a limited size. Because the data models are sorted in a manner that is logical, the developers would have some understanding of the content of the extracted section in addition to obtaining a quantity of data which would be useful to them. With this feature, developers can readily grab data in bulk and do not need to be aware of the precise contents of the data that they are requesting.

### Searching

While the functionality described in the previous section provides significant improvement, there still exists the problem of the client needing to retrieve specific sets of data, but not knowing the ID numbers and not wanting to resort to grabbing a large section and hoping that the data they need is included. Therefore, it was necessary to implement searches that can effectively and efficiently pass through the existing data models and find the requested data defined by conditions entered by the user. The search feature in this API will allow the developer to filter by any constraints to obtain the data they are looking for. For example, a developer may search for a list of Games of certain genre by providing the requested genre. By providing this feature, this API now has a very accessible interface, allowing developers to access the data models in multiple ways, which gives them a lot of flexibility in their code.

### Specifications

It is now necessary to discuss how the API provided by 4Play follows the specifications of a RESTful API.

#### HTTP Protocol
The first characteristic is the usage of HTTP syntax. The API meets this requirement by providing all API calls through the use of HTTP verbs (at this point only GET is available since it was decided that only read access needs to be provided).

#### URI Scheme
The next requirement to consider is the URI scheme, which maps the data models. This interface adheres to this requirement by allowing for simplistic string manipulation of URIs to access each section of the data model. This scheme is organized exactly as it is defined for each of the features described in the previous section, making it easy for developers to understand the API and use it correctly.

#### Content Type
A final, but rather crucial, consideration is the format in which the data is returned. For this API, JSON was chosen for its ability to be easily parsed by programmers. Overall, through fulfilling these requirements, it can be seen that this API is indeed RESTful and therefore follows a scheme that will be simplistic to use.
