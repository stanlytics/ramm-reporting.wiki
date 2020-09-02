# Database Setup

## Metadata
The database is driven through the data held in the schema **metadata**

Within this schema, there are the following tables:
* **clients** - details of the client including the name of the schema used to house their data as well as login details, each client assigned a unique _client_id_
* **core_tables** - the names of all the tables from RAMM that are to used regardless of client, each assigned a unique _table_id_
* **column_defs** - the column definitions for each table in **core_tables** linked by _table_id_
* **client_core_tables** - the specific tables that each client uses, referenced by _table_id_ and _client_id_

The database has been setup so that each individual client has their own schema.  This is so a level of easy separation between each client's data is maintained.

## Column Definitions (from _column_defs_ table)
The **column_defs** table consists of the following fields:
* **column_id** - unique identifier (internal)
* **table_id** - the id of the table from **core_tables** that this column belongs to
* **column_title** - the actual name of the column as it will be stored in the database
* **column_desc** - a description of this column
* **column_type** - the Postgres data type of this column
* **column_order** - the order in which this column appears in the table
* **is_unique** - within the table, is this column the unique identifier (primary key) for that table?
* **is_index** - should this column be used in an index - TODO - haven't implemented this anywhere yet other than holding this entry

Note that when populating this data, most of it is sourced directly from the schema as queried through the RAMM API, however, **is_unique** and **is_index** are manually populated as these are not explicitly defined anywhere in the RAMM API schema definitions.

## Functions
There are two convenience functions currently exist ...