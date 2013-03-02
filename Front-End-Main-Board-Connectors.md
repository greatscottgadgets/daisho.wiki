# Goals

## Worst-Case Parallel Interface Scenario

Support 2 x USB 3.0 interfaces. This involves carrying:

* 78 (2 x 39) 250 MHz signal-ended signals
* 24 (2 x 12) 60 MHz single-ended signals
* 44 (2 x 22) configuration signals -- maybe less depending on what signals can be hard-wired, maybe less if we can multiplex some number of these signals serially.

Total interface signals: 146.

## Worst-Case High-Speed Serial Interface Scenario

HDMI? Thunderbolt?

## Signals Common to All Scenarios

Front-end configuration signals:

* 2 (1 x 2) EEPROM I2C
* 8 (2 x 4) Assorted serial interface (I2C or SPI)
* 8 (4 x 2) Clock reference (four differential clocks -- two in, two out?)

Support for supply and reference voltages:

* 4 VUSB voltage
* 4 Regulated front-end voltage
* 2 I/O voltage references
