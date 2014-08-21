This document was originally written by Jacob Gorban. You can find it [here](http://opencores.com/project,uart16550).I try to make some changes to it.
</p>

### Table of Contents
 
 - Introduction
 - IO ports
 - Registers
 - Operation
 - Architecture

***
## Introduction
The UART (Universal Asynchronous Receiver/Transmitter) core provides serial communication capabilities, which allow communication with modem or other external devices, like another computer using a serial cable and RS232 protocol. This core is designed to be maximally compatible with the industry standard National Semiconductors’ 16550A device.

Features:

- WISHBONE interface in 32-bit or 8-bit data bus modes (selectable)
-	FIFO only operation
-	Register level and functionality compatibility with NS16550A (but not 16450).
-	Debug Interface in 32-bit data bus mode.

Clock freq = 1.8432MHz

| Speed (bps) | Divisor|  DLL | DLM  |
| :--:    | :--:| :--:| :--:|
|50       |2304 | 0x00|  0x09|
|300      | 384 | 0x80|  0x01|
|1200     | 96  | 0x60|  0x00|
|2400     | 48  | 0x30|  0x00|
|4800     | 24  | 0x18|  0x00|
|9600     | 12  | 0x0C|  0x00|
|19200    | 6   | 0x06|  0x00|
|38400    | 3   | 0x03|  0x00|
|57600    | 2   | 0x02|  0x00|
|115200   | 1   | 0x01|  0x00|

![architexture](https://raw.githubusercontent.com/wiki/jackyang74/MIPS-Verilog/image/peripheral/uart/architecture.png)