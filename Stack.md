The 4Play server module features the following:
* Support from a Flask web framework running on Python 3.4
* Flask Compressor module which minimizes the webpage footprint and improves caching on the client side
* PyJade - a template engine that converts the Jade minimal-HTML to HTML5 compatible documents
* Background preprocessor running on NodeJS - used to compile and bundle JavaScript libraries. Features include:
  * GruntJS task runner - simplifies steps required for preparing files for the server - allows workflow to be completed in a single line (see figure 1 for a list of processes packaged into Grunt)
  * Compiles JSX and front-end React framework to ensure ECMA5 compatability.


The 4Play server module is supported by Flask web framework running on Python 3.4. The server also features a Flask Compressor module which minimizes the webpage footprint and improves caching on the client side. Additionally, the server relies on PyJade - a template engine - in order to convert the Jade minimal-HTML to HTML5 compatible documents. Coupled with the Python server is a background preprocessor running on NodeJS. The team relies on the NodeJS framework for compiling and bundling JavaScript libraries. Powered by the GruntJS task runner, the preprocessor also compiles JSX and the front-end React framework to ensure ECMA5 compatibility. Grunt is the tool used to simplify the steps that are required for preparing files for the server, allowing the workflow to be completed in a single line in the terminal. The processes that are packaged into Grunt can be found above GruntJS in Figure 1. 

The decision to rely on such a preprocessor came after the rise in popularity of the NPM package manager which has certainly improved the flexibility of ReactJS with the aid of the open source community. The NodeJS framework also allowed for lightweight creation and maintenance of servers in JavaScript, which is the primary language used in our front-end development (semi-isomorphic).

On the front end, the database which contains the models (see section Database) is implemented through Python with the use of the SQLAlchemy toolkit. The database is referenced in the framework, set up using Flask. The user interface is written using JavaScript, in conjunction with React, HTML, and CSS with extension SASS.

**Figure 1**  
![Imgur](http://i.imgur.com/wETmzkv.png)  
**Figure 2**  
![Imgur](http://i.imgur.com/L6mmgVC.png)  
