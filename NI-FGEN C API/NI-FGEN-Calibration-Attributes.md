# Calibration Attributes
  - [**NIFGEN\_ATTRIBUTE\_CAL\_ADC\_INPUT**](#NIFGEN_ATTRIBUTE_CAL_ADC_INPUT)
  - [**NIFGEN\_ATTRIBUTE\_GAIN\_DAC\_VALUE**](#NIFGEN_ATTRIBUTE_GAIN_DAC_VALUE)
  - [**NIFGEN\_ATTRIBUTE\_OFFSET\_DAC\_VALUE**](#NIFGEN_ATTRIBUTE_OFFSET_DAC_VALUE)
  - [**NIFGEN\_ATTRIBUTE\_OSCILLATOR\_FREQ\_DAC\_VALUE**](#NIFGEN_ATTRIBUTE_OSCILLATOR_FREQ_DAC_VALUE)
  - [**NIFGEN\_ATTRIBUTE\_POST\_AMPLIFIER\_ATTENUATION**](#NIFGEN_ATTRIBUTE_POST_AMPLIFIER_ATTENUATION)
  - [**NIFGEN\_ATTRIBUTE\_PRE\_AMPLIFIER\_ATTENUATION**](#NIFGEN_ATTRIBUTE_PRE_AMPLIFIER_ATTENUATION)
# **NIFGEN\_ATTRIBUTE\_CAL\_ADC\_INPUT**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150227|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the input of the calibration ADC. The ADC can take a reading from several inputs: the analog output, a 2.5 V reference, and ground. The latter two inputs are used to calibrate the ADC itself.

**Note:**  You cannot change this attribute while the device is generating a waveform. If you want to change the device configuration, call the niFgen_AbortGeneration function or wait for the generation to complete.

**Defined Values**

|NIFGEN\_VAL\_ANALOG\_OUTPUT|Specifies that the ADC measures the analog output.|
| :- | :- |
|NIFGEN\_VAL\_INTERNAL\_VOLTAGE\_REFERENCE|Specifies that the ADC measures the internal voltage reference.|
|NIFGEN\_VAL\_GROUND|Specifies that the ADC measures the ground voltage.|
|NIFGEN\_VAL\_ANALOG\_OUTPUT\_DIFFERENTIAL|Specifies that the ADC measures the differential analog output.|
|NIFGEN\_VAL\_ANALOG\_OUTPUT\_PLUS|Specifies that the ADC measures the positive differential analog output.|
|NIFGEN\_VAL\_ANALOG\_OUTPUT\_MINUS|Specifies that the ADC measures the negative differential analog output.|
|NIFGEN\_VAL\_ANALOG\_OUTPUT\_IDLE|Specifies that the ADC measures the idle analog output. |

**Default Value**: NIFGEN\_VAL\_ANALOG\_OUTPUT
# **NIFGEN\_ATTRIBUTE\_GAIN\_DAC\_VALUE**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150223|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the value programmed to the gain DAC. The value should be treated as an unsigned, right-justified number.

**Note:**  You cannot change this property while the device is generating a waveform. If you want to change the device configuration, call the niFgen_AbortGeneration function or wait for the generation to complete.

# **NIFGEN\_ATTRIBUTE\_OFFSET\_DAC\_VALUE**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150224|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the value programmed to the offset DAC. The value should be treated as an unsigned, right-justified number.

**Note:**  You cannot change this attribute while the device is generating a waveform. If you want to change the device configuration, call the niFgen_AbortGeneration function or wait for the generation to complete.

# **NIFGEN\_ATTRIBUTE\_OSCILLATOR\_FREQ\_DAC\_VALUE**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150225|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the value programmed to the oscillator DAC. The value should be treated as an unsigned, right-justified number.

**Note:**  You cannot change this attribute while the device is generating a waveform. If you want to change the device configuration, call the niFgen_AbortGeneration function or wait for the generation to complete.


# **NIFGEN\_ATTRIBUTE\_POST\_AMPLIFIER\_ATTENUATION**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150229|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the amount of post-amplifier attenuation to apply to the signal.

**Note:**  You cannot change this attribute while the device is generating a waveform. If you want to change the device configuration, call the niFgen_AbortGeneration function or wait for the generation to complete.

**Units:** decibels
# **NIFGEN\_ATTRIBUTE\_PRE\_AMPLIFIER\_ATTENUATION**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150228|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the amount of preamplifier attenuation to apply to the signal.

**Note:**  You cannot change this attribute while the device is generating a waveform. If you want to change the device configuration, call the niFgen_AbortGeneration function or wait for the generation to complete.|
| :- | :- |
**Units:** decibels
