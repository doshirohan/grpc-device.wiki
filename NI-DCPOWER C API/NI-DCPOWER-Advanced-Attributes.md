# Advanced Attributes
  - [**NIDCPOWER\_ATTR\_SOURCE\_DELAY**](#NIDCPOWER_ATTR_SOURCE_DELAY)
  - [**NIDCPOWER\_ATTR\_PULSE\_BIAS\_DELAY**](#NIDCPOWER_ATTR_PULSE_BIAS_DELAY)
  - [**NIDCPOWER\_ATTR\_PULSE\_ON\_TIME**](#NIDCPOWER_ATTR_PULSE_ON_TIME)
  - [**NIDCPOWER\_ATTR\_PULSE\_OFF\_TIME**](#NIDCPOWER_ATTR_PULSE_OFF_TIME)
  - [**NIDCPOWER\_ATTR\_OVERRANGING\_ENABLED**](#NIDCPOWER_ATTR_OVERRANGING_ENABLED)
  - [**NIDCPOWER\_ATTR\_OUTPUT\_CAPACITANCE**](#NIDCPOWER_ATTR_OUTPUT_CAPACITANCE)
  - [**NIDCPOWER\_ATTR\_SEQUENCE\_LOOP\_COUNT**](#NIDCPOWER_ATTR_SEQUENCE_LOOP_COUNT)
  - [**NIDCPOWER\_ATTR\_SEQUENCE\_LOOP\_COUNT\_IS\_FINITE**](#NIDCPOWER_ATTR_SEQUENCE_LOOP_COUNT_IS_FINITE)
  - [**NIDCPOWER\_ATTR\_OVP\_ENABLED**](#NIDCPOWER_ATTR_OVP_ENABLED)
  - [**NIDCPOWER\_ATTR\_OVP\_LIMIT**](#NIDCPOWER_ATTR_OVP_LIMIT)
  - [**NIDCPOWER\_ATTR\_COMPLIANCE\_LIMIT\_SYMMETRY**](#NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY)
  - [**NIDCPOWER\_ATTR\_SEQUENCE\_STEP\_DELTA\_TIME**](#NIDCPOWER_ATTR_SEQUENCE_STEP_DELTA_TIME)
  - [**NIDCPOWER\_ATTR\_SEQUENCE\_STEP\_DELTA\_TIME\_ENABLED**](#NIDCPOWER_ATTR_SEQUENCE_STEP_DELTA_TIME_ENABLED)
  - [**NIDCPOWER\_ATTR\_ACTUAL\_POWER\_ALLOCATION**](#NIDCPOWER_ATTR_ACTUAL_POWER_ALLOCATION)
  - [**NIDCPOWER\_ATTR\_POWER\_ALLOCATION\_MODE**](#NIDCPOWER_ATTR_POWER_ALLOCATION_MODE)
  - [**NIDCPOWER\_ATTR\_REQUESTED\_POWER\_ALLOCATION**](#NIDCPOWER_ATTR_REQUESTED_POWER_ALLOCATION)
  - [**NIDCPOWER\_ATTR\_MERGED\_CHANNELS**](#NIDCPOWER_ATTR_MERGED_CHANNELS)
# **NIDCPOWER\_ATTR\_SOURCE\_DELAY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150051|ViReal64|R/W|Channel|Yes|None|
## **Description**
Determines when, in seconds, the device generates the Source Complete event, potentially starting a measurement if the [NIDCPOWER_ATTR_MEASURE_WHEN](#chmtopic259) attribute is set to NIDCPOWER\_VAL\_AUTOMATICALLY\_AFTER\_SOURCE\_COMPLETE.

Refer to the [Single Point Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/SinglePt.html'\)) and [Sequence Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Sequencing.html'\)) topics for more information.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** For the PXIe-4147 and PXIe-4162/4163, 0-10 seconds. For all other supported instruments, 0 to 167 seconds.

**Default Value:** 0.01667 seconds

**Related Topics:**

[Settling Time](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/SettlingTime.html'\))
# **NIDCPOWER\_ATTR\_PULSE\_BIAS\_DELAY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150092 |ViReal64|R/W|Channel|None|N/A|
## **Description**
Determines when, in seconds, the device generates the Pulse Complete event after generating the "off" level of a pulse.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values**: 0 to 167 seconds

**Default Value**: 16.67 milliseconds
# **NIDCPOWER\_ATTR\_PULSE\_ON\_TIME**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150093 |ViReal64|R/W|Channel|None|N/A|
## **Description**
Determines the length, in seconds, of the on phase of a pulse.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values**: For the PXIe-4139 (40 W), 10 microseconds to 167 seconds. For all other supported devices, 50 microseconds to 167 microseconds.

**Default Value**: 34 milliseconds
# **NIDCPOWER\_ATTR\_PULSE\_OFF\_TIME**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150094 |ViReal64|R/W|Channel|None|N/A|
## **Description**
Determines the length, in seconds, of the off phase of a pulse.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values**: 50 microseconds to 167 seconds

**Default Value**: 34 milliseconds
# **NIDCPOWER\_ATTR\_OVERRANGING\_ENABLED**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150007|ViBoolean|R/W|Channel|None|None|
## **Description**
Specifies whether NI-DCPower allows setting the [voltage level](#chmtopic176), [current level](#chmtopic184), [voltage limit](#chmtopic187) and [current limit](#chmtopic179) outside the device specification limits. VI\_TRUE means that overranging is enabled.

Refer to the [Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\)) topic for more information about overranging.

**Defined Values:**

|VI\_TRUE (1)|Overranging is enabled.|
| :- | :- |
|VI\_FALSE (0)|Overranging is disabled.|
**Default Value:** VI\_FALSE

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
# **NIDCPOWER\_ATTR\_OUTPUT\_CAPACITANCE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150014|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies whether to use a low or high capacitance on the output for the specified channel(s).

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Refer to the [NI PXI-4130 Output Capacitance Selection](NI_DC_Power_Supplies_Help.chm::/4130_Output_Cap_Select.html) topic in the *NI DC Power Supplies and SMUs Help* for more information about capacitance.

**Defined Values:**

|NIDCPOWER\_VAL\_LOW (1010)|Output capacitance is low.|
| :- | :- |
|NIDCPOWER\_VAL\_HIGH (1011)|Output capacitance is high.|
**Related Topics:**

[Output Capacitance](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Capacitance.html'\))
# **NIDCPOWER\_ATTR\_SEQUENCE\_LOOP\_COUNT**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150025|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the number of times a sequence is run after initiation.

Refer to the [Sequence Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Sequencing.html'\)) topic in the *NI DC Power Supplies and SMUs Help* for more information about the sequence loop count.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices. When the [NIDCPOWER_ATTR_SEQUENCE_LOOP_COUNT_IS_FINITE](#chmtopic231) attribute is set to VI\_FALSE, the NIDCPOWER\_ATTR\_SEQUENCE\_LOOP\_COUNT attribute is ignored.|
| :- | :- |
**Valid Range**: For the PXIe-4147 and PXIe-4162/4163, 1 to 10000. For all other supported instruments, 1 to 134217727.

**Default Value**: 1

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Related Topics:**
# **NIDCPOWER\_ATTR\_SEQUENCE\_LOOP\_COUNT\_IS\_FINITE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150078|ViBoolean|R/W|Channel|None|None|
## **Description**
Specifies whether a sequence should repeat indefinitely.

Refer to the [Sequence Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Sequencing.html'\)) topic in the *NI DC Power Supplies and SMUs Help* for more information about infinite sequencing.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. When the NIDCPOWER\_ATTR\_SEQUENCE\_LOOP\_COUNT\_IS\_FINITE attribute is set to VI\_FALSE, the [NIDCPOWER_ATTR_SEQUENCE_LOOP_COUNT](#chmtopic230) attribute is ignored.|
| :- | :- |
**Default Value**: VI\_TRUE

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Related Topics:**
# **NIDCPOWER\_ATTR\_OVP\_ENABLED**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250002|ViBoolean|R/W|Channel|None|None|
## **Description**
Enables (VI\_TRUE) or disables (VI\_FALSE) overvoltage protection (OVP).

Refer to the [Output Overvoltage Protection](NI_DC_Power_Supplies_Help.chm::/OutputOvervoltageProtection.html) topic for more information about overvoltage protection.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Defined Values:** 

|VI\_FALSE (0)|Overvoltage protection is disabled.|
| :- | :- |
|VI\_TRUE (1)|Overvoltage protection is enabled.|

**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Output Overvoltage Protection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/OutputOvervoltageProtection.html'\))

[PXIe-4135 Protection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4135_Protection.html'\))

[NI PXIe-4136/4137 Protection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4136_4137_Protection.html'\))

[NI PXIe-4154 Protection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4154_Protection.html'\))
# **NIDCPOWER\_ATTR\_OVP\_LIMIT**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250003|ViReal64|R/W|Channel|None|N/A|
## **Description**
Determines the voltage limit, in volts, beyond which overvoltage protection (OVP) engages. The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously. For example, setting the OVP Limit to 65 will configure the OVP feature to trigger an OVP error if the output exceeds ±65 V.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:**

Valid values vary by device.

**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device. 

**Related Topics:**

[PXIe-4135 Protection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4135_Protection.html'\))

[NI PXIe-4136/4137 Protection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4136_4137_Protection.html'\))
# **NIDCPOWER\_ATTR\_COMPLIANCE\_LIMIT\_SYMMETRY**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150184|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies whether current generation limits and voltage generation limits for the device are applied symmetrically about 0 V and 0 A or asymmetrically with respect to 0 V and 0 A.

When set to NIDCPOWER\_VAL\_SYMMETRIC, voltage limits and current limits are set using a single attribute with a positive value. The resulting range is bounded by this positive value and its opposite.

When set to NIDCPOWER\_VAL\_ASYMMETRIC, you must separately set a limit high and a limit low using distinct attributes.

For asymmetric limits, the range bounded by the limit high and limit low must include zero.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Refer to [Supported Attributes by Device](NIDCPowerCRef.chm::/supportedAttributes.html) for information about supported devices.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_SYMMETRIC (0)|Compliance limits are specified symmetrically about 0.|
| :- | :- |
|NIDCPOWER\_VAL\_ASYMMETRIC (1)|Compliance limits can be specified asymmetrically with respect to 0.|
**Default Value:** NIDCPOWER\_VAL\_SYMMETRIC

**Related Topics:**

[Compliance](NI_DC_Power_Supplies_Help.chm::/compliance.html)

[Ranges](NI_DC_Power_Supplies_Help.chm::/ranges.html)

[Changing Ranges](NI_DC_Power_Supplies_Help.chm::/changing_ranges.html)

[Overranging](NI_DC_Power_Supplies_Help.chm::/overranging.html)
# **NIDCPOWER\_ATTR\_SEQUENCE\_STEP\_DELTA\_TIME**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150198|ViReal64|R/W|Channel|Yes|N/A|
## **Description**
Specifies the amount of time, in seconds, between the start of two consecutive steps in a sequence.

You can specify this attribute as one of the **attributeIDs** when calling the [niDCPower_CreateAdvancedSequenceWithChannels](#chmtopic26) function. In this case, this attribute specifies the amount of time between the start of the active step and the start of the next step.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
This attribute is applicable only if the [NIDCPOWER_ATTR_SEQUENCE_STEP_DELTA_TIME_ENABLED](#chmtopic236) attribute is set to VI\_TRUE. This attribute does not apply to the last step of the last iteration of a sequence.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**You can set values for the [NIDCPOWER_ATTR_SOURCE_DELAY](#chmtopic224) and Measure attributes in conjunction with this attribute. Values for NIDCPOWER\_ATTR\_SOURCE\_DELAY may conflict with the value of this attribute; Measure attributes may conflict with the value of this attribute only if the [NIDCPOWER_ATTR_MEASURE_WHEN](#chmtopic259) attribute is set to NIDCPOWER\_VAL\_AUTOMATICALLY\_AFTER\_SOURCE\_COMPLETE.|
| :- | :- |
**Valid Values**

|**Device**|**Values**|
| :-: | :-: |
|PXIe4135<br>PXIe4136/4137<br>PXIe4138/4139|[12.5 μs, 60 s]|
|PXIe4140/4141<br>PXIe4142/4143<br>PXIe4144/4145|[10 μs, 60 s]|
**Default Value:** Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  NIDCPower coerces the value you specify for this attribute to the nearest multiple of a device-specific resolution. You can read back the value of this attribute to determine the coerced value. |
| :- | :- |

|**Device**|**Selected Value**|**Resolution**|
| :-: | :-: | :-: |
|PXIe4135<br>PXIe4136/4137<br>PXIe4138/4139|[12.5 μs, 21.4748 s]|10 ns|
||(21.4748 s, 60 s]|10 μs|
|PXIe4140/4141<br>PXIe4142/4143<br>PXIe4144/4145|[10 μs, 233.0169 ms]|27.7778 ns|
||(233.0169 ms, 60 s]|10 μs|

|||
| :- | :- |
**Related Topics:**

[Sequence Step Delta Time](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/SequenceStepDeltaTime.html'\))

[Sequence Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Sequencing.html'\))

[Advanced Sequencing](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/AdvancedSequenceMode.html'\))
# **NIDCPOWER\_ATTR\_SEQUENCE\_STEP\_DELTA\_TIME\_ENABLED**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150199|ViBoolean|R/W|Channel|None|N/A|
## **Description**
Specifies whether the [NIDCPOWER_ATTR_SEQUENCE_STEP_DELTA_TIME](#chmtopic235) attribute is enabled (VI\_TRUE) or disabled (VI\_FALSE).

When this attribute is set to VI\_TRUE, you can set the NIDCPOWER\_ATTR\_SEQUENCE\_STEP\_DELTA\_TIME attribute to control the time between consecutive steps in the sequence.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is notsupported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
This attribute is applicable only if the [NIDCPOWER_ATTR_SOURCE_MODE](#chmtopic164) attribute is set to NIDCPOWER\_VAL\_SEQUENCE and may be set to VI\_TRUE only if:

- The [NIDCPOWER_ATTR_SOURCE_TRIGGER_TYPE](#chmtopic267) attribute is set to NIDCPOWER\_VAL\_NONE;
- The [NIDCPOWER_ATTR_SEQUENCE_ADVANCE_TRIGGER_TYPE](#chmtopic275) attribute is set to NIDCPOWER\_VAL\_NONE; and
- The [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_VOLTAGE or NIDCPOWER\_VAL\_DC\_CURRENT.

**Default Value:** Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Sequence Step Delta Time](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/SequenceStepDeltaTime.html'\))

[Sequence Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Sequencing.html'\))

[Advanced Sequencing](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/AdvancedSequenceMode.html'\))
# **NIDCPOWER\_ATTR\_ACTUAL\_POWER\_ALLOCATION**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150205|ViReal64|RO|Channel|None|N/A|
## **Description**
Returns the power, in watts, the device is sourcing on the active channels if the [NIDCPOWER_ATTR_POWER_ALLOCATION_MODE](NIDCPowerCRef.chm::/NIDCPOWER_ATTR_POWER_ALLOCATION_MODE.html) attribute is set to NIDCPOWER\_VAL\_POWER\_ALLOCATION\_MODE\_AUTOMATIC or NIDCPOWER\_VAL\_POWER\_ALLOCATION\_MODE\_MANUAL.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values**: [0, device per-channel maximum power]

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute returns 1 when the [NIDCPOWER_ATTR_POWER_ALLOCATION_MODE](NIDCPowerCRef.chm::/NIDCPOWER_ATTR_POWER_ALLOCATION_MODE.html) attribute is set to NIDCPOWER\_VAL\_POWER\_ALLOCATION\_MODE\_DISABLED.|
| :- | :- |
**Default Value**: Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.
# **NIDCPOWER\_ATTR\_POWER\_ALLOCATION\_MODE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150207|ViInt32|RW|Channel|None|N/A|
## **Description**
Determines whether the device sources the power its output configuration requires or a specific wattage you request; determines whether NIDCPower proactively checks that this sourcing power is within the maximum per-channel and overall sourcing power of the device.

When this attribute configures NIDCPower to perform a sourcing power check, a device is not permitted to source power in excess of its maximum per-channel or overall sourcing power. If the check determines an output configuration or power request would require the device to do so, NIDCPower returns an error.

When this attribute does not configure NIDCPower to perform a sourcing power check, a device complies with requests to source power in excess of its maximum per-channel or overall sourcing power and may shut down to prevent damage.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices. Devices that do not support this attribute behave as if this attribute were set to NIDCPOWER\_VAL\_POWER\_ALLOCATION\_MODE\_DISABLED.|
| :- | :- |
**Defined Values**:

|NIDCPOWER\_VAL\_POWER\_ALLOCATION\_MODE\_DISABLED (1058)|The device attempts to source, on each active channel, the power that the present source configuration requires; NIDCPower does not perform a sourcing power check. If the required power is greater than the maximum sourcing power, the device attempts to source the required amount and may shut down to prevent damage.|
| :- | :- |
|NIDCPOWER\_VAL\_POWER\_ALLOCATION\_MODE\_AUTOMATIC (1059)|The device attempts to source, on each active channel, the power that the present source configuration requires; NIDCPower performs a sourcing power check. If the required power is greater than the maximum sourcing power, the device does not exceed the maximum power, and NIDCPower returns an error.|
|NIDCPOWER\_VAL\_POWER\_ALLOCATION\_MODE\_MANUAL (1060)|The device attempts to source, on each active channel, the power you request with the [NIDCPOWER_ATTR_REQUESTED_POWER_ALLOCATION](NIDCPowerCRef.chm::/NIDCPOWER_ATTR_REQUESTED_POWER_ALLOCATION.html) attribute; NIDCPower performs a sourcing power check. If the requested power is either less than the required power for the present source configuration or greater than the maximum sourcing power, the device does not exceed the requested or allowed power, respectively, and NIDCPower returns an error.|
**Default Value**: Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.
# **NIDCPOWER\_ATTR\_REQUESTED\_POWER\_ALLOCATION**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150206|ViReal64|RW|Channel|None|N/A|
## **Description**
Specifies the power, in watts, to request the device to source from each active channel.

This attribute defines the power to source from the device only if the [NIDCPOWER_ATTR_POWER_ALLOCATION_MODE](NIDCPowerCRef.chm::/NIDCPOWER_ATTR_POWER_ALLOCATION_MODE.html) attribute is set to NIDCPOWER\_VAL\_POWER\_ALLOCATION\_MODE\_MANUAL.

The power you request with this attribute may be incompatible with the power a given source configuration requires or the power the device can provide:

|**Incompatibility**|**Behavior**|
| :-: | :-: |
|Requested power < power required for source configuration|Device does not exceed the requested power NIDCPower returns an error |
|Requested power > maximum per-channel or overall sourcing power|Device does not exceed the allowed power NIDCPower returns an error |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values**: [0, device per-channel maximum power]

**Default Value**: Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.
# **NIDCPOWER\_ATTR\_MERGED\_CHANNELS**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150249|ViString|RW|Channel|None|N/A|
## **Description**
Specifies the channel(s) to merge with a designated primary channel of an SMU in order to increase the maximum current you can source from the SMU.

This attribute designates the merge channels to combine with a primary channel. To designate the primary channel, do the following:

- Initialize the session to the primary channel only
- Pass the primary channel to the **channelName** control of the appropriate set function

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  You cannot change the merge configuration with this property when channels are in the Running state.|
| :- | :- |
For complete information on using merged channels with this property, including valid merge configurations, refer to [Merged Channels](NI_DC_Power_Supplies_Help.chm::/merged-channels.html) in the *NI DC Power Supplies and SMUs Help*.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Default Value**: Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.
### **Related Topics**
[Increasing SMU Output Current by Merging Channels](NI_DC_Power_Supplies_Help.chm::/increasing-smu-current-merging-channels.html)

[Effect of Merging Channels on Other Functions and Properties](NI_DC_Power_Supplies_Help.chm::/merged-channels-api-interactions.html)

[Unmerging Merged Channels](NI_DC_Power_Supplies_Help.chm::/unmerging-merged-smu-channels.html)

[Programming States](NI_DC_Power_Supplies_Help.chm::/programmingStates.html)

[Remote Sense](NI_DC_Power_Supplies_Help.chm::/SenseRemote.html)
