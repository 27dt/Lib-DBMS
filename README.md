## Lib-DBMS

## Introduction

A full-stack flask web app used to interact with an oracle database for a library. Utilizes a Boyce-Codd Normalized Form (BCNF) schema composed from an entity-relationship diagram, featuring tables of the following types:
* branch
* lib_user (specializes into member and staff)
* publisher (and publisher_works)
* author (and author_works)
* book (and book_copy)
* loan and hold
* reading_list and rating

This program also utilizes object-relational modeling principles to abstract database interactions behind classes. The user interface is provided through minimal HTML/CSS pages alongside Jinja templates for simplicity and efficiency.

## Structure
```
.
├── app/
│ ├── routes/
│ │ └── *_routes.py
│ ├── static/
│ │ └── *.css
│ ├── templates/
│ │ └── *.html
│ └── app.py
├── db/
│ ├── connection.py
│ ├── models.py
│ └── init.sql
└── run.py
```
* `app/` is the main directory that holds web routes and flask implementation
	* `routes/` holds all CRUD web routes for each individual entity, found in `*_routes.py`. Note that "`*`" in the filename corresponds to entity names.
	* `static/` holds css style sheets for use with html pages, such as `navbar.css`
	* `templates/` holds html pages defining the interface in which user interacts with database, such as `branch.html`.
	* `app.py`defines the flask app to be created, the database linking, and registers blueprints for each set of routes.
* `db/` is the directory handling database connection and creation
	* `connection.py` specifies connection string for use with oracle db server connection
	* `models.py` holds models for each entity type in the database, for use with query processing and data retrieval
	* `init.sql` holds the full database schema
* `run.py` is the main entry point into the application, which creates and runs the flask app defined in `app.py`
  

## Usage

*This program will not work out of the box: the database connection string is provided through a local .env file.*

Running `run.py` in the appropriate development environment will serve the homepage of the DBMS at `http://127.0.0.1:5000`

The landing page features a small introduction to the program. From here, the navigation bar on the left side can be used to navigate to the contents of any of the tables in the database. Within each specific table page, a user can do any of the following:
* View a list of all existing records within the table
  * Note that a `delete` button is found to the right of each existing record, for quick deletion
* Insert a new record into the table, specifying all of the required fields
* Update an existing record using the existing record ID and specifying the fields to be updated

## Setup

The following dependencies are required. Listed versions are what have been used (*and verified working*) but may not be mandatory:

- **Flask 3.1.3** for web app framework
- **Python-Dotenv 1.2.4** to hide private connection credentials using a ```.env``` file
- **Flask-SQLAlchemy 3.1.1** to interface with the Oracle DB, and handle ORM within routes

Note: SQLAlchemy allows for oracledb to be specified within connection string, hence exclusion of oracledb package dependency.
