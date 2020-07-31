# Description
# Installation
# Features
## Routes
## Cache
A cache is used to manage the users logged to the system. The [memcached-promisify](https://www.npmjs.com/package/memcached-promisify) npm package was used to handle cache operations and an interface was built on top of it to facilitate the cache usage, this interface can be found in the server's cache module (**./server/modules/cache.js**). When a user logs into the system its e-mail is stored in cache associated to a timeout, defined in the configuration file by the programmer, using the **set()** method. Every time the user executes an action that requires it to make an HTTP request it sends over its e-mail as part of the request over to the server that them checks if the user is registered in the cache and if its credentials have not timed out yet. If the user is still registered the logic of the endpoint associated with the request is executed and the client receives the expect answer from the server, if the user is not register, a **401 Unauthorized** error code is sent to the client as the request's answer.

![memcached](https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/memcached.png)

## DB
## Public Resource Folder
# Extension
![server extension](https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/server_extension.PNG)