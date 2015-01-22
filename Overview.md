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

NoSQL Database (optional): This is a server (or cluster of servers) running a non-relational database. These vary widely in their uses. The common element is that they don't format the data into tables, although the exact alternative may vary. They may use documents, key-value pairs, keyspace columns, graphs or mixed data structures. NoSQL databases have a reputation for high performance, although this varies on use case and configuration. If you have multiple application servers, a NoSQL database is one way to share state between them without the performance overhead of a relational database. Examples of NoSQL datastores include Riak, Redis, MongoDB and Cassandra.

Application: Your code lives here. This is a server (or cluster of servers) that listens for HTTP requests and prepares HTTP responses. This might involve communicating with the database(s), or talking to other application servers. For example, if you are writing an eCommerce application your code might get a list of items the user can buy by querying the database and prepare a nice store page so the user can browse the items. When the user wants to buy an item, your application might talk to a credit card company's application to process the payment and a shipping company's application to arrange the item to be shipped, before finally updating the database with the order information. Applications are deployed to Application Servers or Web Containers. The Server or Container handles most of the HTTP server functionality, allowing you to focus on your application's specific logic. Apache Tomcat is the most widely used Java Web Container, while JBoss/Wildfly, Jetty and GlassFish are examples of Java Application Servers.

Load Balancer (optional): If you have more than one application server, you'll need a load balancer to act as the "public gateway" for your deployment. The load balancer takes incoming HTTP requests and routes them to application servers in a way that avoids overloading any given server. Nginx is a very widely used load balancer.

The above pieces could all be deploying on a single physical server, or many physical servers, or as many virtual machines running on a cloud hosting provider, or one of several other deployment strategies. The important thing to know is that there are several processes working together to make a web application work.

# Zooming in: The Application

In a standard Java application, we have a single entry point- the main method. The application starts execution at the top of the main method and stops at the end of the main method. But web applications don't stop on their own- they sit around waiting for HTTP requests, so a main method doesn't make sense here.

In a web application, we have a few entry points:

1. When our application is deployed, a context initialization event occurs. This is a good time to initialize resources that will be used throughout our application (e.g. opening database connections).
1. When our application receives an HTTP request, a new thread is spawned and any classes configured to listen to those HTTP requests will be used from within that thread to form the response. This is where the majority of our code will be.
1. When our application is stopped, a context destruction event occurs. This is a good time to release any resources we obtained during initialization (e.g. closing database connections).

Of course, we can manually spawn and destroy additional threads to take care of background tasks outside of an HTTP request if necessary. 

Since most of our code is responsible for responding to HTTP requests, let's examine the lifecycle of a typical request. We can imagine the request as passing through "layers" of our application:

```
        | Client-Side (Javascript)        |  | Server-side (Java)                       |  | Database (SQL or other API) |
        [ View Layer ]--[ Presenter Layer ]--[ Service Layer ]--[ Database Access Layer ]--[ Database ]
```

On the client side, we divide our web UI into two layers. The View layer is responsible for managing the actual UI elements on the page. It creates the actual text boxes and labels and buttons that the user clicks on and arranges and styles them on the page. When the UI elements are interacted with, the view delegates to the Presenter layer.

The Presenter layer contains the client-side logic. It contains the client-side state relating to the application logic. It can use the View's API to manipulate the view to reflect changes in that state, as well as send requests and receive responses to and from the server-side application.

While we could merge the View and Presenter layers into a single layer, keeping them separate has a few advantages. For one, the browser DOM tree is relatively slow, so constructing views is computationally expensive. We can separate the UI out and singleton-scope it to improve rendering performance. Keeping the view and logic separate also lets us easily reuse the same logic across different views- for example, we could have desktop and mobile versions of our view that use the same logic.

On the server side, we have a service layer which responds to HTTP requests. The service layer is typically quite simple- in a basic web application, it mostly delegates to the database access layer.

The database access layer is responsible for persisting and retrieving objects into and out of the database. While we could merge this with the service layer, we generally make this a separate layer for two reasons. Firstly, we often have multiple services that need to access the same data, and separating our database code from our service code allows us to reuse it more easily. Secondly, database code is often "messy" with lots of long SQL statements. Abstracting complex SQL queries into a separate layer helps keep the rest of our code clean and organized.

Let's use an example to illustrate how these layers work together. Say we have a image website where users can view many image thumbnails at once. On the client side, we construct a view which assembles a web page with the title of out website and widgets for displaying images. We also construct a presenter object. This presenter object sends a request to the server say "get me image #268 and the next 20 images after it". The service layer delegates to the database layer, which provides a method to retrieve a set of images from the database. The database layer runs the query and gets the image data result set back from the database. It uses the result set to build a list of image data and returns this list to the service layer. The service layers sends the image data back as an HTTP response to the presenter. The presenter can update its internal state model with the received image data, and then pass the image URLs to the view. The view can now add the images to the web page and the user can see the images. When user clicks on an image, the view calls the presenter saying "please display image #271" and the process starts over again.