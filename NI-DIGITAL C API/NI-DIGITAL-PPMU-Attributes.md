# PPMU Attributes
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_OUTPUT\_FUNCTION**](#NIDIGITAL_ATTRIBUTE_PPMU_OUTPUT_FUNCTION)
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_VOLTAGE\_LEVEL**](#NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LEVEL)
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_CURRENT\_LIMIT**](#NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT)
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_CURRENT\_LIMIT\_RANGE**](#NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT_RANGE)
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_CURRENT\_LIMIT\_SUPPORTED**](#NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT_SUPPORTED)
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_CURRENT\_LIMIT\_BEHAVIOR**](#NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LIMIT_BEHAVIOR)
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_CURRENT\_LEVEL**](#NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LEVEL)
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_CURRENT\_LEVEL\_RANGE**](#NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LEVEL_RANGE)
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_VOLTAGE\_LIMIT\_LOW**](#NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LIMIT_LOW)
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_VOLTAGE\_LIMIT\_HIGH**](#NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LIMIT_HIGH)
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_APERTURE\_TIME**](#NIDIGITAL_ATTRIBUTE_PPMU_APERTURE_TIME)
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_APERTURE\_TIME\_UNITS**](#NIDIGITAL_ATTRIBUTE_PPMU_APERTURE_TIME_UNITS)
  - [**NIDIGITAL\_ATTRIBUTE\_PPMU\_ALLOW\_EXTENDED\_VOLTAGE\_RANGE**](#NIDIGITAL_ATTRIBUTE_PPMU_ALLOW_EXTENDED_VOLTAGE_RANGE)
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_OUTPUT\_FUNCTION**
## **Specific Attribute:**

|**Numeric Value**|1150015|
| :- | :- |
|**Datatype**|ViInt32|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|None|
|**High-level Functions**|[niDigital_PPMU_ConfigureOutputFunction](#chmtopic70 "PPMU Configuration Group")|
|||
|||
## **Description:**
Specifies whether the PPMU forces voltage or current to the DUT.

|**Defined Values:**||
| :- | :- |
|NIDIGITAL\_VAL\_DC\_VOLTAGE (1300)|Specifies the output function to DC Voltage.|
|NIDIGITAL\_VAL\_DC\_CURRENT (1301)|Specifies the output function to DC Current.|
|||
**Parent topic:** [NI-Digital Pattern Driver C Function Reference](#chmtopic1)
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_VOLTAGE\_LEVEL**
## **Specific Attribute:**

|**Numeric Value**|1150016|
| :- | :- |
|**Datatype**|ViReal64|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|Yes|
|**High-level Functions**|[niDigital_PPMU_ConfigureVoltageLevel](#chmtopic72 "DC Voltage Group")|
|||
|||
## **Description:**
Specifies the voltage level, in volts, that the PPMU forces to the DUT. This attribute is applicable only when you set the PPMU\_OUTPUT\_FUNCTION attribute to DC Voltage. 

**Parent topic:** [NI-Digital Pattern Driver C Function Reference](#chmtopic1)

**Related reference**

[niDigital_PPMU_ConfigureOutputFunction](#chmtopic70 "PPMU Configuration Group")

[niDigital_PPMU_ConfigureCurrentLimitRange](#chmtopic74 "DC Voltage Group")
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_CURRENT\_LIMIT**
## **Specific Attribute:**

|**Numeric Value**|1150054|
| :- | :- |
|**Datatype**|ViReal64|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|Yes|
|**High-level Functions**|[niDigital_PPMU_ConfigureCurrentLimit](#chmtopic73 "DC Voltage Group")|
|||
|||
## **Description:**
Specifies the current limit, in amps, that the output cannot exceed while the PPMU forces voltage to the DUT. This attribute is applicable only when you set the PPMU\_OUTPUT\_FUNCTION attribute to DC Voltage. The PXIe-6570/6571 does not support the PPMU\_CURRENT\_LIMIT attribute and only allows configuration of the PPMU\_CURRENT\_LIMIT\_RANGE attribute. 

**Parent topic:** [NI-Digital Pattern Driver C Function Reference](#chmtopic1)
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_CURRENT\_LIMIT\_RANGE**
## **Specific Attribute:**

|**Numeric Value**|1150017|
| :- | :- |
|**Datatype**|ViReal64|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|Yes|
|**High-level Functions**|niDigital_PPMU_ConfigureCurrentLimitRange
|||
|||
## **Description:**
Specifies the valid range, in amps, to which the current limit can be set while the PPMU forces voltage to the DUT. This attribute is applicable only when you set the PPMU\_OUTPUT\_FUNCTION attribute to DC Voltage. 

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

niDigital_PPMU_ConfigureVoltageLevel
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_CURRENT\_LIMIT\_SUPPORTED**
## **Specific Attribute:**

|**Numeric Value**|1150055|
| :- | :- |
|**Datatype**|ViBoolean|
|**Access**|R|
|**Applies to**|Channel|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Returns whether the device supports configuration of a current limit when you set the PPMU\_OUTPUT\_FUNCTION attribute to DC Voltage. 

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_CURRENT\_LIMIT\_BEHAVIOR**
## **Specific Attribute:**

|**Numeric Value**|1150064|
| :- | :- |
|**Datatype**|ViInt32|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|None|
|**High-level Functions**|niDigital_PPMU_ConfigureCurrentLimit|
|||
|||
## **Description:**
Specifies how the output should behave when the current limit is reached.

|**Defined Values:**||
| :- | :- |
|NIDIGITAL\_VAL\_CURRENT\_REGULATE (3100)|Controls output current so that it does not exceed the current limit. Power continues to generate even if the current limit is reached.|
|||
|||
|||
**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_CURRENT\_LEVEL**
## **Specific Attribute:**

|**Numeric Value**|1150019|
| :- | :- |
|**Datatype**|ViReal64|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|Yes|
|**High-level Functions**|niDigital_PPMU_ConfigureCurrentLevel|
|||
|||
## **Description:**
Specifies the current level, in amps, that the PPMU forces to the DUT. This attribute is applicable only when you set the PPMU\_OUTPUT\_FUNCTION attribute to DC Current. 

Specify valid values for the current level using the niDigital\_PPMU\_ConfigureCurrentLevelRange function.

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

niDigital_PPMU_ConfigureOutputFunction

niDigital_PPMU_ConfigureCurrentLevelRange

NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LEVEL_RANGE

NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LIMIT_LOW

NIDIGITAL_ATTRIBUTE_PPMU_VOLTAGE_LIMIT_HIGH
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_CURRENT\_LEVEL\_RANGE**
## **Specific Attribute:**

|**Numeric Value**|1150020|
| :- | :- |
|**Datatype**|ViReal64|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|Yes|
|**High-level Functions**|niDigital_PPMU_ConfigureCurrentLevelRange|
|||
|||
## **Description:**
Specifies the range of valid values for the current level, in amps, that the PPMU forces to the DUT. This attribute is applicable only when you set the PPMU\_OUTPUT\_FUNCTION attribute to DC Current. 

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LEVEL
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_VOLTAGE\_LIMIT\_LOW**
## **Specific Attribute:**

|**Numeric Value**|1150021|
| :- | :- |
|**Datatype**|ViReal64|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|Yes|
|**High-level Functions**|niDigital_PPMU_ConfigureVoltageLimits|
|||
|||
## **Description:**
Specifies the minimum voltage limit, or low clamp voltage (V CL ), in volts, at the pin when the PPMU forces current to the DUT. This attribute is applicable only when you set the PPMU\_OUTPUT\_FUNCTION attribute to DC Current. 

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LEVEL
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_VOLTAGE\_LIMIT\_HIGH**
## **Specific Attribute:**

|**Numeric Value**|1150022|
| :- | :- |
|**Datatype**|ViReal64|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|Yes|
|**High-level Functions**|niDigital_PPMU_ConfigureVoltageLimits|
|||
|||
## **Description:**
Specifies the maximum voltage limit, or high clamp voltage (V CH ), in volts, at the pin when the PPMU forces current to the DUT. This attribute is applicable only when you set the PPMU\_OUTPUT\_FUNCTION attribute to DC Current.

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

NIDIGITAL_ATTRIBUTE_PPMU_CURRENT_LEVEL
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_APERTURE\_TIME**
## **Specific Attribute:**

|**Numeric Value**|1150037|
| :- | :- |
|**Datatype**|ViReal64|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|None|
|**High-level Functions**|niDigital_PPMU_ConfigureApertureTime|
|||
|||
## **Description:**
Specifies the measurement aperture time for the PPMU.

The PPMU\_APERTURE\_TIME\_UNITS attribute sets the units of the PPMU aperture time.

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

NIDIGITAL_ATTRIBUTE_PPMU_APERTURE_TIME_UNITS
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_APERTURE\_TIME\_UNITS**
## **Specific Attribute:**

|**Numeric Value**|1150038|
| :- | :- |
|**Datatype**|ViInt32|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|None|
|**High-level Functions**|niDigital_PPMU_ConfigureApertureTime|
|||
|||
## **Description:**
Specifies the units of the measurement aperture time for the PPMU.

|**Defined Values:**||
| :- | :- |
|NIDIGITAL\_VAL\_SECONDS (2100)|Specifies the aperture time in seconds.|
|||
|||
**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

NIDIGITAL_ATTRIBUTE_PPMU_APERTURE_TIME
# **NIDIGITAL\_ATTRIBUTE\_PPMU\_ALLOW\_EXTENDED\_VOLTAGE\_RANGE**
## **Specific Attribute:**

|**Numeric Value**|1150076|
| :- | :- |
|**Datatype**|ViBoolean|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Enables the instrument to operate in additional voltage ranges where instrument specifications may differ from standard ranges. When set to VI\_TRUE, this attribute enables extended voltage range operation. Review specification deviations for application suitability before using this attribute. NI recommends setting this attribute to VI\_FALSE when not using the extended voltage range to avoid unintentional use of this range.

The extended voltage range is supported only for PPMU, with the output function set to DC Voltage. A voltage glitch may occur when you change the PPMU output voltage from a standard range to the extended voltage range, or vice-versa, while the PPMU is sourcing. NI recommends temporarily changing the SELECTED\_FUNCTION attribute to Off before sourcing a voltage level that requires a range change.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
