## Next Steps

For thebestbookon.com I think some next steps could be:
1. getting it setup locally (which should be relatively easy)
2. Pairing the "Ask" forms down to their simplest features/questions
3. Implementing the "Offer" form.
4. adding a database (where Q's & A's can be stored)
5. writing the db tables in python sqlalchemy (I have plenty of examples to refer to in similar projects)
6. implementing the /browse or /new recommendations view

#4 is tough annoying because db take up memory on your computer... And we could use docker, but that also adds complexity when the goal is fast learning and not conflating this with tools which may introduce friction. We can mitigate this, for now, by running the database on Open Journal Foundation server

#5 will have the steepest learning curve, which is why it's good, esp. since I have other examples to refer to:
e.g. https://github.com/Skillsera/api.skillsera.org

## Reference Example

Another way to make thebestbookon.com easier to develop is by splitting up the code for the front-end and the back-end into 2 projects like I've done for a similar project: Skillsera.

In the past, I developed a minimal application called Skillsera (which is very, very, very similar to thebestbookon.com -- we could even fork this code and start from there). It only has 2 files of consequence:
* models: https://github.com/Skillsera/api.skillsera.org/blob/master/skillsera/api/graph.py
* routes: https://github.com/Skillsera/api.skillsera.org/blob/master/skillsera/views/v1/__init__.py

## What is a Web Services, Flask, & MVC

Skillsera, and thebestbookon.com both use the very minimal Flask web framework which use Python.

Flask is a python library that one may import. It allows one to define 2 things which constitute a running web application...
[1] A controller: Generally controller includes a router which specifies url patterns which a user might type in to their url bar... e.g. /ask for thebestbookon.com/ask ... And each route pattern will be mapped to a block of controller code which is ultimately responsible for using some data Model [2] to generate a View.

This is where the idea of "MVC" generally comes from.

## MVC

Programmer writes a set of route patterns (mapping urls to functions/classes which use models to generate views).
Programmer runs the website by invoking the main file (typically for flask/python called app.py). By default, flask runs its own little "web server" (something which listens for requests on a port... like 80 or 443 which is what web browsers send on behalf of users)
User goes to a url, this results in a url being sent on port 80 or 443 to our web application's "web server". This url is passed to app.py and is looked up in the router table.
The answer of this router lookup is the corresponding function/class which is designated w/ logic to answer our query. Let's call this the AskController
The AskController then calls whatever models it needs (maybe a database lookup, or any other math stuff) and then returns stuff to the client.


This is the minimum amount of code required to create a full working / forever-runnable web application:

## Minimal Flask Example

```
from flask import Flask         # Imports the Flask module
app = Flask(__name__)           # magic: initializes the app and uses a special variable __name__ to get the name of the file we're in, e.g. app.py
@app.route('/')                 # Flask lets you attach routing logic to controllers
def hello_world():              # When `/` route is hit (i.e. the homepage), we call this function
    # call models as needed...
    return 'Hello, World!'      # 'Hello, World!' because the view returns to the user

if __name__ == "__main__":
    app.run()
```

Above, I just stuck a bunch of "controllers" in their own file for organization:
https://github.com/Skillsera/api.skillsera.org/blob/master/skillsera/views/v1/__init__.py
The controllers call out to a bunch of models defined in
https://github.com/Skillsera/api.skillsera.org/blob/master/skillsera/api/graph.py
Models are just functions that do work. They don't need to be anything related to "web applications". If we needed to get the square root of something, we'd call out to / use a model.

Instead of `'Hello, World!'`  Flask gives Controllers a nice function to take html templates you've defined and plugin/replace variables in the templates with code. Hence "templates"


The nice thing about this setup is Models can be made and tested independently of the web application

If you're a RTM (read the manual) type, here's Flask's documentation:
https://flask.palletsprojects.com/en/1.1.x/quickstart/

There's really only 3 types of tech needed for this project
* Flask (the web framework) + our python controllers
* SqlAlchemy (lets us connect to a database, define tables, and gives us very convenient ways to access data which are easier than sql) for our models
* Some minimal javascript to do things like "type in an isbn and in realtime display info about this book on the page"

For #2, this is what you want :sunglasses: https://leportella.com/sqlalchemy-tutorial.html

## The Database

At some point, we'll want to talk about what the database schema should look like.

The project itself is meant to be super easy and solve a very focused problem (which is to our advantage, and hopefully is intuitive for patrons!). I imagine a few tables?

* `Recommendations` - the info a patrons submits when recommending a book
* `Requests` - the info a patron submits to ask for a recommendation


I'm not even sure the system needs "users" or "books". Perhaps the recommendations and requests just reference an Open Library user ID and edition IDs! (edited) 

The Recommendations table may be a bit trickier than it seems... because I imagine different recommendations may consider varying numbers of books.

So it may in fact make sense to have a table called Books and also a "join table" connecting Books to Recommendations called books_to_recommendations

So in total, maybe 4 tables?

* `requests`
* `recommendations`
* `books`
* `books_to_recommendations`