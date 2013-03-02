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

Given the above signal requirements and no signal multiplexing, we need a connector that has at least 174 signals, and at least 102 grounds, or a ground plane that is integral to the connector's design.

### Samtec

* QTH-RA: QTH-090-01-[F|L]-D-RA-WT-[PGP|K] -- not available? Samtec says "preliminary".
* QSH-RA: QSH-090-01-[F|L]-D-RA-WT-[GP|K] -- not available? Samtec says "preliminary".
* QTS-RA: QTS-100-01-[F|L]-D-RA-WT[|-SP] -- $13.13@1000.
  * QTS-100-01-F-D-RA-WT is $13.69@1000 via Samtec.
  * QTS-100-01-L-D-RA-WT is $15.96@1000 via Samtec.
* QSS-RA: QSS-100-01-[F|L]-D-RA-WT -- $16.32@1000.
  * QSS-100-01-F-D-RA-WT is $17.01@1000 via Samtec.
  * QSS-100-01-L-D-RA-WT is $19.86@1000 via Samtec.
* QRM8-RA: QRM8-078-01[|-L]-RA-GP-[K|TR] -- 156 pins, requires multiplexing
  * QRM8-078-01-L-RA-GP is $18.18@1000 via Samtec.
* QRF8-RA: QRF8-078-01[|-L]-RA-GP-[K|TR] -- 156 pins, requires multiplexing
  * QRF8-078-01-L-RA-GP is $18.18@1000 via Samtec.
* QMS-RA: QMS-[078|104]-01[|-SL]-D-RA[|-MG]-[K|TR] -- 156 pin model requires multiplexing
  * QMS-078-01-SL-D-RA is $17.86@1000 via Samtec.
* QMS-EM: QMS-[078|104]-01[|-SL]-D-EM2[|-PC4][|-TR] -- 156 pin model requires multiplexing
  * QMS-078-01-SL-D-EM2 is $14.29@1000 via Samtec.
  * QMS-104-01-SL-D-EM2 is $17.69@1000 via Samtec.
* QFS-RA: QFS-[078|104]-01[|-SL]-D-RA-[K|TR] -- 156 pin model requires multiplexing
  * QFS-078-01-SL-D-RA is $18.09@1000 via Samtec.
* QFS-EM: QFS-[078|104]-01[|-SL]-D-EM2[|-TR] -- 156 pin model requires multiplexing
  * QFS-078-01-SL-D-EM2 is $14.70@1000 via Samtec.
  * QFS-104-01-SL-D-EM2 is $18.19@1000 via Samtec.
* ERM8-RA: ERM8-075-01[|-L]-D-RA-[K|L][|-TR] -- no ground plane, 150 pins, requires multiplexing
* ERF8-RA: ERF8-075-01[|-L]-D-RA-[L|EGP][|-TR] -- no ground plane, 150 pins, requires multiplexing
* ERM8-EM: ERM8-075-01[|-L]-D[|-EM2]-[L|EGPS][|-TR] -- no ground plane, 150 pins, requires multiplexing
* ERF8-EM: ERF8-075-01[|-L]-D[|-EM2][|-EGPS][|-TR] -- no ground plane, 150 pins, requires multiplexing

* BTH-090-01-[F|L]-D-RA-WT[|-K], no ground plane(?), may not have enough pins
* BSH-090-01-[F|L]-D-RA-WT[|-GP], no ground plane(?), may not have enough pins