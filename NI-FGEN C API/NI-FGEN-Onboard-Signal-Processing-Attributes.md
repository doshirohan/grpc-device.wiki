# Signal Processing Attributes
  - [**NIFGEN\_ATTRIBUTE\_OSP\_ENABLED**](#NIFGEN_ATTRIBUTE_OSP_ENABLED)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_IQ\_RATE**](#NIFGEN_ATTRIBUTE_OSP_IQ_RATE)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_DATA\_PROCESSING\_MODE**](#NIFGEN_ATTRIBUTE_OSP_DATA_PROCESSING_MODE)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_MODE**](#NIFGEN_ATTRIBUTE_OSP_MODE)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_CARRIER\_ENABLED**](#NIFGEN_ATTRIBUTE_OSP_CARRIER_ENABLED)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_CARRIER\_FREQUENCY**](#NIFGEN_ATTRIBUTE_OSP_CARRIER_FREQUENCY)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_FREQUENCY\_SHIFT**](#NIFGEN_ATTRIBUTE_OSP_FREQUENCY_SHIFT)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_TYPE**](#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_TYPE)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_FLAT\_PASSBAND**](#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_FLAT_PASSBAND)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_RAISED\_COSINE\_ALPHA**](#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_RAISED_COSINE_ALPHA)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_ROOT\_RAISED\_COSINE\_ALPHA**](#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_ROOT_RAISED_COSINE_ALPHA)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_GAUSSIAN\_BT**](#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_GAUSSIAN_BT)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_CARRIER\_PHASE\_I**](#NIFGEN_ATTRIBUTE_OSP_CARRIER_PHASE_I)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_CARRIER\_PHASE\_Q**](#NIFGEN_ATTRIBUTE_OSP_CARRIER_PHASE_Q)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_PRE\_FILTER\_GAIN\_I**](#NIFGEN_ATTRIBUTE_OSP_PRE_FILTER_GAIN_I)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_PRE\_FILTER\_GAIN\_Q**](#NIFGEN_ATTRIBUTE_OSP_PRE_FILTER_GAIN_Q)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_PRE\_FILTER\_OFFSET\_I**](#NIFGEN_ATTRIBUTE_OSP_PRE_FILTER_OFFSET_I)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_PRE\_FILTER\_OFFSET\_Q**](#NIFGEN_ATTRIBUTE_OSP_PRE_FILTER_OFFSET_Q)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_ENABLED**](#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_ENABLED)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_INTERPOLATION**](#NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_INTERPOLATION)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_CIC\_FILTER\_ENABLED**](#NIFGEN_ATTRIBUTE_OSP_CIC_FILTER_ENABLED)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_CIC\_FILTER\_GAIN**](#NIFGEN_ATTRIBUTE_OSP_CIC_FILTER_GAIN)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_CIC\_FILTER\_INTERPOLATION**](#NIFGEN_ATTRIBUTE_OSP_CIC_FILTER_INTERPOLATION)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_COMPENSATE\_FOR\_FILTER\_GROUP\_DELAY**](#NIFGEN_ATTRIBUTE_OSP_COMPENSATE_FOR_FILTER_GROUP_DELAY)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_OVERFLOW\_ERROR\_REPORTING**](#NIFGEN_ATTRIBUTE_OSP_OVERFLOW_ERROR_REPORTING)
  - [**NIFGEN\_ATTRIBUTE\_OSP\_OVERFLOW\_STATUS**](#NIFGEN_ATTRIBUTE_OSP_OVERFLOW_STATUS)
# **NIFGEN\_ATTRIBUTE\_OSP\_ENABLED**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150246|ViBoolean|R/W|N/A|None|None|
## **Description**
Enables or disables the OSP block of the signal generator. When the OSP block is disabled, all OSP-related attributes are disabled and have no effect on the generated signal.

**Defined Values**

|VI\_TRUE|Enables the OSP block of the signal generator.|
| :- | :- |
|VI\_FALSE|Disables the OSP block of the signal generator.|

# **NIFGEN\_ATTRIBUTE\_OSP\_IQ\_RATE**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150248|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the rate at which the user-provided waveform data is generated when the NIFGEN_ATTRIBUTE_OSP_ENABLED attribute is set to VI\_TRUE.

NI-FGEN sets the NIFGEN_ATTRIBUTE_ARB_SAMPLE_RATE attribute of the signal generator to the product of the values of the NIFGEN\_ATTRIBUTE\_OSP\_IQ\_RATE, NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_INTERPOLATION, and NIFGEN_ATTRIBUTE_OSP_CIC_FILTER_INTERPOLATION attributes. When the NIFGEN_ATTRIBUTE_OSP_DATA_PROCESSING_MODE attribute is set to NIFGEN\_VAL\_OSP\_REAL, the NIFGEN\_ATTRIBUTE\_OSP\_IQ\_RATE attribute is the rate at which the signal generator processes real (I) data. When the NIFGEN_ATTRIBUTE_OSP_DATA_PROCESSING_MODE attribute is set to NIFGEN\_VAL\_OSP\_COMPLEX, the NIFGEN\_ATTRIBUTE\_OSP\_IQ\_RATE is the rate at which the signal generator processes complex (I/Q) data. 
# **NIFGEN\_ATTRIBUTE\_OSP\_DATA\_PROCESSING\_MODE**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150247|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the way in which data is processed by the OSP block.
### **Defined Values**

|NIFGEN\_VAL\_OSP\_REAL|The waveform data points are real numbers (I data).|
| :- | :- |
|NIFGEN\_VAL\_OSP\_COMPLEX|The waveform data points are complex numbers (I/Q data).|


**Note:**  When using the NI 5450/5451 with I/Q rates higher than 200 MS/s, NI-FGEN restricts this attribute value to NIFGEN\_VAL\_OSP\_COMPLEX.


# **NIFGEN\_ATTRIBUTE\_OSP\_MODE**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150370|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the generation mode of the OSP, which determines the type of data contained in the output signal.

For more information about the OSP modes your device supports, refer to the Devices section of the *NI Signal Generators Help*.

**Defined Values**

|NIFGEN\_VAL\_OSP\_IF|The OSP block generates intermediate frequency (IF) data.|
| :- | :- |
|NIFGEN\_VAL\_OSP\_BASEBAND|The OSP block generates baseband data.|


**Note:**  When using the NI 5450/5451 with I/Q rates higher than 200 MS/s, NI-FGEN restricts this attribute value to NIFGEN\_VAL\_OSP\_BASEBAND.


# **NIFGEN\_ATTRIBUTE\_OSP\_CARRIER\_ENABLED**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150249|ViBoolean|R/W|N/A|None|None|
## **Description**
Enables or disables generation of the carrier.

**Defined Values**

|VI\_TRUE|Generation of the carrier is enabled.|
| :- | :- |
|VI\_FALSE|Generation of the carrier is disabled.|

# **NIFGEN\_ATTRIBUTE\_OSP\_CARRIER\_FREQUENCY**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150250|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the frequency of the generated carrier.
# **NIFGEN\_ATTRIBUTE\_OSP\_FREQUENCY\_SHIFT**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150371|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the amount of frequency shift applied to the baseband signal.

**Note:**  When using the NI 5450/5451 with I/Q rates higher than 200 MS/s, NI-FGEN restricts this attribute value to 0.


# **NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_TYPE**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150253|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the pulse-shaping filter type for the FIR filter.

**Defined Values**:

|NIFGEN\_VAL\_OSP\_FLAT|Applies a flat filter to the data with the passband value specified in the NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_FLAT_PASSBAND attribute.|
| :- | :- |
|NIFGEN\_VAL\_OSP\_RAISED\_COSINE|Applies a raised cosine filter to the data with the alpha value specified in the NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_RAISED_COSINE_ALPHA attribute.|
|NIFGEN\_VAL\_OSP\_ROOT\_RAISED\_COSINE|Applies a root raised cosine filter to the data with the alpha value specified in the NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_ROOT_RAISED_COSINE_ALPHA attribute.|
|NIFGEN\_VAL\_OSP\_GAUSSIAN|Applies a Gaussian filter to the data with the BT value specified in the NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_GAUSSIAN_BT attribute.|
|NIFGEN\_VAL\_OSP\_CUSTOM|Applies a custom filter to the data. If NIFGEN\_VAL\_OSP\_CUSTOM is selected, you must provide a set of FIR filter coefficients with the niFgen_ConfigureCustomFIRFilterCoefficients function.|

# **NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_FLAT\_PASSBAND**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150261|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the passband value to use when calculating the FIR filter coefficients. The FIR filter is designed to be flat to passband x I/Q rate. This attribute is used only when the NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_TYPE attribute is set to NIFGEN\_VAL\_OSP\_FLAT.
# **NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_RAISED\_COSINE\_ALPHA**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150260|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the alpha value to use when calculating the pulse shaping FIR filter coefficients. This attribute is used only when the NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_TYPE attribute is set to NIFGEN\_VAL\_OSP\_RAISED\_COSINE.
# **NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_ROOT\_RAISED\_COSINE\_ALPHA**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150259|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the alpha value to use when calculating the pulse-shaping FIR filter coefficients. This attribute is used only when the NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_TYPE attribute is set to NIFGEN\_VAL\_OSP\_ROOT\_RAISED\_COSINE.
# **NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_GAUSSIAN\_BT**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150262|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the BT value to use when calculating the pulse-shaping FIR filter coefficients. The BT value is the product of the -3 dB bandwidth and the symbol period. This attribute is used only when the NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_TYPE attribute is set to NIFGEN\_VAL\_OSP\_GAUSSIAN.
# **NIFGEN\_ATTRIBUTE\_OSP\_CARRIER\_PHASE\_I**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150251|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the I carrier phase, in degrees, at the first point of the generated signal.

**Default Value**: 0.0
# **NIFGEN\_ATTRIBUTE\_OSP\_CARRIER\_PHASE\_Q**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150252|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the Q carrier phase, in degrees, at the first point of the generated signal. This attribute is used only when the NIFGEN_ATTRIBUTE_OSP_DATA_PROCESSING_MODE attribute is set to NIFGEN\_VAL\_OSP\_COMPLEX.

**Default Value:** -90.0
# **NIFGEN\_ATTRIBUTE\_OSP\_PRE\_FILTER\_GAIN\_I**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150264|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the digital gain to apply to the I data stream before any filtering by the OSP block.

**Defined Values**: -2.0 to 2.0

**Default Value**: 1.0
# **NIFGEN\_ATTRIBUTE\_OSP\_PRE\_FILTER\_GAIN\_Q**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150265|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the digital gain to apply to the Q data stream before any filtering by the OSP block. This attribute is used only when the NIFGEN_ATTRIBUTE_OSP_DATA_PROCESSING_MODE attribute is set to NIFGEN\_VAL\_OSP\_COMPLEX.

**Defined Values**: -2.0 to 2.0

**Default Value**: 1.0
# **NIFGEN\_ATTRIBUTE\_OSP\_PRE\_FILTER\_OFFSET\_I**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150266|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the digital offset to apply to the I data stream. This offset is applied after the prefilter gain and before any filtering.

**Defined Values**: Range is from -1.0 to 1.0

**Default Value**: 0.9
# **NIFGEN\_ATTRIBUTE\_OSP\_PRE\_FILTER\_OFFSET\_Q**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150267|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the digital offset to apply to the Q data stream. This offset is applied after the prefilter gain and before any filtering. This attribute is used only when the NIFGEN_ATTRIBUTE_OSP_DATA_PROCESSING_MODE attribute is set to NIFGEN\_VAL\_OSP\_COMPLEX. 

**Defined Values**: Range is from -1.0 to 1.0

**Default Value**: 0.0
# **NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_ENABLED**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150255|ViBoolean|R/W|N/A|None|None|
## **Description**
Enables or disables the FIR filter.




**Note:**  You must set the NIFGEN_ATTRIBUTE_OSP_CIC_FILTER_ENABLED and NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_ENABLED attributes to the same value.

**Defined Values**

|VI\_TRUE|The FIR filter is enabled.|
| :- | :- |
|VI\_FALSE|The FIR filter is disabled.|

# **NIFGEN\_ATTRIBUTE\_OSP\_FIR\_FILTER\_INTERPOLATION**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150256|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the interpolation factor for the FIR filter. If you do not set this value, NI-FGEN calculates the appropriate value based on the value of the NIFGEN_ATTRIBUTE_OSP_IQ_RATE attribute.
# **NIFGEN\_ATTRIBUTE\_OSP\_CIC\_FILTER\_ENABLED**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150257|ViBoolean|R/W|N/A|None|None|
## **Description**
Enables or disables the CIC filter.

**Note:**  You must set the NIFGEN\_ATTRIBUTE\_OSP\_CIC\_FILTER\_ENABLED and NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_ENABLED attributes to the same value.

**Defined Values**

|VI\_TRUE|Enables the CIC filter.|
| :- | :- |
|VI\_FALSE|Disables the CIC filter.|

# **NIFGEN\_ATTRIBUTE\_OSP\_CIC\_FILTER\_GAIN**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150263|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the gain applied at the final stage of the CIC filter. This attribute is commonly used to compensate for attenuation in the FIR filter. If you set the NIFGEN_ATTRIBUTE_OSP_FIR_FILTER_TYPE attribute to NIFGEN\_VAL\_OSP\_CUSTOM, NI-FGEN calculates the CIC gain to achieve unity gain between the FIR and CIC filters. Setting this attribute overrides the value set by NI-FGEN.
# **NIFGEN\_ATTRIBUTE\_OSP\_CIC\_FILTER\_INTERPOLATION**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150258|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the interpolation factor for the CIC filter. If you do not set this value, NI-FGEN calculates the appropriate value based on the value of the NIFGEN_ATTRIBUTE_OSP_IQ_RATE attribute.
# **NIFGEN\_ATTRIBUTE\_OSP\_COMPENSATE\_FOR\_FILTER\_GROUP\_DELAY**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150389|ViBoolean|R/W|N/A|None|None|
## **Description**
Adjusts for OSP filter group delay when aligning analog outputs and events in OSP mode. If this attribute is enabled, event outputs align more closely with the analog output. The analog output also aligns more closely between two devices synchronized using NI-TClk.

**Note:**  Group delay is the delay that occurs as a result of passing through a FIR filter. At a low I/Q rate, the group delay can become so large that some devices may not be able to align the events with the output. In this case, you must increase the I/Q rate or disable this attribute.

**Defined Values**

|VI\_TRUE|Compensation for the filter group delay is enabled.|
| :- | :- |
|VI\_FALSE|Compensation for the filter group delay is disabled.|

# **NIFGEN\_ATTRIBUTE\_OSP\_OVERFLOW\_ERROR\_REPORTING**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150268|ViInt32|R/W|N/A|None|None|
## **Description**
Configures error reporting when the OSP block detects an overflow in any of its stages. Overflows lead to clipping of the waveform.

You can use the NIFGEN_ATTRIBUTE_OSP_OVERFLOW_STATUS attribute to query for overflow conditions regardless of the setting of the NIFGEN\_ATTRIBUTE\_OSP\_OVERFLOW\_ERROR\_REPORTING attribute. The device continues to generate after an overflow, regardless of the value you select.

**Defined Values**

|NIFGEN\_VAL\_ERROR\_REPORTING\_ERROR|NI-FGEN returns errors whenever an overflow has occurred in the OSP block.|
| :- | :- |
|NIFGEN\_VAL\_ERROR\_REPORTING\_DISABLED|NI-FGEN does not return errors when an overflow occurs in the OSP block.|

# **NIFGEN\_ATTRIBUTE\_OSP\_OVERFLOW\_STATUS**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150269|ViInt32|R/W|N/A|None|None|
## **Description**
Returns a bit field of the overflow status in any stage of the OSP block. This attribute is functional regardless of the value for the NIFGEN_ATTRIBUTE_OSP_OVERFLOW_ERROR_REPORTING attribute.

Write 0 to this attribute to clear the current NIFGEN_ATTRIBUTE_OSP_OVERFLOW_ERROR_REPORTING value.

**Defined Values**

|NIFGEN\_VAL\_OSP\_OVERFLOW\_NONE|None - 0x0|
| :- | :- |
|NIFGEN\_VAL\_OSP\_OVERFLOW\_PRE\_FILTER\_GAIN\_I|Pre-filter gain I - 0x1|
|NIFGEN\_VAL\_OSP\_OVERFLOW\_PRE\_FILTER\_GAIN\_Q|Pre-filter gain Q - 0x2|
|NIFGEN\_VAL\_OSP\_OVERFLOW\_PRE\_FILTER\_OFFSET\_I|Pre-filter offset I - 0x4|
|NIFGEN\_VAL\_OSP\_OVERFLOW\_PRE\_FILTER\_OFFSET\_Q|Pre-filter offset Q - 0x8|
|NIFGEN\_VAL\_OSP\_OVERFLOW\_FIR\_FILTER\_I|FIR filter I - 0x10|
|NIFGEN\_VAL\_OSP\_OVERFLOW\_FIR\_FILTER\_Q|FIR filter Q - 0x20|
|NIFGEN\_VAL\_OSP\_OVERFLOW\_CIC\_FILTER\_I|CIC filter I - 0x40|
|NIFGEN\_VAL\_OSP\_OVERFLOW\_CIC\_FILTER\_Q|CIC filter Q - 0x80|
|NIFGEN\_VAL\_OSP\_OVERFLOW\_COMPLEX\_DATA|0x100|

