# Current Attributes
  - [**NIDCPOWER\_ATTR\_CURRENT\_LEVEL**](#NIDCPOWER_ATTR_CURRENT_LEVEL)
  - [**NIDCPOWER\_ATTR\_CURRENT\_LEVEL\_RANGE**](#NIDCPOWER_ATTR_CURRENT_LEVEL_RANGE)
  - [**NIDCPOWER\_ATTR\_CURRENT\_LEVEL\_AUTORANGE**](#NIDCPOWER_ATTR_CURRENT_LEVEL_AUTORANGE)
  - [**NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT**](#NIDCPOWER_ATTR_VOLTAGE_LIMIT)
  - [**NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT\_HIGH**](#NIDCPOWER_ATTR_VOLTAGE_LIMIT_HIGH)
  - [**NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT\_LOW**](#NIDCPOWER_ATTR_VOLTAGE_LIMIT_LOW)
  - [**NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT\_RANGE**](#NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE)
  - [**NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT\_AUTORANGE**](#NIDCPOWER_ATTR_VOLTAGE_LIMIT_AUTORANGE)
# **NIDCPOWER\_ATTR\_CURRENT\_LEVEL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150009|ViReal64|R/W|Channel|None|[niDCPower_ConfigureCurrentLevel](#chmtopic10)|
## **Description**
Specifies the current level, in amps, that the device attempts to generate on the specified channel(s).

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_CURRENT.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled for the specified current level to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |
**Valid Values:** The valid values for this attribute are defined by the values to which the [NIDCPOWER_ATTR_CURRENT_LEVEL_RANGE](#chmtopic185) attribute is set.

**Related Topics:**

[Constant Current Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Current.html'\))
# **NIDCPOWER\_ATTR\_CURRENT\_LEVEL\_RANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150011|ViReal64|R/W|Channel|Yes|[niDCPower_ConfigureCurrentLevelRange](#chmtopic11)|
## **Description**
Specifies the current level range, in amps, for the specified channel(s).

The range defines the valid value to which the current level can be set. Use the [NIDCPOWER_ATTR_CURRENT_LEVEL_AUTORANGE](#chmtopic186) attribute to enable automatic selection of the current level range.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_CURRENT.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled for the specified current level range to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |
For valid ranges, refer to the ranges topic for your device in the *NI DC Power Supplies and SMUs Help*.

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
# **NIDCPOWER\_ATTR\_CURRENT\_LEVEL\_AUTORANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150017|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies whether NI-DCPower automatically selects the current level range based on the desired current level for the specified channel(s).

If you set this attribute to NIDCPOWER\_VAL\_ON, NI-DCPower ignores any changes you make to the [NIDCPOWER_ATTR_CURRENT_LEVEL_RANGE](#chmtopic185) attribute. If you change the NIDCPOWER\_ATTR\_CURRENT\_LEVEL\_AUTORANGE attribute from NIDCPOWER\_VAL\_ON to NIDCPOWER\_VAL\_OFF, NI-DCPower retains the last value the NIDCPOWER\_ATTR\_CURRENT\_LEVEL\_RANGE attribute was set to (or the default value if the attribute was never set) and uses that value as the current level range.

Query the NIDCPOWER\_ATTR\_CURRENT\_LEVEL\_RANGE attribute by using the [niDCPower_GetAttributeViInt32](#chmtopic95) function for information about which range NI-DCPower automatically selects.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_CURRENT.

**Defined Values:**

|NIDCPOWER\_VAL\_OFF (0)|NI-DCPower does not automatically select the current level range.|
| :- | :- |
|NIDCPOWER\_VAL\_ON (1)|NI-DCPower automatically selects the current level range.|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
# **NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150010|ViReal64|R/W|Channel|None|[niDCPower_ConfigureVoltageLimit](#chmtopic12)|
## **Description**
Specifies the voltage limit, in volts, that the output cannot exceed when generating the desired current level on the specified channels.

The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_CURRENT and the [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234) attribute is set to NIDCPOWER\_VAL\_SYMMETRIC.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled for the specified current level to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |
**Valid Values:** The valid values for this attribute are defined by the values to which the [NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE](#chmtopic190) attribute is set.

**Related Topics:**

[Compliance](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/compliance.html'\))
# **NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT\_HIGH**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150185|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the maximum voltage, in volts, that the output can produce when generating the desired current on the specified channel(s).

This attribute is applicable only if the [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234) attribute is set to NIDCPOWER\_VAL\_ASYMMETRIC and the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_CURRENT.

You must also specify [NIDCPOWER_ATTR_VOLTAGE_LIMIT_LOW](#chmtopic189) to complete the asymmetric range.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled and the output relay must be connected for the specified limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute and the [NIDCPOWER_ATTR_OUTPUT_CONNECTED](#chmtopic167) attribute for more information about enabling the output channel and connecting the output relay respectively.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** [1% of [NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE](#chmtopic190), [NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE](#chmtopic190)]

- The range bounded by the limit high and limit low must include zero.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The limit may be extended beyond the selected limit range if the [NIDCPOWER_ATTR_OVERRANGING_ENABLED](#chmtopic228) attribute is set to VI\_TRUE.|
| :- | :- |
**Default Value:** Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](NI_DC_Power_Supplies_Help.chm::/ranges.html)

[Changing Ranges](NI_DC_Power_Supplies_Help.chm::/changing_ranges.html)

[Overranging](NI_DC_Power_Supplies_Help.chm::/overranging.html)
# **NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT\_LOW**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150186|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the minimum voltage, in volts, that the output can produce when generating the desired current on the specified channel(s).

This attribute is applicable only if the [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234) attribute is set to NIDCPOWER\_VAL\_ASYMMETRIC and the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_CURRENT.

You must also specify [NIDCPOWER_ATTR_VOLTAGE_LIMIT_HIGH](#chmtopic188) to complete the asymmetric range.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled and the output relay must be connected for the specified limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute and the [NIDCPOWER_ATTR_OUTPUT_CONNECTED](#chmtopic167) attribute for more information about enabling the output channel and connecting the output relay respectively.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** [-[NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE](#chmtopic190), -1% of [NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE](#chmtopic190)]

- The range bounded by the limit high and limit low must include zero.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The limit may be extended beyond the selected limit range if the [NIDCPOWER_ATTR_OVERRANGING_ENABLED](#chmtopic228) attribute is set to VI\_TRUE.|
| :- | :- |
**Default Value:** Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](NI_DC_Power_Supplies_Help.chm::/ranges.html)

[Changing Ranges](NI_DC_Power_Supplies_Help.chm::/changing_ranges.html)

[Overranging](NI_DC_Power_Supplies_Help.chm::/overranging.html)
# **NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT\_RANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150012|ViReal64|R/W|Channel|Yes|[niDCPower_ConfigureVoltageLimitRange](#chmtopic13)|
## **Description**
Specifies the voltage limit range, in volts, for the specified channel(s).

The range defines the valid values to which the voltage limit can be set. Use the [NIDCPOWER_ATTR_VOLTAGE_LIMIT_AUTORANGE](#chmtopic191) attribute to enable automatic selection of the voltage limit range.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_CURRENT.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled for the specified voltage limit range to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |
For valid ranges, refer to the Ranges topic for your device in the *NI DC Power Supplies and SMUs Help*.

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
# **NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT\_AUTORANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150018|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies whether NI-DCPower automatically selects the voltage limit range based on the desired voltage limit for the specified channel(s).

If this attribute is set to NIDCPOWER\_VAL\_ON, NI-DCPower ignores any changes you make to the [NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE](#chmtopic190) attribute. If you change the NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT\_AUTORANGE attribute from NIDCPOWER\_VAL\_ON to NIDCPOWER\_VAL\_OFF, NI-DCPower retains the last value the NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT\_RANGE attribute was set to (or the default value if the attribute was never set) and uses that value as the voltage limit range.

Query the NIDCPOWER\_ATTR\_VOLTAGE\_LIMIT\_RANGE attribute by using the [niDCPower_GetAttributeViInt32](#chmtopic95) function to find out which range NI-DCPower automatically selects.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_DC\_CURRENT.

**Defined Values:**

|NIDCPOWER\_VAL\_OFF (0)|NI-DCPower does not automatically select the voltage limit range.|
| :- | :- |
|NIDCPOWER\_VAL\_ON (1)|NI-DCPower automatically selects the voltage limit range.|
nn 

**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
