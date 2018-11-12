Today's readings include:

https://www.thegeekstuff.com/2014/01/sql-vs-nosql-db/?utm_source=tuicool
https://highlyscalable.wordpress.com/2012/03/01/nosql-data-modeling-techniques/

SQL refers to relational databases such as Microsoft SQL, MySQL, or Postgres. Relational databases store data in tables made of columns which describe the data, and rows which contain a single record in the table populating data for each column.

Relational databases generally strive to break down information into each table at its most granular level, and "relate" that data to other data stored in other tables by means of "referential integrity", typically a "foreign key." 

Thus a City table might be used to store a list of cities with city-specific info, such as population or geo-coordinates. An Address table might contain a City column. Instead of typing "Spokane" in that column for every single address in that city, each address row that is in Spokane instead shows the single ID of the Spokane row of the City table. 

Data is thus broken down to its most granular, and least repeatable. If there is only one entry for "Spokane", it can only be misspelled once. If the City Council decides to rename the city to "Spokaloo", it only need be updated in one place.

So relational databases are optimized for data integrity, and for transactional integrity. By contrast, no SQL databases tend to be optimized for speed of access. Sometimes called document databases, NoSQL databases tend to save data as it is used or queried, usually as a semi-structured "document".  As documents, they are good at storing hierarchical data -- you don't have to do a bunch of tricky hierarchical operations to join the data together -- it is already saved as a single document. 

In general, NoSQL databases are easily scalable in a "horizontal" fashion, simply by adding more servers. This tends to be harder to do for SQL databases. 

