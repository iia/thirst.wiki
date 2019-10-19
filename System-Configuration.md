To switch the Wio Node into configuration mode (refer to [this table](https://github.com/iia/thirst/wiki/Hardware:-LEDs-and-Buttons#button-functions)).

In configuration mode the Wio Node starts a WiFi access point. Initially the name of the access point would be of the form, *Thirst-XXX* where each *X* is a 1-byte hexadecimal number and the password of the access point will be *1234567890*.

:warning: **_NOTE: In configuration mode, only one client at a time can connect to the access point to configure the device._**

After connecting to this access point the configuration interface will be available on the IP address: *192.168.42.1* which can be used with a web browser. Refer to graphic *System Configuration Web Interface*.

<p align="center">
    <img
        width="85%"
        align="center"
        alt="System Configuration Web Interface"
        src="https://github.com/iia/thirst/blob/master/.github/res/img/configuration_interface.png" />
    <p align="center">
        <b>System Configuration Web Interface.</b>
    </p>
</p>