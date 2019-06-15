MyInvincibleLibrary is a image storage  software able to recover from failures. It is a client-server model program developed for Linux OS using C++ and Qt Creator, JSON is used for server communication and data storage.

It consists of the following elements: MyIDE, Metadata DB, RAID Library and ServerLibrary.

In the client side there is an option to upload images with their respective metadata and an IDE that uses SQL syntax for database interaction. Using this syntax the user is able to add, modify, consult and erase metadata from the database.

Metadata DB is a NoSQL database made to be used with the insert, select, update and delete queries as methods. It storages the information in JSON files. It also implements the commit and rollback functionalities.

ServerLibrary is a server controller that, using sockets, can connect multiple clients with the RAID Library and the Metadata DB.

Finally RAID Library is an implemented RAID 5 that manages virtual disks as file directories to store the images uploaded. The star feature of this component is its ability to restore a whole file directory that is deleted.