**SQL**, or Structured Query Language, is a language designed to allow both technical and non-technical users query, manipulate, and transform data from a relational database. SQL databases provide safe and scalable storage for millions of websites and mobile applications.

A **relational database** represents a collection of related (two-dimensional) tables. Each of the tables are similar to an Excel spreadsheet, with a fixed number of named columns and any number of rows of data. 

By learning SQL, the goal is to learn how to answer specific questions about this data; for example "_what types of vehicles are on the road have less than four wheels?_"

### Select Queries
To get data from a SQL database, we need to write **select** statements, which are referred to as _queries_. They are statements which declare what data we are looking for. 

ex. _SELECT Title FROM movies_; (this query example targets all the titles of movies from a movie database)

### Queries with constraints
In order to filter certain results from being returned, we need to use a _WHERE_ clause in the query. 

ex. _SELECT * FROM movies_
_WHERE Year BETWEEN 2000 AND 2010;_ (this example targets all the movies in the _year_s between 2000 and 2010)

ex. _SELECT Title, Year FROM movies_
_WHERE Id BETWEEN 1 AND 5;_ (this example find the first 5 movies and their release year)

SQL supports a number of useful operators to do things like case-insensitive string comparison and wildcard pattern matching. 
**All strings must be quoted so that the query parser can distinguish words in the string from SQL keywords.**

ex. _SELECT * FROM movies_
_WHERE Title LIKE "%TOY STORY%";_ (find all the Toy Story movies)

### Filtering and sorting Query Results
SQL can discard rows that have a duplicate column value by using the **DISTINCT** keyword. 

SQL provides a way to sort your results by a given column in ascending or descending order using the **ORDER BY** clause. 

**LIMIT** clause will reduce the number of rows to return.

**OFFSET** clause will specify where to begin counting the number rows from. 

ex. _SELECT DISTINCT Director FROM movies_
_ORDER BY Director ASC;_ (List all directors of movies alphabetically without duplicates)

ex. _SELECT Title, Year FROM movies
ORDER BY Year DESC
LIMIT 4;_ (List the last 4 Pixar movies released from most recent to last)

ex. _SELECT Title FROM movies
ORDER BY Title ASC
LIMIT 5;_ (List the first 5 Pixar movies sorted alphabetically)