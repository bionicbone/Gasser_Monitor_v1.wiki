Status ![Status](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/Status%20-%20Implementation%20Finished.jpg)

One of the options for the Flight Battery Charging System will be to add a FrSky MLVSS or FLVSS battery cell monitor. When connected to the S.Port this will work normally. However, at the same time the Teensy will also decode the Cell data every 708ms so that it can maintain the correct charge and monitor if one cell is getting weaker than the other.

Should you wish to use this level of functionality you will need to add the FrSky MLVSS or FLVSS battery cell monitor like this.

![Teensy FLVSS MLVSS Connections](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/Teensy%20FLVSS%20MLVSS%20connections.jpg)


Set up the Taranis like this
![MLVSS FLVSS Tx Telemetry Setup](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/MLVSS%20FLVSS%20Tx%20Telemetry%20Setup.jpg)