 # 5404 Routing Function
 - [**niFgen\_RouteSignalOut**](#niFgen_RouteSignalOut)

 

# **niFgen\_RouteSignalOut**
ViStatus niFgen\_RouteSignalOut (ViSession vi, ViConstString channelName, ViInt32 routeSignalFrom, ViInt32 routeSignalTo);
## **Purpose**
Routes various signals in the signal generator to the RTSI lines and front panel terminals. 

**Note:**  The signal generator must not be in the Generating state when you call this function.


You can clear a previously routed signal by routing NIFGEN\_VAL\_NONE to the destination terminal. 

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to route a signal. </p><p>**Default Value**: "0"</p>|
|routeSignalFrom|ViInt32|<p>Various signals can be routed out the RTSI lines. </p><p>**Defined Values**</p>|

|NIFGEN\_VAL\_NONE|Nothing <br><br>Sending this value clears the line.|
| :- | :- |
|NIFGEN\_VAL\_MARKER|Marker Event|
|NIFGEN\_VAL\_SYNC\_OUT|SYNC signal <br><br>This signal normally appears on the SYNC OUT front panel connector.|
|NIFGEN\_VAL\_OUT\_START\_TRIGGER|Start Trigger <br><br>The Start Trigger is normally generated at the start of the sequence. Call the niFgen_ConfigureTriggerSource function to receive this trigger.|
|NIFGEN\_VAL\_BOARD\_CLOCK|Signal generator board clock <br><br>The signal generator board clock is 20 MHz for the NI PCI-5401/5411/5431. The NI PXI-5404 has a 20 MHz board clock, and the NI PXI-5421 has integer divisors of 100 MHz. The NI PXI-5401/5411/5431 does not support routing a Board Clock to RTSI lines or front panel connectors.|
|NIFGEN\_VAL\_SYNCHRONIZATION|Synchronization strobe <br><br>A synchronization strobe is used to guarantee absolute synchronization between two or more signal generators. Call the niFgen_ConfigureSynchronization function to receive the strobe.|
|NIFGEN\_VAL\_SOFTWARE\_TRIG|Software trigger|
|NIFGEN\_VAL\_OUT\_UPDATE|—|
|NIFGEN\_VAL\_REF\_OUT|Reference Clock out front panel connector|
|NIFGEN\_VAL\_PXI\_CLK10|PXI 10 MHz backplane Reference Clock|
|NIFGEN\_VAL\_PXI\_STAR|PXI star trigger line|
|NIFGEN\_VAL\_PFI\_0|PFI 0|
|NIFGEN\_VAL\_RTSI\_0|RTSI 0 or PXI\_Trig 0|
|NIFGEN\_VAL\_RTSI\_1|RTSI 1 or PXI\_Trig 1|
|NIFGEN\_VAL\_RTSI\_2|RTSI 2 or PXI\_Trig 2|
|NIFGEN\_VAL\_RTSI\_3|RTSI 3 or PXI\_Trig 3|
|NIFGEN\_VAL\_RTSI\_4|RTSI 4 or PXI\_Trig 4|
|NIFGEN\_VAL\_RTSI\_5|RTSI 5 or PXI\_Trig 5|
|NIFGEN\_VAL\_RTSI\_6|RTSI 6 or PXI\_Trig 6|
|NIFGEN\_VAL\_RTSI\_7|RTSI 7 or PXI\_Trig 7|
|NIFGEN\_VAL\_REF\_CLOCK\_RTSI\_CLOCK|RTSI clock|
|NIFGEN\_VAL\_ONBOARD\_REFERENCE\_CLOCK|Onboard Reference Clock|
|NIFGEN\_VAL\_UPDATE\_CLOCK|Sample Clock|
|NIFGEN\_VAL\_PLL\_REF\_SOURCE|PLL Reference Clock|

|Name|Type|Description|
| :- | :- | :- |
|routeSignalTo|ViInt32|<p>The possible RTSI lines to which you can route a signal. </p><p>**Defined Values**</p>|

|NIFGEN\_VAL\_RTSI\_0|RTSI 0 or PXI\_Trig 0|
| :- | :- |
|NIFGEN\_VAL\_RTSI\_1|RTSI 1 or PXI\_Trig 1|
|NIFGEN\_VAL\_RTSI\_2|RTSI 2 or PXI\_Trig 2|
|NIFGEN\_VAL\_RTSI\_3|RTSI 3 or PXI\_Trig 3|
|NIFGEN\_VAL\_RTSI\_4|RTSI 4 or PXI\_Trig 4|
|NIFGEN\_VAL\_RTSI\_5|RTSI 5 or PXI\_Trig 5|
|NIFGEN\_VAL\_RTSI\_6|RTSI 6 or PXI\_Trig 6|
|NIFGEN\_VAL\_RTSI\_7|RTSI 7 or PXI\_Trig 7|
|NIFGEN\_VAL\_REF\_CLOCK\_RTSI\_CLOCK|RTSI clock|
|NIFGEN\_VAL\_REF\_OUT|Reference Clock out front panel connector|
|NIFGEN\_VAL\_PFI\_0|PFI 0|
|NIFGEN\_VAL\_PFI\_1|PFI 1|
|NIFGEN\_VAL\_PFI\_4|PFI 4|
|NIFGEN\_VAL\_PFI\_5|PFI 5|
|NIFGEN\_VAL\_PXI\_STAR|PXI star trigger line|
|NIFGEN\_VAL\_PXI\_CLK10|PXI 10 MHz backplane Reference Clock|


## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|