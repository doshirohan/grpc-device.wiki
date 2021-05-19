# Patterns Attributes
  - [**NIDIGITAL\_ATTRIBUTE\_START\_LABEL**](#NIDIGITAL_ATTRIBUTE_START_LABEL)
  - [**NIDIGITAL\_ATTRIBUTE\_MASK\_COMPARE**](#NIDIGITAL_ATTRIBUTE_MASK_COMPARE)
# **NIDIGITAL\_ATTRIBUTE\_START\_LABEL**
## **Specific Attribute:**

|**Numeric Value**|1150023|
| :- | :- |
|**Datatype**|ViString|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|niDigital_ConfigureStartLabel|
|||
|||
## **Description:**
Specifies the pattern name or exported pattern label from which to start bursting the pattern.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **NIDIGITAL\_ATTRIBUTE\_MASK\_COMPARE**
## **Specific Attribute:**

|**Numeric Value**|1150060|
| :- | :- |
|**Datatype**|ViBoolean|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Specifies whether the pattern comparisons are masked or not. When set to VI\_TRUE for a specified pin, failures on that pin will be masked. 

**Parent topic:** NI-Digital Pattern Driver C Function Reference
