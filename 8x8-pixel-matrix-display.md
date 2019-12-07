
The upper board of NIBO Burger is equipped with a slot for ARDUINO shields and [nicai-systems](http://www.nicai-systems.com/) provides an 8x8 pixel LED matrix display for that slot. This page describes how the display works and how it can be accessed.

![nicai-maroon-shield-001 xxl3](https://user-images.githubusercontent.com/7021907/70255124-8c973e00-1786-11ea-8288-07de6fbf1ac0.jpg)

## ARDUINO shields

Arduino shields are boards that can be plugged on top of the Arduino PCB or in our case on the upper board of NIBO Burger for extending its capabilities. Every Arduino shield must have the same form-factor as the standard Arduino. NIBO Burger provides following signals:

* D0+D1 ([UART](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter))
* D2-D4
* D10-D13 ([SPI](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface))
* A0
* GND, VCC, RESET
* SDA + SCL ([I²C](https://en.wikipedia.org/wiki/I%C2%B2C))

The following picture represents on the left side an electrical schematic extract of [NIBO Burger](https://github.com/pamasol/Lehrlingsprojekt-Nibo-Burger/files/3652510/nibo_burger_schematic_1_09.pdf) and on the right side the same interface from the [8x8 pixel matrix display](https://github.com/pamasol/Lehrlingsprojekt-Nibo-Burger/files/3652520/maroon_shield_1_03_schematic.pdf). One can see that the pins of the burger and the display fit together. Although the burger has more pins assigned, the common pins match each other.

![arduino_shields_interface](https://user-images.githubusercontent.com/7021907/70073268-d3572d80-15f8-11ea-90ce-cd77397350ca.png)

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
| SDA        | SDA             | -                | I²C bus serial data<br>*Not populated on display (only Burger is I²C bus cabable)*                        |
| SCL        | SCL             | -                | I²C bus serial clock<br>*Not populated on display (only Burger is I²C bus cabable)*                       |
| **3**      | **red**         | **blue**         |                                                                                                           |
| SCL/A5     | SCL.2           | -                |                                                                                                           |
| SCL/A4     | SDA.2           | -                |                                                                                                           |
| A0         | KEY.2           | -                |                                                                                                           |
| VIN        | VCC2            | -                |                                                                                                           |
| GND        | GND.2           | GND              | Ground connection                                                                                         |
| GND        | GND.2           | GND              | Ground connection                                                                                         |
| 5V         | VCC2            | VCC              | 5VDC connection                                                                                           |
| 3.3V       | V3.3            | -                |                                                                                                           |
| RESET      | RESET.2         | RESET            | Reset connection that does a soft reset on the shield.                                                    |
| IOREF      | VCC.2           | -                | This pin on the Arduino board provides the voltage reference with which the microcontroller operates. A properly configured shield can read the IOREF pin voltage and select the appropriate power source or enable voltage translators on the outputs for working with the 5V or 3.3V.|


## Communication between burger and display

ToDo: Explain UART communication

![UART](https://user-images.githubusercontent.com/7021907/70255476-26f78180-1787-11ea-93b3-485143d5c99c.png)

https://www.edn.com/electronics-blogs/embedded-basics/4440395/USART-vs-UART--Know-the-difference

## LED matrix procedure

ToDo: Explain LED matrix multipexing

![LEDMatrix](https://user-images.githubusercontent.com/7021907/70255475-26f78180-1787-11ea-9a09-ff16d1fd6f7f.png)

https://appelsiini.net/2011/how-does-led-matrix-work/