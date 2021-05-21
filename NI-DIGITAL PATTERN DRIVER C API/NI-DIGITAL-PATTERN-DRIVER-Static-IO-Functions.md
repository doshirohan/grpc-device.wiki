# Static IO Functions
  - [**niDigital\_ReadStatic**](#niDigital_ReadStatic)
  - [**niDigital\_WriteStatic**](#niDigital_WriteStatic)
# **niDigital\_ReadStatic**
Static I/O Group 

Reads the current state of comparators for pins you specify in the **channelList** parameter. If there are uncommitted changes to levels or the termination mode, this function commits the changes to the pins. 

C Function Prototype: ViStatus niDigital\_ReadStatic (ViSession vi, ViConstString channelList, ViInt32 bufferSize, ViUInt8[] data, viInt32\* actualNumRead)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|
|**bufferSize**|The number of elements in the ViUInt8 array you specify for data. To determine the size of the buffer to allocate for the data array, pass a value of 0 to the **bufferSize** parameter and a value of VI\_NULL to the **data** parameter. In this case, the value returned by the **actualNumRead** parameter is the size of the array necessary to hold the data.|
|**data**|<p>The returned array of pin states read from the channels in the **channelList**. Data is returned in the order you specify in the **channelList**. If a site is disabled, the function does not return data for that site. If you are using a list of pin names to read data from multiple instruments, use the niDigital\_SortPinResultsBySiteViUInt8 function to order and combine the data to match the **channelList**. You can also use the niDigital\_GetResultsPinMapInformation function to obtain a sorted list of returned sites and channels. </p><p>- NIDIGITAL\_VAL\_L (3): The comparators read a logic low pin state.</p><p>- NIDIGITAL\_VAL\_H (4): The comparators read a logic high pin state.</p><p>- NIDIGITAL\_VAL\_M (6): The comparators read a midband pin state.</p><p>- NIDIGITAL\_VAL\_V (7): The comparators read a value that is above VOH and below VOL, which can occur when you set VOL higher than VOH.</p>|
|**actualNumRead**|The number of values written to the data array.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_WriteStatic**
Static I/O Group 

Writes a static state to the specified pins. The selected pins remain in the specified state until the next pattern burst or call to this function. If there are uncommitted changes to levels or the termination mode, this function commits the changes to the pins.

This function does not change the selected pin function. If you write a static state to a pin that does not have the Digital function selected, the new static state is stored by the instrument, and affects the state of the pin the next time you change the selected function to Digital. 

C Function Prototype: ViStatus niDigital\_WriteStatic (ViSession vi, ViConstString channelList, ViUInt8 state)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|
|**state**|<p>Parameter that specifies one of the following digital states to assign to the pin. </p><p>- NIDIGITAL\_VAL\_0 (0): Specifies to drive low.</p><p>- NIDIGITAL\_VAL\_1 (1): Specifies to drive high.</p><p>- NIDIGITAL\_VAL\_X (5): Specifies to not drive.</p>|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
