# Source Attributes
  - [**NIDCPOWER\_ATTR\_SOURCE\_MODE**](#NIDCPOWER_ATTR_SOURCE_MODE)
  - [**NIDCPOWER\_ATTR\_OUTPUT\_FUNCTION**](#NIDCPOWER_ATTR_OUTPUT_FUNCTION)
  - [**NIDCPOWER\_ATTR\_OUTPUT\_ENABLED**](#NIDCPOWER_ATTR_OUTPUT_ENABLED)
  - [**NIDCPOWER\_ATTR\_OUTPUT\_CONNECTED**](#NIDCPOWER_ATTR_OUTPUT_CONNECTED)
  - [**NIDCPOWER\_ATTR\_OUTPUT\_RESISTANCE**](#NIDCPOWER_ATTR_OUTPUT_RESISTANCE)
  - [**NIDCPOWER\_ATTR\_TRANSIENT\_RESPONSE**](#NIDCPOWER_ATTR_TRANSIENT_RESPONSE)
# **NIDCPOWER\_ATTR\_SOURCE\_MODE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150054|ViInt32|R/W|Channel|None|niDCPower\_ConfigureSourceModeWithChannels|
## **Description**
Specifies whether to run a single output point or a sequence. Refer to the [Single Point Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/SinglePt.html'\)) and [Sequence Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Sequencing.html'\)) topics in the *NI DC Power Supplies and SMUs Help* for more information about source modes.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_SINGLE\_POINT (1020)|The source unit applies a single source configuration.|
| :- | :- |
|NIDCPOWER\_VAL\_SEQUENCE (1021)|The source unit sequentially applies a list of voltage or current configurations.|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**
# **NIDCPOWER\_ATTR\_OUTPUT\_FUNCTION**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150008|ViInt32|R/W|Channel|None|[niDCPower_ConfigureOutputFunction](#chmtopic35)|
## **Description**
Configures the function to generate on the specified channel(s).

When NIDCPOWER\_VAL\_DC\_VOLTAGE is selected, the device generates the desired voltage level on the output as long as the output current is below the current limit. You can use the following attributes to configure the channel when NIDCPOWER\_VAL\_DC\_VOLTAGE is selected:

- [NIDCPOWER_ATTR_VOLTAGE_LEVEL](#chmtopic176)
- [NIDCPOWER_ATTR_CURRENT_LIMIT](#chmtopic179)
- [NIDCPOWER_ATTR_CURRENT_LIMIT_HIGH](#chmtopic180)
- [NIDCPOWER_ATTR_CURRENT_LIMIT_LOW](#chmtopic181)
- [NIDCPOWER_ATTR_VOLTAGE_LEVEL_RANGE](#chmtopic177)
- [NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE](#chmtopic182)
- [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234)

When NIDCPOWER\_VAL\_DC\_CURRENT is selected, the device generates the desired current level on the output as long as the output voltage is below the voltage limit. You can use the following attributes to configure the channel when NIDCPOWER\_VAL\_DC\_CURRENT is selected:

- [NIDCPOWER_ATTR_CURRENT_LEVEL](#chmtopic184)
- [NIDCPOWER_ATTR_VOLTAGE_LIMIT](#chmtopic187)
- [NIDCPOWER_ATTR_VOLTAGE_LIMIT_HIGH](#chmtopic188)
- [NIDCPOWER_ATTR_VOLTAGE_LIMIT_LOW](#chmtopic189)
- [NIDCPOWER_ATTR_CURRENT_LEVEL_RANGE](#chmtopic185)
- [NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE](#chmtopic190)
- [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234)

When NIDCPOWER\_VAL\_PULSE\_VOLTAGE is selected, the device generates pulses at the desired pulse voltage levels on the output as long as the output current is below the pulse current limit. The following attributes can be used to configure the channel when NIDCPOWER\_VAL\_PULSE\_VOLTAGE is selected:

- [NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL](#chmtopic192)
- [NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LEVEL](#chmtopic193)
- [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT](#chmtopic195)
- [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_HIGH](#chmtopic196)
- [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_LOW](#chmtopic197)
- [NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT](#chmtopic198)
- [NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_HIGH](#chmtopic199)
- [NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_LOW](#chmtopic200)
- [NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL_RANGE](#chmtopic194)
- [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](#chmtopic201)
- [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234)

When NIDCPOWER\_VAL\_PULSE\_CURRENT is selected, the device generates pulses at the desired pulse current levels on the output as long as the output voltage is below the pulse voltage limit. The following attributes can be used to configure the channel when NIDCPOWER\_VAL\_PULSE\_CURRENT is selected:

- [NIDCPOWER_ATTR_PULSE_CURRENT_LEVEL](#chmtopic202)
- [NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LEVEL](#chmtopic203)
- [NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT](#chmtopic205)
- [NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_HIGH](#chmtopic206)
- [NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_LOW](#chmtopic207)
- [NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT](#chmtopic208)
- [NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT_HIGH](#chmtopic209)
- [NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LIMIT_LOW](#chmtopic210)
- [NIDCPOWER_ATTR_PULSE_CURRENT_LEVEL_RANGE](#chmtopic204)
- [NIDCPOWER_ATTR_PULSE_VOLTAGE_LIMIT_RANGE](#chmtopic211)
- [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234)

**Defined Values**:

|NIDCPOWER\_VAL\_DC\_VOLTAGE (1006)|Sets the output function to DC voltage.|
| :- | :- |
|NIDCPOWER\_VAL\_DC\_CURRENT (1007)|Sets the output function to DC current.|
|NIDCPOWER\_VAL\_PULSE\_VOLTAGE (1049)|Sets the output function to pulse voltage.|
|NIDCPOWER\_VAL\_PULSE\_CURRENT (1050)|Sets the output function to pulse current.|
**Default Value**:

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Constant Voltage Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Voltage.html'\))

[Constant Current Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Current.html'\))
# **NIDCPOWER\_ATTR\_OUTPUT\_ENABLED**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250006|ViBoolean|R/W|Channel|None|[niDCPower_ConfigureOutputEnabled](#chmtopic37)|
## **Description**
Specifies whether the output is enabled (VI\_TRUE) or disabled (VI\_FALSE).

Depending on the value you specify for the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute, you also must set the voltage level or current level in addition to enabling the output.

This attribute has no effect on the output disconnect relay. To toggle the relay, use the [NIDCPOWER_ATTR_OUTPUT_CONNECTED](#chmtopic167) attribute. 

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  If channels are in the Committed or Uncommitted states, enabling the output does not take effect until you call the [niDCPower_InitiateWithChannels](#chmtopic49) function. Refer to the [Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\)) topic in the *NI DC Power Supplies and SMUs Help* for more information about NI-DCPower programming states.|
| :- | :- |
**Defined Values**:

|VI\_FALSE (0)|Disables generation on the specified channels.|
| :- | :- |
|VI\_TRUE (1)|Enables generation on the specified channels.|
**Default Value**: 

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**
# **NIDCPOWER\_ATTR\_OUTPUT\_CONNECTED**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150060|ViBoolean|R/W|Channel|None|None|
## **Description**
Specifies whether the output relay is connected (closed) or disconnected (open). The [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute does not change based on this attribute; they are independent of each other.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Set this attribute to VI\_FALSE to disconnect the output terminal from the output.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Only disconnect the output when disconnecting is necessary for your application. For example, a battery connected to the output terminal might discharge unless the relay is disconnected. Excessive connecting and disconnecting of the output can cause premature wear on electromechanical relays, such as those used by the PXIe-4147, PXI-4132, or PXIe-4138/39.|
| :- | :- |
**Defined Values:**

|VI\_FALSE (0)|The output relay is disconnected (open).|
| :- | :- |
|VI\_TRUE (1)|The output relay is connected (closed).|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**
# **NIDCPOWER\_ATTR\_OUTPUT\_RESISTANCE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150061|ViReal64|R/W|Channel|None|[niDCPower_ConfigureOutputResistance](#chmtopic9)|
## **Description**
Specifies the output resistance that the device attempts to generate for the specified channel(s).

Depending on the instrument, output resistance is configurable only if you set the output function of the channel using the [niDCPower_ConfigureOutputFunction](NIDCPowerCRef.chm::/cviniDCPower_ConfigureOutputFunction.html) function as follows:

- PXIe-4141, PXIe-4143, PXIe-4145: NIDCPOWER\_VAL\_DC\_VOLTAGE
- PXIe-4135, PXIe-4137, PXIe-4139, PXIe-4147: NIDCPOWER\_VAL\_DC\_CURRENT or NIDCPOWER\_VAL\_DC\_VOLTAGE

**Valid Values**: Vary by device. Refer to the device specifications or the Programmable Output Resistance topic for your device for more information about supported values.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Using the [Merged Channels](#chmtopic240) attribute to merge SMU outputs affects the valid output resistance range you can program. Refer to [Effect of Merging Channels on Other Functions and Properties](NI_DC_Power_Supplies_Help.chm::/merged-channels-api-interactions.html) for details.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Default Value**: 

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[**Output Resistance](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4154_Prog_Output_resist.html'\)) -
# **NIDCPOWER\_ATTR\_TRANSIENT\_RESPONSE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150062|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the transient response.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_SLOW (1041)|Slow transient response time. Refer to [Configuring Transient Response](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/CompensatingforLoad.html'\)) for supported devices.|
| :- | :- |
|NIDCPOWER\_VAL\_NORMAL (1038)|Normal transient response time.|
|NIDCPOWER\_VAL\_FAST (1039)|Fast transient response time.|
|NIDCPOWER\_VAL\_CUSTOM (1042)|Custom transient response time. If you select this value, you can then specify values for the [NIDCPOWER_ATTR_VOLTAGE_GAIN_BANDWIDTH](#chmtopic170), [NIDCPOWER_ATTR_VOLTAGE_COMPENSATION_FREQUENCY](#chmtopic171), [NIDCPOWER_ATTR_VOLTAGE_POLE_ZERO_RATIO](#chmtopic172), [NIDCPOWER_ATTR_CURRENT_GAIN_BANDWIDTH](#chmtopic173), [NIDCPOWER_ATTR_CURRENT_COMPENSATION_FREQUENCY](#chmtopic174), and [NIDCPOWER_ATTR_CURRENT_POLE_ZERO_RATIO](#chmtopic175) attributes. Refer to [Configuring Transient Response](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/CompensatingforLoad.html'\)) for supported devices.|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Transient Response](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Transient_Response.html'\))
