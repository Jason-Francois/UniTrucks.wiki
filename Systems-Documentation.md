# Systems Documentation
In this document, the requirements to run the UniTrucks app will be discussed in addition to a guide on installing the app, and contact information for the developers.
## Table of Contents

[Minimum Software Requirements](#minimum-software-requirements)


[Installation Guide](#installation-guide)

[Troubleshooting](#troubleshooting)

[Contact Information](#contact-information)
## Minimum Software Requirements

### Windows

Operating System: Windows 7 SP1 or later (64-bit)

Disk Space: 400 MB

Tools: Windows Powershell 5.0, Git For Windows 2.x

### macOS

Operating System: macOS (64-bit)

Disk Space: 2.8 GB

Tools: Command-line tools (bash,curl,git 2.x,mkdir,rm,unzip,which,zip)

### Linux

Operating System: macOS(64-bit)

Disk Space: 600 MB

Tools: Command-line tools (bash,curl,git 2.x,mkdir,rm,unzip,which,zip)

Shared Libraries: libGLU.so.1

## Installation Guide: 

### Installing Flutter
Flutter is currently supported by Windows, macOS, and Linux. Visit the links below to get a full in-depth guide to installing Flutter for your operating system.
  - [Windows](https://flutter.dev/docs/get-started/install/windows)
  - [macOS](https://flutter.dev/docs/get-started/install/macos)
  - [Linux](https://flutter.dev/docs/get-started/install/linux)
### Emulators
Apps made using Flutter can work on either iOS or Android devices. This means that in order to see the app in realtime, an emulator must be installed.

**Android (Windows, macOS, Linux)**\
Android Studio is a good editor for running Flutter and comes with its own virtual devices for emulation.
- [Link to YouTube video detailing how to run Android Studio with Flutter](https://www.youtube.com/watch?v=fDnqXmLSqtg)

**iOS (macOS)**\
In order to run Flutter apps on iOS devices, you must use a macOS computer that has Xcode installed.

[Installing Xcode](https://www.youtube.com/watch?v=g-Lsk7ypjDI)\
After installing Xcode, open the iOS emulator either by typing "Simulator" in Spotlight Search or by typing the line
`open -a Simulator` in the terminal. 
### Running the App

**Android Studio**

To run the app from Android Studio, make sure the editor is currently running the main.dart file located in the lib subdirectory of the food_truck_app directory. Then, after loading the virtual device, click Run in the toolbar.
![androidStudioToolBar](uploads/9a837c0d2e7c4a9da60207f42140eb37/androidStudioToolBar.png)

**Terminal**

To run the app from the macOS Terminal, open the food_truck_app directory in the Terminal and run the commands `open -a Simulator` to start the iOS emulator, and then run the command `flutter run` to run the app.

## Troubleshooting
As of the last commit made to this project, there have no noticeable errors, but if the user has some trouble getting flutter to run, debugging tools such as Flutter Inspector may help resolve the issue.

[How to Use Flutter Insepctor](https://flutter.dev/docs/development/tools/devtools/inspector)
