The firmware has the following dependencies:

 * [ESP8266 Non-OS SDK v2.1.0](https://github.com/espressif/ESP8266_NONOS_SDK/).
 * [libesphttpd](https://github.com/Spritetm/libesphttpd) (commit: b7bb4a625bf4a2c7e7eb699caa244ca7989fd079).
 * [heatshrink v0.4.1](https://github.com/atomicobject/heatshrink).
 * [SendGrid API v3](https://sendgrid.com/docs/API_Reference/Web_API_v3/index.html).

### SendGrid API v3

The firmware uses [SendGrid](https://sendgrid.com/) API for sending the notification E-mails. Hence if you are
compiling the firmware you have to provide the SendGrid API v3 key.

:information_source: **_NOTE: The released firmware binaries are already compiled with the key._**

### Building and Flashing

:information_source: **_NOTE: Currently building and flashing is only supported for Linux based systems._**

Firmware building and flashing are managed by a Docker image. The image is pulled and used automatically by
the build and flash scripts. These scripts require a working Docker installation.

Check [Docker documentation](https://docs.docker.com/) for how to install and setup Docker.

There are four scripts for managing building and flashing:

 * thirst-build.sh
 * thirst-build-flash.sh
 * thirst-flash.sh
 * thirst-erase.sh

:information_source: **_NOTE: Make sure that the Wio Node is in flashing mode before executing any script that communicates over the serial port. Refer to [this table](#button-functions) for switching the Wio Node to flashing mode._**

### thirst-build.sh

This script is used to simply build the firmware. After this script has finished executing successfully the
firmware binaries will be generated in the *firmware/bin* directory. The script takes the SendGrid API v3 key as
the only argument.

```console
foo@bar:~/thirst$ ./thirst-build.sh "<GATEWAY_KEY>"
```

### thirst-build-flash.sh

This script is pretty much the same as the *thirst-build.sh* script except that this script will also take care
of flashing the built firmware. This script takes two arguments:
 * SendGrid API v3 key.
 * The serial interface to be used to flash the Wio Node.

```console
foo@bar:~/thirst$ ./thirst-build-flash.sh "<GATEWAY_KEY>" /dev/ttyUSB0
```

Considering */dev/ttyUSB0* is the serial interface to be used for flashing the Wio Node.

### thirst-flash.sh

This one can be used to simply flash the firmware. Particularly useful for flashing released firmware binaries
where no compilation or building is involved. This script must be invoked with two arguments which will specify
the serial interface to be used for flashing and the firmware .zbin file containing the firmware binaries.

:information_source: **_NOTE: The firmware .zbin file must be placed in the *firmware/* directory for this script to work._**

```console
foo@bar:~/thirst$ ./thirst-flash.sh /dev/ttyUSB0 ./thirst_v1.zbin
```

Considering */dev/ttyUSB0* is the serial interface to be used for flashing the Wio Node and the firmware file *thirst_v1.zbin* is present in *firmware/thirst_v1.zbin*.

### thirst-erase.sh

This script can be used to erase the entire flash memory of the Wio Node. Can be useful to use before flashing the device.

```console
foo@bar:~/thirst$ ./thirst-erase.sh /dev/ttyUSB0
```

Considering */dev/ttyUSB0* is the serial interface to be used for erasing the Wio Node flash.

### Hardware Connection for Flashing

To flash the Wio Node the serial USART device must be connected as shown below.

:information_source: **_NOTE: The RX, TX and GND of the USART interface must be connected to GPIO1/TxD, GPIO3/RxD and GND pins of PORT0 respectively as marked in the image._**

<p align="center">
    <img
        width="254"
        height="248"
        src="https://github.com/iia/thirst/blob/master/.github/res/img/hardware_wio_node_pinout.png" />
</p>