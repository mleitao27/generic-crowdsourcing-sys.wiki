# Description
# Installation
# Features
## Routes
The server provides group of endpoints organized as shown bellow. The endpoint where divided into routes, each one dedicated to one part of the system and its functionalities. Being this a generic crowdsourcing system, extensibility is offered to endpoints directly related to the surveys and their answers, give to the programmer, freedom to make the most out of the system. The provided endpoints take in consideration a wide range of features that are possible to implement in this types of systems, if you find the need to add some endpoint please send the endpoint a long with a small description of its purpose to the system (contributors)[https://github.com/mleitao27/generic-crowdsourcing-sys]. Here are the provided endpoints and the suggested usage for each one, because many have to be implemented by the programmer their purpose may change according to the system designer's will.

### oauth
#### 'api/oauth/login'
Handles login with oauth authentication (from extension but implemented in the template).

#### 'api/oauth/register'
Handles registration with oauth authentication (from extension but implemented in the template).

### profile
#### 'api/profile/'
Get profile information of a certain user from the database (from extension, not yet implemented).
#### 'api/profile/requestEdit'
Gets form used to edit user profile (from extension, not yet implemented).
#### 'api/profile/edit'
Send edit profile form, already filled, to update the database (from extension, not yet implemented).

### researcher
#### 'api/researcher/getData'
Gets some data to be displayed in the researcher's console in the web client (from extension, not yet implemented).
#### 'api/researcher/editData'
Edit some system data from the researcher's console (from extension, not yet implemented).
#### 'api/researcher/removeData'
Deletes data from the researcher's console (from extension, not yet implemented).
#### 'api/researcher/validateData'
Validates data from the researcher's console (from extension, not yet implemented).

### results
#### 'api/results/'
Gets results containing users survey answers (from extension, not yet implemented).

### surveys
#### 'api/surveys/'
#### 'api/surveys/submit'
#### 'api/surveys/answer'
#### 'api/surveys/answerImage'
#### 'api/surveys/feedback'
#### 'api/surveys/getMarkers'
(from extension, not yet implemented).

### users
#### 'api/users/'
(already implemented).
#### 'api/users/register'
(already implemented).
#### 'api/users/login'
(already implemented).
#### 'api/users/logout'
(already implemented).
#### 'api/users/changeType'
(already implemented).
#### 'api/users/remove'
(already implemented).

## Cache
A cache is used to manage the users logged to the system. The [memcached-promisify](https://www.npmjs.com/package/memcached-promisify) npm package was used to handle cache operations and an interface was built on top of it to facilitate the cache usage, this interface can be found in the server's cache module (**./server/modules/cache.js**). When a user logs into the system its e-mail is stored in cache associated to a timeout, defined in the configuration file by the programmer, using the **set()** method. Every time the user executes an action that requires it to make an HTTP request it sends over its e-mail as part of the request over to the server that them checks if the user is registered in the cache and if its credentials have not timed out yet. If the user is still registered the logic of the endpoint associated with the request is executed and the client receives the expect answer from the server, if the user is not register, a **401 Unauthorized** error code is sent to the client as the request's answer.

![memcached](https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/memcached.png)

## DB
The system database was built using MongoDB (see [Database docs](https://github.com/mleitao27/generic-crowdsourcing-sys/wiki/Database)) and the [mongodb npm package](https://www.npmjs.com/package/mongodb) was used to connect and manage the database from the server. The db module (**./server/modules/db.js**) was built on top of this package and provides a more user (programmer) friendly interface to interact with the database. THis module implement functions such as **loadCollection()** which allows to connect and retrieve a collection from the db, **insertDocument()** that inserts a document into one of the db's collection, **getDocument()** that simply returns a doc matching a certain search parameter from a specified collection, **updateDocument()** makes an update the fields passed as argument on the document found according to the search params, **deleteDocument()** and **deleteAllDocuments()** which delete both one or all the documents corresponding to the passed search params.

## Public Resource Folder
During the developement of the mobile application a difficulty in using dynamically selected images was noticed. Static resource images can not be loaded in this manner in the mobile app, the only way of doing so is using images posted online through their URL. To fill this gap there was made available in the server a public folder (**./server/extension/public**) where the programmer can make available all the resources needed in the mobile application, these resources are available through the following URL: **https://<SERVER_URL>/public**.

# Extension
![server extension](https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/server_extension.PNG)