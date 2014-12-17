An overview of how Java web apps work, written for noobs by a noob. I don't guarantee any of the information here to be correct. This is just a summary of my experience.

# Environment

From a high level, a web application deployment might look something like this:

```
[Relational Database]---[Application]---[NoSQL Database]
                              |
                       [Load Balancer]
```

Each piece of the deployment performs different roles:

Relational Database (optional): This is a server (or cluster of servers) running a relational database. This is used to persist relational data. Relational data is data that is stored in tables that can reference other tables to model how data relates. While technically optional, relational databases are extremely widely used for data persistence. If your data is well-described using words like "Object A a one-to-many relationship with Object B" or "Object B has a many-to-many relationship with Object C" and you need to persist your data, you probably want a relational database. Examples include PostgreSQL, HSQLDB, SQLite and MariaDB.

NoSQL Database (optional): This is a server (or cluster of servers) running a non-relational database. These vary widely in their uses. The common element is that they don't format the data into tables, although the exact alternative may vary. They may use documents, key-value pairs, keyspace columns, graphs or mixed data structures. NoSQL databases have a reputation for high performance, although this varies on use case and configuration. Examples of NoSQL datastores include Redis, MongoDB and Cassandra.

Application: Your code lives here. This is a server (or cluster of servers) that listens for HTTP requests and prepares HTTP responses. This might involve communicating with the database(s), or talking to other application servers. For example, if you are writing an eCommerce application your code might get a list of items the user can buy by querying the database and prepare a nice store page so the user can browse the items. When the user wants to buy an item, your application might talk to a credit card company's application to process the payment and a shipping company's application to arrange the item to be shipped, before finally updating the database with the order information. Applications are deployed to Application Servers or Web Containers. The Server or Container handles most of the HTTP server functionality, allowing you to focus on your application's specific logic. Apache Tomcat is the most widely used Java Web Container, while JBoss/Wildfly, Jetty and GlassFish are examples of Java Application Servers.

Load Balancer (optional): If you have more than one application server, you'll need a load balancer to act as the "public gateway" for your deployment. The load balancer takes incoming HTTP requests and routes them to application servers in a way that avoids overloading any given server. Nginx is a very widely used load balancer.

The above pieces could all be deploying on a single physical server, or many physical servers, or as many virtual machines running on a cloud hosting provider, or one of several other deployments. The important thing is that there are several processes working together to make a web application work.

# Zooming in: The Application

In a standard Java application, we have a single entry point- the main method. The application starts execution at the top of the main method and stops at the end of the main method. But web applications don't stop on their own- they sit around waiting for HTTP requests, so a main method doesn't make sense here.

In a web application, we have a few entry points:

1. When our application is deployed, a context initialization event occurs. This is a good time to initialize resources that will be used throughout our application (e.g. opening database connections).
1. When our application receives an HTTP request, a new thread is spawned and any classes configured to listen to those HTTP requests will be used from within that thread to form the response. This is where the majority of our code will be.
1. When our application is stopped, a context destruction event occurs. This is a good time to release any resources we obtained during initialization (e.g. closing database connections).

Of course, we can manually spawn and destroy additional threads to take care of background tasks. 