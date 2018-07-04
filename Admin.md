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
