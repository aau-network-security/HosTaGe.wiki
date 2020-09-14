## Welcome to the HosTaGe wiki!

# Getting Started!

## Getting the app

Download the HosTaGe app from the [Play Store](https://play.google.com/store/apps/details?id=dk.aau.netsec.hostage) or from the [Github releases](https://github.com/aau-network-security/HosTaGe/releases) (apk)

## First Launch

On the first launch the app does the following:
1. Show the Terms & Conditions for the app usage
2. Check if the device is rooted, and if rooted, ask for root permissions. This permission is for running services on default ports. If the device is not rooted, the services will not run on default ports. 
3. Ask for the use of location permissions since the app needs WiFi / LTE to work. The app also uses the location permission for accessing the user location for Threat Map.

## HosTaGe App Menu

The app has 6 important fragments - Overview (homescreen), Threat Map, Records, Statistics, Services, Profiles, and Settings. 

![menu](https://github.com/sastry17/HosTaGe-Wiki/blob/master/img/menu.jpg)

Each fragment is described below sections.

## Home Screen (Overview Fragment)

### Starting the Honeypot Service

To start the honeypot service, the device must be connected to WiFi or to an LTE/4G Network. The current support for LTE/4G is minimal. The honeypot service of the app can be started from the home screen using the switch. By default, the "Paranoid" profile is started which emulates all the protocols in HosTaGe.

![home_sw](https://github.com/sastry17/HosTaGe-Wiki/blob/master/img/home_swicth.jpg)

### Attack States

The home screen of the app has an Android bot. The bot exhibits three states through animation which are:
1. Safe (Cheerful Dancing)
2. Under Attack! (Jumping in red with a bee)
3. Infected Network (A vigil bot)

By default when the honeypot service is started on a new network, the android bot starts with a cheerful animation that suggests that the network is safe. The current state of the network can also be checked by double-tapping on the bot. On detecting an attack, the android bot starts to jump in a panic with a bee around it. This is to notify the user that an attack has been detected. The bot exhibits the panic mode for a detected attack for a period of 15 minutes. Following this period, the bot exhibits a warning animation that notifies the user that the network is infected. HosTaGe also stores the infected networks in its database so that the user is notified whenever the app is connected to an infected network.

![safe_bot](https://github.com/sastry17/HosTaGe-Wiki/blob/master/gif/safe.gif) ![alert_bot](https://github.com/sastry17/HosTaGe-Wiki/blob/master/gif/alert.gif)![warn_bot](https://github.com/sastry17/HosTaGe-Wiki/blob/master/gif/warn.gif)

### Connection Information
The information button on the overview screen provides information about the network name, network device MAC, local and external IP of the device. 

![Connection_info](https://github.com/sastry17/HosTaGe-Wiki/blob/master/img/IP.jpg)



## Threat Map

The Threat Map shows an overview of the attacks recorded on specific networks on the map. This helps in having an overview of vulnerable networks in a region. 

![threatMap](https://github.com/sastry17/HosTaGe-Wiki/blob/master/img/threat_map.jpg)

## Records

The Records fragment lists the attacks detected on HosTaGe. It provides attack information like attacker IP, port and packet content. The records also list the detailed communication between the attacker and HosTaGe. 

![record](https://github.com/sastry17/HosTaGe-Wiki/blob/master/gif/records.gif)

## Statistics

The Statistics fragment provides a quick statistical visualization of the attacks recorded based on attacked protocol, SSID.

![statistics](https://github.com/sastry17/HosTaGe-Wiki/blob/master/gif/statistics.gif)