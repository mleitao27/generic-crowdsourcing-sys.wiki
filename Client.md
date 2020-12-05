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
There are several pages in the web application and the navigation between screen was developed using [React Router Dom](https://reactrouter.com/web).A dynamic, client-side routing, that allows to build single-page web application with navigation without the page refreshing as the user navigates. React Router uses component structure to call components, displaying appropriate information. Using **<Link>** functions will navigate the user to the page set parameter, changing the the URL without the page reloading. There is also a navigation bar present in every page, the **Header(./client/src/components/layout/Header.js)**, that allows user to navigate between pages with the method described previously.

### LandingPage (./client/src/pages/LandingPage.js)
The LandingPage consists of the first page that the user sees when enters the web application. The Header is presented at the top, consisting on a navigation bar with clickable options, that allows the user to go to the RegisterPage or the LoginPage.

### RegisterPage (./client/src/pages/RegisterPage.js)
This page, accessible throught the LandingPage navigation bar, allows a new user to register in the system through the register survey found in this page. It requires a **name, email and password** input fields for the registration or an OAuth Buttons, allowing the user to register with third-party apps like Facebook or Google.

### LoginPage (./client/src/pages/LoginPage.js)
This page, accessible throught the LandingPage navigation bar, allows a user to login in the system through the login survey found in this page. It requires a **email and password** input fields for the login or an OAuth Buttons, allowing the user to login with third-party apps like Facebook or Google.


### MenuScreen (./mobile/screens/MenuScreen.js)
The MenuScreen is arrived at after the user succefully logging in and from there is possible to visit the ProfileScreen, ResultsScreen and SurveyScreen using the appropriate buttons and also to go back to the login form in the MainScreen throught the Logout button. As indicated by its name this screen functionality is to serve as a menu from where is possible to go to all the app's functionality screens mention before and so its content consists of four buttons to possibilitate this navigation. The navigation to the ProfileScreen, ResultsScreen and SurveyScreen is made using the **navigate()** method again while when logging the user out of the system triggers the unmount of the MenuScreen from the MainScreen component, rendering its original content, the login form.

<img src="https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/menu_screen.jpg" width="250">

### RegisterScreen (./mobile/screens/RegisterScreen.js)
The RegisterScreen allows a new user to register him or herself in the system through the register survey found in this screen. This screen is accessible throught the login screen and allows to navigate to that same screen by filling the register form or by hitting the back button.

<img src="https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/register_screen.jpg" width="250">

### ProfileScreen, ResultsScreen and SurveyScreen
The ProfileScreen (**./mobile/screens/ProfileScreen.js**), ResultsScreen (**./mobile/screens/ResultsScreen.js**) and SurveyScreen (**./mobile/screens/SurveyScreen.js**) are screens available in the generic system but that must be developed in the system extension in order to better fit the systems specifications. These screens available from the MenuScreen simply render the ProfileScreenExtension (**./mobile/extension/ProfileScreenExtension.js**), ResultsScreenExtension (**./mobile/extension/ResultsScreenExtension.js**) and SurveyScreenExtension (**./mobile/extension/SurveyScreenExtension .js**) components that should be present in the mobile extension (see [Extension](#Extension) section) and should contain application specific features in order to make the application meet the researcher's needs.