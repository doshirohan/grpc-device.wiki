# Configure Functions
  - [**niDCPower\_ConfigureVoltageLevel**](#niDCPower_ConfigureVoltageLevel)
  - [**niDCPower\_ConfigureVoltageLevelRange**](#niDCPower_ConfigureVoltageLevelRange)
  - [**niDCPower\_ConfigureCurrentLimit**](#niDCPower_ConfigureCurrentLimit)
  - [**niDCPower\_ConfigureCurrentLimitRange**](#niDCPower_ConfigureCurrentLimitRange)
  - [**niDCPower\_ConfigureOutputResistance**](#niDCPower_ConfigureOutputResistance)
  - [**niDCPower\_ConfigureCurrentLevel**](#niDCPower_ConfigureCurrentLevel)
  - [**niDCPower\_ConfigureCurrentLevelRange**](#niDCPower_ConfigureCurrentLevelRange)
  - [**niDCPower\_ConfigureVoltageLimit**](#niDCPower_ConfigureVoltageLimit)
  - [**niDCPower\_ConfigureVoltageLimitRange**](#niDCPower_ConfigureVoltageLimitRange)
  - [**niDCPower\_ConfigurePulseVoltageLevel**](#niDCPower_ConfigurePulseVoltageLevel)
  - [**niDCPower\_ConfigurePulseVoltageLevelRange**](#niDCPower_ConfigurePulseVoltageLevelRange)
  - [**niDCPower\_ConfigurePulseBiasVoltageLevel**](#niDCPower_ConfigurePulseBiasVoltageLevel)
  - [**niDCPower\_ConfigurePulseCurrentLimit**](#niDCPower_ConfigurePulseCurrentLimit)
  - [**niDCPower\_ConfigurePulseCurrentLimitRange**](#niDCPower_ConfigurePulseCurrentLimitRange)
  - [**niDCPower\_ConfigurePulseBiasCurrentLimit**](#niDCPower_ConfigurePulseBiasCurrentLimit)
  - [**niDCPower\_ConfigurePulseCurrentLevel**](#niDCPower_ConfigurePulseCurrentLevel)
  - [**niDCPower\_ConfigurePulseCurrentLevelRange**](#niDCPower_ConfigurePulseCurrentLevelRange)
  - [**niDCPower\_ConfigurePulseBiasCurrentLevel**](#niDCPower_ConfigurePulseBiasCurrentLevel)
  - [**niDCPower\_ConfigurePulseVoltageLimit**](#niDCPower_ConfigurePulseVoltageLimit)
  - [**niDCPower\_ConfigurePulseVoltageLimitRange**](#niDCPower_ConfigurePulseVoltageLimitRange)
  - [**niDCPower\_ConfigurePulseBiasVoltageLimit**](#niDCPower_ConfigurePulseBiasVoltageLimit)
  - [**niDCPower\_ConfigureSourceModeWithChannels**](#niDCPower_ConfigureSourceModeWithChannels)
  - [**niDCPower\_ConfigureSourceMode**](#niDCPower_ConfigureSourceMode)
  - [**niDCPower\_ConfigureOutputFunction**](#niDCPower_ConfigureOutputFunction)
  - [**niDCPower\_SetSequence**](#niDCPower_SetSequence)
  - [**niDCPower\_ConfigureOutputEnabled**](#niDCPower_ConfigureOutputEnabled)
  - [**niDCPower\_CreateAdvancedSequenceWithChannels**](#niDCPower_CreateAdvancedSequenceWithChannels)
  - [**niDCPower\_CreateAdvancedSequence**](#niDCPower_CreateAdvancedSequence)
  - [**niDCPower\_CreateAdvancedSequenceCommitStepWithChannels**](#niDCPower_CreateAdvancedSequenceCommitStepWithChannels)
  - [**niDCPower\_CreateAdvancedSequenceStepWithChannels**](#niDCPower_CreateAdvancedSequenceStepWithChannels)
  - [**niDCPower\_CreateAdvancedSequenceStep**](#niDCPower_CreateAdvancedSequenceStep)
  - [**niDCPower\_DeleteAdvancedSequenceWithChannels**](#niDCPower_DeleteAdvancedSequenceWithChannels)
  - [**niDCPower\_DeleteAdvancedSequence**](#niDCPower_DeleteAdvancedSequence)
# **niDCPower\_ConfigureVoltageLevel**
ViStatus niDCPower\_ConfigureVoltageLevel(ViSession vi, ViConstString channelName, ViReal64 level);
## **Purpose**
Configures the voltage level that the specified channel(s) attempt to generate. A channel must be enabled for the specified voltage level to take effect. Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputEnabled.html'\)) function for more information about enabling an output channel. 

The voltage level setting is applicable only if the output function of the channel is set to NIDCPOWER\_VAL\_DC\_VOLTAGE. Use [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cvinidcpower_ConfigureOutputFunction.html'\)) to set the output function.

Channels actively regulate the voltage at the specified level unless doing so causes a current output greater than the [current limit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LIMIT.html'\)) across the channels' output terminals.

**Related Topics:**

[Constant Voltage Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Voltage.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|level|ViReal64|Specifies the voltage level, in volts, for the output channel(s) generation. <br><br>**Valid Values**:<br>The valid values for this parameter are defined by the voltage level range that is selected using the [niDCPower_ConfigureVoltageLevelRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureVoltageLevelRange.html'\)) function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureVoltageLevelRange**
ViStatus niDCPower\_ConfigureVoltageLevelRange(ViSession vi, ViConstString channelName, ViReal64 range);
## **Purpose**
Configures the voltage level range for the specified channel(s). The configured range defines the valid values the voltage level can be set to using the [niDCPower_ConfigureVoltageLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureVoltageLevel.html'\)) function. The voltage level range setting is applicable only if the output function of the channel is set to NIDCPOWER\_VAL\_DC\_VOLTAGE. Use [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cvinidcpower_ConfigureOutputFunction.html'\)) to set the output function.

Use the [NIDCPOWER_ATTR_VOLTAGE_LEVEL_AUTORANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','NIDCPOWER_ATTR_VOLTAGE_LEVEL_AUTORANGE.html'\)) attribute to enable automatic selection of the voltage level range. 

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|range|ViReal64|Specifies the voltage level range, in volts, on the specified channel(s).<br><br>For valid ranges, refer to the *Ranges* topic for your device in the *NI DC Power Supplies and SMUs Help*. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureCurrentLimit**
ViStatus niDCPower\_ConfigureCurrentLimit(ViSession vi, ViConstString channelName, ViInt32 behavior, ViReal64 limit);
## **Purpose**
Configures the current limit for the specified channel(s). The channel must be enabled for the specified current limit to take effect. Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureOutputEnabled.html'\)) function for more information about enabling the output channel.

The current limit is the current that the output should not exceed when generating the desired [voltage level](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureVoltageLevel.html'\)). The current limit setting is applicable only if the output function of the channel is set to NIDCPOWER\_VAL\_DC\_VOLTAGE. Use [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cvinidcpower_ConfigureOutputFunction.html'\)) to set the output function.

**Related Topics:**

[Compliance](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/compliance.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|behavior|ViInt32|Specifies how the output should behave when the current limit is reached.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_CURRENT\_REGULATE|Controls output current so that it does not exceed the current limit. Power continues to generate even if the current limit is reached.|
| :- | :- |

||||
| :- | :- | :- |
|limit|ViReal64|Specifies the current limit, in amps, on the specified channel(s). The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously.<br><br>**Valid Values:**<br>The valid values for this parameter are defined by the current limit range that is configured using the [niDCPower_ConfigureCurrentLimitRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureCurrentLimitRange.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureCurrentLimitRange**
ViStatus niDCPower\_ConfigureCurrentLimitRange(ViSession vi, ViConstString channelName, ViReal64 range);
## **Purpose**
Configures the current limit range for the specified channel(s).The configured range defines the valid values the current limit can be set to using the [niDCPower_ConfigureCurrentLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureCurrentLimit.html'\)) function. The current limit range setting is applicable only if the output function of the channel is set to NIDCPOWER\_VAL\_DC\_VOLTAGE. Use [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cvinidcpower_ConfigureOutputFunction.html'\)) to set the output function.

Use the [NIDCPOWER_ATTR_CURRENT_LIMIT_AUTORANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','NIDCPOWER_ATTR_CURRENT_LIMIT_AUTORANGE.html'\)) attribute to enable automatic selection of the current limit range. 

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|range|ViReal64|Specifies the current limit range, in amps, for the specified channel(s).<br><br>For valid ranges, refer to the *Ranges* topic for your device in the *NI DC Power Supplies and SMUs Help*. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureOutputResistance**
ViStatus niDCPower\_ConfigureOutputResistance(ViSession vi, ViConstString channelName, ViReal64 resistance);
## **Purpose**
Configures the output resistance that the specified channel(s) attempt to generate. A channel must be enabled for the specified output resistance to take effect.

Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cvinidcpower_ConfigureOutputEnabled.html'\)) function for more information about enabling the output channel. 

Channels actively regulate the current and voltage to reach the specified output resistance, although in DC Voltage output mode, the voltage at the output experiences a "virtual drop" that is proportional to its current. In DC Current output mode, the output experiences a "virtual leakage current" that is proportional to the output voltage.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
Depending on the instrument, output resistance is configurable only if you set the output function of the channel using the niDCPower\_ConfigureOutputFunction function as follows:

- PXIe-4141, PXIe-4143, PXIe-4145: NIDCPOWER\_VAL\_DC\_VOLTAGE
- PXIe-4135, PXIe-4137, PXIe-4139, PXIe-4147: NIDCPOWER\_VAL\_DC\_CURRENT or NIDCPOWER\_VAL\_DC\_VOLTAGE
### **Details: Programmable Resistance Range and Merged Channels**
Using the NIDCPOWER\_ATTR\_MERGED\_CHANNELS attribute to merge SMU outputs affects the valid output resistance range you can program. Refer to [Effect of Merging Channels on Other Functions and Properties](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/merged-channels-api-interactions.html'\)) for details.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|resistance|ViReal64|Specifies the output resistance, in ohms, for the specified channel(s). For more information about configuring output resistance, refer to the topic on output resistance for your instrument. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureCurrentLevel**
ViStatus niDCPower\_ConfigureCurrentLevel(ViSession vi, ViConstString channelName, ViReal64 level);
## **Purpose**
Configures the current level that the specified channel(s) attempt to generate. A channel must be enabled for the specified current level to take effect. Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureOutputEnabled.html'\)) function for more information about enabling the output channel.

The current level setting is applicable only if the output function of the channel is set to NIDCPOWER\_VAL\_DC\_CURRENT. Use [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cvinidcpower_ConfigureOutputFunction.html'\)) to set the output function. Channels actively regulate the current at the specified level unless doing so causes a voltage greater than the [voltage limit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureVoltageLimit.html'\)) across the channels' output terminals. 

**Related Topics:**

[Constant Current Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Current.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|level|ViReal64|Specifies the current level, in amps, to generate for the specified channel(s).<br><br>**Valid Values:**<br>The valid values for this parameter are defined by the current level range that is configured using the [niDCPower_ConfigureCurrentLevelRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureCurrentLevelRange.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureCurrentLevelRange**
ViStatus niDCPower\_ConfigureCurrentLevelRange(ViSession vi, ViConstString channelName, ViReal64 range);
## **Purpose**
Configures the current level range for the specified channel(s). The configured range defines the valid values the current level can be set to using the [niDCPower_ConfigureCurrentLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureCurrentLevel.html'\)) function. The current level range setting is applicable only if the output function of the channel is set to NIDCPOWER\_VAL\_DC\_CURRENT. Use [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cvinidcpower_ConfigureOutputFunction.html'\)) to set the output function. 

Use the [NIDCPOWER_ATTR_CURRENT_LEVEL_AUTORANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','NIDCPOWER_ATTR_CURRENT_LEVEL_AUTORANGE.html'\)) attribute to enable automatic selection of the current level range. 

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|range|ViReal64|Specifies the current level range, in amps, for the specified channel(s).<br><br>For valid ranges, refer to the *Ranges* topic for your device in the *NI DC Power Supplies and SMUs Help*. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureVoltageLimit**
ViStatus niDCPower\_ConfigureVoltageLimit(ViSession vi, ViConstString channelName, ViReal64 limit);
## **Purpose**
Configures the voltage limit for the specified channel(s). The channel must be enabled for the specified voltage limit to take effect. Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureOutputEnabled.html'\)) function for more information about enabling the output channel.

The voltage limit is the voltage that the output should not exceed when generating the desired [current level](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureCurrentLevel.html'\)). The voltage limit setting is applicable only if the output function of the channel is set to NIDCPOWER\_VAL\_DC\_CURRENT. Use [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cvinidcpower_ConfigureOutputFunction.html'\)) to set the output function.

**Related Topics:**

[Compliance](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/compliance.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|limit|ViReal64|Specifies the voltage limit, in volts, on the specified output channel(s). The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously.<br><br>**Valid Values:**<br>The valid values for this parameter are defined by the voltage limit range that is configured using the [niDCPower_ConfigureVoltageLimitRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureVoltageLimitRange.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureVoltageLimitRange**
ViStatus niDCPower\_ConfigureVoltageLimitRange(ViSession vi, ViConstString channelName, ViReal64 range);
## **Purpose**
Configures the voltage limit range for the specified channel(s). The configured range defines the valid values the voltage limit can be set to using the [niDCPower_ConfigureVoltageLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureVoltageLimit.html'\)) function. The voltage limit range setting is applicable only if the output function of the channel is set to NIDCPOWER\_VAL\_DC\_CURRENT. Use [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cvinidcpower_ConfigureOutputFunction.html'\)) to set the output function.

Use the [NIDCPOWER_ATTR_VOLTAGE_LIMIT_AUTORANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','NIDCPOWER_ATTR_VOLTAGE_LIMIT_AUTORANGE.html'\)) attribute to enable automatic selection of the voltage limit range. 

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|range|ViReal64|Specifies the voltage limit range, in volts, on the specified channel(s).<br><br>For valid ranges, refer to the *Ranges* topic for your device in the *NI DC Power Supplies and SMUs Help*. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePulseVoltageLevel**
ViStatus niDCPower\_ConfigurePulseVoltageLevel(ViSession vi, ViConstString channelName, ViReal64 level);
## **Purpose**
Configures the pulse voltage level that specified channel(s) attempt to generate during the on phase of a pulse. A channel must be enabled for the specified voltage level to take effect.

Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputEnabled.html'\)) function for more information about enabling the output channel. The pulse voltage level setting is applicable only if the channel is set to the NIDCPOWER\_VAL\_PULSE\_VOLTAGE output function using the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)) function.

Channels actively regulate the voltage at the specified level unless doing so causes a current greater than the [pulse current limit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_cURRENT_lIMIT.html'\)) through the channels' output terminals.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|level|ViReal64|Specifies the pulse voltage level, in volts, for the output channel(s) generation. <br><br>**Valid Values**:<br>The valid values for this parameter are defined by the voltage level range that is selected using the [niDCPower_ConfigurePulseVoltageLevelRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseVoltageLevelRange.html'\)) function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePulseVoltageLevelRange**
ViStatus niDCPower\_ConfigurePulseVoltageLevelRange(ViSession vi, ViConstString channelName, ViReal64 range);
## **Purpose**
Configures the pulse voltage level range for the specified channel(s).

The configured range defines the valid values to which you can set the pulse voltage level and pulse bias voltage level using the [niDCPower_ConfigurePulseVoltageLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm','NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseVoltageLevel.html'\)) and [niDCPower_ConfigurePulseBiasVoltageLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm','NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseBiasVoltageLevel.html'\)) functions. The pulse voltage level range setting is applicable only if the channel is set to the NIDCPOWER\_VAL\_PULSE\_VOLTAGE output function using the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)) function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|range|ViReal64|Specifies the pulse voltage level range, in volts, on the specified channel(s).<br><br>For valid ranges, refer to the *Ranges* topic for your device in the *NI DC Power Supplies and SMUs Help*. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePulseBiasVoltageLevel**
ViStatus niDCPower\_ConfigurePulseBiasVoltageLevel(ViSession vi, ViConstString channelName, ViReal64 level);
## **Purpose**
Configures the pulse bias voltage level that the specified channel(s) attempt to generate during the off phase of a pulse. The channel must be enabled for the specified voltage level to take effect.

Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputEnabled.html'\)) function for more information about enabling the output channel. The pulse bias voltage level setting is applicable only if the channel is set to the NIDCPOWER\_VAL\_PULSE\_VOLTAGE output function using the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)) function.

Channels actively regulate the voltage at the specified level unless doing so causes a current greater than the [pulse bias current limit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT.html'\)) through the channels' output terminals.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|level|ViReal64|Specifies the pulse bias voltage level, in volts, for the output channel(s) generation. <br><br>**Valid Values**:<br>The valid values for this parameter are defined by the pulse voltage level range that is selected using the [niDCPower_ConfigurePulseVoltageLevelRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseVoltageLevelRange.html'\)) function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePulseCurrentLimit**
ViStatus niDCPower\_ConfigurePulseCurrentLimit(ViSession vi, ViConstString channelName, ViReal64 limit);
## **Purpose**
Configures the pulse current limit for the specified channel(s). A channel must be enabled for the specified current limit to take effect.

Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputEnabled.html'\)) function for more information about enabling the output channel. The pulse current limit is the current that the output must not exceed when generating the desired [pulse voltage level](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_vOLTAGE_lEVEL.html'\)). The pulse current limit setting is only applicable if the channel is set to the NIDCPOWER\_VAL\_PULSE\_VOLTAGE output function using the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)) function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|limit|ViReal64|Specifies the pulse current limit, in amps, on the specified channel(s). The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously.<br><br>**Valid Values:**<br>The valid values for this parameter are defined by the pulse current limit range that is configured using the [niDCPower_ConfigurePulseCurrentLimitRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseCurrentLimitRange.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePulseCurrentLimitRange**
ViStatus niDCPower\_ConfigurePulseCurrentLimitRange(ViSession vi, ViConstString channelName, ViReal64 range);
## **Purpose**
Configures the pulse current limit range for the specified channel(s).

The configured range defines the valid values to which you can set the pulse current limit and pulse bias current limit using the [niDCPower_ConfigurePulseCurrentLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm','NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseCurrentLimit.html'\)) and [niDCPower_ConfigurePulseBiasCurrentLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm','NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseBiasCurrentLimit.html'\)) functions. The pulse current limit range setting is applicable only if the channel is set to the NIDCPOWER\_VAL\_PULSE\_VOLTAGE output function using the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)) function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|range|ViReal64|Specifies the pulse current limit range, in amps, on the specified channel(s).<br><br>For valid ranges, refer to the *Ranges* topic for your device in the *NI DC Power Supplies and SMUs Help*. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePulseBiasCurrentLimit**
ViStatus niDCPower\_ConfigurePulseBiasCurrentLimit(ViSession vi, ViConstString channelName, ViReal64 limit);
## **Purpose**
Configures the pulse bias current limit for the specified channel(s). A channel must be enabled for the specified current limit to take effect.

Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputEnabled.html'\)) function for more information about enabling the output channel. The pulse bias current limit is the current that the output must not exceed when generating the desired [pulse bias voltage level](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_pULSE_bIAS_vOLTAGE_lEVEL.html'\)). The pulse bias current limit setting is only applicable if the channel is set to the NIDCPOWER\_VAL\_PULSE\_VOLTAGE output function using the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)) function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|limit|ViReal64|Specifies the pulse bias current limit, in amps, on the specified channel(s). The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously.<br><br>**Valid Values:**<br>The valid values for this parameter are defined by the pulse current limit range that is configured using the [niDCPower_ConfigurePulseCurrentLimitRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseCurrentLimitRange.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePulseCurrentLevel**
ViStatus niDCPower\_ConfigurePulseCurrentLevel(ViSession vi, ViConstString channelName, ViReal64 level);
## **Purpose**
Configures the pulse current level that the specified channel(s) attempt to generate during the on phase of a pulse. A channel must be enabled for the specified current level to take effect.

Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm','NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputEnabled.html'\)) function for more information about enabling the output channel. The pulse current level setting is applicable only if the channel is set to the NIDCPOWER\_VAL\_PULSE\_CURRENT output function using the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputEnabled.html'\)) function.

Channels actively regulate the current at the specified level unless doing so causes a voltage drop greater than the [pulse voltage limit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_lIMIT.html'\)) across the channels' output terminals.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|level|ViReal64|Specifies the pulse current level, in amps, on the specified channel(s).<br><br>**Valid Values:**<br>The valid values for this parameter are defined by the pulse current level range that is configured using the [niDCPower_ConfigureCurrentPulseLevelRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseCurrentLevelRange.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePulseCurrentLevelRange**
ViStatus niDCPower\_ConfigurePulseCurrentLevelRange(ViSession vi, ViConstString channelName, ViReal64 range);
## **Purpose**
Configures the pulse current level range for the specified channel(s).

The configured range defines the valid values to which you can set the pulse current level and pulse bias current level using the [niDCPower_ConfigurePulseCurrentLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm','NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseCurrentLevel.html'\)) and [niDCPower_ConfigurePulseBiasCurrentLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm','NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseBiasCurrentLevel.html'\)) functions. The pulse current level range setting is applicable only if the channel is set to the NIDCPOWER\_VAL\_PULSE\_CURRENT output function using the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)) function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|range|ViReal64|Specifies the pulse current level range, in amps, on the specified channel(s).<br><br>For valid ranges, refer to the *Ranges* topic for your device in the *NI DC Power Supplies and SMUs Help*. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePulseBiasCurrentLevel**
ViStatus niDCPower\_ConfigurePulseBiasCurrentLevel(ViSession vi, ViConstString channelName, ViReal64 level);
## **Purpose**
Configures the pulse bias current level that the specified channel(s) attempt to generate during the off phase of a pulse. A channel must be enabled for the specified current level to take effect.

Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputEnabled.html'\)) function for more information about enabling the output channel. The pulse current level setting is applicable only if the channel is set to the NIDCPOWER\_VAL\_PULSE\_CURRENT output function using the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)) function.

Channels actively regulate the current at the specified level unless doing so causes a voltage drop greater than the [pulse bias voltage limit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT.html'\)) across the channels' output terminals.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|level|ViReal64|Specifies the pulse bias current level, in amps, on the specified channel(s).<br><br>**Valid Values:**<br>The valid values for this parameter are defined by the pulse current level range that is configured using the [niDCPower_ConfigurePulseCurrentLevelRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseCurrentLevelRange.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePulseVoltageLimit**
ViStatus niDCPower\_ConfigurePulseVoltageLimit(ViSession vi, ViConstString channelName, ViReal64 limit);
## **Purpose**
Configures the pulse voltage limit for the specified channel(s). A channel must be enabled for the specified voltage limit to take effect.

Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputEnabled.html'\)) function for more information about enabling the output channel. The pulse voltage limit is the voltage that the output must not exceed when generating the desired [pulse current level](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_cURRENT_lEVEL.html'\)). The pulse voltage limit setting is only applicable if the channel is set to the NIDCPOWER\_VAL\_PULSE\_CURRENT output function using the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)) function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|limit|ViReal64|Specifies the pulse voltage limit, in volts, on the specified output channel(s). The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously.<br><br>**Valid Values:**<br>The valid values for this parameter are defined by the pulse voltage limit range that is configured using the [niDCPower_ConfigurePulseVoltageLimitRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseVoltageLimitRange.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePulseVoltageLimitRange**
ViStatus niDCPower\_ConfigurePulseVoltageLimitRange(ViSession vi, ViConstString channelName, ViReal64 range);
## **Purpose**
Configures the pulse voltage limit range for the specified channel(s).

The configured range defines the valid values to which you can set the pulse voltage limit and pulse bias voltage limit using the [niDCPower_ConfigurePulseVoltageLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm','NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseVoltageLimit.html'\)) and [niDCPower_ConfigurePulseBiasVoltageLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm','NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseBiasVoltageLimit.html'\)) functions. The pulse voltage limit range setting is applicable only if the channel is set to the NIDCPOWER\_VAL\_PULSE\_CURRENT output function using the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)) function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|range|ViReal64|Specifies the pulse voltage limit range, in volts, on the specified channel(s).<br><br>For valid ranges, refer to the *Ranges* topic for your device in the *NI DC Power Supplies and SMUs Help*. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigurePulseBiasVoltageLimit**
ViStatus niDCPower\_ConfigurePulseBiasVoltageLimit(ViSession vi, ViConstString channelName, ViReal64 limit);
## **Purpose**
Configures the pulse bias voltage limit for the specified channel(s). A channel must be enabled for the specified voltage limit to take effect.

Refer to the [niDCPower_ConfigureOutputEnabled](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputEnabled.html'\)) function for more information about enabling the output channel. The pulse bias voltage limit is the voltage that the output must not exceed when generating the desired [pulse bias current level](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_bIAS_cURRENT_lEVEL.html'\)). The pulse bias voltage limit setting is only applicable if the channel is set to the NIDCPOWER\_VAL\_PULSE\_CURRENT output function using the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)) function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|limit|ViReal64|Specifies the pulse bias voltage limit, in volts, on the specified channel(s). The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously.<br><br>**Valid Values:**<br>The valid values for this parameter are defined by the pulse voltage limit range that is configured using the [niDCPower_ConfigurePulseVoltageLimitRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseVoltageLimitRange.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CreateAdvancedSequenceWithChannels**
ViStatus niDCPower\_CreateAdvancedSequenceWithChannels(ViSession vi, ViConstString sequenceName, ViInt32 attributeIDCount,ViInt32 attributeIDs[], viBoolean setAsActiveSequence);
## **Purpose**
Creates an empty advanced sequence. Call the niDCPower\_CreateAdvancedSequenceStepWithChannels function to add steps to the active advanced sequence or, optionally, the niDCPower\_CreateAdvancedSequenceCommitStepWithChannels function to add a Commit step to the active advanced sequence.

You can create multiple advanced sequences for a channel. Advanced sequences for a particular channel are independent from any advanced sequences of other channels. You can configure advanced sequences for one channel at a time or you can confiugre identical advanced sequences for multiple channels in unison.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Each channel can have only one active advanced sequence at a time.|
| :- | :- |
**Support for this function**

You must set the source mode to Sequence to use this function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
Using the niDCPower\_SetSequence function with Advanced Sequence functions for the same channel in the same session is unsupported.

Use this function in the Uncommitted or Committed programming states.

**Related Topics**:

[Advanced Sequence Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/AdvancedSequenceMode.html'\))

[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\))

[niDCPower_CreateAdvancedSequenceStep](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_CreateAdvancedSequenceStep.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|sequenceName|ViConstString|Specifies the name of the sequence to create. |
|attributeIDCount|ViInt32|Specifies the number of attributes in the attributeIDs array.|
|attributeIDs|ViInt32[]|Specifies the attributes you reconfigure per step in the advanced sequence. The following table lists which attributes can be configured in an advanced sequence for each NI-DCPower device that supports advanced sequencing. A ✓ indicates that the attribute can be configured in advanced sequencing. An ✕ indicates that the attribute cannot be configured in advanced sequencing. |

|**Attribute**|**PXIe-4135**|**PXIe-4136**|**PXIe-4137**|**PXIe-4138**|**PXIe-4139**|**PXIe-4140/4142/4144**|**PXIe-4141/4143/4145**|**PXIe-4147**|**PXIe-4162/4163**|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|[NIDCPOWER_ATTR_DC_NOISE_REJECTION](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_DC_NOISE_REJECTION.html'\))|✓|✕|✓|✕|✓|✕|✕|✓|✓|
|[NIDCPOWER_ATTR_APERTURE_TIME](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_APERTURE_TIME.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_MEASURE_RECORD_LENGTH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_MEASURE_RECORD_LENGTH.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_SENSE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_SENSE.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_OVP_ENABLED](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_OVP_ENABLED.html'\))|✓|✓|✓|✕|✕|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_OVP_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_OVP_LIMIT.html'\))|✓|✓|✓|✕|✕|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_DELAY](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_DELAY.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_OFF_TIME](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_OFF_TIME.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_ON_TIME](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_ON_TIME.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_SOURCE_DELAY](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_SOURCE_DELAY.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_COMPENSATION_FREQUENCY](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_COMPENSATION_FREQUENCY.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_GAIN_BANDWIDTH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_GAIN_BANDWIDTH.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_POLE_ZERO_RATIO](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_POLE_ZERO_RATIO.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_COMPENSATION_FREQUENCY](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_COMPENSATION_FREQUENCY.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_GAIN_BANDWIDTH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_GAIN_BANDWIDTH.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_POLE_ZERO_RATIO](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_POLE_ZERO_RATIO.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_LEVEL](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LEVEL.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_LEVEL_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LEVEL_RANGE.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_LIMIT.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_LIMIT_HIGH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_LIMIT_HIGH.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✕|
|[NIDCPOWER_ATTR_VOLTAGE_LIMIT_LOW](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_LIMIT_LOW.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✕|
|[NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LIMIT.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_LIMIT_HIGH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LIMIT_HIGH.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✕|
|[NIDCPOWER_ATTR_CURRENT_LIMIT_LOW](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LIMIT_LOW.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✕|
|[NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_LEVEL](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_LEVEL.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_LEVEL_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_LEVEL_RANGE.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_OUTPUT_ENABLED](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_OUTPUT_ENABLED.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_OUTPUT_FUNCTION](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_OUTPUT_FUNCTION.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_OUTPUT_RESISTANCE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_OUTPUT_RESISTANCE.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LEVEL](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LEVEL.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT_HIGH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT_HIGH.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT_LOW](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT_LOW.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_CURRENT_LEVEL](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_CURRENT_LEVEL.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_CURRENT_LEVEL_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_CURRENT_LEVEL_RANGE.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_HIGH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_HIGH.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_LOW](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_LOW.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_RANGE.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_HIGH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_HIGH.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_LOW](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_LOW.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LEVEL](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LEVEL.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_HIGH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_HIGH.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_LOW](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_LOW.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL_RANGE.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_TRANSIENT_RESPONSE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_TRANSIENT_RESPONSE.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|

|||<br>|
| :- | :- | :- |
|setAsActiveSequence|ViBoolean|Specifies that this current sequence is active.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CreateAdvancedSequence**
ViStatus niDCPower\_CreateAdvancedSequence(ViSession vi, ViConstString sequenceName, ViInt32 attributeIDCount,ViInt32 attributeIDs[], viBoolean setAsActiveSequence);
## **Purpose**
This function is deprecated. Use [niDCPower_CreateAdvancedSequenceWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_CreateAdvancedSequenceWithChannels.html'\)) instead.

Creates an empty advanced sequence. Call the niDCPower\_CreateAdvancedSequenceStep function to add steps to the active advanced sequence.

You can create multiple advanced sequences in a session.

**Support for this function**

You must set the source mode to Sequence to use this function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
Using the niDCPower\_SetSequence function with Advanced Sequence functions is unsupported.

Use this function in the Uncommitted or Committed programming states. Refer to the [Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\)) topic in the *NI DC Power Supplies and SMUs Help* for more information about NI-DCPower programming states.

**Related Topics**:

[Advanced Sequence Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/AdvancedSequenceMode.html'\))

[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\))

[niDCPower_CreateAdvancedSequenceStep](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_CreateAdvancedSequenceStep.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|sequenceName|ViConstString|Specifies the name of the sequence to create. |
|attributeIDCount|ViInt32|Specifies the number of attributes in the attributeIDs array.|
|attributeIDs|ViInt32[]|Specifies the attributes you reconfigure per step in the advanced sequence. The following table lists which attributes can be configured in an advanced sequence for each NI-DCPower device that supports advanced sequencing. A ✓ indicates that the attribute can be configured in advanced sequencing. An ✕ indicates that the attribute cannot be configured in advanced sequencing. |

|**Attribute**|**PXIe-4135**|**PXIe-4136**|**PXIe-4137**|**PXIe-4138**|**PXIe-4139**|**PXIe-4140/4142/4144**|**PXIe-4141/4143/4145**|**PXIe-4147**|**PXIe-4162/4163**|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|[NIDCPOWER_ATTR_DC_NOISE_REJECTION](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_DC_NOISE_REJECTION.html'\))|✓|✕|✓|✕|✓|✕|✕|✓|✓|
|[NIDCPOWER_ATTR_APERTURE_TIME](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_APERTURE_TIME.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_MEASURE_RECORD_LENGTH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_MEASURE_RECORD_LENGTH.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_SENSE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_SENSE.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✕|
|[NIDCPOWER_ATTR_OVP_ENABLED](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_OVP_ENABLED.html'\))|✓|✓|✓|✕|✕|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_OVP_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_OVP_LIMIT.html'\))|✓|✓|✓|✕|✕|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_DELAY](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_DELAY.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_OFF_TIME](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_OFF_TIME.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_ON_TIME](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_ON_TIME.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_SOURCE_DELAY](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_SOURCE_DELAY.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_COMPENSATION_FREQUENCY](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_COMPENSATION_FREQUENCY.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_GAIN_BANDWIDTH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_GAIN_BANDWIDTH.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_POLE_ZERO_RATIO](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_POLE_ZERO_RATIO.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_COMPENSATION_FREQUENCY](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_COMPENSATION_FREQUENCY.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_GAIN_BANDWIDTH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_GAIN_BANDWIDTH.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_POLE_ZERO_RATIO](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_POLE_ZERO_RATIO.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_LEVEL](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LEVEL.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_LEVEL_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LEVEL_RANGE.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_LIMIT.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_LIMIT_HIGH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_LIMIT_HIGH.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✕|
|[NIDCPOWER_ATTR_VOLTAGE_LIMIT_LOW](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_LIMIT_LOW.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✕|
|[NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LIMIT.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_CURRENT_LIMIT_HIGH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LIMIT_HIGH.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✕|
|[NIDCPOWER_ATTR_CURRENT_LIMIT_LOW](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LIMIT_LOW.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✕|
|[NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_LEVEL](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_LEVEL.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_VOLTAGE_LEVEL_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_VOLTAGE_LEVEL_RANGE.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_OUTPUT_ENABLED](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_OUTPUT_ENABLED.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_OUTPUT_FUNCTION](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_OUTPUT_FUNCTION.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|
|[NIDCPOWER_ATTR_OUTPUT_RESISTANCE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_OUTPUT_RESISTANCE.html'\))|✓|✕|✓|✕|✓|✕|✓|✓|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LEVEL](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LEVEL.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT_HIGH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT_HIGH.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT_LOW](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT_LOW.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_CURRENT_LEVEL](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_CURRENT_LEVEL.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_CURRENT_LEVEL_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_CURRENT_LEVEL_RANGE.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_HIGH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_HIGH.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_LOW](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_LOW.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_RANGE.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_HIGH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_HIGH.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_LOW](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_LOW.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LEVEL](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LEVEL.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_HIGH](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_HIGH.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_LOW](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_LOW.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL_RANGE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL_RANGE.html'\))|✓|✓|✓|✓|✓|✕|✕|✕|✕|
|[NIDCPOWER_ATTR_TRANSIENT_RESPONSE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_TRANSIENT_RESPONSE.html'\))|✓|✓|✓|✓|✓|✓|✓|✓|✓|

|||<br>|
| :- | :- | :- |
|setAsActiveSequence|ViBoolean|Specifies that this current sequence is active.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CreateAdvancedSequenceCommitStepWithChannels**
ViStatus niDCPower\_CreateAdvancedSequenceCommitStepWithChannels(ViSession vi, ViConstString channelName, viBoolean setAsActiveSequenceStep);
## **Purpose**
Creates a Commit step in the Active advanced sequence. A Commit step configures channels to a user-defined known state before starting the advanced sequence.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  You can specify the Active advanced sequence using the NIDCPOWER\_ATTR\_ACTIVE\_ADVANCED\_SEQUENCE attribute.|
| :- | :- |
When you create an advanced sequence step, each attribute you passed to the niDCPower\_CreateAdvancedSequenceWithChannels function is reset to its default value for the new step. To configure the step, you must first designate the new step as the Active step using the NIDCPOWER\_ATTR\_ACTIVE\_ADVANCED\_SEQUENCE attribute or the **setAsActiveStep** parameter of this function. Once the step is Active, use set functions to configure new values for the step.

**Support for this Function**

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
You must set the source mode to NIDCPOWER\_VAL\_SEQUENCE to use this function.

Using the niDCPower\_SetSequence function with Advanced Sequence functions for the same channel in the same session is unsupported.

When a Commit step exists in the Active advanced sequence, you cannot set the niDCPower\_OutputFunction function to NIDCPOWER\_VAL\_PULSE\_VOLTAGE or NIDCPOWER\_VAL\_PULSE\_CURRENT in either the Commit step (-1) or step 0.
### **Details**
**When Does the Commit Step Run in a Sequence?**

The driver applies the Commit step to a channel when it transitions to the Committed state. After the driver applies the Commit step to channels, the driver waits until the source delay has elapsed before waiting for the Start trigger.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|<p>**Note** </p><p>- You can provide a specific source delay for the Commit step if you set NIDCPOWER\_ATTR\_SOURCE\_DELAY as one of the attributes to be configured with the niDCPower\_CreateAdvancedSequenceWithChannels function.</p><p>- If you call niDCPower\_InitiateWithChannels while a channel is in the Uncommitted state, the channel implicitly moves through the Committed state before moving to the Running state.</p>|
| :- | :- |
**Differences Between the Commit Step and Other Steps**

- The source unit does not wait on any triggers before running the Commit step.
- The source unit does not emit a Source Complete Event when the Commit step is complete.
- No measurements are taken in the Commit step, therefore you cannot set the NIDCPOWER\_ATTR\_APERTURE\_TIME, NIDCPOWER\_ATTR\_MEASURE\_RECORD\_LENGTH, and NIDCPOWER\_ATTR\_DC\_NOISE\_REJECTION attributes in the Commit step.
- The NIDCPOWER\_ATTR\_SEQUENCE\_STEP\_DELTA\_TIME attribute does not apply to the Commit step, and you cannot configure the NIDCPOWER\_ATTR\_SEQUENCE\_STEP\_DELTA\_TIME attribute in the Commit step.

**Related Topics**:

[Advanced Sequence Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/AdvancedSequenceMode.html'\))

[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\))

[niDCPower_CreateAdvancedSequence](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_CreateAdvancedSequence.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|setAsActiveStep|ViBoolean|Specifies that this current step in the active sequence is active.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CreateAdvancedSequenceStepWithChannels**
ViStatus niDCPower\_CreateAdvancedSequenceStepWithChannels(ViSession vi, viBoolean setAsActiveSequenceStep);
## **Purpose**
Creates a new advanced sequence step in the advanced sequence specified by the Active advanced sequence. When you create an advanced sequence step, each attribute you passed to the niDCPower\_CreateAdvancedSequenceWithChannels function is reset to its default value for that step unless otherwise specified. 

**Support for this Function**

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
You must set the source mode to NIDCPOWER\_VAL\_SEQUENCE to use this function.

Using the niDCPower\_SetSequence function with Advanced Sequence functions for the same channel in the same session is unsupported.

**Related Topics**:

[Advanced Sequence Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/AdvancedSequenceMode.html'\))

[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\))

[niDCPower_CreateAdvancedSequenceWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_CreateAdvancedSequenceWithChannels.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|setAsActiveStep|ViBoolean|Specifies that this current step in the active sequence is active.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_CreateAdvancedSequenceStep**
ViStatus niDCPower\_CreateAdvancedSequenceStep(ViSession vi, viBoolean setAsActiveSequenceStep);
## **Purpose**
This function is deprecated. Use [niDCPower_CreateAdvancedSequenceStepWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_CreateAdvancedSequenceStepWithChannels.html'\)) instead.

Creates a new advanced sequence step in the advanced sequence specified by the Active advanced sequence. When you create an advanced sequence step, each attribute you passed to the niDCPower\_CreateAdvancedSequence function is reset to its default value for that step unless otherwise specified. 

**Support for this Function**

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
You must set the source mode to NIDCPOWER\_VAL\_SEQUENCE to use this function.

Using the niDCPower\_SetSequence function with Advanced Sequence functions is unsupported.

**Related Topics**:

[Advanced Sequence Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/AdvancedSequenceMode.html'\))

[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\))

[niDCPower_CreateAdvancedSequence](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_CreateAdvancedSequence.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|setAsActiveStep|ViBoolean|Specifies that this current step in the active sequence is active.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_DeleteAdvancedSequenceWithChannels**
ViStatus niDCPower\_DeleteAdvancedSequenceWithChannels(ViSession vi, viConstString sequenceName);
## **Purpose**
Deletes a previously created advanced sequence and all the advanced sequence steps in the advanced sequence. 

**Support for this Function**

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
You must set the source mode to Sequence to use this function.

Using the niDCPower\_SetSequence function with Advanced Sequence functions for the same channel in the same session is unsupported.

**Related Topics**:

[Advanced Sequence Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/AdvancedSequenceMode.html'\))

[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ProgrammingStates.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|sequenceName|ViConstString|specifies the name of the sequence to delete.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_DeleteAdvancedSequence**
ViStatus niDCPower\_DeleteAdvancedSequence(ViSession vi, viConstString sequenceName);
## **Purpose**
This function is deprecated. Use [niDCPower_DeleteAdvancedSequenceWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_DeleteAdvancedSequenceWithChannels.html'\)) instead.

Deletes a previously created advanced sequence and all the advanced sequence steps in the advanced sequence. 

**Support for this Function**

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
You must set the source mode to Sequence to use this function.

Using the niDCPower\_SetSequence function with Advanced Sequence functions is unsupported.

**Related Topics**:

[Advanced Sequence Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/AdvancedSequenceMode.html'\))

[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ProgrammingStates.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|sequenceName|ViConstString|specifies the name of the sequence to delete.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureSourceModeWithChannels**
ViStatus niDCPower\_ConfigureSourceModeWithChannels(ViSession vi, ViInt32 sourceMode);
## **Purpose**
Configures the [NIDCPOWER_ATTR_SOURCE_MODE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_SOURCE_MODE.html'\)) attribute. Specifies whether to run a single output point or a sequence.
### **Related topics:**
[Single Point Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Singlept.html'\))

[Sequence Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Sequencing.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|sourceMode|ViInt32|Specifies the source mode for the specified channel(s).<br><br>**Defined Values**: |

|NIDCPOWER\_VAL\_SINGLE\_POINT (1020)|Applies a single source configuration.|
| :- | :- |
|NIDCPOWER\_VAL\_SEQUENCE (1021)|Applies a list of voltage or current configurations sequentially.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureSourceMode**
ViStatus niDCPower\_ConfigureSourceMode(ViSession vi, ViInt32 sourceMode);
## **Purpose**
This function is deprecated. Use [niDCPower_ConfigureSourceModeWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureSourceModeWithChannels.html'\)) instead.

Configures the [NIDCPOWER_ATTR_SOURCE_MODE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_SOURCE_MODE.html'\)) attribute. Specifies whether to run a single output point or a sequence. Refer to the [Single Point Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Singlept.html'\)) and [Sequence Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Sequencing.html'\)) topics in the *NI DC Power Supplies and SMUs Help* for more information about using this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|sourceMode|ViInt32|Specifies the source mode for the NI-DCPower session.<br><br>**Defined Values**: |

|NIDCPOWER\_VAL\_SINGLE\_POINT (1020)|Applies a single source configuration.|
| :- | :- |
|NIDCPOWER\_VAL\_SEQUENCE (1021)|Applies a list of voltage or current configurations sequentially.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureOutputFunction**
ViStatus niDCPower\_ConfigureOutputFunction(ViSession vi, ViConstString channelName, ViInt32 function);
## **Purpose**
Configures the function the specified channel(s) attempt to generate.

When NIDCPOWER\_VAL\_DC\_VOLTAGE is selected, a channel generates the desired voltage level on the output as long as the output current is below the current limit. The following functions can be used to configure the channel when NIDCPOWER\_VAL\_DC\_VOLTAGE is selected:

- [niDCPower_ConfigureVoltageLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureVoltageLevel.html'\))
- [niDCPower_ConfigureCurrentLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureCurrentLimit.html'\))
- [niDCPower_ConfigureVoltageLevelRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureVoltageLevelRange.html'\))
- [niDCPower_ConfigureCurrentLimitRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureCurrentLimitRange.html'\))

When NIDCPOWER\_VAL\_DC\_CURRENT is selected, a channel generates the desired current level on the output as long as the output voltage is below the voltage limit. The following functions can be used to configure the channel when NIDCPOWER\_VAL\_DC\_CURRENT is selected:

- [niDCPower_ConfigureCurrentLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureCurrentLevel.html'\))
- [niDCPower_ConfigureVoltageLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureVoltageLimit.html'\))
- [niDCPower_ConfigureCurrentLevelRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureCurrentLevelRange.html'\))
- [niDCPower_ConfigureVoltageLimitRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureVoltageLimitRange.html'\))

When NIDCPOWER\_VAL\_PULSE\_VOLTAGE is selected, a channel generates pulses at the desired voltage levels on the output as long as the output current is below the current limit. The following VIs can be used to configure the channel when NIDCPOWER\_VAL\_PULSE\_VOLTAGE is selected:

- [niDCPower_ConfigurePulseVoltageLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseVoltageLevel.html'\))
- [niDCPower_ConfigurePulseBiasVoltageLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseBiasVoltageLevel.html'\))
- [niDCPower_ConfigurePulseCurrentLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseCurrentLimit.html'\))
- [niDCPower_ConfigurePulseBiasCurrentLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseBiasCurrentLimit.html'\))
- [niDCPower_ConfigurePulseVoltageLevelRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseVoltageLevelRange.html'\))
- [niDCPower_ConfigurePulseCurrentLimitRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseCurrentLimitRange.html'\))

When NIDCPOWER\_VAL\_PULSE\_CURRENT is selected, a channel generates pulses at the desired current levels on the output as long as the output voltage is below the voltage limit. The following VIs can be used to configure the channel when NIDCPOWER\_VAL\_PULSE\_CURRENT is selected:

- [niDCPower_ConfigurePulseCurrentLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseCurrentLevel.html'\))
- [niDCPower_ConfigurePulseBiasCurrentLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseBiasCurrentLevel.html'\))
- [niDCPower_ConfigurePulseVoltageLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseVoltageLimit.html'\))
- [niDCPower_ConfigurePulseBiasVoltageLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseBiasVoltageLimit.html'\))
- [niDCPower_ConfigurePulseCurrentLevelRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseCurrentLevelRange.html'\))
- [niDCPower_ConfigurePulseVoltageLimitRange](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigurePulseVoltageLimitRange.html'\))

**Related Topics:**

[Constant Voltage Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Voltage.html'\))

[Constant Current Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Current.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|function|ViInt32|Configures the function to generate for the specified channel(s).<br><br>**Defined Values**: |

|NIDCPOWER\_VAL\_DC\_VOLTAGE (1006)|Sets the output function to DC voltage.|
| :- | :- |
|NIDCPOWER\_VAL\_DC\_CURRENT (1007)|Sets the output function to DC current.|
|NIDCPOWER\_VAL\_PULSE\_VOLTAGE (1049)|Sets the output function to pulse voltage.|
|NIDCPOWER\_VAL\_PULSE\_CURRENT (1050)|Sets the output function to pulse current.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_SetSequence**
ViStatus niDCPower\_SetSequence(ViSession vi, ViConstString channelName, ViReal64 values[], ViReal64 sourceDelays[], ViUInt32 size);
## **Purpose**
Configures a series of voltage or current outputs and corresponding source delays. The source mode must be set to [Sequence](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Sequencing.html'\)) for this function to take effect.

Use this function in the Uncommitted or Committed programming states.
### **Support for this Function**
Using this function and advanced sequence functions for the same channel in the same session is not supported.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
### **Related topics:**
[Configuring the Source Unit](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ConfiguringTheSourceUnit.html'\))

[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you do not pass this control, all channels in the session are used.</p>|
|values|ViReal64[]|Specifies the series of voltage levels or current levels, depending on the configured [output function](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Programming_Output.html'\)). <br><br>**Valid Values**:<br>The valid values for this parameter are defined by the voltage level range or current level range. |
|sourceDelays|ViReal64[]|Specifies the source delay that follows the configuration of each value in the sequence. <br><br>**Valid Values**:<br>The valid values are between 0 and 167 seconds. |
|size|ViUInt32|The number of elements in the Values and the Source Delays arrays. The Values and Source Delays arrays should have the same size. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureOutputEnabled**
ViStatus niDCPower\_ConfigureOutputEnabled(ViSession vi, ViConstString channelName, ViBoolean enabled);
## **Purpose**
Enables or disables generation on the specified channel(s). Depending on the selected output function, the voltage level, current level,or output resistance must be set in addition to enabling the output to generate the desired level. For more information about configuring the output level, refer to [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_ConfigureOutputFunction.html'\)).

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  If a channel is in the [Uncommitted](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html#uncommitted'\)) state, enabling the output does not take effect until you call the [niDCPower_InitiateWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','cviniDCPower_InitiateWithChannels.html'\)) function.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|enabled|ViBoolean|Specifies whether the output channels are enabled or disabled.<br><br>**Defined Values**: |

|VI\_TRUE|Enables generation on the specified output channel(s).|
| :- | :- |
|VI\_FALSE|Disables generation on the specified output channel(s). This parameter has no effect on the output disconnect relay. To toggle the relay, use the NIDCPOWER\_ATTR\_OUTPUT\_CONNECTED attribute.|

|||The default value is VI\_TRUE if you use the niDCPower\_InitializeWithIndependentChannels function to open the session. Otherwise the default value is VI\_FALSE, including when you use a calibration session.|
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

