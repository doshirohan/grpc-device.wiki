# Frequency Measurement Functions
  - [**niDigital\_FrequencyCounter\_ConfigureMeasurementTime**](#niDigital_FrequencyCounter_ConfigureMeasurementTime)
  - [**niDigital\_FrequencyCounter\_MeasureFrequency**](#niDigital_FrequencyCounter_MeasureFrequency)
# **niDigital\_FrequencyCounter\_ConfigureMeasurementTime**
Frequency Counters Group 

Configures the measurement time for the frequency counter on the specified channel(s). 

C Function Prototype: ViStatus niDigital\_FrequencyCounter\_ConfigureMeasurementTime (ViSession vi, ViConstString channelList, ViReal64 measurementTime)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|
|**measurementTime**|Measurement time of the frequency counter, in seconds. |

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_FrequencyCounter\_MeasureFrequency**
Frequency Counters Group 

Measures the frequency on the specified channel(s) over the specified measurement time. All channels in the **channelList** should have the same measurement time. 

C Function Prototype: ViStatus niDigital\_FrequencyCounter\_MeasureFrequency (ViSession vi, ViConstString channelList, ViInt32 frequenciesBufferSize, ViReal64[] frequencies, ViInt32\* actualNumFrequencies)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|
|**frequenciesBufferSize**|The specified number of elements in the ViReal64 array you specify for the frequency counter measurements.|
|**frequencies**|The returned frequency counter measurement, in Hz. This function returns -1 if the measurement is invalid for the channel.|
|**actualNumFrequencies**|The returned number of frequency counter measurements written to the measurements array.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference