# **Getting Started with UniTrucks**
This is a guide to using installing and using the developer version of our app UniTrucks.
# Table of Contents

[Installation](#installation)\
[Emulators](#emulators)\
[Running the App](#running-the-app)\
[App Features](#app-features)
## Installation

### Installing Flutter
Flutter is currently supported by Windows, macOS, and Linux. Visit the links below to get a full in-depth guide to installing Flutter for your operating system.
  - [Windows](https://flutter.dev/docs/get-started/install/windows)
  - [macOS](https://flutter.dev/docs/get-started/install/macos)
  - [Linux](https://flutter.dev/docs/get-started/install/linux)
## Emulators
Apps made using Flutter can work on either iOS or Android devices. This means that in order to see the app in realtime, an emulator must be installed.

**Android (Windows, macOS, Linux)**\
Android Studio is a good editor for running Flutter and comes with its own virtual devices for emulation.
- [Link to YouTube video detailing how to run Android Studio with Flutter](https://www.youtube.com/watch?v=fDnqXmLSqtg)

**iOS (macOS)**\
In order to run Flutter apps on iOS devices, you must use a macOS computer that has Xcode installed.

[Installing Xcode](https://www.youtube.com/watch?v=g-Lsk7ypjDI)\
After installing Xcode, open the iOS emulator either by typing "Simulator" in Spotlight Search or by typing the line
`open -a Simulator` in the terminal. 
## Running the App

**Android Studio**

To run the app from Android Studio, make sure the editor is currently running the main.dart file located in the lib subdirectory of the food_truck_app directory. Then, after loading the virtual device, click Run in the toolbar.
![androidStudioToolBar](uploads/9a837c0d2e7c4a9da60207f42140eb37/androidStudioToolBar.png)

**Terminal**

To run the app from the macOS Terminal, open the food_truck_app directory in the Terminal and run the commands `open -a Simulator` to start the iOS emulator, and then run the command `flutter run` to run the app.
## App Features

### Browse Map
One main feature of UniTrucks is that the user is able to view a map of University City and interact with it by zooming in and out, and changing their location by dragging their finger across the screen. In addition to this, the food trucks are represented on the map using markers that when pressed display the name and location of the food truck.

<div float:left align="center">   <img src="uploads/0968c5d8b0083a53dec0cb7f8c50779c/Simulator_Screen_Shot_-_iPhone_11_-_2020-06-05_at_23.17.28.png" alt="drawing" width="300" hspace="20"/> </div>
<div float:left align="center">   <img align="center" src="uploads/1173725b44586885ab5152ca22ee2342/Simulator_Screen_Shot_-_iPhone_11_-_2020-06-05_at_23.17.41.png" width="300" hspace="20"/> </div>

### Change Map Type

Another feature of the app is the ability to change the way the map is shown on the app. Users have the ability to choose between the default display and satellite view by pressing the button in the top right corner of the home screen.

<div float:left align="center">   <img src="uploads/0968c5d8b0083a53dec0cb7f8c50779c/Simulator_Screen_Shot_-_iPhone_11_-_2020-06-05_at_23.17.28.png" alt="drawing" width="300" hspace="20"/> </div>
<div float:left align="center">   <img src="uploads/2d6a65514d7f6694ce0ebac15f3a3bcd/Simulator_Screen_Shot_-_iPhone_11_-_2020-06-05_at_23.17.51.png
" alt="drawing" width="300" hspace="20"/> </div>


### Browse Food Options

If the user presses the button in the top left corner of the screen, the user will then be taken to a page that shows a list of all of the food trucks that our app services.

<div float:left align="center">   <img src="uploads/97d389e224cf2080ca7f5abb6f46e7e3/Simulator_Screen_Shot_-_iPhone_11_-_2020-06-05_at_23.17.57.png" alt="drawing" width="300" hspace="20"/> </div>


### View Food Truck Menus

If a user presses any of the food trucks on the aforementioned page that lists the food trucks, they will then be taken to another screen that shows the menu for that food truck.

<div float:left align="center">   <img src="uploads/f6c364d87735e67bd30c09352bd979ab/Simulator_Screen_Shot_-_iPhone_11_-_2020-06-05_at_23.18.09.png" alt="drawing" width="300" hspace="20"/> </div>




