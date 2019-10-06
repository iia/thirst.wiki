The firmware has two major parts:

* Code that executes on the Wio Node.
* A web interface for configuring the system.

Code that executes on the Wio Node is written in C and the configuration web interface in HTML+CSS+JavaScript. After compilation the firmware binary also contains the web interface embedded into it.

## State Diagram

The overall operation of the system can be represented with the following state diagram.

<div align="center">
    <img
        width="80%"
        src="https://github.com/iia/thirst/blob/master/.github/res/img/firmware_state_diagram.png" />
    <p>
        <b>Thirst Firmware State Diagram.</b>
    </p>
</div>