Hardware details of the Daisho main board design. Definitely a work in progress. Please add questions and ideas as they occur.

# FPGA

Altera EP4C30F29C. 780-pin BGA

## Bank Configurations

### Bank 1

VCCIO = 3.3V. Configuration and miscellaneous control signals.

### Bank 2

VCCIO = 1.8V. Configuration signals, mostly to front-end board. In future revisions, transceivers in this bank may deliver differential pairs to the front-end connector.

### Banks 3, 4, 5

VCCIO = 1.8V. Interface to DDR2 SO-DIMM socket, using DQ/DQS/DM dedicated pins for data/strobe signals, and miscellaneous pins for address/configuration/status.

Bank 5 will share signals with the onboard USB 3.0 interface, primarily slow signals like ULPI and configuration/status.

### Bank 6

VCCIO = 1.8V. High-speed (PIPE RX and TX) interfaces to onboard USB 3.0 PHY. Assorted USB 3.0 configuration/status signals.

### Bank 7

VCCIO = 1.8V default, or front-end controlled. High-speed signals, kept in differential pairs where possible, kept to a bank on the front-end connector.

### Bank 8

VCCIO = 1.8V default, or front-end controlled. High-speed signals, kept in differential pairs where possible, kept to a bank on the front-end connector.

# Mechanical

## Front-End Stacking

Front-end boards will be the same dimensions as the main board. Stand-offs will prevent front-end/main board contact, and provide guides for the 

It's assumed the stack will be used with the front-end facing up, for easy observation of the target connectors and front-end status indicators.

Effort will be made to put most or all of the connectors and indicators along one edge of the stack.