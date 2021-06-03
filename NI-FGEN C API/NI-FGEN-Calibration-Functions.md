# Calibration Functions
  - [**niFgen\_InitExtCal**](#niFgen_InitExtCal)
  - [**niFgen\_CloseExtCal**](#niFgen_CloseExtCal)
  - [**niFgen\_SelfCal**](#niFgen_SelfCal)
  - [**niFgen\_InitializeAnalogOutputCalibration**](#niFgen_InitializeAnalogOutputCalibration)
  - [**niFgen\_WriteBinary16AnalogStaticValue**](#niFgen_WriteBinary16AnalogStaticValue)
  - [**niFgen\_CalAdjustMainPathPreAmpOffset**](#niFgen_CalAdjustMainPathPreAmpOffset)
  - [**niFgen\_CalAdjustMainPathPreAmpGain**](#niFgen_CalAdjustMainPathPreAmpGain)
  - [**niFgen\_CalAdjustMainPathPostAmpGainAndOffset**](#niFgen_CalAdjustMainPathPostAmpGainAndOffset)
  - [**niFgen\_CalAdjustDirectPathGain**](#niFgen_CalAdjustDirectPathGain)
  - [**niFgen\_CalAdjustMainPathOutputImpedance**](#niFgen_CalAdjustMainPathOutputImpedance)
  - [**niFgen\_CalAdjustDirectPathOutputImpedance**](#niFgen_CalAdjustDirectPathOutputImpedance)
  - [**niFgen\_InitializeOscillatorFrequencyCalibration**](#niFgen_InitializeOscillatorFrequencyCalibration)
  - [**niFgen\_CalAdjustOscillatorFrequency**](#niFgen_CalAdjustOscillatorFrequency)
  - [**niFgen\_InitializeCalADCCalibration**](#niFgen_InitializeCalADCCalibration)
  - [**niFgen\_WriteBinary16AnalogStaticValue**](#niFgen_WriteBinary16AnalogStaticValue)
  - [**niFgen\_CalAdjustADC**](#niFgen_CalAdjustADC)
  - [**niFgen\_ReadCalADC**](#niFgen_ReadCalADC)
  - [**niFgen\_InitializeFlatnessCalibration**](#niFgen_InitializeFlatnessCalibration)
  - [**niFgen\_CalAdjustFlatness**](#niFgen_CalAdjustFlatness)
  - [**niFgen\_GetSelfCalSupported**](#niFgen_GetSelfCalSupported)
  - [**niFgen\_GetSelfCalLastDateAndTime**](#niFgen_GetSelfCalLastDateAndTime)
  - [**niFgen\_GetExtCalLastDateAndTime**](#niFgen_GetExtCalLastDateAndTime)
  - [**niFgen\_GetSelfCalLastTemp**](#niFgen_GetSelfCalLastTemp)
  - [**niFgen\_GetExtCalLastTemp**](#niFgen_GetExtCalLastTemp)
  - [**niFgen\_GetExtCalRecommendedInterval**](#niFgen_GetExtCalRecommendedInterval)
  - [**niFgen\_ChangeExtCalPassword**](#niFgen_ChangeExtCalPassword)
  - [**niFgen\_SetCalUserDefinedInfo**](#niFgen_SetCalUserDefinedInfo)
  - [**niFgen\_GetCalUserDefinedInfo**](#niFgen_GetCalUserDefinedInfo)
  - [**niFgen\_GetCalUserDefinedInfoMaxSize**](#niFgen_GetCalUserDefinedInfoMaxSize)
  - [**niFgen\_ReadCurrentTemperature**](#niFgen_ReadCurrentTemperature)
  - [**niFgen\_RestoreLastExtCalConstants**](#niFgen_RestoreLastExtCalConstants)
# **niFgen\_InitExtCal**
ViStatus niFgen\_InitExtCal (ViRsrc resourceName, ViConstString password, ViSession\* vi);
## **Purpose**
Creates and initializes a special NI-FGEN external calibration session. The ViSession returned is an NI-FGEN session that can be used to configure the device using normal attributes and functions. However, flags have been set that allow you to program an external calibration procedure using the special calibration attributes and functions. The NI 5401/5404/5411/5431 have different calibration functions. Refer to the calibration procedure for the signal generator for more information. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|ViRsrc|Specifies the resource name of the device to initialize. |

|**Example #**|**Device Type**|**Syntax**|**Variable**|
| :-: | :-: | :-: | :-: |
|1|NI-DAQmx device|myDAQmxDevice|(myDAQmxDevice = device name)|
|2|NI-DAQmx device|DAQ::myDAQmxDevice|(myDAQmxDevice = device name)|
|3|NI-DAQmx device|DAQ::2|(2 = device name)|
|4|IVI logical name or IVI virtual name|myLogicalName|(myLogicalName = name)|

<p>For NI-DAQmx devices, the syntax is just the device name specified in MAX, as shown in Example 1. Typical default names for NI-DAQmx devices in MAX are Dev1 or PXI1Slot1. You can rename an NI-DAQmx device by right-clicking on the name in MAX and entering a new name.</p><p>An alternate syntax for NI-DAQmx devices consists of DAQ::*NI-DAQmx device name*, as shown in Example 2. This naming convention allows for the use of an NI-DAQmx device in an application that was originally designed for a Traditional NI-DAQ device. For example, if the application expects DAQ::1, you can rename the NI-DAQmx device to 1 in MAX and pass in DAQ::1 for the resource name, as shown in Example 3. </p><p>If you use the DAQ::*n* syntax and an NI-DAQmx device name already exists with that same name, the NI-DAQmx device is matched first.</p><p>You can also pass in the name of an IVI logical name or an IVI virtual name configured with the IVI Configuration utility, as shown in Example 4. A logical name identifies a particular virtual instrument. A virtual name identifies a specific device and specifies the initial settings for the session. </p>

**Caution**  Traditional NI-DAQ and NI-DAQmx device names are not case-sensitive. However, all IVI names, such as logical names, are case-sensitive. If you use logical names, driver session names, or virtual names in your program, you must ensure that the name you use matches the name in the IVI Configuration Store file exactly, without any variations in the case of the characters.

||||
| :- | :- | :- |
|password|ViConstString|The calibration password required to open an external calibration session to the device.|
|*Output*|||
|Name|Type|Description|
|vi|ViSession|Returns a session handle that you can use to identify the device in all subsequent NI-FGEN function calls.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

# **niFgen\_CloseExtCal**
ViStatus niFgen\_CloseExtCal (ViSession vi, ViInt32 action);
## **Purpose**
Closes an NI-FGEN external calibration session and, if specified, stores the new calibration constants and calibration data, such as time and temperature, in the onboard EEPROM.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
|action|ViInt32|<p>Specifies he action to perform upon closing. </p><p>**Defined Values**</p>|

|NIFGEN\_VAL\_EXT\_CAL\_ABORT|No changes are made to the calibration constants and data in the EEPROM.|
| :- | :- |
|NIFGEN\_VAL\_EXT\_CAL\_COMMIT|The new calibration constants and data determined during the external calibration session are stored in the onboard EEPROM.|

|||**Default Value**: NIFGEN\_VAL\_EXT\_CAL\_ABORT|
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

# **niFgen\_SelfCal**
ViStatus niFgen\_SelfCal (ViSession vi);
## **Purpose**
Performs a full internal self-calibration on the device. If the calibration is successful, new calibration data and constants are stored in the onboard EEPROM.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitWithOptions functions and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_InitializeAnalogOutputCalibration**
ViStatus niFgen\_InitializeAnalogOutputCalibration (ViSession vi);
## **Purpose**
Sets up the device to start the analog output calibration.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

# **niFgen\_WriteBinary16AnalogStaticValue**
ViStatus niFgen\_WriteBinary16AnalogStaticValue  (ViSession vi, ViConstString channelName, ViInt16 value);
## **Purpose**
Writes a 16-bit value to the DAC, which can be generated as a DC voltage. This function writes to the DAC only within an external calibration session.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to write the value. </p><p>**Default Value**: "0"</p>|
|value|ViInt16|Specifies the value to write.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

# **niFgen\_CalAdjustMainPathPreAmpOffset**
ViStatus niFgen\_CalAdjustMainPathPreAmpOffset (ViSession vi, ViConstString channelName, ViInt32 configuration, ViInt32[] gainDACValues, ViInt32[] offsetDACValues, ViReal64[] measuredOutputs);
## **Purpose**
Calculates calibration constants pertaining to the preamplifier offset of the main analog path. During external calibration, you can put the device in different configurations; program different gain, offset, and main DAC values; and take measurements of the resulting output voltage. Pass the configuration data, as well as the measurements, to this function to allow NI-FGEN to calculate the appropriate calibration constants and store them in the onboard EEPROM when the calibration session is committed.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the name of the channel being calibrated. </p><p>**Default Value**: "0"</p>|
|configuration|ViInt32|Specifies the preamplifier stage configuration. Refer to the calibration procedure for your device for information about what configurations must be calibrated.|
|gainDACValues|ViInt32[]|Specifies an array of the values programmed to the gain calibration DAC during this calibration stage.|
|offsetDACValues|ViInt32[]|Specifies an array of the values programmed to the offset calibration DAC during this calibration stage.|
|measuredOutputs|ViReal64[]|Specifies an array of the analog output voltages measured during this calibration stage.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_CalAdjustMainPathPreAmpGain**
ViStatus niFgen\_CalAdjustMainPathPreAmpGain (ViSession vi, ViConstString channelName, ViInt32 configuration, ViInt32[] mainDACValues, ViInt32[] gainDACValues, ViInt32[] offsetDACValues, ViReal64[] measuredOutputs);
## **Purpose**
Calculates calibration constants pertaining to the preamplifier gain of the main analog path. During external calibration, you can put the device in different configurations; program different gain, offset, and main DAC values; and take measurements of the resulting output voltage. Pass the configuration data, as well as the measurements to this function to allow NI-FGEN to calculate the appropriate calibration constants and store them in the onboard EEPROM when the calibration session is committed.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the name of the channel being calibrated. </p><p>**Default Value**: "0"</p>|
|configuration|ViInt32|Specifies the preamplifier stage configuration. Refer to the calibration procedure for your device for information on what configurations must be calibrated.|
|mainDACValues|ViInt32[]|Specifies an array of the values programmed to the main output DAC during this calibration stage.|
|gainDACValues|ViInt32[]|Specifies an array of the values programmed to the gain calibration DAC during this calibration stage.|
|offsetDACValues|ViInt32[]|Specifies an array of the values programmed to the offset calibration DAC during this calibration stage.|
|measuredOutputs|ViReal64[]|Specifies an array of the analog output voltages measured during this calibration stage.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_CalAdjustMainPathPostAmpGainAndOffset**
ViStatus niFgen\_CalAdjustMainPathPostAmpGainAndOffset (ViSession vi, ViConstString channelName, ViInt32 configuration, ViInt32[] mainDACValues, ViInt32[] gainDACValues, ViInt32[] offsetDACValues, ViReal64[] measuredOutputs);
## **Purpose**
Calculates calibration constants pertaining to the postamplifier gain and offset of the main analog path. During external calibration, you can put the device in different configurations; program different gain, offset, and main DAC values; and take measurements of the resulting output voltage. Pass the configuration data, as well as the measurements to this function to allow NI-FGEN to calculate the appropriate calibration constants and store them in the onboard EEPROM when the calibration session is committed.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the name of the channel being calibrated. </p><p>**Default Value**: "0"</p>|
|configuration|ViInt32|Specifies the postamplifier stage configuration. Refer to the calibration procedure for your device for information on what configurations must be calibrated.|
|mainDACValues|ViInt32[]|Specifies an array of the values programmed to the main output DAC during this calibration stage.|
|gainDACValues|ViInt32[]|Specifies an array of the values programmed to the gain calibration DAC during this calibration stage.|
|offsetDACValues|ViInt32[]|Specifies an array of the values programmed to the offset calibration DAC during this calibration stage.|
|measuredOutputs|ViReal64[]|Specifies an array of the analog output voltages measured during this calibration stage.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_CalAdjustDirectPathGain**
ViStatus niFgen\_CalAdjustDirectPathGain (ViSession vi, ViConstString channelName, ViInt32[] mainDACValues, ViInt32[] gainDACValues, ViReal64[] measuredOutputs);
## **Purpose**
Calculates calibration constants pertaining to the gain of the direct analog path. During external calibration, you can put the device in different configurations; program different gain and main DAC values; and take measurements of the resulting output voltage. Pass the configuration data, as well as the measurements, to this function to allow NI-FGEN to calculate the appropriate calibration constants and store them in the onboard EEPROM when the calibration session is committed.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the name of the channel being calibrated. </p><p>**Default Value**: "0"</p>|
|mainDACValues|ViInt32[]|Specifies an array of the values programmed to the main output DAC during this calibration stage.|
|gainDACValues|ViInt32[]|Specifies an array of the values programmed to the gain calibration DAC during this calibration stage.|
|measuredOutputs|ViReal64[]|Specifies an array of the analog output voltages measured during this calibration stage.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_CalAdjustMainPathOutputImpedance**
ViStatus niFgen\_CalAdjustMainPathOutputImpedance (ViSession vi, ViConstString channelName, ViInt32 configuration, ViReal64 loadImpedance, ViReal64 measuredSourceVoltage, ViReal64 measuredVoltageAcrossLoad);
## **Purpose**
Calculates calibration constants pertaining to main analog path output impedance. During external calibration, you can put the device in different configurations and take measurements of the resulting output voltage across different loads. Pass the configuration data, as well as the measurements, to this function to allow NI-FGEN to calculate the appropriate calibration constants and store them in the onboard EEPROM when the calibration session is committed.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the name of the channel being calibrated. </p><p>**Default Value**: "0"</p>|
|configuration|ViInt32|Specifies the main path output impedance configuration. Refer to the calibration procedure for your device for information on what configurations must be calibrated.|
|loadImpedance|ViReal64|Specifies the impedance of the load across which the measurement passed in as **measuredVoltageAcrossLoad** is taken.|
|measuredSourceVoltage|ViReal64|Specifies the analog output voltage measured across a very high-impedance load.|
|measuredVoltageAcrossLoad|ViReal64|Specifies the analog output voltage measured across the load impedance specified in the **loadImpedance** parameter.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_CalAdjustDirectPathOutputImpedance**
ViStatus niFgen\_CalAdjustDirectPathOutputImpedance (ViSession vi, ViConstString channelName, ViInt32 configuration, ViReal64 loadImpedance, ViReal64 measuredSourceVoltage, ViReal64 measuredVoltageAcrossLoad);
## **Purpose**
Calculates calibration constants pertaining to direct analog path output impedance. During external calibration, you can put the device in different configurations and take measurements of the resulting output voltage across different loads. Pass the configuration data, as well as the measurements, to this function to allow NI-FGEN to calculate the appropriate calibration constants and store them in the onboard EEPROM when the calibration session is committed.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the name of the channel being calibrated. </p><p>**Default Value**: "0"</p>|
|configuration|ViInt32|Specifies the direct path output impedance configuration. Refer to the calibration procedure for your device for information on what configurations must be calibrated.|
|loadImpedance|ViReal64|Specifies the impedance of the load across which the measurement passed in as **measuredVoltageAcrossLoad** is taken.|
|measuredSourceVoltage|ViReal64|Specifies the analog output voltage measured across a very high-impedance load.|
|measuredVoltageAcrossLoad|ViReal64|Specifies the analog output voltage measured across the load impedance specified in the **loadImpedance** parameter.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_InitializeOscillatorFrequencyCalibration**
ViStatus niFgen\_InitializeOscillatorFrequencyCalibration (ViSession vi);
## **Purpose**
Sets up the device to start the VCXO calibration.

The session handle should be the handle returned by the niFgen_InitExtCal function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_CalAdjustOscillatorFrequency**
ViStatus niFgen\_CalAdjustOscillatorFrequency (ViSession vi, ViReal64 desiredFrequency, ViReal64 measuredFrequency);
## **Purpose**
Calculates calibration constants pertaining to the VCXO. During external calibration, you can generate sine waves and take measurements of the resulting output frequency. Pass the desired and measured frequencies to this function to allow NI-FGEN to calculate the appropriate calibration constants and store them in the onboard EEPROM when the calibration session is committed.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
|desiredFrequency|ViReal64|Specifies the expected frequency of the output waveform. |
|measuredFrequency|ViReal64|Specifies the actual measured frequency of the output waveform.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_InitializeCalADCCalibration**
ViStatus niFgen\_InitializeCalADCCalibration (ViSession vi);
## **Purpose**
Initializes an external calibration session for ADC calibration. For the NI 5421/5422/5441, ADC calibration involves characterizing the gain and offset of the onboard ADC.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_CalAdjustADC**
ViStatus niFgen\_CalAdjustADC (ViSession vi, ViConstString ChannelName, ViInt32 Configuration, ViReal64[] voltagesMeasuredExternally, ViReal64[] voltagesMeasuredWithCalADC);
## **Purpose**
Calculates calibration constants pertaining to the gain and offset of the onboard calibration ADC. During external calibration, you can generate voltages and measure them both externally and with the calibration ADC. Pass the measured voltages to this function to allow NI-FGEN to calculate the appropriate calibration constants and store them in the onboard EEPROM when the calibration session is committed.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or [niFgen_InitializeWithChannels](javascript:LaunchMergedHelp\('SigGenHelp.chm', 'fgencref.chm', 'cvinifgen_InitializeWithChannels.html'\)) functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the name of the channel being calibrated. </p><p>**Default Value**: "0"</p>|
|configuration|ViInt32|Specifies the main path configuration.|
|voltagesMeasuredExternally|ViReal64[]|Specifies an array of analog output voltages measured with an external instrument.|
|voltagesMeasuredWithCalADC|ViReal64[]|Specifies an array of analog output voltages measured with the onboard calibration ADC.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

# **niFgen\_ReadCalADC**
ViStatus niFgen\_ReadCalADC (ViSession vi, ViInt32 numberofReadstoAverage, ViBoolean returnCalibratedValue, ViReal64\* calADCValue);
## **Purpose**
Takes one or more voltage measurements from the onboard calibration ADC and returns the value or the average value. The signal that the ADC actually measures can be specified using the NIFGEN_ATTRIBUTE_CAL_ADC_INPUT attribute. The ADC has some inherent gain and offset. These values can be determined during an external calibration session and stored in the calibration EEPROM.

If the **returnCalibratedValue** parameter is VI\_TRUE, NI-FGEN adjusts the value that is returned to account for the gain and offset of the ADC. Otherwise, the raw voltage value reported by the ADC is returned.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitExtCal function and identifies a particular instrument session.|
|numberofReadstoAverage|ViInt32|Specifies the number of measurements to be taken and averaged to determine the return value.|
|returnCalibratedValue|ViBoolean|Specifies whether the voltage returned from the ADC should be adjusted to account for the gain and offset of the ADC.|
|*Output*|||
|Name|Type|Description|
|calADCValue|ViReal64\*|Specifies the average of the voltage measurements taken from the onboard calibration ADC.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

# **niFgen\_InitializeFlatnessCalibration**
ViStatus niFgen\_InitializeFlatnessCalibration (ViSession vi);
## **Purpose**
Initializes an external calibration session to calibrate flatness.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

# **niFgen\_CalAdjustFlatness**
ViStatus niFgen\_CalAdjustFlatness (ViSession vi, ViConstString channelName, ViInt32 configuration, ViReal64 requestedAmplitude, ViReal64[] frequencies, ViReal64[] measuredAmplitudes, ViInt32 numberOfMeasurements);
## **Purpose**
During external calibration, the device is configured with the different analog settings. Measurements are taken of the resulting output voltage across different frequencies. The configuration data, as well as the measurements, are passed to this function so that NI-FGEN can calculate the appropriate calibration constants and, when the calibration session is committed, store them in the onboard EEPROM.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the name of the channel being calibrated. </p><p>**Default Value**: "0"</p>|
|configuration|ViInt32|Specifies the analog path configuration of the device for this stage of calibration. Refer to the calibration procedure for your device for information on which configurations must be calibrated.|
|requestedAmplitude|ViReal64|Specifies the amplitude, in volts, that was used to configure NI-FGEN to generate the sine tones at different frequencies.|
|frequencies|ViReal64[]|Specifies the frequencies of the output waveform in hertz.|
|measuredAmplitudes|ViReal64[]|Specifies the actual (measured) amplitudes of the output waveform in volts.|
|numberofMeasurements|ViInt32|Specifies the number of measurements to take.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

# **niFgen\_GetSelfCalSupported**
ViStatus niFgen\_GetSelfCalSupported (ViSession vi, ViBoolean\* selfCalSupported);
## **Purpose**
Returns whether the device supports self–calibration.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitWithOptions function and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|selfCalSupported|ViBoolean\*|<p>Returns whether the device supports self-calibration. </p><p>**Defined Values**</p>|

|VI\_TRUE|Self–calibration is supported. |
| :- | :- |
|VI\_FALSE|Self–calibration is not supported.|


## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_GetSelfCalLastDateAndTime**
ViStatus niFgen\_GetSelfCalLastDateAndTime  (ViSession vi, ViInt32\* year, ViInt32\* month, ViInt32\* day, ViInt32\* hour, ViInt32\* minute);
## **Purpose**
Returns the date and time of the last successful self-calibration.

All values are returned as separate parameters. Each parameter is returned as an integer, including the year, month, day, hour, minute, and second. For example, if the device is calibrated in September 2013, this function returns 9 for the **month** parameter and 2013 for the **year** parameter.

The time returned is 24-hour (military) local time. For example, if the device was calibrated at 2:30 PM, this function returns 14 for the **hours** parameter and 30 for the **minutes** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitExtCal function and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|year|ViInt32\*|Specifies the year of the last successful calibration.|
|month|ViInt32\*|Specifies the month of the last successful calibration.|
|day|ViInt32\*|Specifies the day of the last successful calibration.|
|hour|ViInt32\*|Specifies the hour of the last successful calibration.|
|minute|ViInt32\*|Specifies the minute of the last successful calibration.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_GetExtCalLastDateAndTime**
ViStatus niFgen\_GetExtCalLastDateAndTime (ViSession vi, ViInt32\* year, ViInt32\* month, ViInt32\* day, ViInt32\* hour, ViInt32\* minute);
## **Purpose**
Returns the date and time of the last successful external calibration. The time returned is 24-hour (military) local time; for example, if the device was calibrated at 2:30 PM, this function returns 14 for the **hour** parameter and 30 for the **minute** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitExtCal function and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|year|ViInt32\*|Specifies the year of the last successful calibration.|
|month|ViInt32\*|Specifies the month of the last successful calibration.|
|day|ViInt32\*|Specifies the day of the last successful calibration.|
|hour|ViInt32\*|Specifies the hour of the last successful calibration.|
|minute|ViInt32\*|Specifies the minute of the last successful calibration.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

# **niFgen\_GetSelfCalLastTemp**
ViStatus niFgen\_GetSelfCalLastTemp (ViSession vi, ViReal64\* temperature);
## **Purpose**
Returns the temperature at the last successful self-calibration. The temperature is returned in degrees Celsius.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitExtCal function and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|temperature|ViReal64\*|Specifies the temperature at the last successful calibration in degrees Celsius.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_GetExtCalLastTemp**
ViStatus niFgen\_GetExtCalLastTemp (ViSession vi, ViReal64\* temperature);
## **Purpose**
Returns the temperature at the last successful external calibration. The temperature is returned in degrees Celsius.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitExtCal function and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|temperature|ViReal64\*|Specifies the temperature at the last successful calibration in degrees Celsius.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_GetExtCalRecommendedInterval**
ViStatus niFgen\_GetExtCalRecommendedInterval (ViSession vi, ViInt32\* months);
## **Purpose**
Returns the recommended interval between external calibrations in months.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitExtCal function and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|months|ViInt32\*|Specifies the recommended interval between external calibrations in months.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_ChangeExtCalPassword**
ViStatus niFgen\_ChangeExtCalPassword (ViSession vi, ViConstString oldPassword, ViConstString newPassword);
## **Purpose**
Changes the password that is required to initialize an external calibration session. The password may be up to four characters long.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitExtCal function and identifies a particular instrument session.|
|oldPassword|ViConstString|Specifies the old (current) external calibration password.|
|newPassword|ViConstString|Specifies the new (desired) external calibration password. The password may be up to four characters long.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_SetCalUserDefinedInfo**
ViStatus niFgen\_SetCalUserDefinedInfo (ViSession vi, ViConstString info);
## **Purpose**
Stores user-defined information in the onboard EEPROM. Call the niFgen_GetCalUserDefinedInfoMaxSize function to determine the maximum number of characters that can be stored.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitExtCal function and identifies a particular instrument session.|
|info|ViConstString|Specifies the information string that should be stored in the EEPROM.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

# **niFgen\_GetCalUserDefinedInfo**
ViStatus niFgen\_GetCalUserDefinedInfo (ViSession vi, ViString info);
## **Purpose**
Retrieves user-defined information from the onboard EEPROM. Call the niFgen_GetCalUserDefinedInfoMaxSize function to determine the number of characters that can be retrieved. The buffer you provide should be the size of the maximum number of characters stored plus one termination character.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitExtCal function and identifies a particular instrument session.|
|info|ViString|Specifies a string into which the user information is copied. This parameter must point to a character buffer large enough to hold the information string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_GetCalUserDefinedInfoMaxSize**
ViStatus niFgen\_GetCalUserDefinedInfoMaxSize (ViSession vi, ViInt32\* infoSize);
## **Purpose**
Returns the maximum number of characters, excluding the termination character, of user-defined information that can be stored in the onboard EEPROM.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitExtCal function and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|infoSize|ViInt32\*|Specifies the maximum number of characters of user defined info that can be stored in the onboard EEPROM.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_ReadCurrentTemperature**
ViStatus niFgen\_ReadCurrentTemperature (ViSession vi, ViReal64\* temperature);
## **Purpose**
Reads the current onboard temperature of the device. The temperature is returned in degrees Celsius.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init or the niFgen_InitExtCal function and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|Temperature|ViReal64\*|Returns the current temperature read from onboard temperature sensors, in degrees Celsius.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_RestoreLastExtCalConstants**
ViStatus niFgen\_RestoreLastExtCalConstants (ViSession vi);
## **Purpose**
Overwrites the current calibration constants with those from the last successful external calibration. This action effectively undoes any self-calibrations performed since the last time an external calibration was performed. This function should be used if a self-calibration produced invalid calibration constants.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_InitExtCal function and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


