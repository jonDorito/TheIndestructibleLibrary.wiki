## Metadata NoSQL Database

The way in which the database is structured is heavily determined by the required commit feature. This database is essentially a linked list of a series of images tables, each table contains the following members: name, gallery, year, author, size and description.

So the implemented insert, update, select and delete SQL queries are done trough traversing the linked list and manipulating the nodes under certain conditions stablished by the user when creating the query.
A class KeyValue is very fundamental to this database because is used for the creation of conditions that follow the WHEN in the queries, as well as being used for the SET series of attributes.

Also the database class holds a linked list of names of the images wich metadata was deleted for RAID syncrionization, this under the condition that if a metadata is erased, the linked image in the RAID has to be deleted too.
Bassically the client make local changes to a copy of the last version of the database fetch from the server and when doing a commit, the database is parsed as a JSON list into a simple string and passed to the server, the server updates it as the new current database, and the last current passes to be the previous database and both string databases are compressed and writen into their respective JSON files.

The rollback implementation is implemented in a very basic way, it just swaps the current with the previous, updates the JSON files and returns the new current.