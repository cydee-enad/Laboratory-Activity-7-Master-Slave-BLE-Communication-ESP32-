# Team Butadon: BLE Master and Dual Slave Communication

## Group Name

**Team Butadon**

## Project Overview

This project demonstrates Bluetooth Low Energy (BLE) communication between three ESP32 boards. One ESP32 acts as the Master, while the other two act as Slave 1 and Slave 2.

The Master automatically scans for nearby BLE devices, establishes connections with both slaves, and routes button commands to the appropriate device. Each slave receives commands from the Master and controls its assigned LED output.

The project also demonstrates non-blocking button debouncing and multi-device synchronization.

## Objectives

- Establish BLE communication between three ESP32 boards.
- Configure one ESP32 as the Master and two ESP32 boards as Slaves.
- Implement automatic BLE device scanning and connection management.
- Control LED outputs using button commands from the Master.
- Test communication and synchronization between multiple BLE devices.

## System Architecture

The system consists of three ESP32 boards:

| Device | Role | Function |
|---|---|---|
| ESP32 1 | Master | Scans for BLE devices, connects to both slaves, and routes button commands. |
| ESP32 2 | Slave 1 | Receives BLE commands and controls its assigned LED output. |
| ESP32 3 | Slave 2 | Receives BLE commands and controls its assigned LED output. |

### Communication Flow

1. The Master scans for the two BLE slave devices.
2. The Master establishes connections with Slave 1 and Slave 2.
3. When a button is pressed, the Master sends a command to the appropriate slave.
4. The slave receives the command and updates its LED output.
5. Both slave devices operate independently while maintaining communication with the Master.

## Group Members and Roles

| Member Name | Assigned Role | Responsibilities and Contributions |
|---|---|---|
| Abigil Queen Casas | Master (ESP32 Leader) | Configured the BLE Master client sketch, implemented non-blocking button debouncing, handled automatic device scanning, and managed dual BLE slave connection routing. |
| Aiza Kate Buale | Slave 1 (ESP32 Node) | Wired the LED output circuit for Slave 1, flashed the `SLAVE1` BLE Server code with custom UUID matching, and verified command reception on Serial Monitor. |
| Cydee Enad | Slave 2 (ESP32 Node) | Configured and wired the `SLAVE2` board hardware interface, assisted with MAC address extraction, and performed multi-device synchronization testing. |

## Hardware and Software Requirements

### Hardware

- 3 ESP32 development boards
- LEDs
- Current-limiting resistors
- Push buttons
- Breadboards
- Jumper wires
- USB cables

### Software

- Arduino IDE
- ESP32 board support package
- ESP32 BLE library
- Serial Monitor

## Main Features

### BLE Master

The Master ESP32 scans for the slave devices and establishes BLE connections. It uses non-blocking button debouncing to detect button presses without interrupting other operations.

### BLE Slave 1

Slave 1 operates as a BLE server with a custom UUID configuration. It receives commands from the Master and controls its assigned LED output.

### BLE Slave 2

Slave 2 operates as a separate BLE server and handles commands from the Master. It supports multi-device communication and synchronization testing.

## Testing and Results

The system was tested to verify that the Master could discover and connect to both slave devices. Button commands were sent to the corresponding slaves, and the LED outputs were checked for correct responses.

The following tests were performed:

| Test | Expected Behavior | Observed Behavior |
|---|---|---|
| Master scans for BLE devices | Both slaves are discovered | |
| Master connects to Slave 1 | Slave 1 connection is established | |
| Master connects to Slave 2 | Slave 2 connection is established | |
| Button command sent to Slave 1 | Slave 1 LED responds correctly | |
| Button command sent to Slave 2 | Slave 2 LED responds correctly | |
| Both slaves operate simultaneously | Commands are routed to the correct devices | |

## Conclusion

The project demonstrates how three ESP32 boards can communicate using Bluetooth Low Energy. The Master manages connections and sends commands to two independent slave devices, while each slave controls its own LED output.

Through this activity, Team Butadon gained practical experience in BLE communication, device scanning, button debouncing, GPIO control, and multi-device synchronization.
