# Volatage Attributes
  - [**NIDCPOWER\_ATTR\_VOLTAGE\_LEVEL**](#NIDCPOWER_ATTR_VOLTAGE_LEVEL)
  - [**NIDCPOWER\_ATTR\_VOLTAGE\_LEVEL\_RANGE**](#NIDCPOWER_ATTR_VOLTAGE_LEVEL_RANGE)
  - [**NIDCPOWER\_ATTR\_VOLTAGE\_LEVEL\_AUTORANGE**](#NIDCPOWER_ATTR_VOLTAGE_LEVEL_AUTORANGE)
  - [**NIDCPOWER\_ATTR\_CURRENT\_LIMIT**](#NIDCPOWER_ATTR_CURRENT_LIMIT)
  - [**NIDCPOWER\_ATTR\_CURRENT\_LIMIT\_HIGH**](#NIDCPOWER_ATTR_CURRENT_LIMIT_HIGH)
  - [**NIDCPOWER\_ATTR\_CURRENT\_LIMIT\_LOW**](#NIDCPOWER_ATTR_CURRENT_LIMIT_LOW)
  - [**NIDCPOWER\_ATTR\_CURRENT\_LIMIT\_RANGE**](#NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE)
  - [**NIDCPOWER\_ATTR\_CURRENT\_LIMIT\_AUTORANGE**](#NIDCPOWER_ATTR_CURRENT_LIMIT_AUTORANGE)
# **NIDCPOWER\_ATTR\_VOLTAGE\_LEVEL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250001|ViReal64|R/W|Channel|None|[niDCPower_ConfigureVoltageLevel](#chmtopic5)|
## **Description**
Specifies the voltage level, in volts, that the device attempts to generate on the specified channel(s).

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_VOLTAGE.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled for the specified voltage level to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |
**Valid Values**: The valid values for this attribute are defined by the values you specify for the [NIDCPOWER_ATTR_VOLTAGE_LEVEL_RANGE](#chmtopic177) attribute.

**Related Topics:**

[Constant Voltage Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Voltage.html'\))
# **NIDCPOWER\_ATTR\_VOLTAGE\_LEVEL\_RANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150005|ViReal64|R/W|Channel|Yes|[niDCPower_ConfigureVoltageLevelRange](#chmtopic6)|
## **Description**
Specifies the voltage level range, in volts, for the specified channel(s).

The range defines the valid values to which the voltage level can be set. Use the [NIDCPOWER_ATTR_VOLTAGE_LEVEL_AUTORANGE](#chmtopic178) attribute to enable automatic selection of the voltage level range.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_VOLTAGE.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled for the specified voltage level range to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |
For valid ranges, refer to the ranges topic for your device in the *NI DC Power Supplies and SMUs Help*.

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
# **NIDCPOWER\_ATTR\_VOLTAGE\_LEVEL\_AUTORANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150015|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies whether NI-DCPower automatically selects the voltage level range based on the desired voltage level for the specified channel(s).

If you set this attribute to NIDCPOWER\_VAL\_ON, NI-DCPower ignores any changes you make to the [NIDCPOWER_ATTR_VOLTAGE_LEVEL_RANGE](#chmtopic177) attribute. If you change the NIDCPOWER\_ATTR\_VOLTAGE\_LEVEL\_AUTORANGE attribute from NIDCPOWER\_VAL\_ON to NIDCPOWER\_VAL\_OFF, NI-DCPower retains the last value the NIDCPOWER\_ATTR\_VOLTAGE\_LEVEL\_RANGE attribute was set to (or the default value if the attribute was never set) and uses that value as the voltage level range.

Query the NIDCPOWER\_ATTR\_VOLTAGE\_LEVEL\_RANGE attribute by using the [niDCPower_GetAttributeViInt32](#chmtopic95) function for information about which range NI-DCPower automatically selects.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_VOLTAGE.

**Defined Values:**

|NIDCPOWER\_VAL\_OFF (0)|NI-DCPower does not automatically select the voltage level range.|
| :- | :- |
|NIDCPOWER\_VAL\_ON (1)|NI-DCPower automatically selects the voltage level range.|
**Default Value:** NIDCPOWER\_VAL\_OFF

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
# **NIDCPOWER\_ATTR\_CURRENT\_LIMIT**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250005|ViReal64|R/W|Channel|None|[niDCPower_ConfigureCurrentLimit](#chmtopic7)|
## **Description**
Specifies the current limit, in amps, that the output cannot exceed when generating the desired voltage level on the specified channel(s).

The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_VOLTAGE and the [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234) attribute is set to NIDCPOWER\_VAL\_SYMMETRIC.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled for the specified current limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |
**Valid Values:** The valid values for this attribute are defined by the values to which [NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE](#chmtopic182) attribute is set.

**Related Topics:**

[Compliance](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/compliance.html'\))
# **NIDCPOWER\_ATTR\_CURRENT\_LIMIT\_HIGH**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150187|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the maximum current, in amps, that the output can produce when generating the desired voltage on the specified channel(s).

This attribute is applicable only if the [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234) attribute is set to NIDCPOWER\_VAL\_ASYMMETRIC and the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_VOLTAGE.

You must also specify [NIDCPOWER_ATTR_CURRENT_LIMIT_LOW](#chmtopic181) to complete the asymmetric range.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled and the output relay must be connected for the specified limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute and the [NIDCPOWER_ATTR_OUTPUT_CONNECTED](#chmtopic167) attribute for more information about enabling the output channel and connecting the output relay respectively.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** [1% of [NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE](#chmtopic182), [NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE](#chmtopic182)]

- The range bounded by the limit high and limit low must include zero.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The limit may be extended beyond the selected limit range if the [NIDCPOWER_ATTR_OVERRANGING_ENABLED](#chmtopic228) attribute is set to VI\_TRUE.|
| :- | :- |
**Default Value:** Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](NI_DC_Power_Supplies_Help.chm::/ranges.html)

[Changing Ranges](NI_DC_Power_Supplies_Help.chm::/changing_ranges.html)

[Overranging](NI_DC_Power_Supplies_Help.chm::/overranging.html)
# **NIDCPOWER\_ATTR\_CURRENT\_LIMIT\_LOW**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150188|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the minimum current, in amps, that the output can produce when generating the desired voltage on the specified channel(s).

This attribute is applicable only if the [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234) attribute is set to NIDCPOWER\_VAL\_ASYMMETRIC and the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_VOLTAGE.

You must also specify [NIDCPOWER_ATTR_CURRENT_LIMIT_HIGH](#chmtopic180) to complete the asymmetric range.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled and the output relay must be connected for the specified limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute and the [NIDCPOWER_ATTR_OUTPUT_CONNECTED](#chmtopic167) attribute for more information about enabling the output channel and connecting the output relay respectively.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** [-[NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE](#chmtopic182), -1% of [NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE](#chmtopic182)]

- The range bounded by the limit high and limit low must include zero.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The limit may be extended beyond the selected limit range if the [NIDCPOWER_ATTR_OVERRANGING_ENABLED](#chmtopic228) attribute is set to VI\_TRUE.|
| :- | :- |
**Default Value:** Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](NI_DC_Power_Supplies_Help.chm::/ranges.html)

[Changing Ranges](NI_DC_Power_Supplies_Help.chm::/changing_ranges.html)

[Overranging](NI_DC_Power_Supplies_Help.chm::/overranging.html)
# **NIDCPOWER\_ATTR\_CURRENT\_LIMIT\_RANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150004|ViReal64|R/W|N/A|Yes|[niDCPower_ConfigureCurrentLimitRange](#chmtopic8)|
## **Description**
Specifies the current limit range, in amps, for the specified channel(s).

The range defines the valid value to which the current limit can be set. Use the [NIDCPOWER_ATTR_CURRENT_LIMIT_AUTORANGE](#chmtopic183) attribute to enable automatic selection of the current limit range.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_VOLTAGE.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled for the specified current limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |
For valid ranges, refer to the ranges topic for your device in the *NI DC Power Supplies and SMUs Help*.

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
# **NIDCPOWER\_ATTR\_CURRENT\_LIMIT\_AUTORANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150016|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies whether NI-DCPower automatically selects the current limit range based on the desired current limit for the specified channel(s).

If you set this attribute to NIDCPOWER\_VAL\_ON, NI-DCPower ignores any changes you make to the [NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE](#chmtopic182) attribute. If you change this attribute from NIDCPOWER\_VAL\_ON to NIDCPOWER\_VAL\_OFF, NI-DCPower retains the last value the NIDCPOWER\_ATTR\_CURRENT\_LIMIT\_RANGE attribute was set to (or the default value if the attribute was never set) and uses that value as the current limit range.

Query the NIDCPOWER\_ATTR\_CURRENT\_LIMIT\_RANGE attribute by using the [niDCPower_GetAttributeViInt32](#chmtopic95) function for information about which range NI-DCPower automatically selects.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_VOLTAGE.

**Defined Values:**

|NIDCPOWER\_VAL\_OFF (0)|NI-DCPower does not automatically select the current limit range.|
| :- | :- |
|NIDCPOWER\_VAL\_ON (1)|NI-DCPower automatically selects the current limit range.|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
