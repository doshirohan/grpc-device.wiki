# DC Voltage Functions
  - [**niDigital\_PPMU\_ConfigureVoltageLevel**](#niDigital_PPMU_ConfigureVoltageLevel)
  - [**niDigital\_PPMU\_ConfigureCurrentLimit**](#niDigital_PPMU_ConfigureCurrentLimit)
  - [**niDigital\_PPMU\_ConfigureCurrentLimitRange**](#niDigital_PPMU_ConfigureCurrentLimitRange)
# **niDigital\_PPMU\_ConfigureVoltageLevel**
DC Voltage Group 

Configures the voltage level the PPMU outputs to the DUT. You must call the niDigital\_PPMU\_Source function for changes to the PPMU configuration to take effect, even if the PPMU is already sourcing. 

C Function Prototype: ViStatus niDigital\_PPMU\_ConfigureVoltageLevel (ViSession vi, ViConstString channelList, ViReal64 voltageLevel)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|
|**voltageLevel**|Voltage level that the PPMU forces to the DUT pin.|
|||

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT_RANGE
# **niDigital\_PPMU\_ConfigureCurrentLimit**
DC Voltage Group 

Specifies the current limit for the specified pins when forcing voltage.

You must call the niDigital\_PPMU\_Source function for changes to the PPMU configuration to take effect, even if the PPMU is already sourcing. 

When forcing voltage by setting the niDigital\_PPMU\_ConfigureOutputFunction function to NIDIGITAL\_VAL\_DC\_VOLTAGE, the current sourced or sunk is clamped to the specified current limit. Select the smallest current limit that meets the expected current requirements of the DUT. If the current required by the DUT exceeds the selected current limit range, the voltage output may not meet the specified voltage level. Choose a larger current limit range if needed. 

Not all instruments support this capability. Refer to the Current Limit Supported attribute to programmatically determine whether an instrument supports this capability. If high-accuracy current clamping functionality is required, consider using a Source Measure Unit (SMU) instrument. 

C Function Prototype: ViStatus niDigital\_PPMU\_ConfigureCurrentLimit (ViSession vi, ViConstString channelList, ViInt32 behavior, ViReal64 limit)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|
|**behavior**|<p>Behavior of the output current when the current limit is reached. </p><p>- NIDIGITAL\_VAL\_CURRENT\_REGULATE (3100): Controls output current so that it does not exceed the current limit. Power continues to generate even if the current limit is reached.</p>|
|**limit**|Current limit, in amps, on the pins in the **channelList** parameter.The valid values for this parameter are defined by the current limit range.|
|||

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_PPMU\_ConfigureCurrentLimitRange**
DC Voltage Group 

Specifies the current limit range for the specified pins when forcing voltage.

You must call the niDigital\_PPMU\_Source function for changes to the PPMU configuration to take effect, even if the PPMU is already sourcing.

When forcing voltage by setting the niDigital\_PPMU\_ConfigureOutputFunction function to NIDIGITAL\_VAL\_DC\_VOLTAGE, the current sourced or sunk is moderated by the specified current limit range. Select the smallest current range that meets the expected current requirements of the DUT. 

If the current required by the DUT exceeds the selected current limit range, the voltage output may not meet the specified voltage level. Choose a larger current limit range if needed. 

C Function Prototype: ViStatus niDigital\_ConfigureCurrentLimitRange (ViSession vi, ViConstString channelList, ViReal64 range)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**channelList**|<p>List of channel names or list of pins. Do not pass a mix of channel names and pin names. An empty string denotes all digital pattern instrument channels. </p><p>Pin names and pin groups apply to all enabled sites, unless the pin name explicitly specifies the site. You can specify a pin in a specific site using the form site*N*/pinName, where *N* is the site number. This function ignores pins that are not mapped to the digital pattern instrument. </p><p>Specify channel names using the form *PXI1Slot3*/*0*,*2-3* or *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*, where *PXI1Slot3* is the instrument resource name and *0*, *2*, *3* are channel names. To specify channels from multiple instruments, use the form *PXI1Slot3*/*0*,*PXI1Slot3*/*2-3*,*PXI1Slot4*/*2-3*. The instruments must be in the same chassis.</p>|
|**range**|Current range, in amps, to use when forcing a voltage from the PPMU to a DUT.|
|||

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LEVEL
