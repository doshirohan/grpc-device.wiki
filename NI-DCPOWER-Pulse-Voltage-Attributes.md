# Pulse Volatage Attributes
  - [**NIDCPOWER\_ATTRIBUTE\_PULSE\_VOLTAGE\_LEVEL**](#NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LEVEL)
  - [**NIDCPOWER\_ATTRIBUTE\_PULSE\_BIAS\_VOLTAGE\_LEVEL**](#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LEVEL)
  - [**NIDCPOWER\_ATTRIBUTE\_PULSE\_VOLTAGE\_LEVEL\_RANGE**](#NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LEVEL_RANGE)
  - [**NIDCPOWER\_ATTRIBUTE\_PULSE\_CURRENT\_LIMIT**](#NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT)
  - [**NIDCPOWER\_ATTRIBUTE\_PULSE\_CURRENT\_LIMIT\_HIGH**](#NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_HIGH)
  - [**NIDCPOWER\_ATTRIBUTE\_PULSE\_CURRENT\_LIMIT\_LOW**](#NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_LOW)
  - [**NIDCPOWER\_ATTRIBUTE\_PULSE\_BIAS\_CURRENT\_LIMIT**](#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT)
  - [**NIDCPOWER\_ATTRIBUTE\_PULSE\_BIAS\_CURRENT\_LIMIT\_HIGH**](#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT_HIGH)
  - [**NIDCPOWER\_ATTRIBUTE\_PULSE\_BIAS\_CURRENT\_LIMIT\_LOW**](#NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT_LOW)
  - [**NIDCPOWER\_ATTRIBUTE\_PULSE\_CURRENT\_LIMIT\_RANGE**](#NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE)
# **NIDCPOWER\_ATTRIBUTE\_PULSE\_VOLTAGE\_LEVEL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150080 |ViReal64|R/W|Channel|None|niDCPower_ConfigurePulseVoltageLevel|
## **Description**
Specifies the pulse voltage level, in volts, that the device attempts to generate on the specified channel(s) during the on phase of a pulse.

This attribute is applicable only if the NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

|!|**Note** The channel must be enabled for the specified voltage level to take effect. Refer to the NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED attribute for more information about enabling the output channel.|
| :- | :- |


|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Valid Values:** The valid values for this attribute are defined by the values you specify for the NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LEVEL_RANGE attribute.
# **NIDCPOWER\_ATTRIBUTE\_PULSE\_BIAS\_VOLTAGE\_LEVEL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150082 |ViReal64|R/W|Channel|None|niDCPower_ConfigurePulseBiasVoltageLevel|
## **Description**
Specifies the pulse bias voltage level, in volts, that the device attempts to generate on the specified channel(s) during the off phase of a pulse.

This attribute is applicable only if the NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

|!|**Note** The channel must be enabled for the specified voltage level to take effect. Refer to the NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED attribute for more information about enabling the output channel.|
| :- | :- |


|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Valid Values:** The valid values for this attribute are defined by the values you specify for the NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LEVEL_RANGE attribute.
# **NIDCPOWER\_ATTRIBUTE\_PULSE\_VOLTAGE\_LEVEL\_RANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150084 |ViReal64|R/W|Channel|None|niDCPower_ConfigurePulseVoltageLevelRange|
## **Description**
Specifies the pulse voltage level range, in volts, for the specified channel(s).

The range defines the valid values at which you can set the pulse voltage level and pulse bias voltage level.

This attribute is applicable only if the NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

|!|**Note** The channel must be enabled for the specified pulse voltage level range to take effect. Refer to the NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED attribute for more information about enabling the output channel.|
| :- | :- |


|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
For valid ranges, refer to the ranges topic for your device in the *NI DC Power Supplies and SMUs Help*.
# **NIDCPOWER\_ATTRIBUTE\_PULSE\_CURRENT\_LIMIT**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150081 |ViReal64|R/W|Channel|None|niDCPower_ConfigurePulseCurrentLimit|
## **Description**
Specifies the pulse current limit, in amps, that the output cannot exceed when generating the desired pulse voltage on the specified channel(s) during the on phase of a pulse. 

The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously.

This attribute is applicable only if the NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE and the NIDCPOWER_ATTRIBUTE_COMPLIANCE_LIMIT_SYMMETRY attribute is set to NIDCPOWER\_VAL\_SYMMETRIC.

|!|**Note** The channel must be enabled for the specified current limit to take effect. Refer to the NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED attribute for more information about enabling the output channel.|
| :- | :- |


|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Valid Values:** The valid values for this attribute are defined by the values you specify for the NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE attribute.
# **NIDCPOWER\_ATTRIBUTE\_PULSE\_CURRENT\_LIMIT\_HIGH**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150193|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the maximum current, in amps, that the output can produce when generating the desired pulse voltage on the specified channel(s) during the *on* phase of a pulse.

This attribute is applicable only if the NIDCPOWER_ATTRIBUTE_COMPLIANCE_LIMIT_SYMMETRY attribute is set to NIDCPOWER\_VAL\_ASYMMETRIC and the NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

You must also specify NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_LOW to complete the asymmetric range.

|!Note|**Note**  The channel must be enabled and the output relay must be connected for the specified limit to take effect. Refer to the NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED attribute and the NIDCPOWER_ATTRIBUTE_OUTPUT_CONNECTED attribute for more information about enabling the output channel and connecting the output relay respectively.|
| :- | :- |


|!Note|**Note**  Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Valid Values:** 1% of NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE, NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE

- The range bounded by the limit high and limit low must include zero.

|!Note|**Note**  The limit may be extended beyond the selected limit range if the NIDCPOWER_ATTRIBUTE_OVERRANGING_ENABLED attribute is set to VI\_TRUE.|
| :- | :- |
**Default Value:** Refer to Supported Attributes by Device for the default value by device.

**Related Topics:**

Ranges

Changing Ranges

Overranging
# **NIDCPOWER\_ATTRIBUTE\_PULSE\_CURRENT\_LIMIT\_LOW**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150194|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the minimum current, in amps, that the output can produce when generating the desired pulse voltage on the specified channel(s) during the *on* phase of a pulse.

This attribute is applicable only if the NIDCPOWER_ATTRIBUTE_COMPLIANCE_LIMIT_SYMMETRY attribute is set to NIDCPOWER\_VAL\_ASYMMETRIC and the NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

You must also specify NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_HIGH to complete the asymmetric range.

|!Note|**Note**  The channel must be enabled and the output relay must be connected for the specified limit to take effect. Refer to the NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED attribute and the NIDCPOWER_ATTRIBUTE_OUTPUT_CONNECTED attribute for more information about enabling the output channel and connecting the output relay respectively.|
| :- | :- |


|!Note|**Note**  Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Valid Values:** -NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE, -1% of NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE

- The range bounded by the limit high and limit low must include zero.

|!Note|**Note**  The limit may be extended beyond the selected limit range if the NIDCPOWER_ATTRIBUTE_OVERRANGING_ENABLED attribute is set to VI\_TRUE.|
| :- | :- |
**Default Value:** Refer to Supported Attributes by Device for the default value by device.

**Related Topics:**

Ranges

Changing Ranges

Overranging
# **NIDCPOWER\_ATTRIBUTE\_PULSE\_BIAS\_CURRENT\_LIMIT**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150083 |ViReal64|R/W|Channel|None|niDCPower_ConfigurePulseBiasCurrentLimit|
## **Description**
Specifies the pulse bias current limit, in amps, that the output cannot exceed when generating the desired pulse bias voltage on the specified channel(s) during the off phase of a pulse. 

The limit is specified as a positive value, but symmetric positive and negative limits are enforced simultaneously.

This attribute is applicable only if the NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE and the NIDCPOWER_ATTRIBUTE_COMPLIANCE_LIMIT_SYMMETRY attribute is set to NIDCPOWER\_VAL\_SYMMETRIC.

|!|**Note** The channel must be enabled for the specified current limit to take effect. Refer to the NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED attribute for more information about enabling the output channel.|
| :- | :- |


|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Valid Values:** The valid values for this attribute are defined by the values you specify for the NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE property.
# **NIDCPOWER\_ATTRIBUTE\_PULSE\_BIAS\_CURRENT\_LIMIT\_HIGH**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150195|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the maximum current, in amps, that the output can produce when generating the desired pulse voltage on the specified channel(s) during the *off* phase of a pulse.

This attribute is applicable only if the NIDCPOWER_ATTRIBUTE_COMPLIANCE_LIMIT_SYMMETRY attribute is set to NIDCPOWER\_VAL\_ASYMMETRIC and the NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

You must also specify NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT_LOW to complete the asymmetric range.

|!Note|**Note**  The channel must be enabled and the output relay must be connected for the specified limit to take effect. Refer to the NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED attribute and the NIDCPOWER_ATTRIBUTE_OUTPUT_CONNECTED attribute for more information about enabling the output channel and connecting the output relay respectively.|
| :- | :- |


|!Note|**Note**  Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Valid Values:** 1% of NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE, NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE

- The range bounded by the limit high and limit low must include zero.

|!Note|**Note**  The limit may be extended beyond the selected limit range if the NIDCPOWER_ATTRIBUTE_OVERRANGING_ENABLED attribute is set to VI\_TRUE.|
| :- | :- |
**Default Value:** Refer to Supported Attributes by Device for the default value by device.

**Related Topics:**

Ranges

Changing Ranges

Overranging
# **NIDCPOWER\_ATTRIBUTE\_PULSE\_BIAS\_CURRENT\_LIMIT\_LOW**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150196|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the minimum current, in amps, that the output can produce when generating the desired pulse voltage on the specified channel(s) during the *off* phase of a pulse.

This attribute is applicable only if the NIDCPOWER_ATTRIBUTE_COMPLIANCE_LIMIT_SYMMETRY attribute is set to NIDCPOWER\_VAL\_ASYMMETRIC and the NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

You must also specify NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT_HIGH to complete the asymmetric range.

|!Note|**Note**  The channel must be enabled and the output relay must be connected for the specified limit to take effect. Refer to the NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED attribute and the NIDCPOWER_ATTRIBUTE_OUTPUT_CONNECTED attribute for more information about enabling the output channel and connecting the output relay respectively.|
| :- | :- |


|!Note|**Note**  Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Valid Values:** -NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE, -1% of NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE

- The range bounded by the limit high and limit low must include zero.

|!Note|**Note**  The limit may be extended beyond the selected limit range if the NIDCPOWER_ATTRIBUTE_OVERRANGING_ENABLED attribute is set to VI\_TRUE.|
| :- | :- |
**Default Value:** Refer to Supported Attributes by Device for the default value by device.

**Related Topics:**

Ranges

Changing Ranges

Overranging
# **NIDCPOWER\_ATTRIBUTE\_PULSE\_CURRENT\_LIMIT\_RANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150085 |ViReal64|R/W|Channel|None|niDCPower_ConfigurePulseCurrentLimitRange|
## **Description**
Specifies the pulse current limit range, in amps, for the specified channel(s).

The range defines the valid values to which you can set the pulse current limit and pulse bias current limit. 

This attribute is applicable only if the NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION attribute is set to NIDCPOWER\_VAL\_PULSE\_VOLTAGE.

|!|**Note** The channel must be enabled for the specified current limit to take effect. Refer to the NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED attribute for more information about enabling the output channel.|
| :- | :- |


|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
For valid ranges, refer to the ranges topic for your device in the *NI DC Power Supplies and SMUs Help*.
