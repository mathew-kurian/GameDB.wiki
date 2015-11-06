<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Requirements](#requirements)
  - [Infrastructure](#infrastructure)
  - [Team](#team)
  - [Deliverables](#deliverables)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Requirements

The system to be built must comply with the specifications requested by Dr Glenn Downing. The overarching requirement insists that the project must focus on relational data, which can be broken down into at least three (3) subcomponents.
  1. Use **3rd party sources** to **collect relational data**
  2. Store collected information into **SQL database** implemented on MySQL or PostgreSQL with **SQLAlchemy**
  3. Present the data through **web-accessible system** powered by **Python and Flask**.

### Infrastructure

For the user interface of this web application, 4Play serves HTML pages which contain Bootstrap and JavaScript elements to the client. 4Play also embeds relevant media that will enhance the user's experience. Although this HTML will be served statically initially, we will graduate to dynamic HTML in the second phase of the project. The data must be organized in a manner that is easily followable by users of a vast variety of experience levels. Coupled with the HTML markup, the team must also serve raw content through a RESTful API for developers making API calls. This data must be served in a way that does not give client developers a significant overhead of learning nuances of the API.

### Team

This project requires  teamwork through the agile development process. We must focus on software integration and testing throughout the course of the project.

### Deliverables

At the end of the 6 week project duration the team ensure the following deliverables:
 - Fully functional prototype of the proposed system
 - Unit tests for database querying
 - Repository of all code and mockups
 - Documentation and manuals including UML diagrams
 - Deployment scripts: production and development
 - Detailed report of development and DB Models
 - RESTFul API with documentation through Apiary
