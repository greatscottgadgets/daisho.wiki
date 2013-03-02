# Goals

* Co-planar arrangement of front-end and main boards -- no stacking, as it has several potential problems: ventilation, access to SO-DIMM socket, enclosure dimension variations and options (e.g. SoB).
* Connector-integrated ground plane or nearly 2:1 pin:signal count to support good signal integrity for high-speed buses.
* Compact width (ideally less than 4" / 100mm), to keep main board size down, and reduce the spread of signal buses across the board, which would require more effort for length matching.
* Low cost.
* Durable -- many insertions, and low risk of damage during insertion.

## Front-End Scenarios

### 2 x USB 3.0

* 78 (2 x 39) 250 MHz signal-ended signals
* 24 (2 x 12) 60 MHz single-ended signals
* 44 (2 x 22) configuration signals -- maybe less depending on what signals can be hard-wired, maybe less if we can multiplex some number of these signals serially.

Total interface signals: 146.

## Signals Common to All Scenarios

Front-end configuration signals:

* 2 (1 x 2) EEPROM I2C
* 8 (2 x 4) Assorted serial interface (I2C or SPI)
* 8 (4 x 2) Clock reference (four differential clocks -- two in, two out?)

Support for supply and reference voltages:

* 4 VUSB voltage (enough to carry 1A current).
* 4 Regulated front-end voltage (enough to carry 1A current).
* 2 I/O voltage references (variable, connected to FPGA banks).

Total common signals: 28.

# Possible Options

Given the above signal requirements, we need a connector that has at least 174 signals, and at least 102 grounds, or a ground plane that is integral to the connector's design.

### Samtec

* QTH-RA
* QTS/QSS
* QFS/QMS
* QRF8/QRM8
* ERF8-EM/ERM8-RA/ERM8-EM/ERF8-RA
* SEAM/SEAF
* SEAF-RA
* HSEC8-RA/HSEC8-EM