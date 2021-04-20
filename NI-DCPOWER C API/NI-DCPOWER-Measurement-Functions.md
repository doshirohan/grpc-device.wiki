# Measurement Functions
  - [**niDCPower\_ConfigureApertureTime**](#niDCPower_ConfigureApertureTime)
  - [**niDCPower\_ConfigureAutoZero**](#niDCPower_ConfigureAutoZero)
  - [**niDCPower\_ConfigurePowerLineFrequency**](#niDCPower_ConfigurePowerLineFrequency)
  - [**niDCPower\_ConfigureSense**](#niDCPower_ConfigureSense)
  - [**niDCPower\_Measure**](#niDCPower_Measure)
  - [**niDCPower\_MeasureMultiple**](#niDCPower_MeasureMultiple)
  - [**niDCPower\_FetchMultiple**](#niDCPower_FetchMultiple)
  - [**niDCPower\_QueryInCompliance**](#niDCPower_QueryInCompliance)
  - [**niDCPower\_QueryOutputState**](#niDCPower_QueryOutputState)
# **niDCPower\_ConfigureApertureTime**
ViStatus niDCPower\_ConfigureApertureTime(ViSession vi, ViConstString channelName, ViReal64 apertureTime, ViInt32 units);
## **Purpose**
Configures the aperture time on the specified channel(s).

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
The supported values depend on the **units**. Refer to the *Aperture Time* topic for your device in the *NI DC Power Supplies and SMUs Help* for more information. In general, devices support discrete **apertureTime** values, and if you configure **apertureTime** to some unsupported value, NI-DCPower coerces it up to the next supported value.

Refer to the *Measurement Configuration and Timing* or *DC Noise Rejection* topic for your device in the *NI DC Power Supplies and SMUs Help* for more information about how to configure your measurements.

**Related Topics:**

[Aperture Time](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Aperture.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|apertureTime|ViReal64|Specifies the aperture time. Refer to the *Aperture Time* topic for your device in the *NI DC Power Supplies and SMUs Help* for more information. |
|units|ViInt32|Specifies the units for **apertureTime**.<br><br>**Defined Values**: |

|NIDCPOWER\_VAL\_SECONDS (1028)|Specifies seconds.|
| :- | :- |
|NIDCPOWER\_VAL\_POWER\_LINE\_CYCLES (1029)|Specifies Power Line Cycles.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureAutoZero**
ViStatus niDCPower\_ConfigureAutoZero(ViSession vi, ViConstString channelName, ViInt32 autoZero);
## **Purpose**
Configures auto zero for the device.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
Refer to the [NI PXI-4132 Auto Zero](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4132_AutoZero.html'\)) and [NI PXI-4132 Measurement Configuration and Timing ](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4132_MeasureConfigTiming.html'\))topics in the *NI DC Power Supplies and SMUs Help* for more information about how to configure your measurements. 

**Related Topics:**

[Auto Zero](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/AutoZero.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|autoZero|ViInt32|Specifies the auto-zero setting. Refer to the *Measurement Configuration and Timing* topic and the *Auto Zero* topic for your device for more information about how to configure your measurements.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_OFF (0)|Disables auto-zero.|
| :- | :- |
|NIDCPOWER\_VAL\_ONCE (1024)|Makes zero conversions following the first measurement after initiating the channel(s). Channels use these zero conversions for the preceding measurement and future measurements until they are reinitiated.|
|NIDCPOWER\_VAL\_ON (1)|Makes zero conversions for every measurement. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePowerLineFrequency**
ViStatus niDCPower\_ConfigurePowerLineFrequency(ViSession vi, ViReal64 powerLineFrequency);
## **Purpose**
Specifies the power line frequency for all channels in the session. NI-DCPower uses this value to select a timebase for setting the [niDCPower_ConfigureApertureTime](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureApertureTime.html'\)) function in power line cycles (PLCs).

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
Refer to the *Measurement Configuration and Timing* topic for your device in the *NI DC Power Supplies and SMUs Help* for more information about how to configure your measurements.

**Related Topics:**

[Measurement Noise Rejection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/NoiseRejectMeasure.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|powerLineFrequency|ViReal64|Specifies the power line frequency in hertz for specified channel(s). NI-DCPower uses this value to select a timebase for the [NIDCPOWER_ATTR_APERTURE_TIME](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_APERTURE_TIME.html'\)) attribute. Refer to the *Measurement Configuration and Timing* topic for your device for more information about how to configure your measurements.|

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Set this parameter to the frequency of the AC power line.|
| :- | :- |

|||**Defined Values**: |
| :- | :- | :- |

|NIDCPOWER\_VAL\_50\_HERTZ (50.0) |Specifies 50 Hz.|
| :- | :- |
|NIDCPOWER\_VAL\_60\_HERTZ (60.0)|Specifies 60 Hz.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureSense**
ViStatus niDCPower\_ConfigureSense(ViSession vi, ViConstString channelName, ViInt32 sense);
## **Purpose**
Specifies whether to use [local](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm','local_and_remote_sense.html'\)) or [remote](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm','local_and_remote_sense.html'\)) sensing of the output voltage on the specified channel(s). Refer to the *Devices* topic specific to your device in the *NI DC Power Supplies and SMUs* Help for more information about sensing voltage on supported channels. 

**Related Topics:**

[Local and Remote Sense](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4112_LocalAndRemoteSense.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|sense|ViInt32|Specifies local or remote sensing on the specified channel(s).<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_LOCAL (1008)|Local sensing|
| :- | :- |
|NIDCPOWER\_VAL\_REMOTE (1009)|Remote sensing|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_Measure**
ViStatus niDCPower\_Measure(ViSession vi, ViConstString channelName, ViInt32 measurementType, ViReal64 \*measurement)
## **Purpose**
Returns the measured value of either the voltage or current on the specified output channel. Each call to this function blocks other function calls until the hardware returns the **measurement**. To measure multiple output channels, use the [niDCPower_MeasureMultiple](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_MeasureMultiple.html'\)) function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the output channel to measure. Only one measurement at a time may be made with the niDCPower\_Measure function. Use the [niDCPower_MeasureMultiple](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_MeasureMultiple.html'\)) function to measure multiple channels or measurement types. </p><p>Specify the channel using the form PXI1Slot3/0, where PXI1Slot3 is the instrument resource name and 0 is the channel.</p>|
|measurementType|ViInt32|Specifies whether a voltage or current value is measured. <br><br>**Defined Values**: |

|NIDCPOWER\_VAL\_MEASURE\_VOLTAGE (1)|The instrument measures voltage.|
| :- | :- |
|NIDCPOWER\_VAL\_MEASURE\_CURRENT (0)|The instrument measures current.|

||||
| :- | :- | :- |
|*Output*|||
|Name|Type|Description|
|measurement|ViReal64\*|Returns the value of the measurement, either in volts for voltage or amps for current.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_MeasureMultiple**
ViStatus niDCPower\_MeasureMultiple(ViSession vi, ViConstString channelName, ViReal64 voltageMeasurements[], ViReal64 currentMeasurements[]);
## **Purpose**
Returns arrays of the measured voltage and current values on the specified output channel(s). Each call to this function blocks other function calls until the measurements are returned from the device. The order of the measurements returned in the array corresponds to the order on the specified output channel(s). 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|*Output*|||
|Name|Type|Description|
|voltageMeasurements|ViReal64[]|Returns an array of voltage measurements. The measurements in the array are returned in the same order as the channels specified in **channelName**. Ensure that sufficient space has been allocated for the returned array.|
|currentMeasurements|ViReal64[]|Returns an array of current measurements. The measurements in the array are returned in the same order as the channels specified in **channelName**. Ensure that sufficient space has been allocated for the returned array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_FetchMultiple**
ViStatus niDCPower\_FetchMultiple(ViSession vi, ViConstString channelName, ViReal64 timeout, ViInt32 count, ViReal64 voltageMeasurements[], ViReal64 currentMeasurements[], ViBoolean inCompliance[], ViInt32\* actualCount);
## **Purpose**
Returns an array of voltage measurements, an array of current measurements, and an array of compliance measurements that were previously taken and are stored in the NI-DCPower buffer. This function should not be used when the [NIDCPOWER_ATTR_MEASURE_WHEN](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_MEASURE_WHEN.html'\)) attribute is set to NIDCPOWER\_VAL\_ON\_DEMAND. You must first call [niDCPower_InitiateWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitiateWithChannels.html'\)) before calling this function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
Refer to the [Acquiring Measurements](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/AcquiringMeasurements.html'\)) and [Compliance](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/compliance.html'\)) topics in the *NI DC Power Supplies and SMUs Help* for more information about configuring this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|timeout|ViReal64|Specifies the maximum time allowed for this function to complete, in seconds. If the function does not complete within this time interval, NI-DCPower returns an error.|

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  When setting the timeout interval, ensure you take into account any triggers so that the timeout interval is long enough for your application.|
| :- | :- |

||||
| :- | :- | :- |
|count|ViInt32|Specifies the number of measurements to fetch. |
|*Output*|||
|Name|Type|Description|
|voltageMeasurements|ViReal64[]|Returns an array of voltage measurements. Ensure that sufficient space has been allocated for the returned array.|
|currentMeasurements|ViReal64[]|Returns an array of current measurements. Ensure that sufficient space has been allocated for the returned array. |
|inCompliance|ViBoolean[]|Returns an array of Boolean values indicating whether the output was in compliance at the time the measurement was taken. Ensure that sufficient space has been allocated for the returned array. |
|actualCount|ViInt32\*|Indicates the number of measured values actually retrieved from the specified channel. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_QueryInCompliance**
ViStatus niDCPower\_QueryInCompliance(ViSession vi, ViConstString channelName, ViBoolean \*inCompliance);
## **Purpose**
Queries the specified output channel to determine if it is operating at the [compliance](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'compliance.html'\)) limit.

The compliance limit is the current limit when the output function is set to NIDCPOWER\_VAL\_DC\_VOLTAGE. If the output is operating at the compliance limit, the output reaches the current limit before the desired voltage level. Refer to the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)) function and the [niDCPower_ConfigureCurrentLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureCurrentLimit.html'\)) function for more information about output function and current limit, respectively. 

The compliance limit is the voltage limit when the output function is set to NIDCPOWER\_VAL\_DC\_CURRENT. If the output is operating at the compliance limit, the output reaches the voltage limit before the desired current level. Refer to the niDCPower\_ConfigureOutputFunction function and the [niDCPower_ConfigureVoltageLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureVoltageLimit.html'\)) function for more information about output function and voltage limit, respectively.

**Related Topics:**

[Compliance](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/compliance.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the output channel to query. Compliance status can only be queried for one channel at a time. </p><p>Specify the channel using the form PXI1Slot3/0, where PXI1Slot3 is the instrument resource name and 0 is the channel.</p>|
|*Output*|||
|Name|Type|Description|
|inCompliance|ViBoolean\*|Returns whether the specified output channel is in compliance.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_QueryOutputState**
ViStatus niDCPower\_QueryOutputState(ViSession vi, ViConstString channelName, ViInt32 outputState, ViBoolean \*inState);
## **Purpose**
Queries the specified output channel to determine if the output channel is currently in the state specified by **outputState**.

**Related Topics:**

[Compliance](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/compliance.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the output channel to query. The output state may only be queried for one channel at a time. </p><p>Specify the channel using the form PXI1Slot3/0, where is the instrument resource name and 0 is the channel.</p>|
|outputState|ViInt32|Specifies the output state of the output channel that is being queried. <br><br>**Defined Values**:|

|NIDCPOWER\_VAL\_OUTPUT\_CONSTANT\_VOLTAGE (0)|The device maintains a constant voltage by adjusting the current.|
| :- | :- |
|NIDCPOWER\_VAL\_OUTPUT\_CONSTANT\_CURRENT (1)|The device maintains a constant current by adjusting the voltage.|

||||
| :- | :- | :- |
|*Output*|||
|Name|Type|Description|
|inState|ViBoolean\*|Returns whether the specified output channel is in the specified output state.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

