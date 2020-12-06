# Description
This section is dedicated to the Database that is part of the system. Built on MongoDB, this data storage mechanism is a organized collection of structured information or data that can be accessed in run time, being rendered to display data on the client interface or at data processing.  The system database was built using MongoDB (see [Database docs](https://github.com/mleitao27/generic-crowdsourcing-sys/wiki/Database)) and the [mongodb npm package](https://www.npmjs.com/package/mongodb) was used to connect and manage the database from the server. Classified as a NoSQL database program, MongoDB uses JSON-like documents with optional schemas, being a cross-platform document-oriented database program.

# Installation
In the installation section is explained how a programmer can download and install the **MongoDB**, the database chosen to be part of the crowdsourcing system. Optionally, the installation of the MongoDB Compass allows to analyze documents, displaying structures within collections through an intuitive GUI.

1 - Download [NodeJS](https://nodejs.org/en/)

2 - Install MongoDB
```
$ npm install --save mongodb
```
3 - (Optional) Install [MongoDB Compass](https://www.mongodb.com/try/download/compass) 


# Connectivity
## Server
### db (./server/modules/db.js)
The db module (**./server/modules/db.js**) was built on top of this package and provides a more user (programmer) friendly interface to interact with the database. THis module implement functions such as **loadCollection()** which allows to connect and retrieve a collection from the db, **insertDocument()** that inserts a document into one of the db's collection, **getDocument()** that simply returns a doc matching a certain search parameter from a specified collection, **updateDocument()** makes an update the fields passed as argument on the document found according to the search params, **deleteDocument()** and **deleteAllDocuments()** which delete both one or all the documents corresponding to the passed search params.

## Mobile and Web
Despite not having a module for the database, files from the generic or the extension directory contain several endpoints. These endpoits are strongly connected to the Server, making requests that in the majority of the cases need access to the database, loading or uploading the necessary data to the user action. 