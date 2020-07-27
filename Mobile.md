# Description
# Installation
# Usage
# Features

## Screens and Navigation
There are several screens in the application and the navigation between screen was developed using [React Navigation](https://reactnavigation.org/). In the main file (**./mobile/App.js**) rendered a navigator, in this case, a stack navigator from **./mobile/navigation/MainNavigator.js** which works stacking screen on top of each other as the user visits them. The stack navigator give to the routes it defines a navigation prop, this prop allows to navigate to different screens through methods as **push()**, **pop()**, **navigate()** and using this last method is to pass parameters between screens through the **params** field of the object that the method receives as argument. The application default screens are described below as it is the flow between them.

![mobile screens](https://github.com/mleitao27/generic-crowdsourcing-sys/blob/master/docs/mobile_screens.PNG)

### MainScreen (./mobile/screens/MainScreen.js)
The main screen consists of the first screen that the user sees when enters the app. There is presented the login form. From this screen the user can navigate to the menu screen if the login is completed or the RegisterScreen if the appropriate button is pressed. The navigation to the menu screen is made my simply rendering the MenuScreen component over the entire content of the main screen while to go to the register screen the **navigate()** method is used.

### MenuScreen
The

### RegisterScreen


### ProfileScreen, ResultsScreen and SurveyScreen


## Language Picker
The language picking mechanism allows building a multi-language application and consist of a button in the login screen (**./mobile/components/LanguagePicker.js**) to switch language by swiching the value of a react state. The possible languages for the generic part are:

- German (de);
- English (en);
- French (fr);
- Italian (it);
- Portuguese (pt);
- Russian (ru);
- Spanish (es);

For more languages, contact the generic-crowdsourcing-sys developers or wait for updates.  

This state will take the values provided in the languages array from the configuration file (**./mobile/extension/config.js**) and will be passed to other screens as a navigation param. The array is required and should contain at least one of the language codes provided above.

In each screen this state containing the language value will be used as a key for a dictionary from a JSON object to translate both generic screens (**./mobile/extension/dictionaryExtension.json**) and extension screens (**./mobile/data/dictionary.json**). The translation of the extension screens is full responsability of the system programmer.

## Activation
# TODO
- fix screen flow img
- add mainscreen img
- add registerscreen img
- add menuscreen img