# Bluelips Library Design

## TOC
* [Purpose](#purpose)
* [Description](#description)
* [High Level Design Diagram](#high-level-design-diagram)
    * [Description](#description)
        * [BLEServicesManager](#bleservicesmanager)
    * [Services](#services)
        * [Peripheral Scanning](#peripheral-scanning)
        * [Peripheral Connection](#peripheral-connection)
        * [Peripheral Disconnection](#peripheral-disconnection)
        * [Pairing and Bonding](#pairing-and-bonding)
    * [External References](#external-references)        

## Purpose
Describe the design and functionality the iOS Bluelips library provides.

## Description
The Bluelips library provides services that leverage the Bluetooth functionality available in iOS devices. It's build on top of [Core Bluetooth](https://developer.apple.com/documentation/corebluetooth) provided by the iOS SDK. The following stack diagram illustrates this:<br>
<br>
![](images/Bluelips-stack-diagram.png)

As shown Core Bluetooth serves as the foundation block on top of which Bluelips is built.


## High Level Design Diagram
![](images/Bluelips-hl-design-diagram.png)

### Description

#### BLEServicesManager

The BLEServicesManager is the main interface with the library, providing access to its services: 
- **Peripherals Scanning**: the process of scanning for available BLE peripherals (devices) to connect to.
- **Peripheral Connection**: The process of connecting to a BLE peripheral in order to be able to use it.

### Services

#### Peripheral Scanning
This service allows a client application to scan (and obtain a list) of available BLE perihperals.
![](images/peripheral-scanning-sequence-diagram.png)


#### Peripheral Connection
This services comes into play once a list of devices has been scanned and the client application wants to connect to one of the available BLE peripherals.
![](images/peripheral-connection-sequence-diagram.png)


#### Peripheral Disconnection
To disconnect from the current connected peripheral, a client application can use BLEServicesManager’s disconnectFromPeripheral() method as illustrated in the next diagram:
![](images/peripheral-disconnection-sequence-diagram.png)


#### Pairing and Bonding

### External references
[The Ultimate Guide to Apple's Core Bluetooth | Punch Through](https://punchthrough.com/core-bluetooth-basics/).