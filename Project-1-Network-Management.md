# **Angry IP Scanner Network Monitoring**

## **Description**

Team 3 consisting of Nick R., Tanner, John, and Jahseem chose to implement Angry IP Scanner on a network in order to monitor the network and its hosts. Our objective was to deploy Angry IP Scanner in order to monitor a specific IP range.

## Overview
Disable built in security settings on Windows to allow downloading of programs
Download Angry IP Scanner on MGMT01
Set IP range for app to scan on


## Build Documentation

Go into your server manager and turn off your IE Enhanced Security Configuration.

![image](https://user-images.githubusercontent.com/70775749/107809729-8cef7980-6d39-11eb-99b9-fb9faad95876.png)

![image](https://user-images.githubusercontent.com/70775749/107809755-9973d200-6d39-11eb-86a9-817a419ba120.png)

![image](https://user-images.githubusercontent.com/70775749/107809773-a2fd3a00-6d39-11eb-90da-c9bb99c36eeb.png)

Download Angry IP Scanner and Java onto MGMT01to allow the executable version of the app to work properly. Run Angry IP Scanner. The default range should be 10.0.5.0 to 10.0.5.255. Running it once should bring up every IP in the range. Red means that it doesn’t exist, green means it has ports open, as evidenced by the ports section, and blue indicates that it’s running but doesn’t actively show what ports are open.

![image](https://user-images.githubusercontent.com/70775749/107809809-b14b5600-6d39-11eb-8f33-3a372b7982ac.png)

## Downed Host

Before taking WKS01 and WEB01 down:

![image](https://user-images.githubusercontent.com/70775749/107810467-b65cd500-6d3a-11eb-81e4-7e38b5b26562.png)

After taking both Workstation and Web Server down:

![image](https://user-images.githubusercontent.com/70775749/107810501-c70d4b00-6d3a-11eb-9aa4-39509b23aca3.png)

## Pros and Cons of Angry IP Scanner (Recommended)

**Pros**
* Easy to setup and configure
* Nice UI that shows multiple sets of information and it easy to understand
* Built in Help function with a dictionary for basic terms like Feeder, Fetcher, Open Port, Downed Host, etc.

**Cons**
* Doesn’t tell you if a host is down, the IP just won’t be there
* Limited with the alerts you can make


