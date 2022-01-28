# Build 
* **DBMS: PostreSQL** This is the Relational DBMS that I decided to use. It can handle structured data and it is based on SQL language.
* **Object Relational Mapper (ORM): SQLAlchemy** It a layer of abstraction that sits between the database and the API. Thanks to it you can perform all database operations through simple python code, and so SQL queries are generated behind the scenes. It is responsable for defining the structure of the tables within PostreSQL. It is obviously based on the Entity-Relationship Models defined at the beginning. So it is used for the CRUD operations on the database.
* **Pydantic Models** Schema/Pydantic Models define the structure of a request and response, when we call our API.
* **FastAPI** It is a web framework for building API with Python. The path operations defined through it can be seen in the specific Wiki section.
* **Database Migration: Alembic** It is a tool to make changes to our database. Database migrations allow us to incrementally track changes to database schema and rollback changes to any point in time. Alembic can also automatically pull database models from SQLAlchemy and generate proper tables.
* **Dockerization** A Docker-Compose version of the application was built, although some difficulties were encountered. It is probabily not a completely correct step.
# Deploy
* **Heroku** This platform gives the possibility to deploy our application, such that it is ready to use, hosting on it a PostreSQL instance for our app.

