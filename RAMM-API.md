# Background

Access to RAMM has traditionally been through Citrix based applications.
However, they have developed a very rudimentary API to get access using a token based system.

Detail around the API can be found [here](https://www.ramm.com/ramm-api/) on RAMM's product page

There is [Swagger](https://api.ramm.com/v1/documentation/index) documentation and also sample Python code.

## Known Bugs

### Records with NULL geometries

There is an option to return geometries (per record) of certain tables.  
However if, for whatever reason, a single record does not contain a geometry record then that **entire record is not returned**.

Best practice is to do two calls - one returning a full record set without geometries, and one to return a record set with only unique ids and the geometry records, then doing a left outer join to connect those two data sets.  At least using this method, you can quantify how many missing geometries there are and all other attribute based stats will be correct.

### Carriage Returns in base data

A lot of the comments fields in RAMM are open text meaning carriage returns, line feeds commas, pipes, apostrophes, quotes etc can all be loaded into the dataset.  This poses a problem when data is returned as text based responses (e.g. JSON).



