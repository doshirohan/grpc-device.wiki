# Calibration Functions
  - [**niDCPower\_CalSelfCalibrate**](#niDCPower_CalSelfCalibrate)
  - [**niDCPower\_InitExtCal**](#niDCPower_InitExtCal)
  - [**niDCPower\_CloseExtCal**](#niDCPower_CloseExtCal)
  - [**niDCPower\_CalAdjustVoltageLevel**](#niDCPower_CalAdjustVoltageLevel)
  - [**niDCPower\_CalAdjustVoltageMeasurement**](#niDCPower_CalAdjustVoltageMeasurement)
  - [**niDCPower\_CalAdjustCurrentLimit**](#niDCPower_CalAdjustCurrentLimit)
  - [**niDCPower\_CalAdjustCurrentMeasurement**](#niDCPower_CalAdjustCurrentMeasurement)
  - [**niDCPower\_CalAdjustOutputResistance**](#niDCPower_CalAdjustOutputResistance)
  - [**niDCPower\_CalAdjustResidualVoltageOffset**](#niDCPower_CalAdjustResidualVoltageOffset)
  - [**niDCPower\_CalAdjustResidualCurrentOffset**](#niDCPower_CalAdjustResidualCurrentOffset)
  - [**niDCPower\_ConnectInternalReference**](#niDCPower_ConnectInternalReference)
  - [**niDCPower\_CalAdjustInternalReference**](#niDCPower_CalAdjustInternalReference)
  - [**niDCPower\_ChangeExtCalPassword**](#niDCPower_ChangeExtCalPassword)
  - [**niDCPower\_GetExtCalRecommendedInterval**](#niDCPower_GetExtCalRecommendedInterval)
  - [**niDCPower\_GetExtCalLastDateAndTime**](#niDCPower_GetExtCalLastDateAndTime)
  - [**niDCPower\_GetSelfCalLastDateAndTime**](#niDCPower_GetSelfCalLastDateAndTime)
  - [**niDCPower\_GetCalUserDefinedInfoMaxSize**](#niDCPower_GetCalUserDefinedInfoMaxSize)
  - [**niDCPower\_SetCalUserDefinedInfo**](#niDCPower_SetCalUserDefinedInfo)
  - [**niDCPower\_GetCalUserDefinedInfo**](#niDCPower_GetCalUserDefinedInfo)
  - [**niDCPower\_ReadCurrentTemperature**](#niDCPower_ReadCurrentTemperature)
  - [**niDCPower\_GetExtCalLastTemp**](#niDCPower_GetExtCalLastTemp)
  - [**niDCPower\_GetSelfCalLastTemp**](#niDCPower_GetSelfCalLastTemp)
# **niDCPower\_CalSelfCalibrate**
ViStatus niDCPower\_CalSelfCalibrate(ViSession vi, ViConstString channelName);
## **Purpose**
Performs a self-calibration upon the specified channel(s).

This function disables the output, performs several internal calculations, and updates calibration values. The updated calibration values are written to the device hardware if the NIDCPOWER\_ATTR\_SELF\_CALIBRATION\_PERSISTENCE attribute is set to NIDCPOWER\_VAL\_WRITE\_TO\_EEPROM. Refer to the [NIDCPOWER_ATTR_SELF_CALIBRATION_PERSISTENCE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_SELF_CALIBRATION_PERSISTENCE.html'\)) attribute topic for more information about the settings for this attribute.

For the PXIe-4147 and PXIe-4162/4163, you must specify all channels of the instrument with the **channelName** input. You cannot self-calibrate a subset of channels for these instruments.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function calls the [niDCPower_ResetWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ResetWithChannels.html'\)) function, which puts the device configuration into the default state without changing the NIDCPOWER\_ATTR\_SELF\_CALIBRATION\_PERSISTENCE attribute.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
**Related Topics:**

[Self-Calibration](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/SelfCal.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_InitExtCal**
ViStatus niDCPower\_InitExtCal(ViRsrc resourceName, ViConstString password, ViSession \*vi);
## **Purpose**
If **password** is valid, this function creates a new IVI instrument driver session to the device specified in **resourceName** and returns an instrument handle you use to identify the device in all subsequent NI-DCPower function calls. This function also sends initialization commands to set the device to the state necessary for the operation of NI-DCPower.

Opening a calibration session always performs a reset. Refer to the calibration procedure for the device you are calibrating for detailed instructions on the appropriate use of this function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function and the sessions is creates do not support fully qualified channel names.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|ViRsrc|Specifies the **resourceName** assigned by Measurement & Automation Explorer (MAX), for example "PXI1Slot3" where "PXI1Slot3" is an instrument's **resourceName**. **resourceName** can also accept a logical IVI name for a device.|
|password|ViConstString|Specifies the **password** for opening a calibration session. The initial password is factory configured to "NI". **password** can be a maximum of four alphanumeric characters.|
|*Output*|||
|Name|Type|Description|
|vi|ViSession\*|Returns a handle that you use to identify the session in all subsequent NI-DCPower function calls.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CloseExtCal**
ViStatus niDCPower\_CloseExtCal(ViSession vi, ViInt32 action);
## **Purpose**
Closes the session specified in **vi** and deallocates the resources that NI-DCPower reserved for calibration. Refer to the calibration procedure for the device you are calibrating for detailed instructions on the appropriate use of this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument calibration session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) function.|
|action|ViInt32|<p>Specifies how to use the calibration values from this session as the session is closed. </p><p>**Defined Values**: </p>|

|NIDCPOWER\_VAL\_COMMIT (1002)|The new calibration constants are stored in the EEPROM.|
| :- | :- |
|NIDCPOWER\_VAL\_CANCEL (1001)|The old calibration constants are kept, and the new ones are discarded.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CalAdjustVoltageLevel**
ViStatus niDCPower\_CalAdjustVoltageLevel(ViSession vi,ViConstString channelName, ViReal64 range, ViUInt32 numberOfMeasurements, ViReal64 requestedOutputs[], ViReal64 measuredOutputs[]);
## **Purpose**
Calculates the calibration constants for the voltage level for the specified output channel. This function compares the array in **requestedOutputs** to the array in **measuredOutputs** and calculates the calibration constants for the voltage level of the output channel. Refer to the calibration procedure of the device you are calibrating for detailed instructions on the appropriate use of this function. This function can be called only in an external calibration session.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument calibration session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) function.|
|channelName|ViConstString|Specifies the output channel to which these calibration settings apply.|
|range|ViReal64|Specifies the range to calibrate with these settings. Only one channel at a time may be calibrated.|
|numberOfMeasurements|ViUInt32|Specifies the number of elements in **requestedOutputs** and **measuredOutputs**.|
|requestedOutputs|ViReal64[]|Specifies an array of the output values requested in the [niDCPower_ConfigureVoltageLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureVoltageLevel.html'\)) function.|
|measuredOutputs|ViReal64[]|Specifies an array of the output values measured by an external precision digital multimeter.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CalAdjustVoltageMeasurement**
ViStatus niDCPower\_CalAdjustVoltageMeasurement(ViSession vi, ViConstString channelName, ViReal64 range, ViUInt32 numberOfMeasurements, ViReal64 reportedOutputs[], ViReal64 measuredOutputs[]);
## **Purpose**
Calculates the calibration constants for the voltage measurements returned by the [niDCPower_Measure](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_Measure.html'\)) function for the specified output channel. This function compares the array in **reportedOutputs** to the array in **measuredOutputs** and calculates the calibration constants for the voltage measurements returned by the niDCPower\_Measure function. Refer to the calibration procedure for the device you are calibrating for detailed instructions on the appropriate use of this function. This function can only be called in an external calibration session.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument calibration session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) function.|
|channelName|ViConstString|Specifies the channel name to which these calibration settings apply.|
|range|ViReal64|Specifies the range to calibrate with these settings. Only one channel at a time may be calibrated.|
|numberOfMeasurements|ViUInt32|Specifies the number of elements in **reportedOutputs** and **measuredOutputs**.|
|reportedOutputs|ViReal64[]|Specifies an array of the output values that were returned by the [niDCPower_Measure](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_Measure.html'\)) function.|
|measuredOutputs|ViReal64[]|Specifies an array of the output values measured by an external precision digital multimeter.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CalAdjustCurrentLimit**
ViStatus niDCPower\_CalAdjustCurrentLimit(ViSession vi, ViConstString channelName, ViReal64 range, ViUInt32 numberOfMeasurements, ViReal64 requestedOutputs[], ViReal64 measuredOutputs[]);
## **Purpose**
Calculates the calibration constants for the current limit for the specified output channel and range. This function compares the array in **requestedOutputs** to the array in **measuredOutputs** and calculates the calibration constants for the current limit returned by the device. Refer to the calibration procedure for the device you are calibrating for detailed instructions on the appropriate use of this function. This function can only be called from an external calibration session. 

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument calibration session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) function.|
|channelName|ViConstString|Specifies the channel name to which these calibration settings apply.|
|range|ViReal64|Specifies the range to calibrate with these settings. Only one channel at a time may be calibrated.|
|numberOfMeasurements|ViUInt32|Specifies the number of elements in **requestedOutputs** and **measuredOutputs**.|
|requestedOutputs|ViReal64[]|Specifies an array of the output values that were requested in the [niDCPower_ConfigureCurrentLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureCurrentLimit.html'\)) function.|
|measuredOutputs|ViReal64[]|Specifies an array of the output values measured by an external precision digital multimeter.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CalAdjustCurrentMeasurement**
ViStatus niDCPower\_CalAdjustCurrentMeasurement(ViSession vi, ViConstString channelName, ViReal64 range, ViUInt32 numberOfMeasurements, ViReal64 reportedOutputs[], ViReal64 measuredOutputs[]);
## **Purpose**
Calibrates the current measurements returned by the [niDCPower_Measure](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_Measure.html'\)) function for the specified output channel. This function calculates new calibration coefficients for the specified current measurement range based on the **reportedOutputs** and **measuredOutputs**. Refer to the calibration procedure for the device you are calibrating for detailed instructions about the appropriate use of this function. This function can only be called in an external calibration session. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument calibration session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) function.|
|channelName|ViConstString|Specifies the output channel name to which these calibration settings apply.|
|range|ViReal64|Specifies the range to calibrate with these settings. Only one channel at a time may be calibrated.|
|numberOfMeasurements|ViUInt32|Specifies the number of elements in **reportedOutputs** and **measuredOutputs**.|
|reportedOutputs|ViReal64[]|Specifies an array of the output values that were returned by the [niDCPower_Measure](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_Measure.html'\)) function.|
|measuredOutputs|ViReal64[]|Specifies an array of the output values measured by an external precision digital multimeter.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CalAdjustOutputResistance**
ViStatus niDCPower\_CalAdjustOutputResistance(ViSession vi, ViConstString channelName, ViUInt32 numberOfValues, ViReal64 requestedOutputs[], ViReal64 measuredOutputs[]); 
## **Purpose**
Compares the array in **requestedOutputs** to the array in **measuredOutputs** and calculates the calibration constants for the output resistance of the specified channel. Refer to the calibration procedure for the device you are calibrating for detailed instructions on the appropriate use of this function. This function can only be called from an external calibration session. 

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument calibration session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) function.|
|channelName|ViConstString|Specifies the output channel name to which these calibration settings apply. Only one channel at a time can be calibrated.|
|numberOfValues|ViUInt32|Specifies the number of elements in **requestedOutputs** and **measuredOutputs**.|
|requestedOutputs|ViReal64[]|Specifies an array of the output values that were requested in the [niDCPower_ConfigureOutputResistance](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureOutputResistance.html'\)) function.|
|measuredOutputs|ViReal64[]|Specifies an array of the output values measured by an external precision digital multimeter.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CalAdjustResidualVoltageOffset**
ViStatus niDCPower\_CalAdjustResidualVoltageOffset(ViSession vi, ViConstString channelName);
## **Purpose**
Calculates the calibration constants for the residual voltage offsets for the specified output channel. Residual offsets account for minor offset effects on the device that lie outside of the self-calibration circuitry. These offsets can include multiplexer input offsets and leakage effects from internal switching.

This function requires that the output be shorted prior to it being invoked.

Refer to the calibration procedure for the device you are calibrating for detailed instructions on the appropriate use of this function. This function can be called only in an external calibration session.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CalAdjustResidualCurrentOffset**
ViStatus niDCPower\_CalAdjustResidualCurrentOffset(ViSession vi, ViConstString channelName);
## **Purpose**
Calculates the calibration constants for the residual current offsets for the specified output channel. Residual offsets account for minor offset effects on the device that lie outside of the self-calibration circuitry. These offsets can include multiplexer input offsets and leakage effects from internal switching.

This function requires that the output be open prior to it being invoked.

Refer to the calibration procedure for the device you are calibrating for detailed instructions on the appropriate use of this function. This function can be called only in an external calibration session.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConnectInternalReference**
ViStatus niDCPower\_ConnectInternalReference(ViSession vi, ViInt32 internalReference); 
## **Purpose**
Routes the internal reference to the calibration pin in preparation for adjustment. Refer to the calibration procedure for the device you are calibrating for detailed instructions on the appropriate use of this function. This function can only be called from an external calibration session. 

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|internalReference|ViInt32|Specifies the internal reference to be connected to the calibration pin.<br><br>**Defined Values**: |

|NIDCPOWER\_VAL\_INTERNAL\_REFERENCE\_5V (1054)|Calibration pin connected to 5 V internal reference.|
| :- | :- |
|NIDCPOWER\_VAL\_INTERNAL\_REFERENCE\_100KOHM (1055)|Calibration pin connected to 100 kΩ internal reference.|
|NIDCPOWER\_VAL\_INTERNAL\_REFERENCE\_GROUND (1056)|Calibration pin connected to ground reference.|
|NIDCPOWER\_VAL\_INTERNAL\_REFERENCE\_NONE (1057)|Calibration pin disconnected from internal reference.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CalAdjustInternalReference**
ViStatus niDCPower\_CalAdjustInternalReference(ViSession vi, ViInt32 internalReference, ViReal64 internalReferenceValue); 
## **Purpose**
Programs the adjusted reference value to the device. Refer to the calibration procedure for the device you are calibrating for detailed instructions on the appropriate use of this function. This function can only be called from an external calibration session. 

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|internalReference|ViInt32|Specifies the internal reference to be adjusted.<br><br>**Defined Values**: |

|NIDCPOWER\_VAL\_INTERNAL\_REFERENCE\_5V (1054)|Calibration pin connected to 5 V internal reference.|
| :- | :- |
|NIDCPOWER\_VAL\_INTERNAL\_REFERENCE\_100KOHM (1055)|Calibration pin connected to 100 kΩ internal reference.|

||||
| :- | :- | :- |
|internalReferenceValue|ViReal64|Specifies the updated value of the internal reference that will be programmed to the device.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ChangeExtCalPassword**
ViStatus niDCPower\_ChangeExtCalPassword(ViSession vi, ViConstString oldPassword, ViConstString newPassword);
## **Purpose**
Changes the **password** that is required to initialize an external calibration session. The **password** can be a maximum of four alphanumeric characters. If you call this function in a session, **password** is changed immediately. If you call this function in an external calibration session, **password** is changed only after you close the session using the [niDCPower_CloseExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_CloseExtCal.html'\)) function with **action** set to NIDCPOWER\_VAL\_COMMIT.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function can only be used in a session initialized to a single instrument.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) or [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|oldPassword|ViConstString|Specifies the previous password used to protect the calibration values.|
|newPassword|ViConstString|Specifies the new password to use to protect the calibration values.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_GetExtCalRecommendedInterval**
ViStatus niDCPower\_GetExtCalRecommendedInterval(ViSession vi, ViInt32 \*months);
## **Purpose**
Returns the recommended maximum interval, in **months**, between external calibrations.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function can only be used in a session initialized to a single instrument.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) or [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|*Output*|||
|Name|Type|Description|
|months|ViInt32\*|Specifies the recommended maximum interval, in **months**, between external calibrations.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_GetExtCalLastDateAndTime**
ViStatus niDCPower\_GetExtCalLastDateAndTime(ViSession vi, ViInt32 \*year, ViInt32 \*month, ViInt32 \*day, ViInt32 \*hour, ViInt32 \*minute);
## **Purpose**
Returns the date and time of the last successful calibration. The time returned is 24-hour (military) local time; for example, if the device was calibrated at 2:30 PM, this function returns 14 for **hours** and 30 for **minutes**.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function can only be used in a session initialized to a single instrument.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) or [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|*Output*|||
|Name|Type|Description|
|year|ViInt32\*|Returns the **year** the device was last calibrated.|
|month|ViInt32\*|Returns the **month** in which the device was last calibrated.|
|day|ViInt32\*|Returns the **day** on which the device was last calibrated.|
|hour|ViInt32\*|Returns the **hour** (in 24-hour time) in which the device was last calibrated.|
|minute|ViInt32\*|Returns the **minute** in which the device was last calibrated.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_GetSelfCalLastDateAndTime**
ViStatus niDCPower\_GetSelfCalLastDateAndTime(ViSession vi, ViInt32 \*year, ViInt32 \*month, ViInt32 \*day, ViInt32 \*hour, ViInt32 \*minute);
## **Purpose**
Returns the date and time of the oldest successful self-calibration from among the channels in the session.

The time returned is 24-hour (military) local time; for example, if you have a session using channels 1 and 2, and a self-calibration was performed on channel 1 at 2:30 PM, and a self-calibration was performed on channel 2 at 3:00 PM on the same day, this function returns 14 for **hours** and 30 for **minutes**.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function can only be used in a session initialized to a single instrument.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) or [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|*Output*|||
|Name|Type|Description|
|year|ViInt32\*|Returns the **year** the device was last calibrated.|
|month|ViInt32\*|Returns the **month** in which the device was last calibrated.|
|day|ViInt32\*|Returns the **day** on which the device was last calibrated.|
|hour|ViInt32\*|Returns the **hour** (in 24-hour time) in which the device was last calibrated.|
|minute|ViInt32\*|Returns the **minute** in which the device was last calibrated.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_GetCalUserDefinedInfoMaxSize**
ViStatus niDCPower\_GetCalUserDefinedInfoMaxSize(ViSession vi, ViInt32\*infoSize);
## **Purpose**
Returns the maximum number of characters that can be used to store user-defined information in the device onboard EEPROM.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function can only be used in a session initialized to a single instrument.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) or [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|*Output*|||
|Name|Type|Description|
|infoSize|ViInt32\*|Returns the number of characters that can be stored in the device onboard EEPROM.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_SetCalUserDefinedInfo**
ViStatus niDCPower\_SetCalUserDefinedInfo(ViSession vi, ViConstString info);
## **Purpose**
Stores a user-defined string of characters in the device onboard EEPROM. If the string is longer than the maximum allowable size, it is truncated. This function overwrites any existing user-defined information.

If you call this function in a regular session, **info** is immediately changed. If you call this function in an external calibration session, **info** is changed only after you close the session using the [niDCPower_CloseExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_CloseExtCal.html'\)) function with **action** set to NIDCPOWER\_VAL\_COMMIT.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function can only be used in a session initialized to a single instrument.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) or [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|info|ViConstString|Specifies the string to store in the device onboard EEPROM.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_GetCalUserDefinedInfo**
ViStatus niDCPower\_GetCalUserDefinedInfo(ViSession vi, ViString info);
## **Purpose**
Returns the user-defined information in the device onboard EEPROM.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function can only be used in a session initialized to a single instrument.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) or [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|*Output*|||
|Name|Type|Description|
|info|ViString|Returns the user-defined information stored in the device onboard EEPROM.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ReadCurrentTemperature**
ViStatus niDCPower\_ReadCurrentTemperature(ViSession vi, ViReal64 \*temperature);
## **Purpose**
Returns the current onboard **temperature**, in degrees Celsius, of the device.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function can only be used in a session initialized to a single instrument.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) or [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|*Output*|||
|Name|Type|Description|
|temperature|ViReal64\*|Returns the onboard **temperature**, in degrees Celsius, of the device.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_GetExtCalLastTemp**
ViStatus niDCPower\_GetExtCalLastTemp(ViSession vi, ViReal64 \*temperature);
## **Purpose**
Returns the onboard **temperature** of the device, in degrees Celsius, during the last successful external calibration.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function can only be used in a session initialized to a single instrument.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) or [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|*Output*|||
|Name|Type|Description|
|temperature|ViReal64\*|Returns the onboard **temperature** of the device, in degrees Celsius, during the last successful external calibration.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_GetSelfCalLastTemp**
ViStatus niDCPower\_GetSelfCalLastTemp(ViSession vi, ViReal64 \*temperature);
## **Purpose**
Returns the onboard temperature of the device, in degrees Celsius, during the oldest successful self-calibration from among the channels in the session.

For example, if you have a session using channels 1 and 2, and you perform a self-calibration on channel 1 with a device temperature of 25 degrees Celsius at 2:00, and a self-calibration was performed on channel 2 at 27 degrees Celsius at 3:00 on the same day, this function returns 25 for the **temperature** parameter. 

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function can only be used in a session initialized to a single instrument.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitExtCal](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitExtCal.html'\)) or [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|*Output*|||
|Name|Type|Description|
|temperature|ViReal64\*|Returns the onboard **temperature** of the device, in degrees Celsius, during the oldest successful calibration.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

