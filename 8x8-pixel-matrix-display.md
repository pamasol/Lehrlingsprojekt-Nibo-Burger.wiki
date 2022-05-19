
The upper board of NIBO Burger is equipped with a slot for ARDUINO shields and [nicai-systems](http://www.nicai-systems.com/) provides an 8x8 pixel LED matrix display for that slot. This page describes how the display works and how it can be accessed.

![nicai-maroon-shield-001 xxl3](https://user-images.githubusercontent.com/7021907/70255124-8c973e00-1786-11ea-8288-07de6fbf1ac0.jpg)
*Image [source](https://www.brack.ch/nicai-systems-bausatz-shield-led-matrix-379832)*

## ARDUINO shields

Arduino shields are boards that can be plugged on top of the Arduino PCB or in our case on the upper board of NIBO Burger for extending its capabilities. Every Arduino shield must have the same form-factor as the standard Arduino. NIBO Burger provides following signals:

* D0+D1 ([UART](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter))
* D2-D4
* D10-D13 ([SPI](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface))
* A0
* GND, VCC, RESET
* SDA + SCL ([I²C](https://en.wikipedia.org/wiki/I%C2%B2C))

The following picture represents on the left side an electrical schematic extract of [NIBO Burger](https://github.com/pamasol/Lehrlingsprojekt-Nibo-Burger/files/3652510/nibo_burger_schematic_1_09.pdf) and on the right side the same interface from the [8x8 pixel matrix display](https://github.com/pamasol/Lehrlingsprojekt-Nibo-Burger/files/3652520/maroon_shield_1_03_schematic.pdf). One can see the pins of the burger and the display fit together. Although the burger has more pins assigned, the common pins match each other.

![arduino_shields_interface](./src/images/maroon_shield/arduino_shields_interface.png)

The following table shows the pins of the NIBO Burger and the matrix display in detail with a short description.

| PIN        | Burger          | Display          | Description                                                                                               |
| ---------- | --------------- | ---------------- | --------------------------------------------------------------------------------------------------------- |
| **1**      | **red**         | **blue**         |                                                                                                           |
| D0/RXD     | RXD.2           | TTXD             | UART communication<br>*RX on Burger is TX on display*                                                     |
| D1/TXD     | TXD.2           | TRXD             | UART communication<br>*TX on Burger is RX on display*                                                     |
| D2/INT     | LED2.2          | -                |                                                                                                           |
| D3/PWM     | LED3.2          | -                |                                                                                                           |
| D4         | LED1.2          | -                |                                                                                                           |
| **2**      | **red**         | **blue**         |                                                                                                           |
| D10/SS     | LED4.2          | PROG             | SPI communication<br>*SS: Slave Select (often active low, output from master)*                            |
| D11/MOSI   | MOSI.2          | MOSI             | SPI communication<br>*MOSI: Master Output Slave Input, or Master Out Slave In (data output from master)*  |
| D12/MISO   | MISO.2          | MISO             | SPI communication<br>*MISO: Master Input Slave Output, or Master In Slave Out (data output from slave)*   |
| D13/SCK    | SCK.2           | SCK              | SPI communication<br>*SCLK: Serial Clock (output from master)*                                            |
| GND        | GND.2           | GND              | Ground connection                                                                                         |
| SDA        | SDA             | -                | I²C bus serial data<br>*Not populated on display (only Burger is I²C bus capable)*                        |
| SCL        | SCL             | -                | I²C bus serial clock<br>*Not populated on display (only Burger is I²C bus capable)*                       |
| **3**      | **red**         | **blue**         |                                                                                                           |
| SCL/A5     | SCL.2           | -                |                                                                                                           |
| SCL/A4     | SDA.2           | -                |                                                                                                           |
| A0         | KEY.2           | -                |                                                                                                           |
| VIN        | VCC2            | -                |                                                                                                           |
| GND        | GND.2           | GND              | Ground connection                                                                                         |
| GND        | GND.2           | GND              | Ground connection                                                                                         |
| 5V         | VCC2            | VCC              | 5VDC source                                                                                               |
| 3.3V       | V3.3            | -                | 3.3VDC source                                                                                             |
| RESET      | RESET.2         | RESET            | Reset connection that does a soft reset on the shield.                                                    |
| IOREF      | VCC.2           | -                | This pin provides the voltage reference with which the microcontroller operates. A properly configured shield can read the IOREF pin voltage and select the appropriate power source or enable voltage translators on the outputs for working with the 5V or 3.3V.|


## Communication between burger and display

Today a printer is connected to a PC mostly via USB cable, but can you remember when thick cables with clunky connectors were used? Those printers probably were using UART to communicate with the PC.

UART stands for Universal Asynchronous Receiver/Transmitter. It’s not a communication protocol like SPI and I2C, but a physical circuit in a microcontroller, or a stand-alone IC. A UART’s main purpose is to transmit (TX) and receive (RX) serial data.

One of the best things about UART is that it only uses two wires to transmit data between devices.

UARTs transmit data asynchronously, which means there is no clock signal between the two devices that communicate. Therefore, both devices must work with the same Baud rate (frequency) and data package size.

Each packet contains 1 start bit, 5 to 9 data bits (depending on the UART), an optional parity bit, and 1 or 2 stop bits. The following example shows a data word with 7 data bits:

![UART](https://user-images.githubusercontent.com/7021907/70255476-26f78180-1787-11ea-93b3-485143d5c99c.png)  
*Image [source](https://www.edn.com/electronics-blogs/embedded-basics/4440395/USART-vs-UART--Know-the-difference)*

A German video, which is helpful regarding the following content, can be found [here](https://youtu.be/t-K1jHKactw).

**Start bit**  
The UART data transmission line is normally held at a high voltage level when it’s not transmitting data. To start the transfer of data, the transmitting UART pulls the transmission line from high to low for one clock cycle. When the receiving UART detects the high to low voltage transition, it begins reading the bits in the data frame at the frequency of the baud rate.

**Data frame (bits 0 up to 7)**  
The data frame contains the actual data being transferred. It can be 5 bits up to 8 bits long if a parity bit is used. If no parity bit is used, the data frame can be 9 bits long. In most cases, the data is sent with the least significant bit first.

**Parity**  
Parity describes the evenness or oddness of a number. The parity bit is a way for the receiving UART to tell if any data has changed during transmission. Bits can be changed by electromagnetic radiation, mismatched baud rates, or long-distance data transfers. After the receiving UART reads the data frame, it counts the number of bits with a value of 1 and checks if the total is an even or odd number. If the parity bit is a 0 (even parity), the 1 bits in the data frame should total to an even number. If the parity bit is a 1 (odd parity), the 1 bits in the data frame should total to an odd number. When the parity bit matches the data, the UART knows that the transmission was free of errors. But if the parity bit is a 0, and the total is odd; or the parity bit is a 1, and the total is even, the UART knows that bits in the data frame have changed.

**Stop bits**  
To signal the end of the data packet, the sending UART drives the data transmission line from a low voltage to a high voltage for at least two bit durations.

## LED matrix procedure

NIBO Burger LED Matrix comes with 8 x 8 LEDs. If one wants to control each LED individually, 8 x 8 = 64 outputs on the controller are needed. However, in the current case only 2 x 8 = 16 outputs are used for controlling 64 LEDs as the schematic below proves. This approach is called **matrix multiplexing**.

![arduino_shields_led_matrix](./src/images/maroon_shield/arduino_shields_led_matrix.png)

For simplicity purpose we will take a 4 x 4 LED matrix for explaining matrix multiplexing. Please see image below. Rows are marked from A to D, columns are from 1 to 4. Now we can address each LED by row and column. Top left led would be (A,1). Bottom down led would be (D,4).

![LEDMatrix](./src/images/maroon_shield/arduino_shields_interface_4x4-1.png)  
*Image [source](https://docs.broadcom.com/doc/AV02-3697EN)*

By multiplexing, **only one row of the LED matrix is activated at any one time**. During the period in which a given row is energized, the desired LEDs are lit by energizing the appropriate columns. Sometimes this process is known as scanning.

![LEDMatrix](./src/images/maroon_shield/arduino_shields_interface_4x4-1_switching.png)

When switching from row to row fast (for example 60 Hz or more) the human eye cannot register the row change. For the observer it looks as if the desired LEDs are permanently on.
