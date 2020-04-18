The Teensy v3.2 is the heart of the project, it does all the serious stuff and all the sensors connect to it.

First, it is essential that we cut a track on the Teensy that allows power from the USB to power it. It is essential because with all models the Teensy will be power from the model itself and having both USB and model power is really not good!!

![Teensy Power - Cut USB Track](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/Teensy%20Power%20Cut%20Track.jpg)

**NOTE:** Although the Teensy v3.2 can be powered by 3.6v - 6v for this project I recommend 5v - 5.1v because some sensor we will use require a maximum of 5v

**NOTE:** Although I picture a Teensy v4.0 above this project is currently designed for the **Teensy v3.2 only**. At some point in the future this may change. 

Then the basic powering and telemetry connection requirements will be like this
![Teensy - Power SBUS S.PORT Connections](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/Teensy%20Power%20SBUS%20SPORT%20connections.jpg)

If you are struggling for a 5v power supply then I recommend anything like this, they are cheep and will provide enough power for all the sensors currently planned.
![5v Power - Banggood 5v BEC](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/Cheep%205v%20BEC.jpg)