Project Mumbai is our CAN-based rocket avionics PCB stack for competition.

[Requirements](https://docs.google.com/spreadsheets/d/1K5HJlQX3mldfsBhKfwa7eAYXL7gG3qT6fcvyFGiXAcY/edit?usp=sharing)

[Final Design Report](https://docs.google.com/document/d/1iqOAzzNyu1SJB5U6u_5ISWOUwHfgYDO922pDpi75VUk/edit?usp=sharing)

# Hardware Design

The boards all include similar parts to aid in quick design and to increase modularity:
* MCP2562 transceiver chip to interface with CAN bus
* STM32 microcontrollers (F103 variant at this point but this could change in the future)
* Capacitors, resistors, and LED's of the same physical size

The general restock BOM can be found here: TO BE COMPLETED

The CAN-Based system consists of the following SRAD printed circuit boards:
1. [Flight Computer Board](https://github.com/USSTR-Avionics/KnowledgeBase/wiki/Mumbai-(CAN-Rocket-Avionics)#flight-computer-board)
2. [Recovery Board](https://github.com/USSTR-Avionics/KnowledgeBase/wiki/Mumbai-(CAN-Rocket-Avionics)#recovery-board)
3. [Data Logger Board](https://github.com/USSTR-Avionics/KnowledgeBase/wiki/Mumbai-(CAN-Rocket-Avionics)#data-logger-board)
4. [LoRa Radio Board](https://github.com/USSTR-Avionics/KnowledgeBase/wiki/Mumbai-(CAN-Rocket-Avionics)#lora-radio-board)
5. [Power Distribution Board](https://github.com/USSTR-Avionics/KnowledgeBase/wiki/Mumbai-(CAN-Rocket-Avionics)#power-distribution-board)
6. Battery Board
7. [GPS Board](https://github.com/USSTR-Avionics/KnowledgeBase/wiki/Mumbai-(CAN-Rocket-Avionics)#gps-board)
8. Sensor Card 1: Critical Sensors
9. Sensor Card 2: Non-Critical Sensors
10. Sensor Card 3: Temperature Array Board 

The Hybrid rocket will add the following boards to the CAN-Based system: TO BE COMPLETED
1. Vent Board
2. Injector Board
3. ????????

The system also features the following COTS boards for redundancy:
1. [EasyMini Flight Computer](https://www.apogeerockets.com/Electronics-Payloads/Dual-Deployment/EasyMini)
2. [BigRedBee GPS Transmitter](https://shop.bigredbee.com/collections/vhf-uhf-transmitters/products/70cm-100mw-gps-aprs-transmitter)
3. [North Star Systems Payload](https://portal.northstarsystems.ca/login)

## Flight Computer Board

The flight computer board is the brains of the system. It takes in data and makes flight critical decisions like when to deploy the parachute.

## Recovery Board

The recovery board will include a modular deployment system. This consists of being able to easily switch between a burn wire, pyrotechnic, or CO2 canister type of deployment system.

## Data Logger Board

Our data logger board will feature an micro-sd card for quickly gathering data when troubleshooting and be capable of storing 100x more data to FRAM than our mini rocket board allowing for a reliable storage method in flight.

## LoRa Radio Board

Our first revision of our radio board will consist of an RFM96W LoRa Chip. It will be able to take data from CAN-Bus, interpret what data to send over radio, and send that data over 10 km.

## Power Distribution Board
![Power Distribution Board](https://i.ibb.co/gPMfbV6/PDB.png)
* [BOM](https://www.digikey.ca/en/mylists/list/L5ATW990T0)
* [KiCad Files](https://github.com/USSTR-Avionics/Mumbai/tree/master/Power%20Distribution%20Board)

## GPS Board
![GPS Board](https://i.ibb.co/qR03y7S/GPS.png)
* [BOM](https://www.digikey.ca/en/mylists/list/NHKZ8OHQPW)
* [KiCad Files](https://github.com/USSTR-Avionics/Mumbai/tree/master/GPS%20Board)

## Critical Sensors (Sensor Card 1)

## Non-Critical Sensors (Sensor Card 2)

## Temperature Array Board (Sensor Card 2)

Preliminary design has been completed, basing off designs from Andoya Space (see below)
![Temperature Array](https://i.ibb.co/743LsK3/Temp-Array.png)

## Sensor Board

The sensor board contains 100+ payload sensors for the rocket.