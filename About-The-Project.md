This project was built using Flask Web Framework. 

## What is Flask?
Flask is a lightweight web application framework that's built using the python language. It is designed to create, scale and deploy web applications quickly.

## The Design
We used Flask as a REST API Architecture that connects the Pharmacy's Frontend. The API is built around the MVC pattern. 

Models - These are 'blueprints' or classes, in which objects can be created from and stored in an SQL Database
Views  - These are the endpoints (URLs) of the API, in which the frontend can use as a web address to perform CRUD actions to the models.
Controllers - The views use methods called controllers, which act as the middleman; the view endpoint calls the controller method and the controller method manipulates the models.

## How Data is Stored
An SQL database is connected to the Flask app that allows the app to perform transactions on the database without SQL code, using SQLAlchemy ORM. Media Files, such as product images are stored on Google Firebase Storage.