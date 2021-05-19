# PPMU Action Functions
  - [**niDigital\_PPMU\_Source**](#niDigital_PPMU_Source)
  - [**niDigital\_PPMU\_Measure**](#niDigital_PPMU_Measure)
# **niDigital\_PPMU\_Source**
PPMU Action Group 

Starts sourcing voltage or current from the PPMU. This function automatically selects the PPMU function. Changes to PPMU source settings do not take effect until you call this function.

If you modify source settings after you call this function, you must call this function again for changes in the configuration to take effect. 

C Function Prototype: ViStatus niDigital\_PPMU\_Source (ViSession vi, ViConstString channelList)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

NIDIGITAL_ATTRIBUTE_SELECTED_FUNCTION
# **niDigital\_PPMU\_Measure**
PPMU Action Group 

Instructs the PPMU to measure voltage or current. This function can be called to take a voltage measurement even if the pin function is not set to PPMU. 

C Function Prototype: ViStatus niDigital\_PPMU\_Measure (ViSession vi, ViConstString channelList, ViInt32 measurementType, ViInt32 bufferSize, ViReal64[] measurements, ViInt32\* actualNumRead)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|
|**measurementType**|<p>Parameter that specifies whether the PPMU measures voltage or current from the DUT. </p><p>- NIDIGITAL\_VAL\_MEASURE\_CURRENT (2400): The PPMU measures current from the DUT.</p><p>- NIDIGITAL\_VAL\_MEASURE\_VOLTAGE (2401): The PPMU measures voltage from the DUT.</p>|
|**bufferSize**|The number of elements in the ViReal64 array you specify for measurements. To determine the size of the buffer to allocate for the measurements array, pass a value of 0 to the **bufferSize** parameter and a value of VI\_NULL to the **measurements** parameter. In this case, the value returned by the **actualNumRead** parameter is the size of the array necessary to hold the measurements.|
|**measurements**|<p>The returned array of measurements in the order you specify in the **channelList**. </p><p>If a site is disabled, the function does not return data for that site. Use the niDigital\_SortPinResultsBySiteViReal64 function to order and combine the data to match the **channelList**. You can also use the niDigital\_GetResultsPinMapInformation function to obtain a sorted list of returned sites and channels.</p>|
|**actualNumRead**|Number of measurements written to the measurements array.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
