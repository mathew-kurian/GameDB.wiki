<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Database](#database)
  - [Infrastructure](#infrastructure)
  - [Models](#models)
    - [Design](#design)
    - [SQLAlchemy](#sqlalchemy)
    - [Presentation](#presentation)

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

### Models

The database, implemented through Python and SQLAlchemy, includes several models with topics pertaining to the gaming industry that should interest the users of the website. The models provide large amounts of data available to users who wish to have access to in-depth information on a particular entity, be it a specific game, a publisher, or a gaming platform. The user will be able to browse the databases in an organized manner, to be described in detail in a later section. The majority of the database implementation will be done by Matt Kim.

#### Design

Each model is initially reached through a "summary" style homepage, where all available data in that model is presented in a tabular format. The rows of the table represent entries in the model, and the columns of the table contains attributes shared by all entries of the table. A minimum of 5 attributes is available per model. To help the user find related information, the data in the table are links that can redirect the user to the detailed information page of that particular attribute, if such information is available. The data in the models are collected through use of RESTful API, detailed in the RESTful API section.

#### SQLAlchemy

#### Presentation

For ease of data collecting and analysis, the entries can be sorted in order of a particular attribute. For example, the table of video game titles can be sorted by ascending or descending release dates. This behavior is prompted by clicking on the headers of the columns. The feature allows users to organize information in the way that is most convenient for them. The individual entries can be clicked on to expand into a full webpage with more extensive information on the subject, including photos as well as information that could not be clearly presented in the initial table.
