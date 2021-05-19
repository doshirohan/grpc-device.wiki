# PPMU Configuration Functions
  - [**niDigital\_PPMU\_ConfigureOutputFunction**](#niDigital_PPMU_ConfigureOutputFunction)
  - [**niDigital\_PPMU\_ConfigureApertureTime**](#niDigital_PPMU_ConfigureApertureTime)
# **niDigital\_PPMU\_ConfigureOutputFunction**
PPMU Configuration Group 

Configures to source DC voltage or DC current from the PPMU.

You must call the niDigital\_PPMU\_Source function for changes to the PPMU configuration to take effect, even if the PPMU is already sourcing. 

C Function Prototype: ViStatus niDigital\_PPMU\_ConfigureOutputFunction (ViSession vi, ViConstString channelList, ViInt32 outputFunction)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|
|**outputFunction**|<p>Parameter that configures the operation to use for the channels or pins you specify. </p><p>- NIDIGITAL\_VAL\_DC\_VOLTAGE (1300): Specifies the output function to DC Voltage.</p><p>- NIDIGITAL\_VAL\_DC\_CURRENT (1301): Specifies the output function to DC Current.</p>|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LEVEL

NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LEVEL
# **niDigital\_PPMU\_ConfigureApertureTime**
PPMU Configuration Group 

Configures the aperture time for a PPMU measurement on the specified channel(s).

C Function Prototype: ViStatus niDigital\_PPMU\_ConfigureApertureTime (ViSession vi, ViConstString channelList, ViReal64 apertureTime, ViInt32 units)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|
|**apertureTime**|The measurement aperture time for the PPMU.|
|**units**|<p>Units of the measurement aperture time. </p><p>- NIDIGITAL\_VAL\_SECONDS (2100): Specifies the aperture time in seconds.</p>|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
