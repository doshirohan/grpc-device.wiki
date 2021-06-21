# Configuration Functions
  - [**niFgen\_ConfigureOperationMode**](#niFgen_ConfigureOperationMode)
  - [**niFgen\_ConfigureOutputMode**](#niFgen_ConfigureOutputMode)
  - [**niFgen\_ConfigureChannels**](#niFgen_ConfigureChannels)
  - [**niFgen\_ConfigureOutputEnabled**](#niFgen_ConfigureOutputEnabled)
  - [**niFgen\_ConfigureOutputImpedance**](#niFgen_ConfigureOutputImpedance)
  - [**niFgen\_EnableAnalogFilter**](#niFgen_EnableAnalogFilter)
  - [**niFgen\_DisableAnalogFilter**](#niFgen_DisableAnalogFilter)
  - [**niFgen\_EnableDigitalFilter**](#niFgen_EnableDigitalFilter)
  - [**niFgen\_DisableDigitalFilter**](#niFgen_DisableDigitalFilter)
  - [**niFgen\_EnableDigitalPatterning**](#niFgen_EnableDigitalPatterning)
  - [**niFgen\_DisableDigitalPatterning**](#niFgen_DisableDigitalPatterning)
# **niFgen\_ConfigureOperationMode**
ViStatus niFgen\_ConfigureOperationMode (ViSession vi, ViConstString channelName, ViInt32 operationMode);
## **Purpose**
Determines how the signal generator produces waveforms. NI signal generators support only Continuous operation mode. To control trigger mode, use the niFgen_ConfigureTriggerMode function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to configure the operation mode. </p><p>**Defined Value**: "0"</p>|
|operationMode|ViInt32|<p>Specifies the operation mode you want the signal generator to use. NI-FGEN sets the NIFGEN_ATTRIBUTE_OPERATION_MODE attribute to this value. NI-FGEN supports only one value. </p><p>**Defined Value**: NIFGEN\_VAL\_OPERATE\_CONTINUOUS</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_ConfigureOutputMode**
ViStatus niFgen\_ConfigureOutputMode (ViSession vi, ViInt32 outputMode);
## **Purpose**
Configures the output mode of the signal generator. The output mode determines how the signal generator produces waveforms. For example, you can select to generate a standard waveform, an arbitrary waveform, or a sequence of arbitrary waveforms.

**Note:**   The signal generator must not be in the Generating state when you call this function.

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|outputMode|ViInt32|Specifies the output mode that you want the signal generator to use. The value you specify determines which functions and attributes you can use to configure the waveform the signal generator produces.<br><br>Refer to the NIFGEN_ATTRIBUTE_OUTPUT_MODE attribute for more information about setting this parameter.<br><br>**Default Value**: NIFGEN\_VAL\_OUTPUT\_FUNC<br><br>**Defined Values**<br>|


|NIFGEN\_VAL\_OUTPUT\_FUNC|**Standard Function mode**—Generates standard function waveforms such as sine, square, triangle, and so on.|
| :- | :- |
|NIFGEN\_VAL\_OUTPUT\_FREQ\_LIST|**Frequency List mode**—Generates a standard function using a list of frequencies you define.|
|NIFGEN\_VAL\_OUTPUT\_ARB|**Arbitrary waveform mode**—Generates waveforms from user-created/provided waveform arrays of numeric data.|
|NIFGEN\_VAL\_OUTPUT\_SEQ|**Arbitrary sequence mode**—Generates downloaded waveforms in an order your specify.|
|NIFGEN\_VAL\_OUTPUT\_SCRIPT|**Script mode**—Allows you to use scripting to link and loop multiple waveforms in complex combinations.|



## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_ConfigureChannels**
ViStatus niFgen\_ConfigureChannels (ViSession vi, ViConstString channels);
## **Purpose**
Configures the channels to use with the instrument specified in the **vi** parameter. If you call this function, you must call it immediately after initializing your session and before configuring attributes or writing data.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channels|ViConstString|Specifies the channel on which all subsequent channel-based attributes in the session are set. Valid values are non-negative integers. For example, 0 is the only valid value on devices with one channel, while devices with two channels support values of 0 and 1. You can specify more than one channel by inserting commas between values (for example, 0,1). |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_ConfigureOutputEnabled**
ViStatus niFgen\_ConfigureOutputEnabled (ViSession vi, ViConstString channelName, ViBoolean enabled);
## **Purpose**
Configures the signal generator to generate a signal at the channel output connector. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to enable the output. </p><p>**Default Value**: "0"</p>|
|enabled|ViBoolean|<p>Specifies whether you want to enable or disable the output. NI-FGEN uses this value to set the NIFGEN_ATTRIBUTE_OUTPUT_ENABLED attribute. </p><p>**Default Value**: VI\_TRUE</p><p>**Defined Values**</p>|

|VI\_TRUE|Enable the output.|
| :- | :- |
|VI\_FALSE|Disable the output.|



## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_ConfigureOutputImpedance**
ViStatus niFgen\_ConfigureOutputImpedance (ViSession vi, ViConstString channelName, ViReal64 impedance);
## **Purpose**
Configures the output impedance for the channel you specify.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to set the output impedance. </p><p>**Default Value**: "0"</p>|
|impedance|ViReal64|<p>Specifies the impedance value that you want the signal generator to use. NI-FGEN sets the NIFGEN_ATTRIBUTE_OUTPUT_IMPEDANCE attribute to this value. </p><p>**Units**: Ω (ohms)</p><p>**Default Value**: NIFGEN\_VAL\_50\_OHMS</p><p>**Defined Values**:</p>|

|NIFGEN\_VAL\_50\_OHMS|Specifies that 50 Ω of impedance is used|
| :- | :- |
|NIFGEN\_VAL\_75\_OHMS|Specifies that 75 Ω of impedance is used|




## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_EnableAnalogFilter**
ViStatus niFgen\_EnableAnalogFilter (ViSession vi, ViConstString channelName, ViReal64 filterCorrectionFrequency);
## **Purpose**
Configures the analog filter for the device. This function sets the NIFGEN_ATTRIBUTE_ANALOG_FILTER_ENABLED attribute to VI\_TRUE. This setting can be applied in Arbitrary Waveform, Arbitrary Sequence, or Script output modes. You also can use this setting in Standard Function and Frequency List output modes for user-defined waveforms.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to enable the analog filter. </p><p>**Default Value**: "0"</p>|
|filterCorrectionFrequency|ViReal64|<p>Specifies the filter correction frequency of the analog filter. On the NI 5411 and NI 5431, NI-FGEN adjusts signal amplitude to compensate for the filter attenuation at that frequency. To disable amplitude correction, set **filterCorrectionFrequency** to 0. For Standard Function output mode, **filterCorrectionFrequency** typically should be set to the same value as the frequency of the standard waveform. </p><p>**Units**: hertz</p><p>**Default Value**: 0</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_DisableAnalogFilter**
ViStatus niFgen\_DisableAnalogFilter (ViSession vi, ViConstString channelName);
## **Purpose**
Disables the analog filter. This function sets the NIFGEN_ATTRIBUTE_ANALOG_FILTER_ENABLED attribute to VI\_FALSE. This setting can be applied in Arbitrary Waveform, Arbitrary Sequence, or Script output modes. You also can use this setting in Standard Function and Frequency List output modes for user-defined waveforms.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to disable the analog filter. </p><p>**Default Value**: "0"</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_EnableDigitalFilter**
ViStatus niFgen\_EnableDigitalFilter (ViSession vi, ViConstString channelName);
## **Purpose**
Enables the digital filter by setting the NIFGEN_ATTRIBUTE_DIGITAL_FILTER_ENABLED attribute to VI\_TRUE. This setting can be applied in Arbitrary Waveform, Arbitrary Sequence, or Script output modes. You also can use this setting in Standard Function and Frequency List output modes for user-defined waveforms.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to enable the digital filter. </p><p>**Default Value**: "0"</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_DisableDigitalFilter**
ViStatus niFgen\_DisableDigitalFilter (ViSession vi, ViConstString channelName);
## **Purpose**
Disables the digital filter. This function sets the NIFGEN_ATTRIBUTE_DIGITAL_FILTER_ENABLED attribute to VI\_FALSE. This setting can be applied in Arbitrary Waveform, Arbitrary Sequence, or Script output modes. You also can use this setting in Standard Function and Frequency List output modes for user-defined waveforms.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to disable the digital filter. </p><p>**Default Value**: "0"</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_EnableDigitalPatterning**
ViStatus niFgen\_EnableDigitalPatterning (ViSession vi, ViConstString channelName);
## **Purpose**
Enables digital pattern output on the signal generator. This function sets the NIFGEN_ATTRIBUTE_DIGITAL_PATTERN_ENABLED attribute to VI\_TRUE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to enable the digital pattern output. </p><p>**Default Value**: "0"</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_DisableDigitalPatterning**
ViStatus niFgen\_DisableDigitalPatterning (ViSession vi, ViConstString channelName);
## **Purpose**
Disables digital pattern output on the signal generator. This function sets the NIFGEN_ATTRIBUTE_DIGITAL_PATTERN_ENABLED attribute to VI\_FALSE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to disable digital pattern output. </p><p>**Default Value**: "0"</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


