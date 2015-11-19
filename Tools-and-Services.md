<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Summary](#summary)
  - [Frontend](#frontend)
  - [Server](#server)
  - [Database](#database)
  - [Hosting](#hosting)
- [Hosting, in more detail](#hosting-in-more-detail)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

##Summary

###Frontend
* [Pyjade](https://github.com/SyrusAkbary/pyjade)
* [React](https://facebook.github.io/react/)
* [Sass](http://sass-lang.com/)
* [Bootstrap](http://getbootstrap.com/)

###Server
* [Flask](http://flask.pocoo.org/)
* [NodeJS](https://nodejs.org/en/)
* [GruntJS](http://gruntjs.com/)

###Database
* [SQLAlchemy](http://www.sqlalchemy.org/)
* [MySQL](https://www.mysql.com/)
* [Apache Solr](http://lucene.apache.org/solr/)

###Hosting
* [Rackspace](http://www.rackspace.com/)
* [Namecheap](https://www.namecheap.com/)

##Hosting, in more detail
1. **Setup**

    Create a developer account at [developer.rackspace.com](https://developer.rackspace.com/).

2. **Creating Server**

   Go to [mycloud.rackspace.com](https://mycloud.rackspace.com/) and click on create a server. Follow their instructions. The server can now be accessed through `ssh root@server.ip.address`. Remember to also set up the purchased domain to point to this IP address.

3. **Setting up Server**

    NodeJS has a guide [here](https://nodejs.org/en/docs/guides/anatomy-of-an-http-transaction/) that is very useful.

4. **Setting up Flask**

    Refer to Flask's Quickstart tutorial [here](http://flask.pocoo.org/docs/0.10/quickstart/).
