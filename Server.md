<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Server](#server)
    - [Flask](#flask)
      - [Stack](#stack)
    - [Preprocessor](#preprocessor)
      - [Stack](#stack-1)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Server

The server is responsible for handling all client requests to access the website. Design choices regarding software and services used to create the server are illustrated in the sections that follow.

#### Flask

An integral component of the system is the Python Flask framework. The framework effectively maps incoming requests to the correct handler which in turn serves the correct content. The system also relies on a Compressor module which minimizes the webpage footprint and improves caching on the client side. A template engine called PyJade converts the Jade minimal-HTML to HTML5 compatible documents. The user interface is written using JavaScript, in conjunction with React, HTML, and CSS with extension SASS.

#####  Stack

![](http://i.imgur.com/L6mmgVC.png)  

#### Preprocessor
One major component of the Server is the preprocessor. The preprocessor prepares the JavaScript and CSS for the front end. In order to automate the process, the team employed GruntJS using the NodeJS platform. The decision to rely on the NodeJS preprocessor came after the rise in popularity of the NPM package manager which has certainly improved the flexibility of ReactJS with the aid of the open source community. The NodeJS framework also provided lightweight process manager which managed the Python server. The JavaScript framework for the preprocessor allowed the team to harness the benefits of isomorphic apps. 

##### Stack

![](http://i.imgur.com/wETmzkv.png)  
