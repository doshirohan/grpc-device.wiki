# Query Functions
  - [**niDCPower\_QueryMaxCurrentLimit**](#niDCPower_QueryMaxCurrentLimit)
  - [**niDCPower\_QueryMaxVoltageLevel**](#niDCPower_QueryMaxVoltageLevel)
  - [**niDCPower\_QueryMinCurrentLimit**](#niDCPower_QueryMinCurrentLimit)
  - [**niDCPower\_QueryLatchedOutputCutoffState**](#niDCPower_QueryLatchedOutputCutoffState)
  - [**niDCPower\_ClearLatchedOutputCutoffState**](#niDCPower_ClearLatchedOutputCutoffState)
# **niDCPower\_QueryMaxCurrentLimit**
ViStatus niDCPower\_QueryMaxCurrentLimit(ViSession vi, ViConstString channelName, ViReal64 voltageLevel, ViReal64 \*maxCurrentLimit);
## **Purpose**
Queries the maximum current limit on an output channel if the output channel is set to the specified **voltageLevel**.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the output channel to query. The maximum current limit may only be queried for one channel at a time. </p><p>Specify the channel using the form PXI1Slot3/0, where PXI1Slot3 is the instrument resource name and 0 is the channel.</p>|
|voltageLevel|ViReal64|Specifies the voltage level to use when calculating the **maxCurrentLimit**.|
|*Output*|||
|Name|Type|Description|
|maxCurrentLimit|ViReal64\*|Returns the maximum current limit that can be set with the specified **voltageLevel**.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_QueryMaxVoltageLevel**
ViStatus niDCPower\_QueryMaxVoltageLevel(ViSession vi, ViConstString channelName, ViReal64 currentLimit, ViReal64 \*maxVoltageLevel);
## **Purpose**
Queries the maximum voltage level on an output channel if the output channel is set to the specified **currentLimit**.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the output channel to query. The maximum voltage level may only be queried for one channel at a time. </p><p>Specify the channel using the form PXI1Slot3/0, where PXI1Slot3 is the instrument resource name and 0 is the channel.</p>|
|currentLimit|ViReal64|Specifies the current limit to use when calculating the **maxVoltageLevel**.|
|*Output*|||
|Name|Type|Description|
|maxVoltageLevel|ViReal64\*|Returns the maximum voltage level that can be set on an output channel with the specified **currentLimit**.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_QueryMinCurrentLimit**
ViStatus niDCPower\_QueryMinCurrentLimit(ViSession vi, ViConstString channelName, ViReal64 voltageLevel, ViReal64 \*minCurrentLimit);
## **Purpose**
Queries the minimum current limit on an output channel if the output channel is set to the specified **voltageLevel**.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the output channel to query. The minimum current limit may only be queried for one channel at a time. </p><p>Specify the channel using the form PXI1Slot3/0, where PXI1Slot3 is the instrument resource name and 0 is the channel.</p>|
|voltageLevel|ViReal64|Specifies the voltage level to use when calculating the **minCurrentLimit**.|
|*Output*|||
|Name|Type|Description|
|minCurrentLimit|ViReal64\*|Returns the minimum current limit that can be set on an output channel with the specified **voltageLevel**.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_QueryLatchedOutputCutoffState**
ViStatus niDCPower\_QueryLatchedOutputCutoffState(ViSession vi, ViConstString channelName, ViInt32 outputCutoffReason ViBoolean\* outputCutoffState);
## **Purpose**
Discovers if an output cutoff limit was exceeded for the specified reason. When an output cutoff is engaged, the output of the channel(s) is disconnected. If a limit was exceeded, the state is latched until you clear it with [niDCPower_ClearLatchedOutputCutoffState](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ClearLatchedOutputCutoffState.html'\)) or [niDCPower_ResetWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ResetWithChannels.html'\)).

**outputCutoffReason** specifies the conditions for which an output is disconnected.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|outputCutoffReason|ViInt32|Specifies which output cutoff conditions to query.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_ALL (-1)|Any output cutoff condition was met. |
| :- | :- |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_VOLTAGE\_OUTPUT\_HIGH (1)|The output exceeded the high cutoff limit for voltage output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_VOLTAGE\_OUTPUT\_LOW (2)|The output fell below the low cutoff limit for voltage output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_CURRENT\_MEASURE\_HIGH (4)|The measured current exceeded the high cutoff limit for current output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_CURRENT\_MEASURE\_LOW (8)|The measured current fell below the low cutoff limit for current output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_POSITIVE\_VOLTAGE\_CHANGE (16)|The voltage slew rate increased beyond the positive change cutoff for voltage output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_NEGATIVE\_VOLTAGE\_CHANGE (32)|The voltage slew rate decreased beyond the negative change cutoff for voltage output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_POSITIVE\_CURRENT\_CHANGE (64)|The current slew rate increased beyond the positive change cutoff for current output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_NEGATIVE\_CURRENT\_CHANGE (128)|The current slew rate decreased beyond the negative change cutoff for current output. |

||||
| :- | :- | :- |
|*Output*|||
|Name|Type|Description|
|outputCutoffState|ViBoolean\*|Specifies whether an output cutoff has engaged.<br><br>**Defined Values**: |

|VI\_TRUE|An output cutoff has engaged for the conditions in **outputCutoffReason**.|
| :- | :- |
|VI\_FALSE|No output cutoff has engaged.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ClearLatchedOutputCutoffState**
ViStatus niDCPower\_ClearLatchedOutputCutoffState(ViSession vi, ViConstString channelName, ViInt32 outputCutoffReason);
## **Purpose**
Clears the state of an output cutoff that was engaged.

To clear the state for all output cutoff reasons, use NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_ALL.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|outputCutoffReason|ViInt32|Specifies the reasons for which to clear the output cutoff state.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_ALL (-1)|Clears all output cutoff conditions. |
| :- | :- |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_VOLTAGE\_OUTPUT\_HIGH (1)|Clears cutoffs caused when the output exceeded the high cutoff limit for voltage output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_VOLTAGE\_OUTPUT\_LOW (2)|Clears cutoffs caused when the output fell below the low cutoff limit for voltage output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_CURRENT\_MEASURE\_HIGH (4)|Clears cutoffs caused when the measured current exceeded the high cutoff limit for current output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_CURRENT\_MEASURE\_LOW (8)|Clears cutoffs caused when the measured current fell below the low cutoff limit for current output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_POSITIVE\_VOLTAGE\_CHANGE (16)|Clears cutoffs caused when the voltage slew rate increased beyond the positive change cutoff for voltage output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_NEGATIVE\_VOLTAGE\_CHANGE (32)|Clears cutoffs caused when the voltage slew rate decreased beyond the negative change cutoff for voltage output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_POSITIVE\_CURRENT\_CHANGE (64)|Clears cutoffs caused when the current slew rate increased beyond the positive change cutoff for current output. |
|NIDCPOWER\_VAL\_OUTPUT\_CUTOFF\_REASON\_NEGATIVE\_CURRENT\_CHANGE (128)|Clears cutoffs caused when the voltage slew rate decreased beyond the negative change cutoff for current output. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

