Status  ![status](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/Status%20-%20Testing%20Implimentation%20Started.jpg)

Rx Link Quality analysis can be achieved using the basic wiring and is designed to analyse the data presented on the SBUS output of the Rx. Using this data, and when the Tx is set up to send a known wave signal on an unused channel, we can determine many things that link to the quality of the RF signal and understand what data any flight controller is receiving. It should be considered as an end-to-end quality indicator (i.e. Tx to Rx output).

# Measurement Methodology

![](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20BFP%20Methodology.jpg) 

Using this methodology we can detect:-
* Quality of the link from Tx to Rx as a percentage of last 100 frames @bionicbone method (BFP)
* SBUS 16 channel Frame Sync Errors
* Lock outs (i.e. SBUS not updating servos) and length of lock out in ms (MFH)
* Actual SBUS refresh rates being achieved (SBL & SBH)
* Lost Frames indicated by Rx as a percentage of last 100 frames as per "Tadango method" (LFP)
* Number of potential Fail Safes as indicated by Rx
* Using all the above and overall End to End Tx / Rx / SBUS Quality Indicator  (E2EQ)
* Capable 8 channel or 16 channel monitoring


## Setting up the wave for 8 channel mode or 16 channel one wave mode on the FrSky Transmitter (OpenTx 2.3.5)

The one wave setup requires a single channel mix linked to a logical switch and a logical switch linked to the channel mix. This is perfect for the more common 8 channel mode (i.e. Tx bind in 8ch mode). For 16 channel mode (i.e. Tx bind in 16ch mode) this setup is OK, but due to how RF frames on FrSky are transmitted only 50% of all frames are checked and to cover that then each frame loss is doubled. In reality this probably would not be true at that precise time, for that reason in 16 channel mode it is recommended to use two waves.

In the following screen shots we are using Channel 7 for the wave and logical switch 15. Technically this could be any channel from 1-8 in 8 channel mode and any channel from 1-16 in 16 channel mode.

**NOTE: The Teensy will automatically determine the correct mode and channel(s) used.**

![LQ Tx Wave Setup Mix](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20Tx%20Wave%20Setup%20Mix.jpg)

![LQ Tx Wave Setup Logical Switch](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20Tx%20Wave%20Setup%20Logical%20Switch.jpg)

When complete the selected channel output should move from fully off to fully on over a period of 2 seconds and then move from fully on to fully off over another 2 seconds.

![LQ Tx Wave Setup Channel Check](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20Tx%20Wave%20Setup%20Channel%20Check.jpg)


## Setting up the second wave for 16 channel mode on the FrSky Transmitter (OpenTx 2.3.5)

For 16 channel mode with two waves then we need to follow the instructions above to place a wave on one channel between channels 1-8.

Then copy that channel mix to another channel in the block of channels 9-16.

**NOTE: There is no need to create another logical switch, in fact it is better to use the same logical switch as the first wave to ensure they are in sync.**

![LQ Tx Wave Setup Mix Copy](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20Tx%20Wave%20Setup%20Mix%20Copy.jpg)

When complete both channel outputs should move from fully off to fully on over a period of 2 seconds and then move from fully on to fully off over another 2 seconds. **Remember there must be one in channels 1-8 and another in channel 9-16!**

![LQ Tx Setup Channel Check Copy](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20Tx%20Wave%20Setup%20Channel%20Check%20Copy.jpg)

## Setting up the telemetry sensors on the FrSky Transmitter (OpenTx 2.3.5)

** NOTE: There are so many sensors created here they may be changed, reduced or turned into optional for problem solving for the final project **

![LQ Tx Telemetry Setup](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20Tx%20Telemetry%20Setup.jpg)


TODO - Add understanding of how the read the initial BFP values, i.e. 16ch mode with 2 waves etc.

TODO - Add some live samples of in flight tests to show what good data looks like.

TODO - Add some samples of warning levels etc.

 
 
## Rx Link Quality

This is an example for the BFP% output, the @bionicbone method of determining the lost frames (or other issues) that creates a situation where the SBUS has not received one or more updates on the SBUS output of the Rx.

![LQ BFP in All Channel Modes-Test3](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20BFP%20in%20all%20channel%20modes-Test3.jpg) 


## SBUS 16 Channel Frame Sync Errors

FrSky D16 presents 16 channels on the SBUS regardless of 8 or 16 channel mode, in 8 channel mode channels 9-16 just report 0 (most of the time) and all 16 channels are updated every 9ms (on average). However, when operating in 16 channel mode only 8 channels are updated in any one SBUS frame. Therefore when channels 1-8 are updated then channel 9-16 are held, and then on the next frame channels 1-8 hold their values while channels 9-16 are updated etc. This should repeat normally, thus every frame (channel set 1-8 or 9-16) is updated every 18ms. However, testing the X4RSB running on v2.1.0 firmware it was noted that intermittently both channels are updated, or both are not updated (lost frame or OpenTx timer issue). After either of these events the next frame could be either a 1-8 or 9-16 update regardless of which set would be considered to be next using any form of logic. Because of this intermittently we need to re-sync the next expected frame to be received. 

Here is an example of frame sync error on X4RSB v2.1.0:-
![LQ Sync 16ch 2 Wave Success](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20Sync16ch%202%20Wave%20Success.jpg)

Why is this important? Well before we can consider monitoring 16 channel mode for Link Quality and Frame Holds it is essential we can 1) understand if we are using 8 channel or 16 channel mode.  2) understand which frame we should receive next. 

In tests the following Rx had the following results:-
* X4RSB > 98% Frames are in sync


TODO add more Rx test results
TODO write up that if success is <98% it triggers an error code that is sent via telemetry so it can be detected.



## Frame Holds (Servo Holds)

When frame holds occur it means that the servo position is not updated, this data allows us to understand how long in milliseconds a set of channels either 1-8 or 9-16 fails to update.

![LQ Hold 16ch 2 Wave Calculation](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20Hold%2016ch%202%20Wave%20Calculation%20on%20ch1-8.jpg) 

This data can be charted

![LQ Hold 16ch 2 Wave Chart](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20Hold%2016ch%202%20Wave%20Chart.jpg) 

## SBUS Refresh Rates

Frsky quote 9ms refresh rates on ACCST, and on average that is correct. However, it is not perfect on all Rx. Here is an example of an X4R Rx on Firmware v2.1.0. As you can see there is a frequency where the frame rate is on of sync in a pattern. I do not know why this occurs and I know it has occurred since the early days so its nothing to actually be concerned about, but it is detectable. Note that it is coded so that this pattern influences the End to End SBUS Quality indicator since it is expected that not all Rx will do this and thus the quality indicator should be better on those Rx.

![LQ SBUS Frame Rates](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20SBUS%20Frame%20Rates.jpg)

## Rx Lost Frame Indicator on v2.1.0 (and possibly above)

When FrSky introduced v2 firmware they "beautified" the Lost Frame sensor. Basically changing it from signalling on every frame lost to only signalling if 4 consecutive frames are lost. this means it normally reads 100% OK. It is the is the reason I developed the BFP (@bionicbone) method based on SBUS signal quality.

![LQ LFP on v2.1.0 firmware](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20LFP%20on%20v2.1.0%20firmware.jpg)

## System End to End Quality Indicator

There are so many types of data available in this part of the project. It may not be good to transmit them all over telemetry at the same time. In view of this one data stream has been created that is influenced by all the other data types. Here is a few examples of how it is influenced, but there could be a whole topic on this one.

**NOTE: If a fail safe is indicated by the Rx then the E2EQ data will drop to Zero until it recovers**

Review the following chart and the ones that follow it to see how each data stream has influenced the E2EQ value.

![LQ End to End Quality Indicator](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20End%20to%20End%20Quality%20Indicator.jpg)

![LQ End to End SBUS Frame Rate](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20End%20to%20End%20SBUS%20Frame%20Rate.jpg)

![LQ End to End Frame Holds](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20End%20to%20End%20Frame%20Holds.jpg)

![LQ End to End BFP Influence](https://github.com/bionicbone/Gasser_Monitor_v1/blob/master/Documentation/LQ%20End%20to%20End%20BFP%20influence.jpg)



