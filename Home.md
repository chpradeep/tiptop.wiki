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
 