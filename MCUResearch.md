For the micro-processor unit, we narrowed down the choices to two serious options.

### Microprocessor Options

| Microprocessor | Manufacturer | Power Consumption (at 5V) | Preformance (at 16 MHz)|Supported Communication Protocols | Price | Datasheet 
| ---------- | ---------- | ---------- | ---------- | ---------- | ---------- | ---------- | ---------- |
| ATmega328p |Atmel|9.5mA|16 MIPS|UART, PWM, SPI, I^2C|$3.43|[Link](http://www.atmel.com/images/Atmel-8271-8-bit-AVR-Microcontroller-ATmega48A-48PA-88A-88PA-168A-168PA-328-328P_datasheet_Complete.pdf)|
|PIC18F25K50|Microchip|7mA|4 MIPS|UART, PWM, SPI, I^2C|$2.96|[Link](http://ww1.microchip.com/downloads/en/DeviceDoc/30684A.pdf)|

##Features
We chose the ATmega over the PIC chip because of performance and ease of programming. Here are the features of the ATmega 328P:
  * Advanced RISC Architecture
    * 131 instructions
    * 20 MIPS at 20MHz
  * Memory
    * 32K bytes of In-System Self-Programmable Flash program memory
    * 1K Bytes EEPROM
    * 2K Bytes Internal SRAM
  * Timers
    * Two 8 bit Timer/Counters
    * One 16 bit Timer/Counter
  * Supported Communication Protocols
    * Six PWM Channels
    * Programmable Serial USART
    * Master/Slave SPI Serial Interface
    * Byte-Oriented 2 wire Serial Interface (I^2C)
  * Operating Voltage Range 1.8 - 5.5V
  * Clock Frequency: 0.1 - 20MHz