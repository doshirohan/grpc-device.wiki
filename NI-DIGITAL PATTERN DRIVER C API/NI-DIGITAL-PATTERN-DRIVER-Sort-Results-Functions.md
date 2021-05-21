# Sort Results Functions
  - [**niDigital\_GetPinResultsPinInformation**](#niDigital_GetPinResultsPinInformation)
  - [**niDigital\_GetSiteResultsSiteNumbers**](#niDigital_GetSiteResultsSiteNumbers)
# **niDigital\_GetPinResultsPinInformation**
Sort Results Group 

Returns the pin names, site numbers, and channel names that correspond to per-pin data read from the digital pattern instrument.

The function returns pin information in the same order as values read using the niDigital\_ReadStatic function, niDigital\_PPMU\_Measure function, and niDigital\_GetFailCount function. Use this function to match values the previously listed functions return with pins, sites, and instrument channels. 

C Function Prototype: ViStatus niDigital\_GetPinResultsPinInformation (ViSession vi, ViConstString channelList, ViInt32 bufferSize, ViInt32[] pinIndexes, ViInt32[] siteNumbers, ViInt32[] channelIndexes, ViInt32\* actualNumValues)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|
|**bufferSize**|The number of elements in the arrays you specify for **pinIndexes**, **siteNumbers**, and **channelIndexes**, if they are not NULL. To determine the size of the buffer to allocate for the arrays, pass a value of 0 to the **bufferSize** parameter and a value of VI\_NULL to the array parameters. In this case, the value returned by the **actualNumValues** parameter is the size of the arrays necessary to hold the output values.|
|**pinIndexes**|<p>The returned index of the pins corresponding to data read from the digital pattern instrument using the specified **channelList**. If you do not want to use this parameter, pass VI\_NULL. </p><p>Call niDigital\_GetPinName to get the name of the pin associated with an index.</p>|
|**siteNumbers**|The returned site numbers that correspond to data read from the digital pattern instrument using the specified **channelList**. If you do not want to use this parameter, pass VI\_NULL. |
|**channelIndexes**|<p>The returned index of channels corresponding to data read from the digital pattern instrument using the specified **channelList**. If you do not want to use this parameter, pass VI\_NULL. </p><p>Call niDigital\_GetChannelName to get the name of the channel associated with an index. Channel indexes are one-based.</p>|
|**actualNumValues**|The number of values written to the output arrays. This function always writes the same number of values to all output arrays, if they are not set to VI\_NULL.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_GetSiteResultsSiteNumbers**
Sort Results Group 

Returns the site numbers that correspond to per-site data read from the digital pattern instrument.

The function returns site numbers in the same order as values read using the niDigital\_GetSitePassFail and niDigital\_FetchCaptureWaveformU32 functions. Use this function to match values the previously listed functions return with site numbers. 

C Function Prototype: ViStatus niDigital\_GetSiteResultsSiteNumbers (ViSession vi, ViConstString siteList, ViInt32 siteResultType, ViInt32 siteNumbersBufferSize, ViInt32[] siteNumbers, ViInt32\* actualNumSiteNumbers)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**siteList**|Site numbers listed as a comma-delimited list of strings of form site*N*, where *N* is the site number.|
|**siteResultType**|<p>The type of data specified in the results array. </p><p>- NIDIGITAL\_VAL\_PASS\_FAIL (3300): Get site numbers for pass/fail data.</p><p>- NIDIGITAL\_VAL\_CAPTURE\_WAVEFORM (3301): Get site numbers for capture waveforms.</p>|
|**siteNumbersBufferSize**|The number of elements in the ViInt32 array you specify for **siteNumbers**. To determine the size of the buffer to allocate for the **siteNumbers** array, pass a value of 0 to the **siteNumbersBufferSize** parameter and a value of VI\_NULL to the **siteNumbers** parameter. In this case, the value returned by the **actualNumSiteNumbers** parameter is the size of the array necessary to hold the site numbers.|
|**siteNumbers**|The returned array of site numbers that correspond to the values specified by **siteResultType**.|
|**actualNumSiteNumbers**|Number of sites written in the **siteNumbers** array.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
