Please read this tutorial https://reactnative.dev/docs/environment-setup for complete guide how to create a react native application, this is just a supplementary guide and a documentation on how I started the development environment

# TLDR:
**You will need Node, Watchman, the React Native command line interface, a JDK, and Android Studio**

This project uses the React Native CLI

Here are the versions mentioned above
* Node: 18.18.2
* Watchman: 2023.12.04.00
* Java Development Kit: 17.0.9
* Android Studio (below is the version needs to be installed)

1. Android SDK Platform - Android 13.0 API Level 33
2. Android SDK Platform Tools - 34.0.5
3. Android Emulator - 33.1.24
4. Android Virtual Device - Pixel 7 API 33 | x86_64

* React Native: 0.73.1


# Long answer:

### Install the following
1. Node - `brew install node`

**Node** refers to latest and stable version in the `brew install node`, however for this project we used a version manager for node called Node Version Manager short for **nvm** this enables the developer to switch node version with ease so the other project that uses Node will have preference which version to use, please take a look at nvm and how to install in your computer

Once nvm is installed, run `nvm use 18.18.2` this will move the node version to `18.18.2` which is the required Node version to run this project

2. Watchman - `brew install watchman`

3. Install Java Development Kit

`brew tap homebrew/cask-versions`

`brew install --cask zulu17`

4. Install Android Studio here [https://developer.android.com/studio/index.html](https://developer.android.com/studio/index.html)

After installing android studio follow this instructions
* Open your Android Studio -> Click More Actions -> Click SDK Manager
* Check the Android 13.0 ("Tiramisu") and hit apply and click Ok, this will proceed you to install the SDK Platform
* After installation, check the Show Package Details at right bottom of the window and check the `Intel x86 Atom_64 System Image` and hit apply, this will proceed to installation of package
* select the "SDK Tools" tab and check the box next to "Show Package Details" here as well. Look for and expand the "Android SDK Build-Tools" entry, then make sure that 33.0.0 is selected and hit apply, this will proceed to installation
* Add the following lines to your `~/.zprofile` or `~/.zshrc` (if you are using bash, then `~/.bash_profile` or` ~/.bashrc`) config file:

`export ANDROID_HOME=$HOME/Library/Android/sdk`

`export PATH=$PATH:$ANDROID_HOME/emulator`

`export PATH=$PATH:$ANDROID_HOME/platform-tools`

Run source `~/.zprofile` (or source `~/.bash_profile` for bash) to load the config into your current shell.

5. Create React Native project - using this command `npx react-native@latest init ${projectName}`

After creating of project please note that you should do the following before running the command `npm run start`:
* if `adb --version` command returns no version do this command `brew install --cask android-platform-tools`, this will install Android Debug Bridge or short for adb
* go to your project and go to android folder and create a local.properties file and paste this `sdk.dir = /Users/${username}/Library/Android/sdk` this will look for SDK directory

then you can go ahead start the project using `npm run start` and `npm run android`


