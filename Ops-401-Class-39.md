# What is SQL?

If you haven’t written anything with SQL before, it’s easy to fall into the trap of “oh, SQL is that thing for getting data out of a database” and that underestimation of it’s power and complexity directly leads to many of the security issues that occur when you put a web application in front of a SQL database.

It’s not usually regarded this way, but SQL is a full programming language unto itself. Every ridiculous stunt or weirdness that some ill advised programmer has thought of has been done with some version of SQL.

In fact, it’s probably better if you start mentally substituting the word “command” every time you hear “query”. In particular if you’re trying to convince an executive or someone about the potential seriousness of SQL Injection attacks, saying: “This flaw lets attackers execute arbitrary commands on our server.” Sounds much more frightening than something that otherwise sounds like: “They can run reports on our data.”


### What’s a Database Table?
If (in the midst of your other IT duties) you were suddenly tasked with opening up a ‘Ye Olde Cheese Shoppe’ booth at the local farmers market and weren’t allowed to use computers, you’d probably fall back on making lists of what you had on hand, what prices the items were selling for, etc.

In a database, these lists are called tables – and they’re the fundamental building block of how data is structured in a database. At its core, a table is simply a list of information.

I find that it’s sometimes helpful to think of database tables like sheets in a spreadsheet. Each sheet is the list and the columns in that sheet are the attributes of the items in that list.


### What are the basic SQL Commands?
Data doesn’t magically get into a database (unless you took that one elective offered at Hogwarts). You use SQL commands to Create, Read, Update and Delete (CRUD) the information inside of your tables. Most web applications and frameworks revolve around these same principles, building out forms to manipulate the underlying data which is stored in the database.

It’s important to know these commands as SQL Injection attacks are built upon the notion of altering what you would expect to happen and slipping past your defenses.

**_A note about SQL Syntax_**
A common convention when writing SQL statements is to make the SQL command words capitalized and to lowercase the words that would change statement to statement (table names, options, etc.)


### How To Select Data?
Select statements have lots of options and can get really complex, but the most important thing to know about is filtering (adding conditions to get only the rows you really want in a table) – this is where the most common type of SQL injection attack occurs.


### Why is string concatenation the root of all evil?

String concatenation (the fancy programmers word for smashing smaller strings together into one larger string) is a quick and easy way to build SQL statements.

String concatenation doesn’t care what you pass into it. It doesn’t know what an “id” is supposed to look like, so when a malicious trickster changes the “id” value in the URL from a 1 to:

URL: /show_me_the_cheese?id=(UPDATE products SET price = 0.1 WHERE ID = 1)

The same web application code will be executed as before:

sql_string = “SELECT * FROM products WHERE id = ” + id

Except this time the sql_string will have a value of:

SELECT * FROM products WHERE id =
    (UPDATE products
     SET price = 0.1
     WHERE ID = 1)

That’s a 100% valid SQL statement. The subquery that was swapped in place of the id of 1 will execute first and will let anyone order as much Bravino as they want for a dime.

### How do Web Frameworks Prevent SQL Injection?
While web frameworks are typically thought of to be productivity enhancers, most incorporate best security practices for their programming language. Security (and in particular web security) is a complex topic and it’s exceedingly difficult to cover all the angles that you’d need to on your own.

In general, web frameworks prevent SQL injection attacks by providing easy methods of data querying so that developers aren’t seduced into writing hideously vulnerable SQL string concatenation statements.

**_They perform two important tasks:_**

First, they offer specific user input sanitization countermeasures to defeat common SQL Injection patterns: the framework will strip NULL characters, line breaks, single quotes, etc. that are often used to piggyback additional SQL commands into an intended query.

Second, they provide a syntax for declaring what a SQL statement is supposed to look like before actually trying to execute it. Depending on what framework you’re using, the name may vary, but the intent is the same: make sure that the form of the SQL statement that you want to execute is correct prior to running it.


### What’s vulnerable to SQL injection attacks?
Traditionally SQL Injection attacks (which have been around since the invention of the HTML

tag) have been the domain of big web applications. Sites that you interact with by opening up Chrome and typing some URL in the “everything bar” and being on your way.
Since those early days of the web a couple important developments have happened: one technological and one user focused.

The user development was simply that a billion people have now gotten online and while some still Google for “Facebook.com” to check their “E-Messages” – most people are more comfortable with browsers and general web concepts than any other generalized form of computing interface.

The technological advancement was the development of SQLite (which you may have used earlier in the article) as an absolutely crackerjack, free portable database – and this is where ice should chill your spine – suitable for use in things like mobile app development, Internet of Things Devices, Networking Equipment and any other geegaw that would previously have made use of a poorly formatted text file as a storage mechanism.

### Together, these two advancements are responsible for:

* Everything having a web configuration interface backed by a database.
* Everything being susceptible to SQL injection attacks.

Which is why we now live in a world where:

* Smart Home Hubs
Smart home hubs can be compromised. Their credentials overridden, people could spy on you from your own security system.

* Network Equipment
Once cracked, network devices like routers and switches offer a tremendous foothold for launching more in depth attacks deeper into a network.

* Fancy Electric Sport Cars
Have to date mostly only had their accounts compromised, but it’s not unthinkable that things like remotely disabling the car (a modern anti-theft feature), or other more dangerous features could be implemented. Other manufacturers have already been remotely hacked.

* Android Apps
Once compromised your private pictures and contacts are vulnerable.

* iOS Apps
The interconnectedness of mobile apps and the APIs they depend upon offer a new entry point for many SQL Injection attacks.

<br>

All content cited from [Varonis](https://www.varonis.com/blog/sql-injection-identification-and-prevention-part-1/).

***
This content is relevant to our coursework as it provides foundational awareness around SQL injection, something we are studying this week.