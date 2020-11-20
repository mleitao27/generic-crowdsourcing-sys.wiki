# ⚠️ UNDER CONSTRUCTION ⚠️ 
# Description
In this section is explored the server part of the system. This [Node.js](https://nodejs.org/en/) was built using the [Express.js](https://expressjs.com/) web application framework, although simple and flexible this framework provides a robust set of features to build web and mobile applications. Making avaialble a huge variety of HTTP utility methods and middleware [Express.js](https://expressjs.com/) has become one of the most used frameworks for this purpose.

The server has the same extension mechanism as the other parts of the system. A set of endpoints is provided in the generic part of the server covering many features essential to every crowdsourcing system, other extra features were also considered in additional endepoints (see [Routes](#routes) section). The endpoints invoke functions imported from the extension where the programmer has the possibility of implemented the features and logic that better suits its system functionality.

# Installation
In the installation section is explained how a programmer can download and intall the **server** part of the system in order to start extending the system and creating a new crowdsourcing application.

1 - Download [NodeJS](https://nodejs.org/en/)

2 - Clone repo
```
$ git clone https://github.com/mleitao27/generic-crowdsourcing-sys.git
```

3 - Enter the server directory
```
$ cd generic-crowdsourcing-sys/server
```

4 - Install dependencies
```
$ npm install
```

5 - Run server
```
$ npm start
```

6 - Extend the system, creating your own server!

# Features
## Routes
The server provides group of endpoints organized as shown bellow. The endpoint where divided into routes, each one dedicated to one part of the system and its functionalities. Being this a generic crowdsourcing system, extensibility is offered to endpoints directly related to the surveys and their answers, give to the programmer, freedom to make the most out of the system. The provided endpoints take in consideration a wide range of features that are possible to implement in this types of systems, if you find the need to add some endpoint please send the endpoint a long with a small description of its purpose to the system (contributors)[https://github.com/mleitao27/generic-crowdsourcing-sys]. Here are the provided endpoints and the suggested usage for each one, because many have to be implemented by the programmer their purpose may change according to the system designer's will.

### oauth
#### POST 'api/oauth/login'
Handles login with oauth authentication (from extension but implemented in the template). Calls loginHandler(req, res) function from the oauthExtension file.

#### POST 'api/oauth/register'
Handles registration with oauth authentication (from extension but implemented in the template). Calls registerHandler(req, res) function from the oauthExtension file.


### profile
#### POST 'api/profile/'
Get profile information of a certain user from the database (from extension, not yet implemented). Calls getProfile(req, res) function from the profileExtension file.

#### POST 'api/profile/editRequest'
Gets form used to edit user profile (from extension, not yet implemented). Calls editProfileRequest(req, res) function from the profileExtension file.

#### POST 'api/profile/edit'
Send edit profile form, already filled, to update the database (from extension, not yet implemented). Calls editProfile(req, res) function from the profileExtension file.

#### POST 'api/profile/editRanking'
Edits user ranking can be called in different occasions or not at all depending on the app implementation. Calls editRanking(req, res) function from the profileExtension file.


### researcher
#### POST 'api/researcher/getData'
Gets some data to be displayed in the researcher's console in the web client. Calls getData(req, res) function from the researcherExtension file.

#### POST 'api/researcher/editData'
Edit some system data from the researcher's console. Calls editData(req, res) function from the researcherExtension file.

#### POST 'api/researcher/removeData'
Deletes data from the researcher's console. Calls removeData(req, res) function from the researcherExtension file.

#### POST 'api/researcher/validateData'
Validates data from the researcher's console. Calls validateData(req, res) function from the researcherExtension file.


### results
#### POST 'api/results/'
Gets results containing users survey answers. Calls getResults(req, res) function from the resultsExtension file.


### surveys
#### POST 'api/surveys/'
Gets a survey. Calls dynamicSurvey(req, res) and staticSurvey(req, res) functions from the surveyExtension file.

#### POST 'api/surveys/submit'
Submit a new survey to the server. Calls submitSurvey(req, res) functions from the surveyExtension file.

#### POST 'api/surveys/answer'
Submit survey answer. Calls processAnswer(req, res) functions from the surveyExtension file.

#### POST 'api/surveys/answerImage'
Submit image as (part of) survey answer. Calls processImage(req, res) functions from the surveyExtension file.

#### POST 'api/surveys/feedback'
Get feedback of an answer.  Calls immediate(req, res) and differenciated(req, res) functions from the feedback module file.

#### POST 'api/surveys/getInfo'
Get info to help answer survey. Calls getInfo(req, res) functions from the surveyExtension file.


### users
#### POST 'api/users/'
Gets all users registerd in the system (already implemented). The request body must contain the **adminEmail** to check if the user making the request (usually the admin) is logged in the cache.

#### POST 'api/users/register'
Register new users in the system (already implemented). The request body must contain the **name**, **password**, **email** and **type** (normal or researcher) of the new user to be registered in the system.

#### POST 'api/users/login'
Logins user in the system (already implemented). The request body must contain the **email** and **password** of the user logging into the system.

#### POST 'api/users/logout'
Logs user out of the system (already implemented). The request body must contain the **email** of the user logging out of the system.

#### POST 'api/users/changeType'
Allows admin to change user type between normal and researcher (already implemented). The request body must contain the **adminEmail** in order to check if the admin is logged in the system but also the **email** of the user whose type is being changed and the new **type** is being changed into.

#### POST 'api/users/remove'
Allows admin to remove user from the system (already implemented). The request body must contain the **adminEmail** and **adminPassword** to validade the admin identity in such an important decision and also the **emailDelete** which is the email of the user being deleted from the system.


## Cache
A cache is used to manage the users logged to the system. The [memcached-promisify](https://www.npmjs.com/package/memcached-promisify) npm package was used to handle cache operations and an interface was built on top of it to facilitate the cache usage, this interface can be found in the server's cache module (**./server/modules/cache.js**). When a user logs into the system its e-mail is stored in cache associated to a timeout, defined in the configuration file by the programmer, using the **set()** method. Every time the user executes an action that requires it to make an HTTP request it sends over its e-mail as part of the request over to the server that them checks if the user is registered in the cache and if its credentials have not timed out yet. If the user is still registered the logic of the endpoint associated with the request is executed and the client receives the expect answer from the server, if the user is not register, a **401 Unauthorized** error code is sent to the client as the request's answer.

![memcached](https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/memcached.png)

## DB
The system database was built using MongoDB (see [Database docs](https://github.com/mleitao27/generic-crowdsourcing-sys/wiki/Database)) and the [mongodb npm package](https://www.npmjs.com/package/mongodb) was used to connect and manage the database from the server. The db module (**./server/modules/db.js**) was built on top of this package and provides a more user (programmer) friendly interface to interact with the database. THis module implement functions such as **loadCollection()** which allows to connect and retrieve a collection from the db, **insertDocument()** that inserts a document into one of the db's collection, **getDocument()** that simply returns a doc matching a certain search parameter from a specified collection, **updateDocument()** makes an update the fields passed as argument on the document found according to the search params, **deleteDocument()** and **deleteAllDocuments()** which delete both one or all the documents corresponding to the passed search params.

## Public Resource Folder
During the developement of the mobile application a difficulty in using dynamically selected images was noticed. Static resource images can not be loaded in this manner in the mobile app, the only way of doing so is using images posted online through their URL. To fill this gap there was made available in the server a public folder (**./server/extension/public**) where the programmer can make available all the resources needed in the mobile application, these resources are available through the following URL: **https://<SERVER_URL>/public**.

## Dynamic surveys
The survey content may change depending on a variety of factors such as user inherent characteristics or even the system's state. To fulfill that need the extension template has a survey array which allows the programmer to easily server to the user multiple surveys created by the researcher. This mechanism consist of a folder in the extension (**./server/extension/surveys**) that contain all the JSON files of the used surveys and also an array that groups all these surveys. This array can be modified into an object to better accommodate the programmer's needs. The array can be used in the surveysExtension to easily access a specific survey, here the programmer must implement an algorithm that uses the user or system's characteristics to delivery the correct survey from the array/object. To implement the surveys in the mobile application was used the [react-native-json-forms](https://www.npmjs.com/package/react-native-json-forms) tool.

## Feedback modules
Similarly to the [Dynamic surveys](#dynamic-surveys), the Feedback modules is a mechanism provided in the extension template that gives the system some extra feature to allow the construction of more complex crowdsourcing systems. Some answers to a survey may be subject to additional processing before being able to give the user any feedback, because this may take some time to be finished this feature provides an easy way to handle that processing and its respective feedback. In the feedback folder (**./server/extension/feedback**) must be provided all the necessary differenciated feedback modules containing all the processing logic and feedback mechanisms, these modules must them bundled in the diffFeedbackArray and called whenever an aswer is submitted.

# Extension
The extension (./server/extension) folder is the part of the system dedicated to hold the files containing the specific system features, in other other, the features implemented by each programmer so the application can solve a specific problem. Any change to the system must be contained to to this folder, respecting the functions and components provided in the template can added as much functions and components as needed. The server extension template structure is the following:

![server extension](https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/server_extension.PNG)

## Files

### feedback folder
This folder as mentioned in the [Feedback modules](#feedback-modules) section contains the files responsible for implementing the differenciated feedback feature that allows the system to process each survey answer and return the appropriate feedback.

#### diffFeedback1.js, diffFeedback2.js and diffFeedback3.js
These 3 files are dummy files created just to populate the [diffFeedbackArray](#diffFeedbackArrayjs). When implementing this feature these files must contain processing modules with the necessary logic to draw the wanted conclusions from the given answer. The modules must also contain a way to give feedback to the user after concluding the handling of the answer data and will b invoked by the [diffFeedbackArray](#diffFeedbackArrayjs).

#### diffFeedbackArray.js
The diffFeedbackArray.js is an array that will import all the differenciated feedback modules and then exports them in an array. Each array position must contain an object with a **name** fields used to identify the module and a **module** field with the callback functionfor that type of differenciated feedback. This array will then be iterated in the [feedbackExtension](#feedbackExtensionjs) in the **diffFeedback()** function called from the [surveysExtension](#surveysExtensionjs) in the **proccessAnswer()**.

### public folder
As mentioned in the [Public Resource Folder](#public-resource-folder) this is the folder that should hold all the file destined to be available online for any of the system's clients.

### surveys folder
This folder as mentioned in the [Dynamic surveys](#dynamic-surveys) section contains the files responsible for implementing the dynamic survey serving feature that allows the system to send to the user different survey according to some state.

#### survey1.json, survey2.json and survey3.json
These 3 files are dummy files created just to populate the [surveyArray](#surveyArrayjs). When implementing this feature these files must contain the surveys, in this case because of the forms display tool used on the mobile application side the surveys are presented in JSON format. The content of these files should vary depending on the tool used to display the forms and the survey itself.

#### surveyArray.js
Equivalently to the [diffFeedbackArray](#diffFeedbackArrayjs) the surveyArray is an array that imports all the wanted surveys and that will be accessed in the [surveysExtension](#surveysExtensionjs) but this time in the **getSurvey()** function to send to the user the appropriate survey.

### config.js
Object containing all the configuration variables essencial to the proper functioning of the system. There are some required fields in this js object, that are in the file template, more fields can be added if required. The **admin** is an array containing objects with the credentials that system administrators should use to login and have access to the administration console. The **userTimeout** is the value in seconds during which a user stays logged in the cache.

### dbExtension.js
The dbExtension file contains function to handle extension specific interaction with the database. In the provide template are present the **storeAnswer()** function responsible for storing the answer data in the database and also the **storeSurvey()** function that was designed to allow researchers to update and store a new survey in the db whenever they want.

### feedbackExtension.js
This file is responsible to implement the feedback mechanisms both immediate and differenciated throught the **immediateFeedback()** and **diffFeedback()** functions.

### oauthExtension.js
The oauthExtension.js file contains all the functions that extend the oauth endpoints. The **registerHandler()** and **loginHandler()** as the names suggest handle user registration and login for the different thrid party platforms being used for authentication. Because this file is must be implemented by the developer the purpose of these functions may change, the previous descriptions are merely suggestions.

### profileExtension.js
The profileExtension.js file contains all the functions that extend the profile endpoints. The **getProfile()** function retrieves the user's profile information from the database, the **editProfileRequest()** sends to the user a form o edit its profile while the **editProfile()** submits the actual updates done to the profile info. Because this file is must be implemented by the developer the purpose of these functions may change, the previous descriptions are merely suggestions.

### researcherExtension.js
The researcherExtension.js file contains all the functions that extend the researcher endpoints. The researcher console can display, edit, remove and validate data from the database all this can be achieved through the endpoints that call, respectively, the **getData()**, **editData()**, **removeData()** and **validateData()** methods. Because this file is must be implemented by the developer the purpose of these functions may change, the previous descriptions are merely suggestions.

### resultsExtension.js
The resultsExtension.js file contains all the functions that extend the results endpoints. The only function in this file is **getResults()**, responsible for getting all the user's previous answers from the database and sending them back to the mobile app. Because this file is must be implemented by the developer the purpose of these functions may change, the previous descriptions are merely suggestions.

### surveysExtension.js
The surveysExtension.js file contains all the functions that extend the surveys endpoints. The **getSurvey()** function should be used to send to the client the survey to be presented in the app, the **getInfo()** function is used to fetch from the database some data that might be useful for the user before answering a survey, the **processAnswer()** method as indicated by the name should be used to process the user's answer, for example, by storing it in the database and send some feedback, the implementation of **processImage()** should allow the server to receive and process an image as a survey answer, the **returnFeedback()** helps the client to check if the feedback of a given answer is ready (great for feedback that is depends on some time-consuming processing) and finally the **submitForm()** assists the implementation of the feature that allow researchers to submit and updated the surveys "on the fly". Because this file is must be implemented by the developer the purpose of these functions may change, the previous descriptions are merely suggestions.

## Interactions
The integration of the server extension with the server's generic code is pictured below. The server offers the clients many endpoints created to allow the implementation of the maximum number of features useful for a crowdsourcing system but because the from system to system these features may change or some not even be implemented, the logic beyond each endpoint must be implement by the programmer in the extension. So, each endpoint invokes a method from the extension.

![server extension](https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/server_extension_usage.png)