<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Server](#server)
    - [Stack](#stack)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Server

The server is responsible for handling all client requests to access the website. Design choices regarding software and services used to create the server are illustrated in the sections that follow.

#### Stack

The 4Play server module features the following components:
* Support from a Flask web framework running on Python 3.4
* Flask Compressor module which minimizes the webpage footprint and improves caching on the client side
* PyJade - a template engine that converts the Jade minimal-HTML to HTML5 compatible documents
* Background preprocessor running on NodeJS - used to compile and bundle JavaScript libraries. Features include:
  * GruntJS task runner - simplifies steps required for preparing files for the server - allows workflow to be completed in a single line (see figure 1 for a list of processes packaged into Grunt)
  * Compiles JSX and front-end React framework to ensure ECMA5 compatability.

The decision to rely on the NodeJS preprocessor came after the rise in popularity of the NPM package manager which has certainly improved the flexibility of ReactJS with the aid of the open source community. The NodeJS framework also allowed for lightweight creation and maintenance of servers in JavaScript, which is the primary language used in our front-end development (semi-isomorphic).

On the front end, the database which contains the models (see section Database) is implemented through Python with the use of the SQLAlchemy toolkit. The database is referenced in the framework, set up using Flask. The user interface is written using JavaScript, in conjunction with React, HTML, and CSS with extension SASS.

**Figure 1**  
![Imgur](http://i.imgur.com/wETmzkv.png)  
**Figure 2**  
![Imgur](http://i.imgur.com/L6mmgVC.png)  
