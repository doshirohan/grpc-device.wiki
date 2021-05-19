# Timing Offset Attributes
  - [**NIDIGITAL\_ATTRIBUTE\_TDR\_OFFSET**](#NIDIGITAL_ATTRIBUTE_TDR_OFFSET)
  - [**NIDIGITAL\_ATTRIBUTE\_TIMING\_ABSOLUTE\_DELAY\_ENABLED**](#NIDIGITAL_ATTRIBUTE_TIMING_ABSOLUTE_DELAY_ENABLED)
  - [**NIDIGITAL\_ATTRIBUTE\_TIMING\_ABSOLUTE\_DELAY**](#NIDIGITAL_ATTRIBUTE_TIMING_ABSOLUTE_DELAY)
# **NIDIGITAL\_ATTRIBUTE\_TDR\_OFFSET**
## **Specific Attribute:**

|**Numeric Value**|1150051|
| :- | :- |
|**Datatype**|ViReal64|
|**Access**|R/W|
|**Applies to**|Channel|
|**Coercion**|None|
|**High-level Functions**|niDigital_ApplyTDROffsets|
|||
|||
## **Description:**
Specifies the TDR Offset.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **NIDIGITAL\_ATTRIBUTE\_TIMING\_ABSOLUTE\_DELAY\_ENABLED**
## **Specific Attribute:**

|**Numeric Value**|1150071|
| :- | :- |
|**Datatype**|ViBoolean|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Specifies whether the TIMING\_ABSOLUTE\_DELAY attribute should be applied to adjust the digital pattern instrument timing reference relative to other instruments in the system.

Do not use this feature with digital pattern instruments in a Semiconductor Test System (STS). Timing absolute delay conflicts with the adjustment performed during STS timing calibration.

When set to VI\_TRUE, the digital pattern instrument automatically adjusts the timing absolute delay to correct the instrument timing reference relative to other instruments in the system for better timing alignment among synchronized instruments.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **NIDIGITAL\_ATTRIBUTE\_TIMING\_ABSOLUTE\_DELAY**
## **Specific Attribute:**

|**Numeric Value**|1150072|
| :- | :- |
|**Datatype**|ViReal64|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|Yes|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Specifies a timing delay, measured in seconds, and applies the delay to the digital pattern instrument in addition to TDR and calibration adjustments.

If the TIMING\_ABSOLUTE\_DELAY\_ENABLED attribute is set to VI\_TRUE, this value is the intermodule skew measured by NI-TClk. You can modify this value to override the timing delay and align the I/O timing of this instrument with another instrument that shares the same reference clock.

If the TIMING\_ABSOLUTE\_DELAY\_ENABLED attribute is VI\_FALSE, this attribute will return 0.0. Changing the TIMING\_ABSOLUTE\_DELAY\_ENABLED attribute from VI\_FALSE to VI\_TRUE will set the TIMING\_ABSOLUTE\_DELAY value back to your previously set value.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
