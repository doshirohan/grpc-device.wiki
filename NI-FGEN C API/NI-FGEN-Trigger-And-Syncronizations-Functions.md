# Trigger And Syncronizations Functions
  - [**niFgen\_ConfigureDigitalEdgeStartTrigger**](#niFgen_ConfigureDigitalEdgeStartTrigger)
  - [**niFgen\_ConfigureP2PEndpointFullnessStartTrigger**](#niFgen_ConfigureP2PEndpointFullnessStartTrigger)
  - [**niFgen\_ConfigureSoftwareEdgeStartTrigger**](#niFgen_ConfigureSoftwareEdgeStartTrigger)
  - [**niFgen\_DisableStartTrigger**](#niFgen_DisableStartTrigger)
  - [**niFgen\_ConfigureDigitalEdgeScriptTrigger**](#niFgen_ConfigureDigitalEdgeScriptTrigger)
  - [**niFgen\_ConfigureDigitalLevelScriptTrigger**](#niFgen_ConfigureDigitalLevelScriptTrigger)
  - [**niFgen\_ConfigureSoftwareEdgeScriptTrigger**](#niFgen_ConfigureSoftwareEdgeScriptTrigger)
  - [**niFgen\_DisableScriptTrigger**](#niFgen_DisableScriptTrigger)
  - [**niFgen\_ConfigureTriggerMode**](#niFgen_ConfigureTriggerMode)
  - [**niFgen\_SendSoftwareEdgeTrigger**](#niFgen_SendSoftwareEdgeTrigger)
  - [**niFgen\_ConfigureSynchronization**](#niFgen_ConfigureSynchronization)
  - [**niFgen\_ExportSignal**](#niFgen_ExportSignal)
  - [**niFgen\_RouteSignalOut**](#niFgen_RouteSignalOut)
# **niFgen\_ConfigureDigitalEdgeStartTrigger**
ViStatus niFgen\_ConfigureDigitalEdgeStartTrigger (ViSession vi, ViConstString source, ViInt32 edge);
## **Purpose**
Configures the Start Trigger for digital edge triggering.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|source|ViConstString|<p>Specifies which trigger source the signal generator uses. </p><p>**Default Value**: "PFI0"</p><p>**Defined Values:**</p>|

|"PFI0"|PFI 0|
| :- | :- |
|"PFI1"|PFI 1|
|"PFI2"|PFI 2|
|"PFI3"|PFI 3|
|"PFI4"|PFI 4|
|"PFI5"|PFI 5|
|"PFI6"|PFI 6|
|"PFI7"|PFI 7|
|"PXI\_Trig0"|PXI trigger line 0 or RTSI line 0|
|"PXI\_Trig1"|PXI trigger line 1 or RTSI line 1|
|"PXI\_Trig2"|PXI trigger line 2 or RTSI line 2|
|"PXI\_Trig3"|PXI trigger line 3 or RTSI line 3|
|"PXI\_Trig4"|PXI trigger line 4 or RTSI line 4|
|"PXI\_Trig5"|PXI trigger line 5 or RTSI line 5|
|"PXI\_Trig6"|PXI trigger line 6 or RTSI line 6|
|"PXI\_Trig7"|PXI trigger line 7 or RTSI line 7|
|"PXI\_Star"|PXI star trigger line|

||||
| :- | :- | :- |
|edge|ViInt32|<p>Specifies the edge to detect. </p><p>**Default Value:** NIFGEN\_VAL\_RISING\_EDGE</p><p>**Defined Values:**</p>|

|NIFGEN\_VAL\_RISING\_EDGE|Occurs when the signal transitions from low level to high level.|
| :- | :- |
|NIFGEN\_VAL\_FALLING\_EDGE|Occurs when the signal transitions from high level to low level.|



## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_ConfigureP2PEndpointFullnessStartTrigger**
ViStatus niFgen\_ConfigureP2PEndpointFullnessStartTrigger (ViSession vi, ViInt32 p2pEndpointFullnessLevel);
## **Purpose**
Configures the Start Trigger for to detect peer-to-peer endpoint fullness. Generation begins when the number of samples in the peer-to-peer endpoint reaches the threshold indicated by the **p2pEndpointFullnessLevel** parameter. 

**Note:**  Because there is an additional internal FIFO in the signal generator, the writer peer must actually write 2,304 bytes more than the quantity of data specified by this function to satisfy the trigger level.

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|p2pEndpointFullnessLevel|ViInt32|<p>Specifies the quantity of data in the FIFO endpoint that asserts the trigger. The value –1 specifies that NI-FGEN uses a default value based on your endpoint configuration. </p><p>**Units**: samples per channel</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_ConfigureSoftwareEdgeStartTrigger**
ViStatus niFgen\_ConfigureSoftwareEdgeStartTrigger (ViSession vi);
## **Purpose**
Configures the Start Trigger for software edge triggering.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_DisableStartTrigger**
ViStatus niFgen\_DisableStartTrigger (ViSession vi);
## **Purpose**
Disables the Start Trigger.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_ConfigureDigitalEdgeScriptTrigger**
ViStatus niFgen\_ConfigureDigitalEdgeScriptTrigger (ViSession vi, ViConstString triggerID, ViConstString source, ViInt32 edge);
## **Purpose**
Configures the specified Script Trigger for digital edge triggering.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|triggerID|ViConstString|<p>Specifies the Script Trigger used for triggering. </p><p>**Default Value**: "ScriptTrigger0"</p><p>**Defined Values:**</p>|

|"ScriptTrigger0"|Script Trigger 0|
| :- | :- |
|"ScriptTrigger1"|Script Trigger 1|
|"ScriptTrigger2"|Script Trigger 2|
|"ScriptTrigger3"|Script Trigger 3|

||||
| :- | :- | :- |
|source|ViConstString|<p>Specifies which trigger source the signal generator uses</p><p>**Default Value**: "PFI0"</p><p>**Defined Values:**</p>|

|"PFI0"|PFI 0|
| :- | :- |
|"PFI1"|PFI 1|
|"PFI2"|PFI 2|
|"PFI3"|PFI 3|
|"PFI4"|PFI 4|
|"PFI5"|PFI 5|
|"PFI6"|PFI 6|
|"PFI7"|PFI 7|
|"PXI\_Trig0"|PXI trigger line 0 or RTSI line 0|
|"PXI\_Trig1"|PXI trigger line 1 or RTSI line 1|
|"PXI\_Trig2"|PXI trigger line 2 or RTSI line 2|
|"PXI\_Trig3"|PXI trigger line 3 or RTSI line 3|
|"PXI\_Trig4"|PXI trigger line 4 or RTSI line 4|
|"PXI\_Trig5"|PXI trigger line 5 or RTSI line 5|
|"PXI\_Trig6"|PXI trigger line 6 or RTSI line 6|
|"PXI\_Trig7"|PXI trigger line 7 or RTSI line 7|
|"PXI\_Star"|PXI star trigger line|

||||
| :- | :- | :- |
|edge|ViInt32|<p>Specifies the edge to detect. </p><p>**Default Value:** NIFGEN\_VAL\_RISING\_EDGE</p><p>**Defined Values:**</p>|

|NIFGEN\_VAL\_RISING\_EDGE|Occurs when the signal transitions from low level to high level.|
| :- | :- |
|NIFGEN\_VAL\_FALLING\_EDGE|Occurs when the signal transitions from high level to low level.|



## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_ConfigureDigitalLevelScriptTrigger**
ViStatus niFgen\_ConfigureDigitalLevelScriptTrigger (ViSession vi, ViConstString triggerID, ViConstString source, ViInt32 triggerWhen);
## **Purpose**
Configures the specified Script Trigger for digital level triggering.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|triggerID|ViConstString|<p>Specifies the Script Trigger used for triggering. </p><p>**Default Value**: "ScriptTrigger0"</p><p>**Defined Values**</p>|

|"ScriptTrigger0"|Script Trigger 0|
| :- | :- |
|"ScriptTrigger1"|Script Trigger 1|
|"ScriptTrigger2"|Script Trigger 2|
|"ScriptTrigger3"|Script Trigger 3|


||||
| :- | :- | :- |
|source|ViConstString|<p>Specifies which trigger source the signal generator uses. </p><p>**Default Value**: "PFI0"</p><p>**Defined Values**</p>|

|"PFI0"|PFI 0|
| :- | :- |
|"PFI1"|PFI 1|
|"PFI2"|PFI 2|
|"PFI3"|PFI 3|
|"PFI4"|PFI 4|
|"PFI5"|PFI 5|
|"PFI6"|PFI 6|
|"PFI7"|PFI 7|
|"PXI\_Trig0"|PXI trigger line 0 or RTSI line 0|
|"PXI\_Trig1"|PXI trigger line 1 or RTSI line 1|
|"PXI\_Trig2"|PXI trigger line 2 or RTSI line 2|
|"PXI\_Trig3"|PXI trigger line 3 or RTSI line 3|
|"PXI\_Trig4"|PXI trigger line 4 or RTSI line 4|
|"PXI\_Trig5"|PXI trigger line 5 or RTSI line 5|
|"PXI\_Trig6"|PXI trigger line 6 or RTSI line 6|
|"PXI\_Trig7"|PXI trigger line 7 or RTSI line 7|
|"PXI\_Star"|PXI star trigger line|

||||
| :- | :- | :- |
|triggerWhen|ViInt32|<p>Specifies whether the Script Trigger asserts on a high or low digital level. </p><p>**Default Value**: "HighLevel"</p><p>**Defined Values**</p>|

|"HighLevel"|Script Trigger asserts on a high digital level.|
| :- | :- |
|"LowLevel"|Script Trigger asserts on a low digital level.|



## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_ConfigureSoftwareEdgeScriptTrigger**
ViStatus niFgen\_ConfigureSoftwareEdgeScriptTrigger (ViSession vi, ViConstString triggerID);
## **Purpose**
Configures the specified Script Trigger for software edge triggering.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|triggerID|ViConstString|<p>Specifies the Script Trigger used for triggering. </p><p>**Default Value**: "ScriptTrigger0"</p><p>**Defined Values**</p>|

|"ScriptTrigger0"|Script Trigger 0|
| :- | :- |
|"ScriptTrigger1"|Script Trigger 1|
|"ScriptTrigger2"|Script Trigger 2|
|"ScriptTrigger3"|Script Trigger 3|



## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_DisableScriptTrigger**
ViStatus niFgen\_DisableScriptTrigger (ViSession vi, ViConstString triggerID);
## **Purpose**
Disables the specified Script Trigger.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|triggerID|ViConstString|<p>Specifies the Script Trigger used for triggering. </p><p>**Default Value**: "ScriptTrigger0"</p><p>**Defined Values**</p>|

|"ScriptTrigger0"|Script Trigger 0|
| :- | :- |
|"ScriptTrigger1"|Script Trigger 1|
|"ScriptTrigger2"|Script Trigger 2|
|"ScriptTrigger3"|Script Trigger 3|


## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_ConfigureTriggerMode**
ViStatus niFgen\_ConfigureTriggerMode (ViSession vi, ViConstString channelName, ViInt32 triggerMode);
## **Purpose**
Sets the trigger mode for your device. Refer to the *Trigger Modes* topic for your device in the *NI Signal Generators Help* for descriptions of the specific behavior for supported trigger modes.

**Note:**  The signal generator must not be in the Generating state when you call this function.<br><br>In Frequency List output mode, Stepped trigger mode is the same as Burst trigger mode. 

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to configure the trigger mode. </p><p>**Default Value**: "0"</p>|
|triggerMode|ViInt32|<p>Specifies the trigger mode. </p><p>**Default Value**: NIFGEN\_VAL\_CONTINUOUS</p><p>**Defined Values**</p>|

|NIFGEN\_VAL\_SINGLE|The waveform that you describe in the sequence list generates only once by going through the entire staging list. Only one trigger is required to start the waveform generation. You can use Single trigger mode in any output mode. After a trigger is received, the waveform generation starts from the first stage and continues through to the last stage.|
| :- | :- |
|NIFGEN\_VAL\_CONTINUOUS |The waveform that you describe in the staging list generates infinitely by repeatedly cycling through the staging list. After a trigger is received, the waveform generation starts from the first stage and continues through to the last stage. After the last stage is completed, the waveform generation loops back to the start of the first stage and continues until it is stopped. Only one trigger is required to start the waveform generation.|
|NIFGEN\_VAL\_STEPPED|After a Start Trigger is received, the waveform described by the first stage generates. Then, the device waits for the next trigger signal. On the next trigger, the waveform described by the second stage generates, and so on. After the staging list is exhausted, the waveform generation returns to the first stage and continues to repeat the cycle.|
|NIFGEN\_VAL\_BURST|After a Start Trigger is received, the waveform described by the first stage generates until another trigger is received. At the next trigger, the buffer of the previous stage completes, then the waveform described by the second stage generates. After the staging list is exhausted, the waveform generation returns to the first stage and continues to repeat the cycle. In Frequency List mode, the duration instruction is ignored, and the trigger switches the frequency to the next frequency in the list.|



## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_SendSoftwareEdgeTrigger**
ViStatus niFgen\_SendSoftwareEdgeTrigger (ViSession vi, viInt32 trigger, viConstString triggerID);
## **Purpose**
Sends a command to trigger the signal generator. This VI can act as an override for an external edge trigger. 

**Note**  This VI does not override external digital edge triggers of the NI 5401/5411/5431. 

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|trigger|ViInt32|<p>Specifies the type of trigger to send. </p><p>**Default Value**: NIFGEN\_VAL\_START\_TRIGGER</p><p>**Defined Values**</p>|

|NIFGEN\_VAL\_START\_TRIGGER|Transitions the device from an Idle state to a Generation state where the device can respond to Sample clocks.|
| :- | :- |
|NIFGEN\_VAL\_SCRIPT\_TRIGGER|Allows you to create sophisticated generation operations that are determined by the generation script.|

||||
| :- | :- | :- |
|triggerID|ViConstString|<p>Identifies the specific trigger to use. </p><p>**Default Value**: "None"</p><p>**Defined Values**</p>|

|"None"|None|
| :- | :- |
|"ScriptTrigger0"|Script Trigger 0|
|"ScriptTrigger1"|Script Trigger 1|
|"ScriptTrigger2"|Script Trigger 2|
|"ScriptTrigger3"|Script Trigger 3|



## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_ConfigureSynchronization**
ViStatus niFgen\_ConfigureSynchronization (ViSession vi, ViConstString channelName, ViInt32 synchronizationSource);
## **Purpose**
Sets the signal generator to receive a synchronization signal to synchronize two or more NI 5401/5411/5431 signal generators. One signal generator should route a SYNC signal to a RTSI line by calling the niFgen_ExportSignal function (use the niFgen_RouteSignalOut function for the NI 5404), and other signal generators should receive the signal by calling the niFgen\_ConfigureSynchronization function.

**Note:**  The signal generator must not be in the Generating state when you call this function.<br><br>Only the NI 5401/5411/5431 signal generators require this function to be called for proper synchronization. 

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to configure the synchronization signal. </p><p>**Default Value**: "0"</p>|
|synchronizationSource|ViInt32|<p>Specify the source of the synchronization signal you want to use. </p><p>**Default Value**: NIFGEN\_VAL\_NONE</p><p>**Defined Values**</p>|

|NIFGEN\_VAL\_NONE  |Specifies that no synchronization source is used.|
| :- | :- |
|NIFGEN\_VAL\_RTSI\_0  |Specifies that RTSI 0 or PXI\_Trig 0 is used as the synchronization source.|
|NIFGEN\_VAL\_RTSI\_1  |Specifies that RTSI 1 or PXI\_Trig 1 is used as the synchronization source.|
|NIFGEN\_VAL\_RTSI\_2  |Specifies that RTSI 2 or PXI\_Trig 2 is used as the synchronization source.|
|NIFGEN\_VAL\_RTSI\_3  |Specifies that RTSI 3 or PXI\_Trig 3 is used as the synchronization source.|
|NIFGEN\_VAL\_RTSI\_4  |Specifies that RTSI 4 or PXI\_Trig 4 is used as the synchronization source.|
|NIFGEN\_VAL\_RTSI\_5  |Specifies that RTSI 5 or PXI\_Trig 5 is used as the synchronization source.|
|NIFGEN\_VAL\_RTSI\_6  |Specifies that RTSI 6 or PXI\_Trig 6 is used as the synchronization source.|
|NIFGEN\_VAL\_TTL0  |Specifies that TTL 0 is used as the synchronization source.|
|NIFGEN\_VAL\_TTL1  |Specifies that TTL 1 is used as the synchronization source.|
|NIFGEN\_VAL\_TTL2  |Specifies that TTL 2 is used as the synchronization source.|
|NIFGEN\_VAL\_TTL3  |Specifies that TTL 3 is used as the synchronization source.|
|NIFGEN\_VAL\_TTL4  |Specifies that TTL 4 is used as the synchronization source.|
|NIFGEN\_VAL\_TTL5  |Specifies that TTL 5 is used as the synchronization source.|
|NIFGEN\_VAL\_TTL6  |Specifies that TTL 6 is used as the synchronization source.|


## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_ExportSignal**
ViStatus niFgen\_ExportSignal (ViSession vi, ViInt32 signal, ViConstString signalIdentifier, ViConstString outputTerminal);
## **Purpose**
Routes signals (clocks, triggers, and events) to the output terminal you specify.

Any routes created within a session persist after the session closes to prevent signal glitching. To unconfigure signal routes created in previous sessions, set **resetDevice** in the niFgen_init function to VI\_TRUE or use the niFgen_ResetDevice function.

If you export a signal with this function and commit the session, the signal is routed to the output terminal you specify.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|signal|ViInt32|Specifies the source of the signal to route.<br><br>**Defined Values** |

|NIFGEN\_VAL\_ONBOARD\_REFERENCE\_CLOCK|Onboard 10 MHz synchronization clock (PCI only)|
| :- | :- |
|NIFGEN\_VAL\_SYNC\_OUT|SYNC OUT signal <br><br>The SYNC OUT signal is normally generated on the SYNC OUT front panel connector.|
|NIFGEN\_VAL\_START\_TRIGGER|Start Trigger|
|NIFGEN\_VAL\_MARKER\_EVENT|Marker Event|
|NIFGEN\_VAL\_SAMPLE\_CLOCK\_TIMEBASE|The clock from which the Sample Clock is derived|
|NIFGEN\_VAL\_SYNCHRONIZATION|Synchronization strobe (NI 5404/5411/5431 only) <br><br>A synchronization strobe is used to guarantee absolute synchronization between two or more signal generators.|
|NIFGEN\_VAL\_SAMPLE\_CLOCK|Sample Clock|
|NIFGEN\_VAL\_REFERENCE\_CLOCK|PLL Reference Clock|
|NIFGEN\_VAL\_SCRIPT\_TRIGGER|Script Trigger|
|NIFGEN\_VAL\_READY\_FOR\_START\_EVENT|Ready For Start Event|
|NIFGEN\_VAL\_STARTED\_EVENT|Started Event|
|NIFGEN\_VAL\_DONE\_EVENT|Done Event|
|NIFGEN\_VAL\_DATA\_MARKER\_EVENT|Data Marker Event|

||||
| :- | :- | :- |
|signalIdentifier|ViConstString|Specifies which instance of the selected signal to export.<p>**Defined Values** </p>|


|"" (empty string)|Default (for non instance-based signals)|
| :-              | :-                                     |
|"ScriptTrigger0"|Script Trigger 0|
|"ScriptTrigger1"|Script Trigger 1|
|"ScriptTrigger2"|Script Trigger 2|
|"ScriptTrigger3"|Script Trigger 3|
|"Marker0"|Marker 0|
|"Marker1"|Marker 1|
|"Marker2"|Marker 2|
|"Marker3"|Marker 3|
|"DataMarker0"|Data Marker 0\*|
|"DataMarker1"|Data Marker 1\*|
|"DataMarker2"|Data Marker 2\*|
|"DataMarker3"|Data Marker 3\*|

\* These Data Marker values apply only to single-channel devices or to multichannel devices that are configured for single-channel operation. When using a device that is configured for multichannel operation, specify the channel number along with the signal identifier. For example, to export Data Marker 0 on channel 1 of a device configured for multichannel operation, use the value "1/ DataMarker0." If you do not specify a channel when using a device configured for multichannel generation, DataMarker0 generates on all channels.

||||
| :- | :- | :- |
|outputTerminal|ViConstString|Specifies the output terminal to export the signal.<p></p><p>**Note:**   The following **Defined Values** are examples of possible output terminals. For a complete list of the output terminals available on your device, refer to the Routes topic for your device or the **Device Routes** tab in MAX.</p><p>**Defined Values:** </p> |

|"" (empty string)|Do not export signal|
| :- | :- |
|"PFI0"|PFI line 0|
|"PFI1"|PFI line 1|
|"PFI4"|PFI line 4|
|"PFI5"|PFI line 5|
|"PXI\_Trig0"|PXI or RTSI line 0|
|"PXI\_Trig1"|PXI or RTSI line 1|
|"PXI\_Trig2"|PXI or RTSI line 2|
|"PXI\_Trig3"|PXI or RTSI line 3|
|"PXI\_Trig4"|PXI or RTSI line 4|
|"PXI\_Trig5"|PXI or RTSI line 5|
|"PXI\_Trig6"|PXI or RTSI line 6|
|"PXI\_Trig7"|PXI or RTSI line 7|
|"DDC\_ClkOut"|Clock out from DDC connector|
|"PXI\_Star"|PXI star trigger line|


## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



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

||||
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



