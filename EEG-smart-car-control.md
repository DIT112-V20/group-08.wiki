## Feature description
The application can connect to a EEG headset via Bluetooth. Data from the headset can then be used to gather information about how concentrated the end-user wearing the headset is, through the help of the implementation of the [Neurosky android developer tools](https://store.neurosky.com/products/android-developer-tools-4) in the application back end java classes. While concentration level data is gathered, signals are sent to the Arduino smart car via another Bluetooth connection, which in turn drives the smart car.

## Milestones connected to feature
* [Basic vehicle functions](https://github.com/DIT112-V20/group-08/wiki/Basic-vehicular-functions)
* [Basic obstacle avoidance](https://github.com/DIT112-V20/group-08/wiki/Basic-obstacle-avoidance)
* [Gather data from EEG chip](https://github.com/DIT112-V20/group-08/wiki/Gather-data-from-EEG-chip)
* [Car motion with EEG data](https://github.com/DIT112-V20/group-08/wiki/Car-motion-with-EEG-data)
* [App - back end](https://github.com/DIT112-V20/group-08/wiki/App-back-end)
* [App - front end](https://github.com/DIT112-V20/group-08/wiki/App-front-end)

## Example use case
This feature could be applied in a situation where an end-user is not able to use their hands and fingers to use the application and drive the smart car, or simply where an end-user wants to have a bit of fun by testing the capacity of their brain power.

## Disclaimer
NeuroDrive is not assosicated with NeuroSky but is dependent on an algorithm created by them to function. Their algorithm allows communication between the TGAM inside the [Force Trainer II](https://en.wikipedia.org/wiki/Force_Trainer) and the NeuroDrive Application. If this software was (for some reason) ever to be used in it must comply with Neurosky EULA.