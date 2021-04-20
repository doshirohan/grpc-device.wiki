# Pulse Volatage Attributes
  - [**NIDCPOWER\_ATTR\_PULSE\_VOLTAGE\_LEVEL**](#NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL)
  - [**NIDCPOWER\_ATTR\_PULSE\_BIAS\_VOLTAGE\_LEVEL**](#NIDCPOWER_ATTR_PULSE_BIAS_VOLTAGE_LEVEL)
  - [**NIDCPOWER\_ATTR\_PULSE\_VOLTAGE\_LEVEL\_RANGE**](#NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL_RANGE)
  - [**NIDCPOWER\_ATTR\_PULSE\_CURRENT\_LIMIT**](#NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT)
  - [**NIDCPOWER\_ATTR\_PULSE\_CURRENT\_LIMIT\_HIGH**](#NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_HIGH)
  - [**NIDCPOWER\_ATTR\_PULSE\_CURRENT\_LIMIT\_LOW**](#NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_LOW)
  - [**NIDCPOWER\_ATTR\_PULSE\_BIAS\_CURRENT\_LIMIT**](#NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT)
  - [**NIDCPOWER\_ATTR\_PULSE\_BIAS\_CURRENT\_LIMIT\_HIGH**](#NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_HIGH)
  - [**NIDCPOWER\_ATTR\_PULSE\_BIAS\_CURRENT\_LIMIT\_LOW**](#NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_LOW)
  - [**NIDCPOWER\_ATTR\_PULSE\_CURRENT\_LIMIT\_RANGE**](#NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE)
# **NIDCPOWER\_ATTR\_PULSE\_VOLTAGE\_LEVEL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150080 |ViReal64|R/W|Channel|None|[niDCPower_ConfigurePulseVoltageLevel](#chmtopic14)|
## **Description**
Specifies the pulse voltage level, in volts, that the device attempts to generate on the specified channel(s) during the on phase of a pulse.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

|![](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** The channel must be enabled for the specified voltage level to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** The valid values for this attribute are defined by the values you specify for the [NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL_RANGE](#chmtopic194) attribute.
# **NIDCPOWER\_ATTR\_PULSE\_BIAS\_VOLTAGE\_LEVEL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150082 |ViReal64|R/W|Channel|None|[niDCPower_ConfigurePulseBiasVoltageLevel](#chmtopic16)|
## **Description**
Specifies the pulse bias voltage level, in volts, that the device attempts to generate on the specified channel(s) during the off phase of a pulse.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

|![](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** The channel must be enabled for the specified voltage level to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** The valid values for this attribute are defined by the values you specify for the [NIDCPOWER_ATTR_PULSE_VOLTAGE_LEVEL_RANGE](#chmtopic194) attribute.
# **NIDCPOWER\_ATTR\_PULSE\_VOLTAGE\_LEVEL\_RANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150084 |ViReal64|R/W|Channel|None|[niDCPower_ConfigurePulseVoltageLevelRange](#chmtopic15)|
## **Description**
Specifies the pulse voltage level range, in volts, for the specified channel(s).

The range defines the valid values at which you can set the pulse voltage level and pulse bias voltage level.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

|![](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** The channel must be enabled for the specified pulse voltage level range to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
For valid ranges, refer to the ranges topic for your device in the *NI DC Power Supplies and SMUs Help*.
# **NIDCPOWER\_ATTR\_PULSE\_CURRENT\_LIMIT**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150081 |ViReal64|R/W|Channel|None|[niDCPower_ConfigurePulseCurrentLimit](#chmtopic17)|
## **Description**
Specifies the pulse current limit, in amps, that the output cannot exceed when generating the desired pulse voltage on the specified channel(s) during the on phase of a pulse. 

The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE and the [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234) attribute is set to NIDCPOWER\_VAL\_SYMMETRIC.

|![](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** The channel must be enabled for the specified current limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** The valid values for this attribute are defined by the values you specify for the [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](#chmtopic201) attribute.
# **NIDCPOWER\_ATTR\_PULSE\_CURRENT\_LIMIT\_HIGH**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150193|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the maximum current, in amps, that the output can produce when generating the desired pulse voltage on the specified channel(s) during the *on* phase of a pulse.

This attribute is applicable only if the [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234) attribute is set to NIDCPOWER\_VAL\_ASYMMETRIC and the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

You must also specify [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_LOW](#chmtopic197) to complete the asymmetric range.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled and the output relay must be connected for the specified limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute and the [NIDCPOWER_ATTR_OUTPUT_CONNECTED](#chmtopic167) attribute for more information about enabling the output channel and connecting the output relay respectively.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** [1% of [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](#chmtopic201), [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](#chmtopic201)]

- The range bounded by the limit high and limit low must include zero.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The limit may be extended beyond the selected limit range if the [NIDCPOWER_ATTR_OVERRANGING_ENABLED](#chmtopic228) attribute is set to VI\_TRUE.|
| :- | :- |
**Default Value:** Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](NI_DC_Power_Supplies_Help.chm::/ranges.html)

[Changing Ranges](NI_DC_Power_Supplies_Help.chm::/changing_ranges.html)

[Overranging](NI_DC_Power_Supplies_Help.chm::/overranging.html)
# **NIDCPOWER\_ATTR\_PULSE\_CURRENT\_LIMIT\_LOW**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150194|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the minimum current, in amps, that the output can produce when generating the desired pulse voltage on the specified channel(s) during the *on* phase of a pulse.

This attribute is applicable only if the [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234) attribute is set to NIDCPOWER\_VAL\_ASYMMETRIC and the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

You must also specify [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_HIGH](#chmtopic196) to complete the asymmetric range.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled and the output relay must be connected for the specified limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute and the [NIDCPOWER_ATTR_OUTPUT_CONNECTED](#chmtopic167) attribute for more information about enabling the output channel and connecting the output relay respectively.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** [-[NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](#chmtopic201), -1% of [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](#chmtopic201)]

- The range bounded by the limit high and limit low must include zero.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The limit may be extended beyond the selected limit range if the [NIDCPOWER_ATTR_OVERRANGING_ENABLED](#chmtopic228) attribute is set to VI\_TRUE.|
| :- | :- |
**Default Value:** Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](NI_DC_Power_Supplies_Help.chm::/ranges.html)

[Changing Ranges](NI_DC_Power_Supplies_Help.chm::/changing_ranges.html)

[Overranging](NI_DC_Power_Supplies_Help.chm::/overranging.html)
# **NIDCPOWER\_ATTR\_PULSE\_BIAS\_CURRENT\_LIMIT**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150083 |ViReal64|R/W|Channel|None|[niDCPower_ConfigurePulseBiasCurrentLimit](#chmtopic19)|
## **Description**
Specifies the pulse bias current limit, in amps, that the output cannot exceed when generating the desired pulse bias voltage on the specified channel(s) during the off phase of a pulse. 

The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously.

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE and the [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234) attribute is set to NIDCPOWER\_VAL\_SYMMETRIC.

|![](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** The channel must be enabled for the specified current limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** The valid values for this attribute are defined by the values you specify for the [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](#chmtopic201) property.
# **NIDCPOWER\_ATTR\_PULSE\_BIAS\_CURRENT\_LIMIT\_HIGH**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150195|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the maximum current, in amps, that the output can produce when generating the desired pulse voltage on the specified channel(s) during the *off* phase of a pulse.

This attribute is applicable only if the [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234) attribute is set to NIDCPOWER\_VAL\_ASYMMETRIC and the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

You must also specify [NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_LOW](#chmtopic200) to complete the asymmetric range.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled and the output relay must be connected for the specified limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute and the [NIDCPOWER_ATTR_OUTPUT_CONNECTED](#chmtopic167) attribute for more information about enabling the output channel and connecting the output relay respectively.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** [1% of [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](#chmtopic201), [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](#chmtopic201)]

- The range bounded by the limit high and limit low must include zero.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The limit may be extended beyond the selected limit range if the [NIDCPOWER_ATTR_OVERRANGING_ENABLED](#chmtopic228) attribute is set to VI\_TRUE.|
| :- | :- |
**Default Value:** Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](NI_DC_Power_Supplies_Help.chm::/ranges.html)

[Changing Ranges](NI_DC_Power_Supplies_Help.chm::/changing_ranges.html)

[Overranging](NI_DC_Power_Supplies_Help.chm::/overranging.html)
# **NIDCPOWER\_ATTR\_PULSE\_BIAS\_CURRENT\_LIMIT\_LOW**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150196|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the minimum current, in amps, that the output can produce when generating the desired pulse voltage on the specified channel(s) during the *off* phase of a pulse.

This attribute is applicable only if the [NIDCPOWER_ATTR_COMPLIANCE_LIMIT_SYMMETRY](#chmtopic234) attribute is set to NIDCPOWER\_VAL\_ASYMMETRIC and the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

You must also specify [NIDCPOWER_ATTR_PULSE_BIAS_CURRENT_LIMIT_HIGH](#chmtopic199) to complete the asymmetric range.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The channel must be enabled and the output relay must be connected for the specified limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute and the [NIDCPOWER_ATTR_OUTPUT_CONNECTED](#chmtopic167) attribute for more information about enabling the output channel and connecting the output relay respectively.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** [-[NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](#chmtopic201), -1% of [NIDCPOWER_ATTR_PULSE_CURRENT_LIMIT_RANGE](#chmtopic201)]

- The range bounded by the limit high and limit low must include zero.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  The limit may be extended beyond the selected limit range if the [NIDCPOWER_ATTR_OVERRANGING_ENABLED](#chmtopic228) attribute is set to VI\_TRUE.|
| :- | :- |
**Default Value:** Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](NI_DC_Power_Supplies_Help.chm::/ranges.html)

[Changing Ranges](NI_DC_Power_Supplies_Help.chm::/changing_ranges.html)

[Overranging](NI_DC_Power_Supplies_Help.chm::/overranging.html)
# **NIDCPOWER\_ATTR\_PULSE\_CURRENT\_LIMIT\_RANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150085 |ViReal64|R/W|Channel|None|[niDCPower_ConfigurePulseCurrentLimitRange](#chmtopic18)|
## **Description**
Specifies the pulse current limit range, in amps, for the specified channel(s).

The range defines the valid values to which you can set the pulse current limit and pulse bias current limit. 

This attribute is applicable only if the [NIDCPOWER_ATTR_OUTPUT_FUNCTION](#chmtopic165) attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

|![](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** The channel must be enabled for the specified current limit to take effect. Refer to the [NIDCPOWER_ATTR_OUTPUT_ENABLED](#chmtopic166) attribute for more information about enabling the output channel.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
For valid ranges, refer to the ranges topic for your device in the *NI DC Power Supplies and SMUs Help*.
