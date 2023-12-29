Please read this tutorial https://reactnative.dev/docs/environment-setup for complete guide how to create a react native application, this is just a supplementary guide and a documentation on how I started the development environment

# TLDR:
**You will need Node, Watchman, the React Native command line interface, Xcode and CocoaPods.**

This project uses the React Native CLI and for Mac os

Here are the versions mentioned above
* Node: 18.18.2
* Watchman: 2023.12.04.00
* React Native: 0.73.1
* Xcode: 15.1
* CocoaPods: 1.14.3

# Long answer:

### Install the following
1. Node - `brew install node`

**Node** refers to latest and stable version in the `brew install node`, however for this project we used a version manager for node called Node Version Manager short for **nvm** this enables the developer to switch node version with ease so the other project that uses Node will have preference which version to use, please take a look at nvm and how to install in your computer

Once nvm is installed, run `nvm use 18.18.2` this will move the node version to `18.18.2` which is the required Node version to run this project

2. Watchman - `brew install watchman`

3. Install Xcode - can be installed on Mac App Store

Please follow the instruction below

* Install Xcode's Command Line Tools
<img width="832" alt="Screenshot 2023-12-29 at 12 04 33" src="https://github.com/Dahnnyboi/react-native-testing/assets/40038228/48aa87d4-8432-4672-8139-c5c33176d278">

* Install Xcode's iOS simulator
<img width="830" alt="Screenshot 2023-12-29 at 12 05 12" src="https://github.com/Dahnnyboi/react-native-testing/assets/40038228/95040ccf-40f2-4627-87b7-552a846d5c7e">

4. Install CocoaPods - before installing CocoaPods using this `sudo gem install cocoapods` command, please take a look below,

Mac has default Ruby & Ruby Gems installed however it is not the latest (for some, if there is no install please install ruby), if thats the case please follow this guide

* Install Ruby Version Manager or **rvm** using `\curl -sSL https://get.rvm.io | bash -s stable` (just like nvm), this enables to switch ruby version
* Switch to version `3.2.2` using `rvm install 3.2.2` and `rvm use 3.2.2`, and please make sure check the version of ruby using `ruby --version`
* Run this command `sudo gem install cocoapods`

5. Create React Native project - using this command `npx react-native@latest init ${projectName}`

There you go! start running your project using `npm run start` and `npm run ios`
