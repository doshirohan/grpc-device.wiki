# Standard Output Functions
  - [**niFgen\_ConfigureStandardWaveform**](#niFgen_ConfigureStandardWaveform)
  - [**niFgen\_DefineUserStandardWaveform**](#niFgen_DefineUserStandardWaveform)
  - [**niFgen\_ClearUserStandardWaveform**](#niFgen_ClearUserStandardWaveform)
  - [**niFgen\_ConfigureFrequency**](#niFgen_ConfigureFrequency)
  - [**niFgen\_ConfigureAmplitude**](#niFgen_ConfigureAmplitude)
# **niFgen\_ConfigureStandardWaveform**
ViStatus niFgen\_ConfigureStandardWaveform (ViSession vi, ViConstString channelName, ViInt32 waveform, ViReal64 amplitude, ViReal64 dcOffset, ViReal64 frequency, ViReal64 startPhase);
## **Purpose**
Configures the following attributes of the signal generator that affect standard waveform generation:

- NIFGEN_ATTRIBUTE_FUNC_WAVEFORM
- NIFGEN_ATTRIBUTE_FUNC_AMPLITUDE
- NIFGEN_ATTRIBUTE_FUNC_DC_OFFSET
- NIFGEN_ATTRIBUTE_FUNC_FREQUENCY
- NIFGEN_ATTRIBUTE_FUNC_START_PHASE

**Note:**  You must call the niFgen_ConfigureOutputMode function with the **outputMode** parameter set to NIFGEN\_VAL\_OUTPUT\_FUNC before calling this function.

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from theniFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to configure a standard waveform. </p><p>**Default Value**: "0"</p>|
|waveform|ViInt32|<p>Specifies the standard waveform that you want the signal generator to produce. NI-FGEN sets the NIFGEN_ATTRIBUTE_FUNC_WAVEFORM attribute to this value. </p><p>**Default Value**: NIFGEN\_VAL\_WFM\_SINE</p><p>**Defined Values**</p>|

|NIFGEN\_VAL\_WFM\_SINE|Specifies that the signal generator produces a sinusoid waveform.|
| :- | :- |
|NIFGEN\_VAL\_WFM\_SQUARE|Specifies that the signal generator produces a square waveform.|
|NIFGEN\_VAL\_WFM\_TRIANGLE|Specifies that the signal generator produces a triangle waveform.|
|NIFGEN\_VAL\_WFM\_RAMP\_UP|Specifies that the signal generator produces a positive ramp waveform.|
|NIFGEN\_VAL\_WFM\_RAMP\_DOWN|Specifies that the signal generator produces a negative ramp waveform.|
|NIFGEN\_VAL\_WFM\_DC|Specifies that the signal generator produces a constant voltage.|
|NIFGEN\_VAL\_WFM\_NOISE|Specifies that the signal generator produces white noise.|
|NIFGEN\_VAL\_WFM\_USER|Specifies that the signal generator produces a user-defined waveform as defined with the niFgen_DefineUserStandardWaveform function.|


||||
| :- | :- | :- |
|amplitude|ViReal64|<p>Specifies the amplitude of the standard waveform that you want the signal generator to produce. This value is the amplitude at the output terminal. NI-FGEN sets the NIFGEN_ATTRIBUTE_FUNC_AMPLITUDE attribute to this value. </p><p>For example, to produce a waveform ranging from –5.00 V to +5.00 V, set the amplitude to 10.00 V.</p><p>**Units**: peak-to-peak voltage</p><p>**Default Value**: None</p><p>**Note:**   This parameter does not affect signal generator behavior when you set the **waveform** parameter of the niFgen\_ConfigureStandardWaveform function to NIFGEN\_VAL\_WFM\_DC.</p>|



||||
| :- | :- | :- |
|dcOffset|ViReal64|<p>Specifies the DC offset of the standard waveform that you want the signal generator to produce. The value is the offset from ground to the center of the waveform you specify with the **waveform** parameter, observed at the output terminal. For example, to configure a waveform with an amplitude of 10.00 V to range from 0.00 V to +10.00 V, set the **dcOffset** to 5.00 V. NI-FGEN sets the NIFGEN_ATTRIBUTE_FUNC_DC_OFFSETattribute to this value. </p><p>**Units**: volts</p><p>**Default Value**: None</p>|
|frequency|ViReal64|Specifies the frequency of the standard waveform that you want the signal generator to produce. NI-FGEN sets the NIFGEN_ATTRIBUTE_FUNC_FREQUENCY attribute to this value.<p>**Units**: hertz</p><p>**Default Value**: None</p><p>**Note:**  This parameter does not affect signal generator behavior when you set the **waveform** parameter of the niFgen\_ConfigureStandardWaveform function to NIFGEN\_VAL\_WFM\_DC.</p><p>Frequency ranges vary from device to device. For information about the frequencies supported on your device, refer to the *Features Supported* topic for your device in the *NI Signal Generators Help*.</p>|



||||
| :- | :- | :- |
|startPhase|ViReal64|Specifies the horizontal offset of the standard waveform that you want the signal generator to produce. Specify this parameter in degrees of one waveform cycle. NI-FGEN sets the NIFGEN_ATTRIBUTE_FUNC_START_PHASE attribute to this value. A start phase of 180 degrees means output generation begins halfway through the waveform. A start phase of 360 degrees offsets the output by an entire waveform cycle, which is identical to a start phase of 0 degrees.<p>**Units**: degrees of one cycle</p><p>**Default Value**: 0.00</p><p>**Note:**   This parameter does not affect signal generator behavior when you set the **waveform** parameter to NIFGEN\_VAL\_WFM\_DC.</p> |






## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_DefineUserStandardWaveform**
ViStatus niFgen\_DefineUserStandardWaveform (ViSession vi, ViConstString channelName, ViInt32 waveformSize, ViReal64[] waveformDataArray);
## **Purpose**
Defines a user waveform for use in either Standard Function or Frequency List output mode. 

To select the waveform, set the **waveform** parameter to NIFGEN\_VAL\_WFM\_USER with either the niFgen_ConfigureStandardWaveform or the niFgen_CreateFreqList function.

The waveform data must be scaled between –1.0 and 1.0. Use the **amplitude** parameter in the niFgen_ConfigureStandardWaveform function to generate different output voltages. 

**Note:**  You must call the niFgen_ConfigureOutputMode function to set the **outputMode** parameter to NIFGEN\_VAL\_OUTPUT\_FUNC or NIFGEN\_VAL\_OUTPUT\_FREQ\_LIST before calling this function. 

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from theniFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to define a user standard waveform. </p><p>**Default Value**: "0"</p>|
|waveformSize|ViInt32|Specifies the size of the waveform in samples.<br><br>**Default Value**: 16384|
|waveformDataArray|ViReal64[]|<p>Specifies the array of data you want to use for the new arbitrary waveform. The array must have at least as many elements as the value that you specify in **waveformSize**. </p><p>You must normalize the data points in the array to be between –1.00 and +1.00.</p><p>**Default Value**: None</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_ClearUserStandardWaveform**
ViStatus niFgen\_ClearUserStandardWaveform (ViSession vi, ViConstString channelName);
## **Purpose**
Clears the user-defined waveform created by the niFgen_DefineUserStandardWaveform function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from theniFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name from which you want to clear a user standard waveform. </p><p>**Default Value**: "0"</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_ConfigureFrequency**
ViStatus niFgen\_ConfigureFrequency (ViSession vi, ViConstString channelName, ViReal64 frequency);
## **Purpose**
Configures the frequency of the standard waveform that you want the signal generator to produce.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from theniFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to configure a standard waveform. </p><p>**Default Value**: "0"</p>|
|frequency|ViReal64|Specifies the frequency of the standard waveform that you want the signal generator to produce. NI-FGEN sets the NIFGEN_ATTRIBUTE_FUNC_FREQUENCY attribute to this value.<p>**Units**: hertz</p><p>**Default Value**: None</p><p>**Note:**  This parameter does not affect signal generator behavior when you set the **waveform** parameter of the niFgen\_ConfigureStandardWaveform function to NIFGEN\_VAL\_WFM\_DC.</p><p>Frequency ranges vary from device to device. For information about the frequencies supported on your device, refer to the *Features Supported* topic for your device in the *NI Signal Generators Help*.</p>|







## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_ConfigureAmplitude**
ViStatus niFgen\_ConfigureAmplitude (ViSession vi, ViConstString channelName, ViReal64 amplitude);
## **Purpose**
Configures the amplitude of the standard waveform that you want the signal generator to produce.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from theniFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to configure a standard waveform. </p><p>**Default Value**: "0"</p>|
|amplitude|ViReal64|<p>Specifies the amplitude of the standard waveform that you want the signal generator to produce. This value is the amplitude at the output terminal. NI-FGEN sets the NIFGEN_ATTRIBUTE_FUNC_AMPLITUDE attribute to this value. </p><p>For example, to produce a waveform ranging from –5.00 V to +5.00 V, set the amplitude to 10.00 V.</p><p>**Units**: peak-to-peak voltage</p><p>**Default Value**: None</p><p>**Note:**   This parameter does not affect signal generator behavior when you set the **waveform** parameter of the niFgen\_ConfigureStandardWaveform function to NIFGEN\_VAL\_WFM\_DC.</p>|




## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


