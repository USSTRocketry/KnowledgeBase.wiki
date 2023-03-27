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
2. Recovery Board
3. Data Logger Board
4. LoRa Radio Board
5. Power Distribution Board
6. Battery Board
7. GPS Board
8. Temperature Array Board 
9. Sensor Board

The Hybrid rocket will add the following boards to the CAN-Based system: TO BE COMPLETED
1. 

The system also features the following COTS boards for redundancy:
1. [EasyMini Flight Computer](https://www.apogeerockets.com/Electronics-Payloads/Dual-Deployment/EasyMini)
2. [BigRedBee GPS Transmitter](https://shop.bigredbee.com/collections/vhf-uhf-transmitters/products/70cm-100mw-gps-aprs-transmitter)
3. North Star Systems Payload Board

## Flight Computer Board

## Recovery Board

## Data Logger Board

## LoRa Radio Board

Our first

## Power Distribution Board
![Power Distribution Board](https://i.ibb.co/gPMfbV6/PDB.png)
* BOM
* KiCad Files

## GPS Board
![GPS Board](https://i.ibb.co/qR03y7S/GPS.png)
* BOM
* KiCad Files

## Temperature Array Board

Preliminary design has been completed, basing off designs from Andoya Space (see below)
![Temperature Array](https://i.ibb.co/743LsK3/Temp-Array.png)

## Sensor Board

