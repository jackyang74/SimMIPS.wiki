This document was originally written by Jacob Gorban. You can find it [here](http://opencores.com/project,uart16550).I try to make some changes to it.
</p>

### Table of Contents
 
 - Introduction
 - IO ports
 - Registers
 - Operation
 - Architecture

***
## 1. Introduction
The UART (Universal Asynchronous Receiver/Transmitter) core provides serial communication capabilities, which allow communication with modem or other external devices, like another computer using a serial cable and RS232 protocol. This core is designed to be maximally compatible with the industry standard National Semiconductors’ 16550A device.

Features:

- WISHBONE interface in 32-bit or 8-bit data bus modes (selectable)
-	FIFO only operation
-	Register level and functionality compatibility with NS16550A (but not 16450).
-	Debug Interface in 32-bit data bus mode.

## 2. IO Ports

### 2.1 WISHBONE interface signals

|Port   | Width |   Direction| Description |
|:--       |:--:   |:--:   |:--   |
|CLK        |1      |Input  |Block’s clock input|
|WB_RST_I   |1      |Input  |Asynchronous Reset|
|WB_ADDR_I  |5 or 3 |Input  |Used for register selection|
|WB_SEL_I   |4|     |Input  |Select signal|
|WB_DAT_I   |32 or 8|Input  |Data input|
|WB_DAT_O   |32 or 8|Output |Data output|
|WB_WE_I    |1      |Input  |Write or read cycle selection|
|WB_STB_I   |1      |Input  |Specifies transfer cycle|
|WB_CYC_I   |1      |Input  |A bus cycle is in progress|
|WB_ACK_O   |1      |Output |Acknowledge of a transfer|

### 2.2 Other internal signals

|Port   |Width  |Direction  |Description|
|:--   |:--:   |:--:   |:--|
|INT_O  |1      |Output |Interrupt output|
|BAUD_O |1      |Output |Optional baud rate output signal.The signal here is the 16 x actual baud rate.It is enabled if UART_HAS_BAUDRATE_OUTPUT is defined|

### 2.3 External (off-chip) connections

|Port   |Width  |Direction  |Description|
|:--|:--:|:--:|:--|
|STX_PAD_O  |1  |Output |The serial output signal|
|SRX_PAD_I  |1  |Input  |The serial input signal|
|RTS_PAD_O  |1  |Output |Request To Send|
|DTR_PAD_O  |1  |Output |Data Terminal Ready|
|CTS_PAD_I  |1  |Input  |Clear To Send|
|DSR_PAD_I  |1  |Input  |Data Set Ready|
|RI_PAD_I   |1  |Input  |Ring Indicator|
|DCD_PAD_I  |1  |Input  |Data Carrier Detect|

# 3. CLocks

There will be a clock divisor in uart. The input clock frequency is divided by 16 to generate the time base for communucation.

![对方](<img src="http://www.forkosh.com/mathtex.cgi? \Large x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}">)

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