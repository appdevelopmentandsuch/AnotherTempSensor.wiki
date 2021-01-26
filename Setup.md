## Arduino Setup

### Board Setup

![nodemcu setup](https://user-images.githubusercontent.com/22528729/105787830-dcb20080-5f44-11eb-8b9e-43bbe4154e51.gif)

1. Add the following URL to the Additional Board Managers URL in order to install the NodeMCU board
```
http://arduino.esp8266.com/stable/package_esp8266com_index.json
```
2. Go to `Tools => Board => Boards Manager`, search for `NodeMCU`, and install the `esp8266` library, at this point in time, the version we are using is `2.7.4`
3. Select the `NodeMCU 1.0 (ESP-12E Module)` board

### Library Setup

### Configure secrets.h

* `SECRET_SSID`: The name of the network your device will connect to.
* `SECRET_PASS`: The password of the network your device will connect to.
* `SECRET_MQTT_USER`: The name of the MQTT user your device will connect as.
* `SECRET_MQTT_PASS`: The password of the MQTT user your device will connect as.