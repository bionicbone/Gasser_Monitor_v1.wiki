Status ![status](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/Status%20-%20Implementation%20Finished.jpg)

We have the option to add up to 3 temperature sensors which will transmit data over telemetry for logging on the Taranis.

Sensors available are:
* Ambient Temperature Sensor  (good for indicating if it is too cold to fly i.e. VBAR @ 0c is not good)
* Canopy Temperature Sensor (good for indicating if a scale model needs more ventilation)
* Engine / ESC Temperature Sensor (good for indicating if the Engine or ESC is being driven too hard)

Here is Engine Analysis

![Temperature Sensor Analysis](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/Temperature%20Sensor%20Analysis.jpg)

We need to connect the 3 temperature sensors like this:

![Teensy LM35 Temperature Connections](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/Teensy%20LM35%20Temperature%20Connections.jpg)

Wiring the Sensors

![Temperature Sensor Connections](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/Temperature%20Sensor%20Connections.jpg)


**Setting up the Telemetry Sensors on the FrSky Taranis Tx (OpenTx 2.3.5)**

![Temperature Tx Telemetry Setup](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/Temperature%20Tx%20Telemetry%20Setup.jpg)

