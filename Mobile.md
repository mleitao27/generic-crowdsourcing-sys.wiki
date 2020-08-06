# Description
This section is dedicated to the mobile application part of the system. The mobile application was built using the [React Native](https://reactnative.dev/) framework, making available for both Android and iOS. For the development of the app was used [Expo](https://expo.io/) which is a framework and platform for universal React applications that offers a set of tools and services to facilitate the development, building and deployment of iOS, Android and web apps.

The mobile app follows the schema of the rest of the system, it has a generic part that implement the basic functionalities and makes the integration with the remaining parts of the system and it also has a specific part. This specific part can be found in its totality in the extension folder and it is composed of a series components and functions that are yet to be developed by each programmer in order to implement the wanted features. The extension folder must also include the components and functions provided in the template in order to connect with the generic part, these function and components may and should suffer changes in order to integrate the specific features that the programmer needs to implement.

# Installation
In the installation section is explained how a programmer can download and intall the **mobile** part of the system in order to start extending the system and creating a new crowdsourcing application.

1 - Download [NodeJS](https://nodejs.org/en/)

2 - Get the command line tool
```
$ npm install expo-cli --global
```

3 - Clone repo
```
$ git clone https://github.com/mleitao27/generic-crowdsourcing-sys.git
```

4 - Enter the mobile directory
```
$ cd generic-crowdsourcing-sys/mobile
```

5 - Install dependencies
```
$ npm install
```

6 - Run expo
```
$ expo start
```

7 - Extend the system, creating your own app!

# Features
## Screens and Navigation
There are several screens in the application and the navigation between screen was developed using [React Navigation](https://reactnavigation.org/). In the main file (**./mobile/App.js**) rendered a navigator, in this case, a stack navigator from **./mobile/navigation/MainNavigator.js** which works stacking screen on top of each other as the user visits them. The stack navigator give to the routes it defines a navigation prop, this prop allows to navigate to different screens through methods as **push()**, **pop()**, **navigate()** and using this last method is to pass parameters between screens through the **params** field of the object that the method receives as argument. The application default screens are described below as it is the flow between them.

![mobile screens](https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/mobile_screens.PNG)

### MainScreen (./mobile/screens/MainScreen.js)
The MainScreen consists of the first screen that the user sees when enters the app. There is presented the login form. From this screen the user can navigate to the MenuScreen if the login is completed or the RegisterScreen if the appropriate button is pressed. The navigation to the MenuScreen is made my simply rendering the MenuScreen component over the entire content of the MainScreen  while to go to the RegisterScreen the **navigate()** method is used.

<img src="https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/main_screen.jpg" width="250">

### MenuScreen (./mobile/screens/MenuScreen.js)
The MenuScreen is arrived at after the user succefully logging in and from there is possible to visit the ProfileScreen, ResultsScreen and SurveyScreen using the appropriate buttons and also to go back to the login form in the MainScreen throught the Logout button. As indicated by its name this screen functionality is to serve as a menu from where is possible to go to all the app's functionality screens mention before and so its content consists of four buttons to possibilitate this navigation. The navigation to the ProfileScreen, ResultsScreen and SurveyScreen is made using the **navigate()** method again while when logging the user out of the system triggers the unmount of the MenuScreen from the MainScreen component, rendering its original content, the login form.

<img src="https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/menu_screen.jpg" width="250">

### RegisterScreen (./mobile/screens/RegisterScreen.js)
The RegisterScreen allows a new user to register him or herself in the system through the register survey found in this screen. This screen is accessible throught the login screen and allows to navigate to that same screen by filling the register form or by hitting the back button.

<img src="https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/register_screen.jpg" width="250">

### ProfileScreen, ResultsScreen and SurveyScreen
The ProfileScreen (**./mobile/screens/ProfileScreen.js**), ResultsScreen (**./mobile/screens/ResultsScreen.js**) and SurveyScreen (**./mobile/screens/SurveyScreen.js**) are screens available in the generic system but that must be developed in the system extension in order to better fit the systems specifications. These screens available from the MenuScreen simply render the ProfileScreenExtension (**./mobile/extension/ProfileScreenExtension.js**), ResultsScreenExtension (**./mobile/extension/ResultsScreenExtension.js**) and SurveyScreenExtension (**./mobile/extension/SurveyScreenExtension .js**) components that should be present in the mobile extension (see [Extension](#Extension) section) and should contain application specific features in order to make the application meet the researcher's needs.

## Language Picker
The language picking mechanism allows building a multi-language application and consist of a button in the login screen (**./mobile/components/LanguagePicker.js**) to switch language by swiching the value of a react state. The possible languages for the generic part are:

- German (de);
- English (en);
- French (fr);
- Italian (it);
- Portuguese (pt);
- Russian (ru);
- Spanish (es);

NOTE: For more languages, contact the generic-crowdsourcing-sys developers or wait for updates. Most of the translations were made using Google Translator, if there is something wrong with them please raise an issue or contact the developers.

This state will take the values provided in the languages array from the configuration file (**./mobile/extension/config.js**) and will be passed to other screens as a navigation param. The array is required and should contain at least one of the language codes provided above.

In each screen this state containing the language value will be used as a key for a dictionary from a JSON object to translate both generic screens (**./mobile/extension/dictionaryExtension.json**) and extension screens (**./mobile/data/dictionary.json**). The translation of the extension screens is full responsability of the system programmer. If a language is present in the configuration array but does not have an entry in the dictionary extension an error will occur.

## Activation
Activation is a notification mechanism, designed to warn the app user to answer the survey. The notifications can have different triggers, the activation modes should be chosen to better fit the app's purpose. These modes are selected by adding them to the **ActivationModes** array in the activationJSON file (**./mobile/extension/activationJSON.json**). The processing of the selected activation(s) must be implemented in the activationHandler (**./mobile/extension/activationHandler.js**) in this function the programmer must create an algorithm that takes as input the data from the json file and notifies the user at some point of the app's usage. The proposed activation modes, presented in the template are:

### null
The following json must be added to the array when no activation mode should be selected.

```json
{
    "mode": "null"
}
``` 

### area
The following json must be added to the array when the area activation mode should be selected. For this mode an areas array should be presented and a geofence is created around these areas, the areas must have a name, an area, an id, a latitude and longitude as demonstrated bellow. Whenever the user jumps on of these fences it receives a notification requesting that an answer to the app's survey, this creates a sort of limit the survey's answers area wise. An implementation for this activation mode's handler is already provided in the activationHandler template.

```json
{
    "mode": "area",
    "areas": [{
        "name": "area 1",
        "area": "1234567890",
        "id": "ID",
        "long": "-9,2039890587",
        "lat": "38,7086696107"
    }, ...]   
}
```

### deltat
The following json must be added to the array when the deltat activation mode should be selected. In this activation mode the user should receive notifications in time intervals of **delta** seconds. No implementation for this activation mode's handler is provided in the activationHandler template.

```json
{
    "mode": "deltat",
    "delta": "60"
}
```

### activity
The following json must be added to the array when the activity activation mode should be selected. In this activation mode the notifications should be associated to the **activity** that can take values, for example, from the [Google Fit](https://developers.google.com/fit/rest/v1/reference/activity-types) sensors and the notification should be received at the specified **timing**. No implementation for this activation mode's handler is provided in the activationHandler template.

```json
{
    "mode": "activity",
    "activity": "running",
    "timing": "end"  
}
```

### time
The following json must be added to the array when the time activation mode should be selected. In this activation mode the user should receive notifications after the **start** time and before the **end** time specified in the json file. This mode can be combined with other modes in oreder to limit the notifications to a specific time of the day. No implementation for this activation mode's handler is provided in the activationHandler template.

```json
{
    "mode": "time",
    "start": "00:00:00",
    "end": "24:00:00"   
}
```

# Extension
The extension(**./mobile/extension**) folder is the part of the system dedicated to hold the files containing the specific system features, in other other, the features implemented by each programmer so the application can solve a specific problem. Any change to the system must be contained to to this folder, respecting the functions and components provided in the template can added as much functions and components as needed. The mobile extension template structure is the following:

<img src="https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/mobile_extension.PNG" width="250">

## Files
### activationHandler.js and activationJSON.json
The activatioHandler.js, as mentioned before, should contain a function that receives the activation mode from the JSON file and activates the notifications accordingly. This file, present in the template, already contains the implementation for the area activation mode, that consists in activating a geofencing service (**startGeofencingAsync()**) made available by [Expo Location](https://docs.expo.io/versions/latest/sdk/location/). This service runs a function registered with [Expo Task Manager](https://docs.expo.io/versions/latest/sdk/task-manager/) every time the user location matches one of the areas selected. The activationJSON.json is a json file that must contain all the activation modes that the programmer wishes to use in the application. All the modes selected in the json file must have a handle implementation in the activationHandle file, otherwise nothing will happen. Because some activation modes may require to use the task manager the handling of the activationJSON is made in the main app file (**./mobile/App.js**) before rendering the navigator containing the entire app. These files must not be delete from the extension even if the programmer does not want to implement these feature, in this case the json file must contain the null mode and the activationHandler must contain the activationHandler function but without any code inside of it.

### config.js
Object containing all the configuration variables essencial to the proper functioning of the system. There are some required fields in this js object, that are in the file template, more fields can be added if required. The **credentials** are the keys for the Google and Facebook OAuth athentication already provided, if another oauth method is added then the respective key should also be added, on the other hand, if the programmer does not want to use oauth authentications at all the credentials can be deleted or left blank. The **serverURL** field is mandatory and should contain the URL of the server to send the HTTP requests need to make the system work (see Server docs). The **languages** field, also required, should contain an array with all the languages in which the app will be available, if a certain language is in the array them it should have an entry in the dictionaryExtension (see [dictionaryExtension.json](#dictionaryExtensionjson) section).

### dictionaryExtension.json
The dictionaryExtension is a json file that handles the translation of the extension part of the app. All the text from the extension that has to be translated should have an entry in the dictionaryExtension for every language selected in the configuration language array. If the system is not using the multi language feature, the programmer can always use the dictionaryExtension to implement the strings in code or just hardcode them, the bearing in mind that the generic part is only available in the languages mentioned before. The entries already provided in the dictionaryExtension are necessary if the programmer chooses to use the provide OAuthButtons implementation (see [OAuthButtons.js](#OAuthButtonsjs) section).

### OAuthButtons.js
OAuthButtons consist of two buttons in both login and register screens, these buttons allow to authenticate the app's users using credentials from third party platforms. In the template is provided an implementation to authenticate with Google or Facebook. In this file there are both the functions to retrieve the keys and ids from these platforms using the corresponding credentials and the functions responsible to authenticate with the generic-crowdsourcing-system server. This file can altered to added new third party platforms to authenticate with or even remove the provided ones. To unable the provided oauth mechanisms the programmer can simply delete the content of the file leaving it rendering only an empty view.

### ProfileScreenExtension.js, ResultsScreenExtension.js and SurveyScreenExtension.js
These files are provided in the template but they are empty, they must be used by the programmer to implement the corresponding screens (Profile, Results and Survey) in order to display the most appropriate content to the application usage. This files are mandatory if the system admin does not wishes to use the screens they should be left empty as foun in the template but never deleted.

## Iteractions
The main interactions that occur between the generic part of the system and the extension are demonstrated bellow. These interactions involve getting the server URL for all the HTTP requests made, the oauth credentials for the login with Google and Facebook, the screens' extension for the application specific screens and the handler and JSON for the notification activation mechanism.

![mobile extension usage](https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/mobile_extension_usage.png)