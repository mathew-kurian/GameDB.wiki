_The server is responsible for handling all client requests to access the website. Design choices regarding software and services used to create the server are illustrated below._

## Stack
The 4Play server is backed at the lowest level by Node.js, and notably npm, its package library, which is used in conjunction with Grunt. Node.js allows for lightweight creation and maintenance of servers in JavaScript, which is the primary language used in our front-end development. Grunt is the tool used to simplify the steps that are required for preparing files for the server, allowing the workflow to be completed in a single line in the terminal. The processes that are packaged into Grunt can be found above GruntJS in Figure 2. 

In the front end, the database which contains the models (see section Database) is implemented through Python with the use of the SQLAlchemy toolkit. The database is referenced in the framework, set up using Flask. 
