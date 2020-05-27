## Functional requirements
### Connectivity
* The application shall be able to connect to the smart car via bluetooth
     - If the car loses its connection with the remote it should stop all motion instantly.
* The application shall allow the headset to connect via bluetooth.

### App UI functions
* The UI shall allow the end-user to engage a kill switch to turn off the car.
* The user controlling the smart car should be able to make the car stop all motion instantly.

### Smart car navigation
* The UI shall allow the end-user to turn the smart car right and left.
* The user controlling the smart car should be able to turn the car to the left.
* The user controlling the smart car should be able to turn the car to the right.
* The user controlling the smart car should be able to move the car forward.
* The user controlling the smart car should be able to move the car backward.
* The user controlling the car should be able to turn the car to front left.
* The user controlling the car should be able to turn the car to front right.
* The user controlling the car should be able to move the car back left.
* The user controlling the car should be able to move the car back right.

### EEG data
* The app shall display changes in the EEG readings from the headset.
* The smart car shall respond to EEG data sent from the app.
     - The system shall be able to gather data from the EEG-chip in our headset.
     - The system shall convert the data from the EEG-chip to integers.

## Non-functional requirements

### Connectivity
* The application shall be able to connect to the smart car via wifi in 10 seconds.
* The application shall allow the headset to connect via bluetooth in 10 seconds.

### App UI functions
* The end-user shall be able to fully understand the UI within 30s.

### Smart car navigation
* The car should stop move when no input directions are given.

### EEG data
* Car should change motion upon EEG data update within 10 seconds.

## Constraints

### Connectivity
* The remote control must be within range of the wifi/bluetooth module.