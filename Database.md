<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Database](#database)
  - [Infrastructure](#infrastructure)
    - [Model Attributes](#model-attributes)
    - [Relationships Between Models](#relationships-between-models)
    - [UML Diagram](#uml-diagram)
  - [Models](#models)
    - [SQLAlchemy](#sqlalchemy)
      - [Tables](#tables)
      - [Relationships](#relationships)
      - [Views](#views)
  - [Presentation](#presentation)
    - [Sorting](#sorting)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Database

As per the requirements of this project, a database is employed in this project to store, sort, and present the information. The following subsections delve into more detail regarding the structure of these tables and their relationships, as well as to the reasons why we chose to design them in the way that we did.

### Infrastructure

After careful review, the team has adopted a tri-modular system:

  1. Games
  2. Platforms
  3. Companies

The system also features supporting entities in order to store associations between the primary tables.

  1. GameCompany
  2. GamePlatform
  3. CompanyPlatform (materialized view)

Additionally, the team designed a `URLs` table to store information about embedded media for the aforementioned entities.

#### Model Attributes

| Table     | Columns     |
| :------------- | :------------- |
| Games       | ID, Name, Release Date, Genre, Description, Deck, Videos⁺, Images⁺, Developers⁺, Publishers⁺, Platforms⁺ |
| Companies | ID, Name, LocationAddress, LocationCity, LocationState, LocationCountry, Phone, Videos⁺, Images⁺, Website, Description, DevelopedGames⁺, PublishedGames⁺, Platforms⁺ |
| Platforms | ID, Name, ReleaseDate, Price, OnlineSupport, Description, Deck, Videos⁺, Images⁺, Companies⁺, Games⁺ |
| GamePlatform | Game_ID, Platform_ID, Game_Deck⁺, Platform_Deck⁺ |
| GameCompany | Game_ID, Company_ID, Game_Deck⁺, Company_Deck⁺ |
| CompanyPlatform⁺⁺ | Platform_ID, Company_ID, Platform_Deck⁺, Company_Deck⁺ |
| URLs | ID, Source, Entity_ID, Entity_Type |

⁺ Retrieved on access by SQLAlchemy  
⁺⁺ View

**Attribute Explanations**

1. Games

    * ID -- unique number given to each entity in a model
    * Name -- the name of the entity
    * Release Date -- release date of the game
    * Genre - genre of the game (action, strategy, etc)
    * Description -- summary of the game
    * Deck -- a shorter version of the summary
    * Videos -- related videos
    * Images -- related images
    * Developers -- Companies which developed the game
    * Publishers -- Companies which published the game
    * Platforms -- platforms which the game was released on

2. Companies

    * ID -- unique number given to each entity in a model
    * Name -- the name of the entity
    * LocationAddress -- address of the company
    * LocationCity -- city in which the company is located in
    * LocationState -- state in which the company is located in
    * LocationCountry -- country in which the company is located in
    * Phone -- the company's phone number
    * Website -- link to the company's site
    * Description -- description of the company
    * DevelopedGames -- list of games that was developed by the company
    * PublishedGames -- list of games that was published by the company
    * Platforms -- platforms which the company has released games for

3. Platforms 

    * ID -- unique number given to each entity in a model
    * Name -- the name of the entity
    * ReleaseDate -- release date of the platform
    * Price -- price of the platform
    * OnlineSupport -- whether or not the platform has online support
    * Description -- description of the platform
    * Deck -- shorter description
    * Companies -- companies which has released games for this platform
    * Games -- games available on this platform

4. GamePlatform

    * Game_ID -- ID of the game to connect to the platform
    * Platform_ID -- ID of the platform to connect to the game
    * Game_Deck -- deck of the game
    * Platform_Deck -- deck of the platform

5. GameCompany

    * Game_ID -- ID of the game to connect to the company
    * Company_ID -- ID of the company to connect to the game
    * Game_Deck -- deck of the game
    * Company_Deck -- deck of the company

6. CompanyPlatform

    * Company_ID -- ID of the company to connect to the platform
    * Platform_ID -- ID of the platform to connect to the company
    * Platform_Deck -- deck of the platform
    * Company_Deck -- deck of the company

7. URLs

    * ID -- unique number given to each entity in a model
    * Source -- source of the URL
    * Entity_ID -- ID of the entity the embedded URL is for
    * Entity_Type -- type of the entity

#### Relationships Between Models

Many of the models contain interconnected information. For example, Games has the attribute Publisher, which are itself a model. For details on how models are related to each other, refer to the class diagram in the previous section. As such, the user will be able to move from model to model through links. In terms of data modeling, the team has placed importance in understanding the association relationships between the models and ensuring the foreign key constraint is applied on the dataset. Additionally, due to the many-to-many relationships that were encountered in the initial diagrams, the team has introduced association tables between Games and Companies as well as between Games and Platforms. Since the underlying database management service (DBMS) follows the relational algebra techniques (RDBMS), understanding the relationship to the Platform table can be achieved via an innerjoin with the association tables. This allows for us to efficiently query information between Companies and Platforms. Since there are connected tables, there are two association tables:

- GamesPlatform
- GamesCompanies

Also, the system uses a materialized view called CompanyPlatform which is used to complete the 3 way relationship with minimal data duplication.

#### UML Diagram

![](https://raw.githubusercontent.com/bluejamesbond/cs373-idb/master/other/UMLDiagram.png)

### Models

The database, implemented through Python and SQLAlchemy, includes several models with topics pertaining to the gaming industry that should interest the users of the website. The models provide large amounts of data available to users who wish to have access to in-depth information on a particular entity, be it a specific game, a publisher, or a gaming platform. The user will be able to browse the databases in an organized manner, to be described in detail in a later section. The majority of the database implementation will be done by Matt Kim.

#### SQLAlchemy

The team relied on the Python library called SQLAlchemy in order to convert the SQL entities into object relational mapping. Dubbed ORM, the mapping allows users to access the entities as objects which can then be read and modified without the direct use of SQL queries.

##### Tables
The Table API allows users to define the mapping between SQL columns and object attributes. This ensures that all database-dependent code is both concise and readable.

```Python
class Company(Base, Serializer):
  # ...
  description = Column(Text(4294967295))
```

Usage:

```Python
electronicArts = session.query(Company).get(1)
print(electronicArts.description)
```

##### Relationships
One of the most powerful features of SQLAlchemy is the Relationship API. The API allows developers to include attributes in model that require an join with related tables. In the following example, the Game model has "hybrid" attribute which performs an inner join during runtime.

```Python
class Game(Base, Serializer):
  __tablename__ = 'games'
    # ...
  images = relationship(Url, primaryjoin=and_(Url.entity_id == id, Url.entity == __tablename__, Url.type == 'image'),
                          foreign_keys=[Url.entity_id], viewonly=True)
```

##### Views
Although SQLAlchemy does bind to the the optimized views feature that SQL offers, the ORM does imitate the feature by allowing developers to create tables based on a query. The following example shows the 4Play `CompanyPlatform` table which is used to optimize the "indirect" association between Companies and Platforms.

``` Python
class CompanyPlatform(Base, Serializer):
    __public__ = ['company_id', 'platform_id', 'platform_name', 'company_name', 'platform_deck', 'company_deck']
    __mapper_args__ = {
        'primary_key': [GameCompany.company_id, GamePlatform.platform_id]}
    __table__ = select(
        [GameCompany.company_id, GamePlatform.platform_id, GamePlatform.platform_name.label('platform_name'),
         GameCompany.company_name.label('company_name'), GamePlatform.platform_deck.label('platform_deck'),
         GameCompany.company_deck.label('company_deck'), GamePlatform.platform_image.label('platform_image'),
         GameCompany.company_image.label('company_image')]). \
        select_from(
        join(GameCompany, GamePlatform,
             GameCompany.game_id == GamePlatform.game_id)
    ).distinct().group_by('company_id', 'platform_id').alias()
```


In the end, the modularity, functionality, and maintainability offered by SQLAlchemy outweighed the steep learning curve.

### Presentation

Each entry in the database will have its own individual page which displays all available information on it in a clear manner. The models are initially reached through a "summary" style homepage, where all available data in that model is presented in a tabular format. The rows of the table represent entries in the model, and the columns of the table contains attributes shared by all entries of the table. A minimum of 5 attributes is available per model. To help the user find related information, the data in the table are links that can redirect the user to the detailed information page of that particular attribute, if such information is available. The data in the models are collected through use of RESTful API, detailed in the RESTful API section.

To satisfy the requirement of embedded media, each page has a small number (approximately four) of video links and images to enhance user experience. The URLs for these videos and images are stored in the database entries for each individual page. This media serves to give viewers a significantly higher amount of content than possible with words, while not cluttering the page.

#### Sorting

For ease of data collecting and analysis, the entries can be sorted in order of a particular attribute. For example, the table of video game titles can be sorted by ascending or descending release dates. This behavior is prompted by clicking on the headers of the columns. The feature allows users to organize information in the way that is most convenient for them. The individual entries can be clicked on to expand into a full webpage with more extensive information on the subject, including photos as well as information that could not be clearly presented in the initial table.
