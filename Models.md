<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Existing Models](#existing-models)
  - [Games](#games)
  - [Company](#company)
  - [Platform](#platform)
- [Relationships Between Models](#relationships-between-models)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

##Existing Models#

### Games #
* ID
* Name
* Release Date
* Genre
* Description
* Deck
* Videos
* Images
* Developer
* Publisher
* Platforms

### Company #
* Name
* LocationAddress
* LocationCity
* LocationState
* LocationCountry
* Phone
* Images
* Website
* Description
* DevelopedGames
* PublishedGames
* Platforms

### Platform #
* Name
* ReleaseDate
* Price
* OnlineSupport
* Description
* Deck
* Images
* Companies
* Games

Each entry in the database will have its own individual page which displays all available information on it in a clear manner.

##Relationships Between Models#

![](https://github.com/bluejamesbond/cs373-idb/blob/master/other/UMLDiagram.png)

Many of the models contain interconnected information. For example, Games has the attribute Publisher, which are itself a model. For details on how models are related to each other, refer to the class diagram in the previous section. As such, the user will be able to move from model to model through links. In terms of data modeling, the team has placed importance in understanding the association relationships between the models and ensuring the foreign key constraint is applied on the dataset. Additionally, due to the many-to-many relationships that were encountered in the initial diagrams, the team has introduced association tables between Games and Companies as well as between Games and Platforms. Since the underlying database management service (DBMS) follows the relational algebra techniques (RDBMS), understanding the relationship to the Platform table can be achieved via an innerjoin with the association tables. This allows for us to efficiently query information between Companies and Platforms.

Currently, the models are being used to convert the JSON data that was scraped from GiantBomb's API into a database that can be accessed by the Python back-end. Any additional data that is scraped must first be converted as such before it can be shown on the website.
