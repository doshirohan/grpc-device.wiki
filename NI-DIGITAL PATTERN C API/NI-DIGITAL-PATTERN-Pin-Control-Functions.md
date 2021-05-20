# Pin Control Functions
  - [**niDigital\_SelectFunction**](#niDigital_SelectFunction)
# **niDigital\_SelectFunction**
Pin Control Group 

Specifies whether digital pattern instrument channels are controlled by the PPMU, Digital, disconnected, or off. Changes take effect immediately.

Channels disconnect when a new instrument session is created if the reset input parameter is VI\_TRUE. The niDigital\_BurstPattern function automatically changes the function to Digital for the pins in the pattern if the **selectDigitalFunction** parameter is set to VI\_TRUE. The niDigital\_PPMU\_Source function always changes the function to PPMU for the pins in the **channelList** automatically.

C Function Prototype: ViStatus niDigital\_SelectFunction (ViSession vi, ViConstString channelList, ViInt32 function)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|
|**function**|<p>Parameter that specifies whether to disconnect the pins, or use the PPMU or pin driver to control the pins. </p><p>- NIDIGITAL\_VAL\_DIGITAL (1100): The pin is connected to the driver, comparator, and active load functions. The PPMU is not sourcing, but can make voltage measurements. The state of the digital pin driver when you change the selected function to Digital is determined by the most recent call to the niDigital\_WriteStatic function or the last vector of the most recently executed pattern burst, whichever happened last. </p><p>Use the niDigital\_WriteStatic function to control the state of the digital pin driver through software. Use the niDigital\_BurstPattern function to control the state of the digital pin driver through a pattern. Set the **selectDigitalFunction** parameter of the niDigital\_BurstPattern function to VI\_TRUE to automatically switch the selected function of the pins in the pattern burst to NIDIGITAL\_VAL\_DIGITAL.</p><p>- NIDIGITAL\_VAL\_PPMU (1101): The pin is connected to the PPMU. The driver, comparator, and active load are off while this function is selected. </p><p>Call the niDigital\_PPMU\_Source function to source a voltage or current. The niDigital\_PPMU\_Source function automatically switches the selected function to the PPMU state and starts sourcing from the PPMU. Changing the selected function to NIDIGITAL\_VAL\_DISCONNECT, NIDIGITAL\_VAL\_OFF, or NIDIGITAL\_VAL\_DIGITAL causes the PPMU to stop sourcing.</p><p>If you change the selected function to PPMU using the niDigital\_SelectFunction function, the PPMU is initially not sourcing.</p>|

|![Note](ksvdyhay.001.png)|**Note**   You can make PPMU voltage measurements using the niDigital\_PPMU\_Measure function from within any selected function.|
| :- | :- |

||<p>- NIDIGITAL\_VAL\_OFF (1102): The pin is electrically connected, and the PPMU and digital pin driver are off while this function is selected.</p><p>- NIDIGITAL\_VAL\_DISCONNECT (1103): The pin is electrically disconnected from instrument functions. Selecting this function causes the PPMU to stop sourcing prior to disconnecting the pin. </p>|
| :- | :- |

|![Caution](ksvdyhay.002.png)|**Caution**   In the Disconnect state, some I/O protection and sensing circuitry remains exposed. Do not subject the instrument to voltage beyond its operating range.|
| :- | :- |

|||
| :- | :- |
|||
Return value: Reports the status of the operation.

**Parent topic:** [NI-Digital Pattern Driver C Function Reference](#chmtopic1)
