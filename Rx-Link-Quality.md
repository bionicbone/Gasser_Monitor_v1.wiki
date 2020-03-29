Status  ![status](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/Status%20-%20Design%20Testing%20Started.jpg)

Rx Link Quality analysis can be achieved using the basic wiring and is designed to analyse the data presented on the SBUS output of the Rx. Using this data, and when the Tx is set up to send a known wave signal on an unused channel, we can determine many things that link to the quality of the RF signal and understand what data any flight controller is receiving. It should be considered as an end-to-end quality indicator (i.e. Tx to Rx output). 

* Lock outs (i.e. SBUS not updating servos) and length of lock out in ms.
* Actual Quality of the link from Tx to Rx as a percentage of last 100 frames @bionicbone method
* Actual SBUS refresh rates being achieved
* Lost Frames indicated by Rx as a percentage of last 100 frames as per "Tadango method"
* Number of potential Fail Safes as indicated by Rx
* Capable 8 channel or 16 channel monitoring

This is an example for the BFP% output, the @bionicbone method of determining the lost frames (or other issues) that create a situation where the SBUS has not received one or more updates on the SBUS output of the Rx.

**NOTE: The last two charts here is one reason why this part of the project is still in testing, I believe the estimation of the second wave can be better to reduce those significant drops in the LQ BFP% indicator.**

![LQ BFP in All Channel Modes](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20BFP%20in%20all%20channel%20modes.jpg) 

**Setting up the wave on the FrSky Transmitter (OpenTx 2.3.5)**

**NOTE: The setup requires a mix linked to a logical switch and a logical switch linked to the mix channel**

![LQ Tx Wave Setup Mix](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20Tx%20Wave%20Setup%20Mix.jpg)

![LQ Tx Wave Setup Logical Switch](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20Tx%20Wave%20Setup%20Logical%20Switch.jpg)

When complete the selected channel output should move from fully off to fully on over a period of 2 seconds and then move from fully on to fully off over another 2 seconds.

![LQ Tx Wave Setup Channel Check](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20Tx%20Wave%20Setup%20Channel%20Check.jpg)