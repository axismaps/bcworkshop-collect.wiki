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

To connect to the online database, open Postico and enter the connection parameters in a new favorites window. Then click `Connect`:

![connect](img/connect.png)

Once you're connected to the database, Portico will show you a view of all of the tables. Double-click a table to view its contents.

![tables](img/tables.png)

## Modifying records

Modifying records is a simple process of directly editing a cell and typing a change or selecting a row (or rows) and making changes in Postico's sidebar:

![modify](img/modify.png)

## Basic Queries

###SQL
SQL is a standard language for accessing and manipulating databases. There's a great introduction [here](http://www.w3schools.com/sql/sql_intro.asp). For example, with SQL you can update or delete records in the database, as well as perform more sophisticated operations such as to combine and create new tables from your data. Learn more about PostgreSQL, the open-source database, [here](http://www.postgresql.org/about/).

Try a few simple queries on the bcworkshop database:

```
SELECT * FROM neighborhoods
```
Returns a table of all of the columns from the neighborhoods table.

```
SELECT name, description FROM neighborhoods
```
Returns a table with just the name and description columns from the neighborhoods table.

```
SELECT name, description FROM neighborhoods WHERE id = 209
```
Returns a table with the name and description columns from the neighborhoods table for the single record with an id of 209.

```
SELECT neighborhoods.name,
       organizations.name
FROM   neighborhoods
       INNER JOIN organization_lookup
               ON neighborhoods.id = neighborhood
       INNER JOIN organizations
               ON organization = organizations.id
```
Returns a table with the two `name` columns from the `neighborhoods` and `organizations` tables. The `organization_lookup` table serves as a bridge, allowing the join between neighborhoods and organizations to be made.

###PostGIS
[PostGIS](http://postgis.net/documentation) is open-source software that adds spatial functions to PostgreSQL. In other words, it allows Postgres to be used as a spatial database. Spatial queries can be written to do GIS types of analyses using the geometry of features. A good discussion on spatial databases and functions can be found [here](http://workshops.boundlessgeo.com/postgis-spatialdbtips/introduction.html#spatial-functions).

See the [Template System](https://github.com/axismaps/bcworkshop-services/wiki/Template-System) wiki for a run-down of the basic queries used for bcworkshop.