# Ivi Compliance Or Obsolete Functions
  - [**niScope\_ClearError**](#niScope_ClearError)
  - [**niScope\_ClearInterchangeWarnings**](#niScope_ClearInterchangeWarnings)
  - [**niScope\_ConfigureAcquisitionRecord**](#niScope_ConfigureAcquisitionRecord)
  - [**niScope\_ConfigureChannel**](#niScope_ConfigureChannel)
  - [**niScope\_ConfigureEdgeTriggerSource**](#niScope_ConfigureEdgeTriggerSource)
  - [**niScope\_ConfigureRefLevels**](#niScope_ConfigureRefLevels)
  - [**niScope\_ConfigureTrigger**](#niScope_ConfigureTrigger)
  - [**niScope\_ConfigureTriggerCoupling**](#niScope_ConfigureTriggerCoupling)
  - [**niScope\_ConfigureTriggerOutput**](#niScope_ConfigureTriggerOutput)
  - [**niScope\_ConfigureTVTriggerLineNumber**](#niScope_ConfigureTVTriggerLineNumber)
  - [**niScope\_ConfigureTVTriggerSource**](#niScope_ConfigureTVTriggerSource)
  - [**niScope\_error\_message**](#niScope_error_message)
  - [**niScope\_error\_query**](#niScope_error_query)
  - [**niScope\_FetchWaveform**](#niScope_FetchWaveform)
  - [**niScope\_FetchWaveformMeasurement**](#niScope_FetchWaveformMeasurement)
  - [**niScope\_GetChannelName**](#niScope_GetChannelName)
  - [**niScope\_GetNextCoercionRecord**](#niScope_GetNextCoercionRecord)
  - [**niScope\_GetNextInterchangeWarning**](#niScope_GetNextInterchangeWarning)
  - [**niScope\_IsInvalidWfmElement**](#niScope_IsInvalidWfmElement)
  - [**niScope\_ReadWaveform**](#niScope_ReadWaveform)
  - [**niScope\_ReadWaveformMeasurement**](#niScope_ReadWaveformMeasurement)
  - [**niScope\_ResetInterchangeCheck**](#niScope_ResetInterchangeCheck)
  - [**niScope\_SendSWTrigger**](#niScope_SendSWTrigger)
# **niScope\_ClearError**
## **C Function Prototype**
ViStatus niScope\_ClearError (ViSession vi);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Clears the error information for the current execution thread and the IVI session you specify. If you pass VI\_NULL for the Instrument Handle parameter, this function clears the error information only for the current execution thread.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ClearInterchangeWarnings**
## **C Function Prototype**
ViStatus niScope\_ClearInterchangeWarnings (ViSession vi);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Clears the list of current interchange warnings.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureAcquisitionRecord**
## **C Function Prototype**
ViStatus niScope\_ConfigureAcquisitionRecord (ViSession vi, ViReal64 timeperRecord, ViInt32 minNumPoints, ViReal64 acquisitionStartTime);
## **Purpose**
This function is included for compliance with the IviScope Class Specification.

Configures the most commonly configured attributes of the instrument acquisition subsystem.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|timeperRecord|ViReal64|<p>Specifies the time per record.</p><p>Units: Seconds.</p>|
|minNumPoints|ViInt32|<p>Pass the minimum number of points you require in the record for each channel. Call niScope_ActualRecordLength to obtain the actual record length used. </p><p>Valid Values: 1 – available onboard memory</p>|
|acquisitionStartTime|ViReal64|Specifies the position of the first point in the waveform record relative to the trigger event.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureChannel**
## **C Function Prototype**
ViStatus niScope\_ConfigureChannel (ViSession vi, ViConstString channel, ViReal64 range, ViReal64 offset, ViInt32 coupling, ViReal64 probeAttenuation, ViBoolean enabled);
## **Purpose**
This function is included for compliance with the IviScope Class Specification.

Configures the most commonly configured attributes of the instrument's channel subsystem.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel|ViConstString|<p>The channel to configure. For more information, refer to Channel String Syntax. </p><p>Default Value: "0"</p>|
|range|ViReal64|Specifies the voltage range for the specified channel(s).|
|offset|ViReal64|<p>Selects the DC offset added to the specified channel(s).</p><p>Default Value: 0</p>|
|coupling|ViInt32|<p>Specify how you want the digitizer to couple the input signal for the channel. </p><p><h3>**Defined Values** </h3></p><p>NISCOPE\_VAL\_AC (0)</p><p>NISCOPE\_VAL\_DC (1)</p><p>NISCOPE\_VAL\_GND (2)</p><p>A certain amount of delay is required for the coupling capacitor to charge after changing vertical coupling from DC to AC. This delay is typically:</p><p>Low Impedance Source—150 ms<br>10X Probe—1.5 s<br>100X Probe—15 s</p>|
|probeAttenuation|ViReal64|<p>Specifies the probe attenuation for the specified channel(s).</p><p>Default Value: 1.00</p><p>Valid Range: 1.00 – 100</p><p>If you have a probe with *y*X attenuation, set this parameter to *y*. For example, enter a value of 10 for a 10X probe.</p>|
|enabled|ViBoolean|<p>Specify whether to enable the digitizer to acquire data for the channel when you call niScope_InitiateAcquisition or niScope_ReadWaveform. </p><p>Default Value:<br>NISCOPE\_VAL\_TRUE (1)</p><p><h3>**Defined Values**</h3></p><p>NISCOPE\_VAL\_TRUE (1)—Acquire data on this channel<br>NISCOPE\_VAL\_FALSE (0)—Do not acquire data on this channel</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureEdgeTriggerSource**
## **C Function Prototype**
ViStatus niScope\_ConfigureEdgeTriggerSource (ViSession vi, ViConstString source, ViReal64 level, ViInt32 slope);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Sets the edge triggering attributes. An edge trigger occurs when the trigger signal specified with the source parameter passes through the voltage threshold specified with the level parameter and has the slope specified with the slope parameter.

This function affects instrument behavior only if the triggerType is NISCOPE\_VAL\_EDGE. Set the trigger type and trigger coupling before calling this function.

If the trigger source is one of the analog input channels, you must configure the vertical range, vertical offset, vertical coupling, probe attenuation, and the maximum input frequency before calling this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|level|ViReal64|The voltage threshold for the trigger. Refer to NISCOPE_ATTR_TRIGGER_LEVEL for more information.|
|level|ViReal64|The voltage threshold for the trigger. Refer to NISCOPE_ATTR_TRIGGER_LEVEL for more information.|
|slope|ViInt32|Specifies whether you want a rising edge or a falling edge to trigger the digitizer. Refer to NISCOPE_ATTR_TRIGGER_SLOPE for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureRefLevels**
## **C Function Prototype**
ViStatus niScope\_ConfigureRefLevels (ViSession vi, ViReal64 low, ViReal64 mid, ViReal64 high);
## **Purpose**
This function is included for compliance with the IviScope Class Specification.

Configures the reference levels for all channels of the digitizer. The levels may be set on a per channel basis by setting NISCOPE_ATTR_MEAS_CHAN_HIGH_REF_LEVEL, NISCOPE_ATTR_MEAS_CHAN_LOW_REF_LEVEL , and NISCOPE_ATTR_MEAS_CHAN_MID_REF_LEVEL.

This function configures the reference levels for waveform measurements. Call this function before calling niScope_FetchMeasurement to take a rise time, fall time, width negative, width positive, duty cycle negative, or duty cycle positive measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|low|ViReal64|<p>Pass the low reference you want the digitizer to use for waveform measurements.</p><p>Units: Either a percentage or voltage based on NISCOPE_ATTR_MEAS_REF_LEVEL_UNITS. A percentage is calculated with the voltage low and voltage high measurements representing 0% and 100%, respectively.</p><p>Default Value: 10.0</p>|
|mid|ViReal64|<p>Pass the mid reference you want the digitizer to use for waveform measurements.</p><p>Units: Either a percentage or voltage based on NISCOPE_ATTR_MEAS_REF_LEVEL_UNITS. A percentage is calculated with the voltage low and voltage high measurements representing 0% and 100%, respectively.</p><p>Default Value: 50.0</p>|
|high|ViReal64|<p>Pass the high reference you want the digitizer to use for waveform measurements.</p><p>Units: Either a percentage or voltage based on NISCOPE_ATTR_MEAS_REF_LEVEL_UNITS. A percentage is calculated with the voltage low and voltage high measurements representing 0% and 100%, respectively.</p><p>Default Value: 90.0</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTrigger**
## **C Function Prototype**
ViStatus niScope\_ConfigureTrigger (ViSession vi, ViInt32 triggerType, ViReal64 holdoff);
## **Purpose**

|!Note|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Configures the common attributes of the trigger subsystem.

When you use niScope_ReadWaveform, the instrument waits for a trigger. You specify the type of trigger for which the instrument waits with the Trigger Type parameter.

If the instrument requires multiple waveform acquisitions to build a complete waveform, it waits for the length of time you specify with the **holdoff** parameter to elapse since the previous trigger. The instrument then waits for the next trigger.
## **Related topics:**
- Configuring Triggers
- Coercions of Trigger Parameters
- Triggering
- NI-SCOPE Programming Flow
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|triggerType |ViInt32|Specifies the type of trigger for which the digitizer will wait.|
|holdoff |ViReal64|The length of time the digitizer waits after detecting a trigger before enabling NI-SCOPE to detect another trigger. Refer to NISCOPE_ATTR_TRIGGER_HOLDOFF for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerCoupling**
## **C Function Prototype**
ViStatus niScope\_ConfigureTriggerCoupling (ViSession vi, ViInt32 coupling);
## **Purpose**

|![](notes.png)|**Note**  This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Sets the trigger coupling attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|coupling|ViInt32|<p>Specify how you want the instrument to couple the trigger signal. </p><p><h3>**Defined Values**</h3></p><p>NISCOPE\_VAL\_AC (0)</p><p>NISCOPE\_VAL\_DC (1)</p><p>NISCOPE\_VAL\_HF\_REJECT (2)</p><p>NISCOPE\_VAL\_LF\_REJECT (3) </p><p>NISCOPE\_VAL\_AC\_PLUS\_HF\_REJECT (1001)</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerOutput** 
## **C Function Prototype**
ViStatus niScope\_ConfigureTriggerOutput (ViSession vi, ViInt32 triggerEvent, ViConstString triggerOutput);
## **Purpose**

|![](notes.png)|**Note**  This function is obsolete. Consider using niScope_ExportSignal instead.|
| :- | :- |
Configures the digitizer to generate a signal pulse that other digitizers can detect when configured for digital triggering. 

For NI-DAQmx devices, closing the session clears the route. However, if you want to clear the routes before closing the session, call this function again and route the NISCOPE\_VAL\_STOP\_TRIGGER\_EVENT to NISCOPE\_VAL\_NONE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|triggerEvent|ViInt32|Specifies the condition in which this device generates a digital pulse.|
|triggerOutput|ViConstString|<p>Specifies the hardware signal line on which the digital pulse is generated. </p><p>**Valid Values**</p><p>NISCOPE\_VAL\_NO\_EVENT<br>NISCOPE\_VAL\_STOP\_TRIGGER\_EVENT <br>NISCOPE\_VAL\_START\_TRIGGER\_EVENT <br>NISCOPE\_VAL\_END\_OF\_ACQUISITION\_EVENT <br>NISCOPE\_VAL\_END\_OF\_RECORD\_EVENT</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTVTriggerLineNumber**
## **C Function Prototype**
ViStatus niScope\_ConfigureTVTriggerLineNumber (ViSession vi, ViInt32 lineNumber);
## **Purpose**
This function is included for compliance with the IviScope Class Specification.

Configures the TV line upon which the instrument triggers. The line number is absolute and not relative to the field of the TV signal.

This function affects instrument behavior only if the trigger type is set to NISCOPE\_VAL\_TV\_TRIGGER and the TV trigger event is set to NISCOPE\_VAL\_TV\_EVENT\_LINE\_NUMBER. Call niScope_ConfigureTVTriggerSource to set the TV trigger event before calling this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|lineNumber|ViInt32|<p>Specify the line number of the signal you want to trigger off of. The valid ranges of the attribute depend on the signal format configured. </p><p>Default Value: 1</p>|

|**Signal Format**|**Line Numbers**|
| :-: | :-: |
|M-NTSC, 480i, 480p|1 to 525|
|BG/PAL, SECAM, 576i, 576p |1 to 625|
|720p|1 to 750|
|1080i,1080p |1 to 1,125|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTVTriggerSource**
## **C Function Prototype**
ViStatus niScope\_ConfigureTVTriggerSource (ViSession vi, ViConstString source, ViInt32 signalFormat, ViInt32 event, ViInt32 polarity);
## **Purpose**

|![](notes.png)|**Note**  This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Configures the instrument for TV triggering. It configures the TV signal format, the event, and the signal polarity.

This function affects instrument behavior only if the trigger type is NISCOPE\_VAL\_TV\_TRIGGER. Set the trigger type and trigger coupling before calling this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|source|ViConstString|<p>Pass the source you want the digitizer to monitor for a trigger. </p><p><h3>**Defined Values** </h3></p><p>"0"—Channel 0<br>"1"—Channel 1<br>NISCOPE\_VAL\_EXTERNAL—Analog External Trigger Input</p>|
|signalFormat|ViInt32|<p>Specifies the Video/TV signal format. </p><p><h3>**Defined Values**</h3></p><p>NISCOPE\_VAL\_NTSC (1)<br>NISCOPE\_VAL\_PAL (2) <br>NISCOPE\_VAL\_SECAM (3)</p>|
|event|ViInt32|<p>Video/TV event to trigger off of.</p><p><h3>**Defined Values**</h3></p><p>NISCOPE\_VAL\_TV\_EVENT\_FIELD1 (1)—trigger on field 1 of the signal<br>NISCOPE\_VAL\_TV\_EVENT\_FIELD2 (2)—trigger on field 2 of the signal<br>NISCOPE\_VAL\_TV\_EVENT\_ANY\_FIELD (3)—trigger on the first field acquired<br>NISCOPE\_VAL\_TV\_EVENT\_ANY\_LINE (4)—trigger on the first line acquired<br>NISCOPE\_VAL\_TV\_EVENT\_LINE\_NUMBER (5)—trigger on a specific line of a video signal. Valid values vary depending on the signal format configured.</p>|
|polarity|ViInt32|<p>Specifies the polarity of the video signal to trigger off of. </p><p><h3>**Defined Values**</h3></p><p>NISCOPE\_VAL\_TV\_POSITIVE (1)<br>NISCOPE\_VAL\_TV\_NEGATIVE (2)</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_error\_message**
## **C Function Prototype**
ViStatus niScope\_error\_message (ViSession vi, ViStatus errorCode, ViChar errorMessage[IVI\_MAX\_MESSAGE\_BUF\_SIZE]);
## **Purpose**
Takes the error code returned by NI-SCOPE functions and returns the interpretation as a user-readable string. You can pass VI\_NULL as the instrument handle, which is useful to interpret errors after niScope_init has failed. 

|![](notes.png)|**Note**  This function is obsolete. Consider using niScope_GetErrorMessage instead. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|errorCode|ViStatus|The error code that is returned from any of the instrument driver functions.|
|*Output*|||
|Name|Type|Description|
|errorMessage[]|ViChar|Returns the interpreted error code as a user-readable string; you must pass a ViChar array at least IVI\_MAX\_MESSAGE\_BUF\_SIZE bytes in length.|

<br/>
<br/>

# **niScope\_error\_query**
## **C Function Prototype**
ViStatus niScope\_error\_query (ViSession vi, ViInt32\* errCode, ViChar[] errMessage);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification. |
| :- | :- |
Reads an error code and message from the error queue. National Instruments digitizers do not contain an error queue. Errors are reported as they occur. Therefore, this function does not detect errors.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|errCode|ViInt32\*|Returns the error code for the session or execution thread. If you pass 0 for the Buffer Size, you can pass VI\_NULL for this parameter.|
|errMessage|ViChar[]|Formats the error code into a user-readable message string. The array must contain at least 256 elements (ViChar[256]).|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_FetchWaveform**
## **C Function Prototype**
ViStatus niScope\_FetchWaveform (ViSession vi, ViConstString channel, ViInt32 waveformSize, ViReal64[] waveform, ViInt32\* actualPoints, ViReal64\* initialX, ViReal64\* xIncrement);
## **Purpose**

|![](notes.png)|**Note**  This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Returns the waveform from a previously initiated acquisition that the digitizer acquires for the channel you specify. 

niScope_InitiateAcquisition starts an acquisition on the channels that you enable with niScope_ConfigureVertical. The digitizer acquires waveforms for the enabled channels concurrently. You use niScope_AcquisitionStatus to determine when the acquisition is complete. You must call this function separately for each enabled channel to obtain the waveforms.

You can call niScope_ReadWaveform instead of niScope_InitiateAcquisition. niScope_ReadWaveform starts an acquisition on all enabled channels, waits for the acquisition to complete, and returns the waveform for the channel you specify. Call this function to obtain the waveforms for each of the remaining channels.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel|ViConstString|<p>The channel to configure. For more information, refer to Channel String Syntax. </p><p>Default Value: "0"</p>|
|waveformSize|ViInt32|The number of elements to insert into the **waveform** array.|
|*Output*|||
|Name|Type|Description|
|waveform|ViReal64[]|<p>Returns the waveform that the digitizer acquires. </p><p>Units: volts</p><p>Notes:<br>If the digitizer cannot sample a point in the waveform, this function returns an error.</p>|
|actualPoints|ViInt32\*|Indicates the actual number of points the function placed in the **waveform** array.|
|initialX|ViReal64\*|<p>Indicates the time of the first point in the **waveform** array relative to the Reference Position. </p><p>Units: seconds</p><p>For example, if the digitizer acquires the first point in the **waveform** array 1 second before the trigger, this parameter returns the value –1.0. If the acquisition of the first point occurs at the same time as the trigger, this parameter returns the value 0.0.</p>|
|xIncrement|ViReal64\*|<p>Indicates the length of time between points in the **waveform** array. </p><p>Units: seconds</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_FetchWaveformMeasurement**
## **C Function Prototype**
ViStatus niScope\_FetchWaveformMeasurement (ViSession vi, ViConstString channel, ViInt32 measFunction, ViReal64\* measurement);
## **Purpose**

|![](notes.png)|<p>**Notes**  This function is included for compliance with the IviScope Class Specification. </p><p>You can use niScope_ReadWaveformMeasurement instead of this function. niScope_ReadWaveformMeasurement starts an acquisition on all enabled channels, waits for the acquisition to complete, obtains a waveform measurement on the specified channel, and returns the waveform for the specified channel. Call this function separately to obtain any other waveform measurements on a specific channel.</p>|
| :- | :- |
Configure the appropriate reference levels before calling this function. You can configure the low, mid, and high references by setting the following attributes:

NISCOPE_ATTR_MEAS_HIGH_REF 
NISCOPE_ATTR_MEAS_LOW_REF 
NISCOPE_ATTR_MEAS_MID_REF
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel|ViConstString|<p>The channel to configure. For more information, refer to Channel String Syntax. </p><p>Default Value: "0"</p>|
|measFunction|ViInt32|Characteristic of the acquired waveform to be measured.|
|*Output*|||
|Name|Type|Description|
|measurement|ViReal64\*|The measured value.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetChannelName**
## **C Function Prototype**
ViStatus niScope\_GetChannelName (ViSession vi, ViInt32 index, ViInt32 bufferSize, ViChar[] channelString);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Returns the channel string that is in the channel table at an index you specify. Not applicable to National Instruments digitizers.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|index|ViInt32|A 1-based index into the channel table.|
|bufferSize|ViInt32|<p>Passes the number of bytes in the ViChar array you specify for the **description** parameter. </p><p>If the error description, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies BufferSize - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the Buffer Size is 4, the function places "123" into the buffer and returns 7.</p><p>If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value.</p>|
|*Output*|||
|Name|Type|Description|
|channelString|ViChar[]|Returns the channel string that is in the channel table at the index you specify. Do not modify the contents of the channel string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetNextCoercionRecord**
## **C Function Prototype**
ViStatus niScope\_GetNextCoercionRecord (ViSession vi, ViInt32 bufferSize, ViChar[] record);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Returns the coercion information associated with the IVI session. This function retrieves and clears the oldest instance in which the instrument driver coerced a value you specified to another value.

If you set NISCOPE_ATTR_RECORD_COERCIONS to VI\_TRUE, NI-SCOPE keeps a list of all coercions it makes on ViInt32 or ViReal64 values that you pass to instrument driver functions. Use this function to retrieve information from that list.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|bufferSize|ViInt32|<p>Passes the number of bytes in the ViChar array you specify for the Description parameter. </p><p>If the error description, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **bufferSize** – 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the **bufferSize** is 4, the function places "123" into the buffer and returns 7. </p><p>If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value. </p><p>If you pass 0, you can pass VI\_NULL for the Description buffer parameter.</p>|
|*Output*|||
|Name|Type|Description|
|record|ViChar[]|Returns the next coercion record for the IVI session. If there are no coercions records, the function returns an empty string. The buffer must contain at least as many elements as the value you specify with the **bufferSize** parameter.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetNextInterchangeWarning**
## **C Function Prototype**
ViStatus niScope\_GetNextInterchangeWarning (ViSession vi, ViInt32 bufferSize, ViChar[] interchangeWarning);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Returns the interchangeability warnings associated with the IVI session. It retrieves and clears the oldest instance in which the class driver recorded an interchangeability warning. Interchangeability warnings indicate that using your application with a different instrument might cause different behavior. 

Use this function to retrieve interchangeability warnings. The driver performs interchangeability checking when NISCOPE_ATTR_INTERCHANGE_CHECK is set to VI\_TRUE. The function returns an empty string in the **interchangeWarning** parameter if no interchangeability warnings remain for the session.

In general, the instrument driver generates interchangeability warnings when an attribute that affects the behavior of the instrument is in a state that you did not specify.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|bufferSize|ViInt32|<p>Passes the number of bytes in the ViChar array you specify for the **Description** parameter. </p><p>If the error description, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **bufferSize**; – 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the Buffer Size is 4, the function places "123" into the buffer and returns 7.</p><p>If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value.</p><p>If you pass 0, you can pass VI\_NULL for the Description buffer parameter.</p>|
|*Output*|||
|Name|Type|Description|
|interchangeWarning|ViChar[]|Returns the next interchange warning for the IVI session. If there are no interchange warnings, the function returns an empty string. The buffer must contain at least as many elements as the value you specify with the **bufferSize** parameter.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_IsInvalidWfmElement**
## **C Function Prototype**
ViStatus niScope\_IsInvalidWfmElement (ViSession vi, ViReal64 elementValue, ViBoolean\* isInvalid);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Determines whether a value you pass from the waveform array is invalid. After the read and fetch waveform functions execute, each element in the waveform array contains either a voltage or a value indicating that the instrument could not sample a voltage.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|elementValue|ViReal64|Pass one of the values from the waveform array returned by the read and fetch waveform functions.|
|*Output*|||
|Name|Type|Description|
|isInvalid|ViBoolean\*|<p>Returns whether the element value is a valid voltage or a value indicating that the digitizer could not sample a voltage.</p><p>Return values:</p><p>VI\_TRUE—The element value indicates that the instrument could not sample the voltage.<br>VI\_FALSE—The element value is a valid voltage.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ReadWaveform**
## **C Function Prototype**
ViStatus niScope\_ReadWaveform (ViSession vi, ViConstString channel, ViInt32 waveformSize, ViInt32 maxtime, ViReal64[] waveform, ViInt32\* actualPoints, ViReal64\* initialX, ViReal64\* xIncrement);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Initiates an acquisition on the channels that you enable with niScope_ConfigureVertical. This function then waits for the acquisition to complete and returns the waveform for the channel you specify. Call niScope_FetchWaveform to obtain the waveforms for each of the remaining enabled channels without initiating another acquisition.

Use niScope_ActualRecordLength to determine the required size for the **waveform** array.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel|ViConstString|<p>The channel to configure. For more information, refer to Channel String Syntax. </p><p>Default Value: "0"</p>|
|waveformSize|ViInt32|The number of elements to insert into the **waveform** array.|
|maxtime|ViInt32|<p>Pass the maximum length of time in which to allow the read waveform operation to complete. </p><p>If the operation does not complete within this time interval, the function returns the **NISCOPE\_ERROR\_MAX\_TIME\_EXCEEDED** error code. When this occurs, you can call niScope_Abort to cancel the read waveform operation and return the digitizer to the idle state.</p><p>Units: milliseconds</p><p>Other Defined Values<br>NISCOPE\_VAL\_MAX\_TIME\_NONE <br>NISCOPE\_VAL\_MAX\_TIME\_INFINITE</p>|
|*Output*|||
|Name|Type|Description|
|waveform|ViReal64[]|Returns the waveform that the digitizer acquires.<br>Units: volts|
|actualPoints|ViInt32\*|Indicates the actual number of points the function placed in the **waveform** array.|
|initialX|ViReal64\*|<p>Indicates the time of the first point in the **waveform** array relative to the Reference Position. </p><p>Units: seconds</p><p>For example, if the digitizer acquires the first point in the **waveform** array 1 second before the trigger, this parameter returns the value –1.0. If the acquisition of the first point occurs at the same time as the trigger, this parameter returns the value 0.0.</p>|
|xIncrement|ViReal64\*|<p>Indicates the length of time between points in the **waveform** array. </p><p>Units: seconds</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ReadWaveformMeasurement**
## **C Function Prototype**
ViStatus niScope\_ReadWaveformMeasurement (ViSession vi, ViConstString channel, ViInt32 measFunction, ViInt32 maxTime, ViReal64\* measurement);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Initiates a new waveform acquisition and returns a specified waveform measurement from a specific channel.

This function initiates an acquisition on the channels that you enable with the niScope_ConfigureVertical function. It then waits for the acquisition to complete, obtains a waveform measurement on the channel you specify, and returns the measurement value. You specify a particular measurement type, such as rise time, frequency, or voltage peak-to-peak. 

You can call the niScope_FetchWaveformMeasurement function separately to obtain any other waveform measurement on a specific channel without initiating another acquisition. 

You must configure the appropriate reference levels before calling this function. Configure the low, mid, and high references by calling niScope_ConfigureRefLevels or by setting the following attributes:

NISCOPE_ATTR_MEAS_HIGH_REF 
NISCOPE_ATTR_MEAS_LOW_REF 
NISCOPE_ATTR_MEAS_MID_REF
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel|ViConstString|<p>The channel to configure. For more information, refer to Channel String Syntax. </p><p>Default Value: "0"</p>|
|measFunction|ViInt32|The scalar measurement to perform.|
|maxTime|ViInt32|<p>Pass the maximum length of time in which to allow the read waveform operation to complete. </p><p>If the operation does not complete within this time interval, the function returns the **NISCOPE\_ERROR\_MAX\_TIME\_EXCEEDED** error code. When this occurs, you can call niScope_Abort to cancel the read waveform operation and return the digitizer to the idle state.</p><p>Units: milliseconds</p>|
|*Output*|||
|Name|Type|Description|
|measurement|ViReal64\*|The measured value.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ResetInterchangeCheck**
## **C Function Prototype**
ViStatus niScope\_ResetInterchangeCheck (ViSession vi);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
When developing a complex test system that consists of multiple test modules, it is generally a good idea to design the test modules so that they can run in any order. To do so requires ensuring that each test module completely configures the state of each instrument it uses.

If a particular test module does not completely configure the state of an instrument, the state of the instrument depends on the configuration from a previously executed test module. 
If you execute the test modules in a different order, the behavior of the instrument and therefore the entire test module is likely to change.

This change in behavior is generally instrument-specific and represents an interchangeability problem. You can use this function to test for such cases. After you call this function, the interchangeability checking algorithms in the specific driver ignore all previous configuration operations. 
By calling this function at the beginning of a test module, you can determine whether the test module has dependencies on the operation of previously executed test modules. 

This function does not clear the interchangeability warnings from the list of previously recorded interchangeability warnings. If you want to guarantee that niScope_GetNextInterchangeWarning only returns those interchangeability warnings that are generated after calling this function, you must clear the list of interchangeability warnings.

You can clear the interchangeability warnings list by repeatedly calling niScope_GetNextInterchangeWarning until no more interchangeability warnings are returned. If you are not interested in the content of those warnings, you can call niScope_ClearInterchangeWarnings.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_SendSWTrigger**
## **C Function Prototype**
ViStatus niScope\_SendSWTrigger (ViSession vi);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification. Consider using niScope_SendSoftwareTriggerEdge instead.|
| :- | :- |
Sends a command to trigger the digitizer. Call this function after you call niScope_ConfigureTriggerSoftware.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

