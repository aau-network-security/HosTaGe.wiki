## Welcome to the HosTaGe wiki!

# Getting Started!

### Getting the app

Download the HosTaGe app from the [Play Store](https://play.google.com/store/apps/details?id=dk.aau.netsec.hostage) or from the [Github releases](https://github.com/aau-network-security/HosTaGe/releases) (apk)

### First Launch

On the first launch the app does the following:
1. Show the Terms & Conditions for the app usage
2. Check if the device is rooted, and if rooted, ask for root permissions. This permission is for running services on default ports. If the device is not rooted, the services will not run on default ports. 
3. Ask for the use of location permissions since the app needs WiFi / LTE to work. The app also uses the location permission for accessing the user location for Threat Map.

### Starting the Honeypot Service

To start the honeypot service, the device must be connected to WiFi or to an LTE/4G Network. The current support for LTE/4G is minimal. The honeypot service of the app can be started from the home screen using the switch.  

![home](https://github.com/aau-network-security/HosTaGe/blob/master/wiki/home_swicth.jpg)