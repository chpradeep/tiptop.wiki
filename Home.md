Welcome to the tiptop wiki!

# What it is about??
It is an IoT platform provides instruments for your smart devices communication and management. It consists of the communication layer, control software and multi-platform(ESP8266 , Raspberry PI, Arduino, GSM) libraries and exposes APIs for application to connect, sense and control IoT devices through IoT platform.
Speaking more technically, it's a scalable, hardware- and cloud-agnostic microservice-based platform with device-management APIs in different protocols, which allows you to set up and monitor devices connectivity, control them and analyze the behavior.

Our platform covers the whole flow starting from Data Transition, Validation and Collection. We also provide graphical user interface so you'd be able to start your discovery without being obliged to connect real hardware to the platform at startup.

# Actors of Platform

If you want to use this platform, You should be one among the following

### Device
* Device is a unit that runs microcode, and it communicates with the API in the following cases:
* When started, device registers within the framework by passing unique identifier, display name and other meta-information.
* Device sends notifications with an arbitrary content format to notify other components about the changes in the device's environment.
* Device listens for commands issued by other components and executes them in an appropriate way.
### User
* Client is an application that is used to monitor and/or control devices. It could be a user interface, or completely automated software that manages the entire device network. Clients may invoke the API in the following use cases:
* Client enumerates all the devices in the network, view their status and other meta-information.
* Client listens for device notifications and processes them in an appropriate way.
* Client sends commands to devices to trigger any logic on the device side.
### Admin
* Administrator controls all aspects of the environment with the full access to the API. Commonly, administrators will need to use this API in the following cases:
* Administrator creates and manages API users (clients and other administrators).
* Administrator creates and manages device networks and associates users with them.
* Administrator monitors devices and all dispatched notifications and commands.
### Application
* Application is an authenticated entity which can access the api's of platform through which it can control or sense the a device.
* Applications are authorized by JSON tokens.
* Applications can make use of Action api's of a device and can subscribe to the events of it.

***
 
# Device Management

It is a generic platform and supports any type of device with any type of properties. The admin can define a new **Device type** by providing its 
###  Properties
 - parameters the device can sense from its environment
 - parameters required by the device to act on the environment
 - meta-data which represents the state of the device
 - configuration parameters of the device
### Actions
 - to perform/act on the device environment
 - to change the device's configurable parameters
 - to query the device properties
### Events
 - triggers when the device sense a change in the device environment
 - triggers when the device wants to communicate it's status
 - triggers to update on change of the device configurations
 - triggers as a feedback for actions
***
  


A **DeviceType** is a resource provided by the platform which gives a logical representation of a Device. A DevcieType is a json with following structure.
#### DeviceType (Deprecated)
```json
{
 "Nam" : "Name of the device",
 "Pro" : "Its an array of Property objects",
 "Act" : "Its an array of Action objects",
 "Eve" : "Its an array of Event objects"
}
```
Change is the only constant.
Also the Properties/Actions/Events keep changing for a same device. To handle this IoT platform supports multiple versions for a device.
To support multiple version the DeviceType modified as follows.
#### DeviceType
```json
"Nam": {
 "V0.0" : {
  "Pro" : "Its an array of Property objects",
  "Act" : "Its an array of Action objects",
  "Eve" : "Its an array of Event objects"
 },
 "V1.0" : {
  "Pro" : "Its an array of Property objects",
  "Act" : "Its an array of Action objects",
  "Eve" : "Its an array of Event objects"
 }
}
```
#### Property
```json
 "Nam":{
  "Dtp" : "Data Type of Property one of [ 'Boolean' , 'String' , 'Number']",
  "Typ" : "Property Type one of ['SEN' , 'ACT' , 'MTA' , 'CFG']"
 }
``` 

* SEN - parameters the device can sense from its environment
* ACT - parameters required by the device to act on the environment
* MTA - meta-data which represents the state of the device
* CFG - configuration parameters of the device

#### Action
```json
 "Nam":{
  "Atp" : "Type of Action one of [ 'BSC' , 'CON' , 'QRY']",
  "Inp" : "An array of properties"
 }
``` 

* BSC - to perform/act on the device environment
* CON - to change the device's configurable parameters
* QRY - to query the device properties

#### Event
```json
 "Nam":{
  "Etp" : "Type of Event one of [ 'BSC' , 'CON' , 'MTA' , 'FBC']",
  "Inp" : "An array of properties"
 }
``` 

 * BSC - triggers when the device sense a change in the device environment
 * CON - triggers when the device wants to communicate it's status
 * MAT - triggers to update on change of the device configurations
 * FBC - triggers as a feedback for actions

***
The Admin only have the write access to the "DeviceType" resource and have access to the following API's

1. Create a DeviceType
2. Update a DeviceType
3. Deprecate a DeviceType
4. Get all DeviceTypes
5. Get all versions of selected DeviceType
6. Get all Properties, Actions and Events of a selected DeviceType and version.
