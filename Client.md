# ⚠️ UNDER CONSTRUCTION ⚠️ 
# Description
This section is dedicated to the Web application part of the system. The web application was built using the React framework, making it available for any browser. 

The client application consists on a complementary tool to the system, focused on the management and reliability of the Generic Crowdsourcing System. The web interface follows the schema of the rest of the system, it has a generic part that implement the basic functionalities and makes the integration with the remaining parts of the system and it also has a specific part. This specific part can be found in its totality in the extension folder and it is composed of a series components and functions that are yet to be developed by each programmer in order to implement the wanted features. The extension folder must also include the components and functions provided in the template in order to connect with the generic part, these function and components may and should suffer changes in order to integrate the specific features that the programmer needs to implement.

# Installation
In the installation section is explained how a programmer can download and intall the **mobile** part of the system in order to start extending the system and creating a new crowdsourcing application.

1 - Download [NodeJS](https://nodejs.org/en/)

2 - Clone repo
```
$ git clone https://github.com/mleitao27/generic-crowdsourcing-sys.git
```

4 - Enter the client directory
```
$ cd generic-crowdsourcing-sys/client
```

5 - Install dependencies
```
$ npm install
```

6 - Run web app
```
$ npm start
```

7 - Extend the system, creating your own app!

8- When you’re ready to deploy to production run:
```
$ npm run build
```

# Features
## Pages and Navigation
There are several pages in the web application and the navigation between screen was developed using [React Router Dom](https://reactrouter.com/web). A dynamic, client-side routing, that allows to build single-page web application with navigation without the page refreshing as the user navigates. React Router uses component structure to call components, displaying appropriate information. Using **<Link>** functions will navigate the user to the page set parameter, changing the the URL without the page reloading. There is also a navigation bar present in every page, the **Header(./client/src/components/layout/Header.js)**, that allows user to navigate between pages with the method described previously. The routing of the web application pages happens with 2 props: *isLogged*, that tells the login user state, and *userType*, that tells the user type (normal, researcher or administrator).

### LandingPage (./client/src/pages/LandingPage.js)
The LandingPage consists of the first page that the user sees when enters the web application. The Header is presented at the top, consisting on a navigation bar with clickable options, that allows the user to go to the RegisterPage or the LoginPage.

### RegisterPage (./client/src/pages/RegisterPage.js)
This page, accessible throught the LandingPage navigation bar, allows a new user to register in the system through the register survey found in this page. It requires a **name, email and password** input fields for the registration or an OAuth Buttons, allowing the user to register with third-party apps like Facebook or Google.

### LoginPage (./client/src/pages/LoginPage.js)
This page, accessible throught the LandingPage navigation bar, allows a user to login in the system through the login survey found in this page. It requires a **email and password** input fields for the login or an OAuth Buttons, allowing the user to login with third-party apps like Facebook or Google. After login, according to the the **userType** props: researcher or administrator,  the user is redirected to **ResearcherPage** or **AdminPage** respectively or, in case of a "normal" user, it goes back to the **LandingPage**, maintaining in any case the **isLogged** props **true**.

### ResearcherPage (./client/src/pages/ResearcherPage.js)
The ResearcherPage is activated upon any researcher login, displaying a Header with a Logout button that redirects to the **LogoutPage**. This Researcher page can provide **Data Validation** to the system, displaying a list of answers. Each user answer is then presented to the researcher as well as a delete icon per item, able to delete it from the system.  This is done based on the scientific knowledge of the researcher, that upon error detection, is capable of deleting the respective item that is proven to be faulty or inaccurate. There is also displayed the **JSON Survey Submit** module that allows Researcher to submit a JSON containing the Survey to be used in the mobile application. Lastly, theres the **Download** button, that using [react-download-link](https://www.npmjs.com/package/react-download-link) can provide to the researcher the possibility to download all the complete answers or some fields, giving to the Researcher a JSON file that can be used in other external applications for data analysis.

### AdminPage (./client/src/pages/AdminPage.js)
The AdminPage is activated upon any administrator login, displaying a Header with a Logout button that redirects to the **LogoutPage**. This Administrator page can provide **User Type Changing** to the system, displaying a list of users. Each user is then presented to the researcher as well as a delete icon per item, able to delete it from the system and a toggle button that changes user type between user and researcher. 

### LogoutPage (./client/src/pages/LogoutPage.js)
The LogoutPage is activated when a system user, upon login, clicks on the displayed Header the Logout button, redirecting to this **LogoutPage**. This page displays a Logout button to confirm the user decision, being redirected to the LandingPage after logout.

### ExpiredSessionPage (./client/src/pages/ExpiredSessionPage.js)
The ExpiredSessionPage is activated when the user session expires, a timeout that is set on the server caching service. This page displays a button that, upon click, redirects the user to the LoginPage, allowing the user to login again.

## Components (./client/src/components)
On this directory are files like **Download.js, MainButton.js, UserItem.js, UserList.js**. These files represent modular components, representing a set of characteristics that compose a cohesive module that can be imported and reused.

## Extension (./client/src/extension)
The extension folder is the part of the system dedicated to hold the files containing the specific system features, in other other, the features implemented by each programmer so the application can solve a specific problem. Any change to the system must be contained to to this folder, respecting the functions and components provided in the template can added as much functions and components as needed.

## Configuration File (./client/src/extension/config.js)
The **config.js** file allows the programmer to insert OAuth **credentials**, declare the **Server URL** and set the **homepage**. This last parameter of the configuration file, like the **Server URL**, is loaded to several components and functions of the web application and it declares what is the URL of the host service that the web application is stored. This is necessary to the routing service, since it requires the complete URL to redirect the user and not only the internal directory.
