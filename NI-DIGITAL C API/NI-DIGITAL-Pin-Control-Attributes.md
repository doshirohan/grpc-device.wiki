# Pin Control Attributes
  - [**NIDIGITAL\_ATTRIBUTE\_SELECTED\_FUNCTION**](#NIDIGITAL_ATTRIBUTE_SELECTED_FUNCTION)
# **NIDIGITAL\_ATTRIBUTE\_SELECTED\_FUNCTION**
## **Specific Attribute:**

|**Numeric Value**|1150004|
| :- | :- |
|**Datatype**|ViInt32|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|None|
|**High-level Functions**|niDigital_SelectFunction|
|||
|||
## **Description:**
Specifies whether digital pattern instrument channels are controlled by the pattern sequencer or PPMU, disconnected, or off.

|**Defined Values:**||
| :- | :- |
|NIDIGITAL\_VAL\_DIGITAL (1100)|<p>The pin is connected to the driver, comparator, and active load functions. The PPMU is not sourcing, but can make voltage measurements. The state of the digital pin driver when you change the selected function to Digital is determined by the most recent call to the niDigital\_WriteStatic function or the last vector of the most recently executed pattern burst, whichever happened last. </p><p>Use the niDigital\_WriteStatic function to control the state of the digital pin driver through software. Use the niDigital\_BurstPattern function to control the state of the digital pin driver through a pattern. Set the **selectDigitalFunction** parameter of the niDigital\_BurstPattern function to VI\_TRUE to automatically switch the selected function of the pins in the pattern burst to NIDIGITAL\_VAL\_DIGITAL.</p>|
|NIDIGITAL\_VAL\_PPMU (1101)|<p>The pin is connected to the PPMU. The driver, comparator, and active load are off while this function is selected. </p><p>Call the niDigital\_PPMU\_Source function to source a voltage or current. The niDigital\_PPMU\_Source function automatically switches the selected function to the PPMU state and starts sourcing from the PPMU. Changing the selected function to NIDIGITAL\_VAL\_DISCONNECT, NIDIGITAL\_VAL\_OFF, or NIDIGITAL\_VAL\_DIGITAL causes the PPMU to stop sourcing.</p><p>If you change the selected function to PPMU using the niDigital\_SelectFunction function, the PPMU is initially not sourcing.</p>|

**Note**   You can make PPMU voltage measurements using the niDigital\_PPMU\_Measure function from within any selected function.

|||
| :- | :- |
|NIDIGITAL\_VAL\_OFF (1102)|The pin is electrically connected, and the PPMU and digital pin driver are off while this function is selected.|
|NIDIGITAL\_VAL\_DISCONNECT (1103)|The pin is electrically disconnected from instrument functions. Selecting this function causes the PPMU to stop sourcing prior to disconnecting the pin. |

**Caution**   In the Disconnect state, some I/O protection and sensing circuitry remains exposed. Do not subject the instrument to voltage beyond its operating range.

|||
| :- | :- |
|||
**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

niDigital_BurstPattern

niDigital_PPMU_Source
