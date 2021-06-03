# Arbitrary Waveform Attributes
  - [**NIFGEN\_ATTRIBUTE\_ARB\_GAIN**](#NIFGEN_ATTRIBUTE_ARB_GAIN)
  - [**NIFGEN\_ATTRIBUTE\_ARB\_OFFSET**](#NIFGEN_ATTRIBUTE_ARB_OFFSET)
  - [**NIFGEN\_ATTRIBUTE\_ARB\_WAVEFORM\_HANDLE**](#NIFGEN_ATTRIBUTE_ARB_WAVEFORM_HANDLE)
  - [**NIFGEN\_ATTRIBUTE\_ARB\_MARKER\_POSITION**](#NIFGEN_ATTRIBUTE_ARB_MARKER_POSITION)
  - [**NIFGEN\_ATTRIBUTE\_ARB\_REPEAT\_COUNT**](#NIFGEN_ATTRIBUTE_ARB_REPEAT_COUNT)
  - [**NIFGEN\_ATTRIBUTE\_ARB\_SEQUENCE\_HANDLE**](#NIFGEN_ATTRIBUTE_ARB_SEQUENCE_HANDLE)
  - [**NIFGEN\_ATTRIBUTE\_MAX\_NUM\_SEQUENCES**](#NIFGEN_ATTRIBUTE_MAX_NUM_SEQUENCES)
  - [**NIFGEN\_ATTRIBUTE\_MAX\_SEQUENCE\_LENGTH**](#NIFGEN_ATTRIBUTE_MAX_SEQUENCE_LENGTH)
  - [**NIFGEN\_ATTRIBUTE\_MIN\_SEQUENCE\_LENGTH**](#NIFGEN_ATTRIBUTE_MIN_SEQUENCE_LENGTH)
  - [**NIFGEN\_ATTRIBUTE\_MAX\_LOOP\_COUNT**](#NIFGEN_ATTRIBUTE_MAX_LOOP_COUNT)
  - [**NIFGEN\_ATTRIBUTE\_SCRIPT\_TO\_GENERATE**](#NIFGEN_ATTRIBUTE_SCRIPT_TO_GENERATE)
  - [**NIFGEN\_ATTRIBUTE\_WAVEFORM\_QUANTUM**](#NIFGEN_ATTRIBUTE_WAVEFORM_QUANTUM)
  - [**NIFGEN\_ATTRIBUTE\_MAX\_NUM\_WAVEFORMS**](#NIFGEN_ATTRIBUTE_MAX_NUM_WAVEFORMS)
  - [**NIFGEN\_ATTRIBUTE\_MIN\_WAVEFORM\_SIZE**](#NIFGEN_ATTRIBUTE_MIN_WAVEFORM_SIZE)
  - [**NIFGEN\_ATTRIBUTE\_MAX\_WAVEFORM\_SIZE**](#NIFGEN_ATTRIBUTE_MAX_WAVEFORM_SIZE)
# **NIFGEN\_ATTRIBUTE\_ARB\_GAIN**
## **IviFgenArbWfm Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250202|ViReal64|R/W|Channel|None|[niFgen_ConfigureArbWaveform](NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_ConfigureArbWaveform)|
## **Description**
Specifies the factor by which the signal generator scales the arbitrary waveform data. When you create arbitrary waveforms, you must first normalize the data points to the range –1.0 to +1.0. Use this channel–based attribute to scale the arbitrary waveform to other ranges. For example, when you set this attribute to 2.0, the output signal ranges from –2.0 V to +2.0 V.

Use this attribute when the NIFGEN_ATTRIBUTE_OUTPUT_MODE attribute is set to NIFGEN\_VAL\_OUTPUT\_ARB, NIFGEN\_VAL\_OUTPUT\_SCRIPT or NIFGEN\_VAL\_OUTPUT\_SEQ.
# **NIFGEN\_ATTRIBUTE\_ARB\_OFFSET**
## **IviFgenArbWfm Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250203|ViReal64|R/W|Channel|None|[niFgen_ConfigureArbWaveform](NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_ConfigureArbWaveform)|
## **Description**
Specifies the value that the signal generator adds to the arbitrary waveform data. When you create arbitrary waveforms, you must first normalize the data points to the range –1.0 to +1.0. Use this channel–based attribute to shift the arbitrary waveform range. For example, when you set this attribute to 1.0, the output signal ranges from 2.0 V to 0.0 V.

Use this attribute when the NIFGEN_ATTRIBUTE_OUTPUT_MODE attribute is set to NIFGEN\_VAL\_OUTPUT\_ARB, NIFGEN\_VAL\_OUTPUT\_SCRIPT, or NIFGEN\_VAL\_OUTPUT\_SEQ.

**Units**: volts
# **NIFGEN\_ATTRIBUTE\_ARB\_WAVEFORM\_HANDLE**
## **IviFgenArbWfm Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250201|ViInt32|R/W|Channel|None|[niFgen_ConfigureArbWaveform](NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_ConfigureArbWaveform)|
## **Description**
Selects which arbitrary waveform the signal generator produces. You can create multiple arbitrary waveforms using one of the following niFgen Create Waveform functions:

- niFgen_CreateWaveformF64
- niFgen_CreateWaveformI16
- niFgen_CreateWaveformFromFileI16
- niFgen_CreateWaveformFromFileF64
- niFgen_CreateWaveformFromFileHWS

These functions return a handle that you can use to identify the particular waveform. To configure the signal generator to produce a particular waveform, set this channel–based attribute to the waveform handle.

Use this attribute only when the NIFGEN_ATTRIBUTE_OUTPUT_MODE attribute is set to NIFGEN\_VAL\_OUTPUT\_ARB.

**Note:**  You cannot change this attribute while the device is generating a waveform. If you want to change the device configuration, call the niFgen_AbortGeneration function or wait for the generation to complete.


# **NIFGEN\_ATTRIBUTE\_ARB\_MARKER\_POSITION**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150327|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the position for a marker to be asserted in the arbitrary waveform. Use this attribute when the NIFGEN_ATTRIBUTE_OUTPUT_MODE attribute is set to NIFGEN\_VAL\_OUTPUT\_ARB. Use the niFgen_ExportSignal function to export the marker signal.

**Default Value**: -1
# **NIFGEN\_ATTRIBUTE\_ARB\_REPEAT\_COUNT**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150328|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies number of times to repeat the arbitrary waveform when the **triggerMode** parameter of the niFgen_ConfigureTriggerMode function is set to NIFGEN\_VAL\_SINGLE or NIFGEN\_VAL\_STEPPED. This attribute is ignored if the **triggerMode** parameter is set to NIFGEN\_VAL\_CONTINUOUS or NIFGEN\_VAL\_BURST. Use this attribute when the NIFGEN_ATTRIBUTE_OUTPUT_MODE attribute is set to NIFGEN\_VAL\_OUTPUT\_ARB.

When used during streaming operations, this attribute specifies the number of times to repeat the streaming waveform (the onboard memory allocated for streaming).

**Default Value**: 1
# **NIFGEN\_ATTRIBUTE\_ARB\_SEQUENCE\_HANDLE**
## **IviFgenArbSeq Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250211|ViInt32|R/W|Channel|None|[niFgen_ConfigureArbSequence](NI-FGEN-Arbitrary-Sequence-Output-Functions#niFgen_ConfigureArbSequence)|
## **Description**
Selects which sequence the signal generator produces. You can create multiple sequences using the niFgen_CreateArbSequence function. The niFgen\_CreateArbSequence function returns a handle that you can use to identify the particular sequence. To configure the signal generator to produce a particular sequence, set this channel–based attribute to the sequence handle value.

Use this attribute only when the NIFGEN_ATTRIBUTE_OUTPUT_MODE attribute is set to NIFGEN\_VAL\_OUTPUT\_SEQ.

**Note:**  You cannot change this attribute while the device is generating a waveform. If you want to change the device configuration, call the niFgen_Abort_Generation function or wait for the generation to complete.


# **NIFGEN\_ATTRIBUTE\_MAX\_NUM\_SEQUENCES**
## **IviFgenArbSeq Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250212|ViInt32|RO|N/A|None|[niFgen_QueryArbSeqCapabilities](NI-FGEN-Arbitrary-Sequence-Output-Functions#niFgen_QueryArbSeqCapabilities)|
## **Description**
Returns the maximum number of arbitrary sequences that the signal generator allows. Typically, this value is constant for the signal generator.
# **NIFGEN\_ATTRIBUTE\_MAX\_SEQUENCE\_LENGTH**
## **IviFgenArbSeq Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250214|ViInt32|RO|N/A|None|[niFgen_QueryArbSeqCapabilities](NI-FGEN-Arbitrary-Sequence-Output-Functions#niFgen_QueryArbSeqCapabilities)|
## **Description**
Returns the maximum number of arbitrary waveforms that the signal generator allows in a sequence. Typically, this value is constant for the signal generator.
# **NIFGEN\_ATTRIBUTE\_MIN\_SEQUENCE\_LENGTH**
## **IviFgenArbSeq Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250213|ViInt32|RO|N/A|None|[niFgen_QueryArbSeqCapabilities](NI-FGEN-Arbitrary-Sequence-Output-Functions#niFgen_QueryArbSeqCapabilities)|
## **Description**
Returns the minimum number of arbitrary waveforms that the signal generator allows in a sequence. Typically, this value is constant for the signal generator.
# **NIFGEN\_ATTRIBUTE\_MAX\_LOOP\_COUNT**
## **IviFgenArbSeq Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250215|ViInt32|RO|N/A|None|[niFgen_QueryArbSeqCapabilities](NI-FGEN-Arbitrary-Sequence-Output-Functions#niFgen_QueryArbSeqCapabilities)|
## **Description**
Returns the maximum number of times that the signal generator can repeat a waveform in a sequence. Typically, this value is constant for the signal generator.
# **NIFGEN\_ATTRIBUTE\_SCRIPT\_TO\_GENERATE**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150270|ViString|R/W|Yes|None|None|
## **Description**
Specifies which script the generator produces. To configure the generator to run a particular script, set this attribute to the name of the script.

Use the niFgen_WriteScript function to create multiple scripts. Use this property only when the NIFGEN_ATTRIBUTE_OUTPUT_MODE attribute is set to NIFGEN\_VAL\_OUTPUT\_SCRIPT.

**Note:**  You cannot change this attribute while the device is generating a waveform. If you want to change the device configuration, call the niFgen_AbortGeneration function or wait for the generation to complete.


# **NIFGEN\_ATTRIBUTE\_WAVEFORM\_QUANTUM**
## **IviFgenArbWfm Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250206|ViInt32|RO|N/A|None|[niFgen_QueryArbWfmCapabilities](NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_QueryArbWfmCapabilities)|
## **Description**
Returns the quantum value that the signal generator allows. The size of each arbitrary waveform must be a multiple of a quantum value. 

For example, when this attribute returns a value of 4, all waveform sizes must be a multiple of 4. Typically, this value is constant for the signal generator.
# **NIFGEN\_ATTRIBUTE\_MAX\_NUM\_WAVEFORMS**
## **IviFgenArbWfm Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250205|ViInt32|RO|N/A|None|[niFgen_QueryArbWfmCapabilities](NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_QueryArbWfmCapabilities)|
## **Description**
Returns the maximum number of arbitrary waveforms that the signal generator allows. On some signal generators, this value may vary with remaining onboard memory. 
# **NIFGEN\_ATTRIBUTE\_MIN\_WAVEFORM\_SIZE**
## **IviFgenArbWfm Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250207|ViInt32|RO|N/A|None|[niFgen_QueryArbWfmCapabilities](NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_QueryArbWfmCapabilities)|
## **Description**
Returns the minimum number of points that the signal generator allows in an arbitrary waveform. Typically, this value is constant for the signal generator.

**Note:**  In some cases you may need to supply a larger waveform than the value specified by this property. Refer to the *NI Signal Generators Help* for a table of minimum waveform sizes.


# **NIFGEN\_ATTRIBUTE\_MAX\_WAVEFORM\_SIZE**
## **IviFgenArbWfm Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250208|ViInt32|RO|N/A|None|[niFgen_QueryArbWfmCapabilities](NI-FGEN-Arbitrary-Waveform-Output-Functions#niFgen_QueryArbWfmCapabilities)|
## **Description**
Returns the size, in samples, of the largest waveform that can be created. This attribute reflects the space currently available, taking into account previously allocated waveforms and instructions. On some signal generators, this value may vary with remaining onboard memory.
