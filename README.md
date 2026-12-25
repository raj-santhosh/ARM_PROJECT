# RFID-Based Attendance Management System using ARM7 and Linux

## Project Overview

This project implements an RFID-based attendance management system using an ARM7 microcontroller and a Linux-based application.



When an RFID card is scanned, the RFID reader sends the card ID to the LPC2129 microcontroller through UART0. The microcontroller receives the data using an interrupt-driven UART mechanism and checks the card ID against a predefined list of authorized IDs.



If the card is authorized, the microcontroller communicates with the RTC through the I2C protocol to retrieve the current time and date. The RFID ID and RTC information are then transmitted to a Linux application through UART.



The Linux application verifies the employee details using a database file and automatically records attendance as IN or OUT in an attendance log.

## Hardware Components

- ARM7 LPC2129 Microcontroller
- RFID Reader Module
- RFID Cards/Tags
- RTC Module (DS1307)
- LED Indicator
- USB-to-Serial Converter
- I2C communication

## Software and Tools

- Embedded C
- C Programming
- Linux
- UART Protocol
- I2C Protocol
- Keil µVision
- GCC Compiler
- Serial Terminal

## Communication Protocols

### 1. UART Communication

- UART0 is used for communication between the RFID reader and LPC2129.
- UART0 interrupt is used to receive RFID data character by character.
- The microcontroller transmits the RFID ID and RTC information to the Linux application.
- Baud rate: 9600 bps.

### 2. I2C Communication

- I2C is used for communication between the LPC2129 and DS1307 RTC.
- The microcontroller reads seconds, minutes, hours, date, month, and year from the RTC.
- RTC data is retrieved only when an authorized RFID card is detected.

## Working Principle

1. The RFID reader scans an RFID card.
2. The RFID card ID is transmitted to the LPC2129 through UART0.
3. UART0 interrupt receives the RFID ID character by character.
4. The microcontroller compares the received ID with predefined authorized RFID IDs.
5. If the card is unauthorized:
   - An unauthorized message is transmitted.
   - The LED blinks three times.
6. If the card is authorized:
   - An authorized message is transmitted.
   - The current time and date are read from the DS1307 RTC using I2C.
   - RFID ID, time, and date are transmitted to the Linux application.
7. The Linux application searches for the employee ID in `data.txt`.
8. Attendance is automatically recorded as IN or OUT in `attendance.log`.

## System Architecture
```yaml
       RFID Card
           |
           v
       RFID Reader
           |
          UART
           |
           v
    ARM7 LPC2129 MCU
           |
     UART0 Interrupt
           |
     RFID ID Validation
           |
       +---+---+
       |       |
  Authorized  Unauthorized
       |       |
       v       v
   I2C RTC   LED Blinks
       |
   Read Time & Date
       |
      UART
       |
       v
   Linux Application
       |
   Employee Database
       |
   Attendance Management
       |
       v
    attendance.log
```

## Linux Application

The Linux application receives serial data from the microcontroller using the `/dev/ttyUSB0` interface.



It performs the following operations:

- Reads RFID ID, time, and date from serial communication.
- Searches employee information in `data.txt`.
- Identifies the employee using the RFID ID.
- Checks the previous attendance status.
- Automatically toggles attendance between IN and OUT.
- Stores attendance details in `attendance.log`.

## File Structure
```sql
RFID-ATTENDANCE-SYSTEM/
|
|-- Embedded/
|   |-- RFID_main.c
|   |-- uart0_driver.c
|   |-- uart0_intr.c
|   |-- i2c_driver.c
|
|-- Linux/
|   |-- main.c
|   |-- data.txt
|   |-- attendance.log
|
|-- README.md
```

*Adjust the filenames and folders to match your actual repository.*

## Key Features

- Interrupt-driven UART communication.
- Character-by-character RFID data reception.
- RFID-based employee authorization.
- I2C-based RTC integration.
- Real-time attendance tracking.
- Automatic IN/OUT attendance management.
- Linux-based serial communication.
- LED indication for unauthorized cards.

## Concepts Learned

- ARM7 LPC2129 microcontroller programming.
- UART interrupt handling and VIC configuration.
- I2C master communication.
- RTC interfacing and BCD data handling.
- Embedded C programming.
- Linux serial communication using `termios`.
- File handling in C.
- Hardware and software integration.

## Future Improvements

- Store employee RFID IDs in EEPROM.
- Add a user-friendly attendance dashboard.
- Implement employee registration and deletion.
- Add attendance reports with date-wise filtering.
- Improve data validation and error handling.

## Conclusion

This project demonstrates the integration of embedded systems and Linux applications to develop an automated RFID-based attendance management system. It provides practical experience in UART interrupts, I2C communication, RTC interfacing, embedded C programming, and Linux serial communication.

this will perfect to put my readme file ?or anything imp
