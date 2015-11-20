<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Tools and Services](#tools-and-services)
  - [Hosting](#hosting)
    - [Setup](#setup)
    - [Environment](#environment)
  - [NodeJS](#nodejs)
    - [Libraries](#libraries)
  - [Python](#python)
    - [Libraries](#libraries-1)
  - [Media](#media)
  - [Other](#other)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Tools and Services
The following section focuses on the services, libraries, and frameworks we relied on for the 3 web components: hosting, front-end, and backend.

### Hosting
- [Rackspace](http://www.rackspace.com/)
- [Namecheap](https://www.namecheap.com/)

#### Setup

Create a developer account at [developer.rackspace.com](https://developer.rackspace.com/). Go to [mycloud.rackspace.com](https://mycloud.rackspace.com/) and click on create a server. Follow their instructions. The server can now be accessed through `ssh root@server.ip.address`. Remember to also set up the purchased domain to point to this IP address.

#### Environment

Our system was built using a Python and NodeJS. Python modules were installed using `pip` manager; NodeJS modules required `npm`. Since the RackSpace server had very low memory, we increased the swap space to 1GB which allowed much larger applications to run. The system also relied on MySQL which we used to set up.

### NodeJS
The NodeJS framework was used to pre-process content for the Python web server. NodeJS was also equipped with a process manager which helped us better manager background tasks i.e. the server and search engine.

#### Libraries
The following describes some of the most important NodeJS dependencies. The complete list of dependencies can be seen in out [package.json](https://raw.githubusercontent.com/bluejamesbond/cs373-idb/master/package.json)

- **`async@1.4.2`**: Provided a way to track and manage asynchronous function calls
- **`fixed-data-table@^0.4.7`**: Efficient React library for handling large tables with minimal impact on usability
- **`moment@^2.10.6`**: Library used to handle parsing/formatting time formatting
- **`cheerio@^0.19.0`**: Used for picking out DOM elements while scraping for content
- **`react-router@^1.0.0-rc3`**: React-based module for creating "dynamically" loaded webpages using the HistoryAPI
- **`react@^0.14.1`**: Front-end data and event binding framework
- **`superagent@^1.4.0`**: Cross-browser wrapper for AJAX requests
- **`underscore@^1.8.3`**: Go-to tool-belt for JavaScript developers who want to have Python like syntax on the web and the benefits of chaining
- **`pm2@^0.15.8`**: Used to run and monitor long-runing processes on the server like the Flask app and the Solr instance. The following image shows active processes on the server
![](http://i.imgur.com/6EgnHh1.png)
- **`grunt`**: Ran a series of short tasks which were used to prepare static content for the website
![](http://i.imgur.com/qU2juqz.png)

### Python
A Python framework was used to create the web server which served all the content to clients visiting the site.

#### Libraries
- **`flask`**: Content provider and route handler for the web server
- **`flask-compress`**: Compressed and minified the outgoing data
- **`ijson`**: Streamed JSON reader used in low-memory environments
- **`pyjade`**: HTML template engine
- **`PyMySQL`**: SQL-Python Connector
- **`SQLAlchemy`**: Models the SQL tables and allows for ORM-style access to the database
- **`pysolr`**: Used to interface with the local Solr instance

### Media
In order build a set of related media, the team scraped Google Images and Youtube. The content is then presented on the website. When a picture does not load in the front-end, the application tries to fetch another image in hopes of replacing broken media. Both aesthetic and performance implications were taken into consideration when acquiring the resources.

### Other
- **MySQL**: Used to store all the information presented in the website
- **Apache Solr**: Indexed searching framework
