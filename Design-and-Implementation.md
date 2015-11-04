<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Design](#design)
    - [I/O Model](#io-model)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Design

In order to meet the aforementioned requirements and maximize usability, the 4Play team developed a two module system which consists of a **database** and a **web server**.

  - **Database**: Stores game information in a normalized and indexable format
  - **Web Server**: Presents the information to the client

#### I/O Model

The figure displayed below shows the high-level input/output model of the system. The following subsections will discuss 4Play’s design decisions and explicate how each module works.

![](http://i.imgur.com/KO0FcbD.png)
