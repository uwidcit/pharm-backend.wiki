This explanation is based on the file structure of the application.

App - contains the main folders of the application (MVC files, main file, config file etc.)
app.create_app() - registers views to app

__init__.py - Allows all files within the directories and their contents to be importable throughout the app.
ex. 
from product import *
__You can now import any methods from the product.py controller.

main.py - connects app configurations and settings and runs the app.

config.py - sets up application variables such as database connection, type of environment (debug, production) etc.

MVC patterns are held in folders where each model has their own dedicated file for view, controller and model.They are found in folders named models, views and controllers.

wsgi.py - takes instance of Flask app from main and runs it in PRODUCTION.

manage.py - Allows developers to perform database actions within app.  Works as an interface for controllers to place data into database.
Use this in command line as python3 manage.py <method-name>

Procfile - tells Heroku to run gunicorn production version of the app.

initDB.py - redundant as manage.py initDB command does the same thing; they both initialise an empty database instance.

app.json - contains application information (name, description etc.)

migrations - This folder uses albemic migration manager system to perform changes to database.

env.py - adds basic table migration configurations for offline and online (local and production) mode.


