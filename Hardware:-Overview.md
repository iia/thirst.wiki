The hardware of the project comprises of three major parts:

 * Seeed Studio Wio Node.
 * Soil moisture sensor.
 * Power supply.

## Seeed Studio Wio Node
[Seeed Studio Wio Node](https://www.seeedstudio.com/Wio-Node-p-2637.html) is used as the brains of the hardware. It is based on Espressif [ESP8266 WROOM 2 module](https://www.espressif.com/en/products/hardware/esp-wroom-02/overview) with two [Grove connectors](http://wiki.seeedstudio.com/Grove_System/). The ESP8266 WROOM 2 module integrates a [ESP8266EX SoC](https://www.espressif.com/en/products/hardware/esp8266ex/overview) which is based on Tensilica L106 32-bit RISC processor.

## Soil Moisture Sensor
Any analog soil moisture sensors can be used for this project considering the following factors:

* The sensor must be adapted to be connected to the WROOM 2 module with the Grove connector.
* The sensor must be able to be powered by the **VCC** pin of the Grove connector.
* The analog voltage reference of the sensor must be able to be provided by the **VCC** pin of the Grove connector.

Initially the [Grove Moisture Sensor](https://www.seeedstudio.com/Grove---Moisture-Sensor-p-955.html) was used for the project as it was readily compatible with the Grove connector. One major problem with this sensor is that the sensor is of resistive type with copper coating on the legs which is subject to corrosion. A better alternative is a capacitive type of sensor. The project was also tested with this [DFRobot Capacitive Soil Moisture Sensor](https://wiki.dfrobot.com/Capacitive_Soil_Moisture_Sensor_SKU_SEN0193). Which requires connector adaptation to be able to connect the sensor to the Grove connector of the Wio Node.

## Power Supply

The hardware can be powered by both the JST connector and the Micro USB connector of the Wio Node. The Wio Node incorporates LiPo charging circuitry. If a LiPo battery is connected to the JST connector then connecting power to the Micro USB port will start charging the battery from the power provided by the Micro USB port. The system is tested with a single cell 18650 LiPo battery.