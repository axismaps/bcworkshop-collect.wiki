## What's a database?

There are a few things that make a database different from a regular spreadsheet:

1. A database is a collection of tables, not just a single table.
1. Tables in a database have structure, or rules and constraints about the data they contain (e.g., `Primary Key` below).
1. Databases allow us to create complex relationships among the data. By using queries, we can combine and filter the data in helpful ways.

In other ways, tables in a database are similar to spreadsheets:

1. Tables in a database store data about one type of thing (e.g., neighborhoods and their names, sizes, populations).
1. Their rows (aka records) are used to represent those individual "things" and their columns are used describe those "things".

> **PRIMARY KEY:** One kind of database constraint is called a `Primary Key`, which is used to uniquely identify records in a table. A `Primary Key` column can play an important role in joining tables of data together. Where key values match across tables, rows of data can be aligned. That makes it possible to return attributes from any of the joined tables given a single primary key.

## Connecting to a database

To connect to an online database, just enter the connection parameters in the favorites window:

![connect](images/connect.png)

Once you're connected to the database, Portico will show you a view of all of the tables:

![connect](images/tables.png)

## Modifying records

Modifying records is a simple process of directly editing a cell and typing a change or selecting a row (or rows) and making changes in Postico's sidebar:

![connect](images/modify.png)

## Basic Queries

See the [Template System](https://github.com/axismaps/bcworkshop-services/wiki/Template-System) wiki for a run-down of the basic queries used for bc-workshop.