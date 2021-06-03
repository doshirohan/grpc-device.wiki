# Obsolete Attributes
  - [**NIFGEN\_ATTRIBUTE\_ERROR\_ELABORATION**](#NIFGEN_ATTRIBUTE_ERROR_ELABORATION)
  - [**NIFGEN\_ATTRIBUTE\_PRIMARY\_ERROR**](#NIFGEN_ATTRIBUTE_PRIMARY_ERROR)
  - [**NIFGEN\_ATTRIBUTE\_SECONDARY\_ERROR**](#NIFGEN_ATTRIBUTE_SECONDARY_ERROR)
  - [**NIFGEN\_ATTRIBUTE\_OPERATION\_MODE**](#NIFGEN_ATTRIBUTE_OPERATION_MODE)
  - [**NIFGEN\_ATTRIBUTE\_REF\_CLOCK\_SOURCE**](#NIFGEN_ATTRIBUTE_REF_CLOCK_SOURCE)
  - [**NIFGEN\_ATTRIBUTE\_UPDATE\_CLOCK\_SOURCE**](#NIFGEN_ATTRIBUTE_UPDATE_CLOCK_SOURCE)
  - [**NIFGEN\_ATTRIBUTE\_CYCLE\_COUNT**](#NIFGEN_ATTRIBUTE_CYCLE_COUNT)
  - [**NIFGEN\_ATTRIBUTE\_IO\_SESSION**](#NIFGEN_ATTRIBUTE_IO_SESSION)
  - [**NIFGEN\_ATTRIBUTE\_NUM\_CHANNELS**](#NIFGEN_ATTRIBUTE_NUM_CHANNELS)
  - [**NIFGEN\_ATTRIBUTE\_ACTUAL\_ARB\_SAMPLE\_RATE**](#NIFGEN_ATTRIBUTE_ACTUAL_ARB_SAMPLE_RATE)
  - [**NIFGEN\_ATTRIBUTE\_DAQMX\_TASK**](#NIFGEN_ATTRIBUTE_DAQMX_TASK)
# **NIFGEN\_ATTRIBUTE\_ERROR\_ELABORATION**
## **Specific Attribute** 

|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|None|
## **Description**
Specifies an optional string that contains additional information concerning the primary error condition.
# **NIFGEN\_ATTRIBUTE\_PRIMARY\_ERROR**
## **Specific Attribute** 

|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies a code that describes the first error that occurred since the last call to the niFgen_GetError function on the session. The value follows the VXI *plug&play* completion code conventions. A negative value describes an error condition. A positive value describes a warning condition and indicates that no error occurred. A zero indicates that no error or warning occurred. The error and warning values can be status codes defined by IVI, VISA, class drivers, or specific drivers.
# **NIFGEN\_ATTRIBUTE\_SECONDARY\_ERROR**
## **Specific Attribute** 

|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies an optional code that provides additional information concerning the primary error condition. The error and warning values can be status codes defined by IVI, VISA, class drivers, or specific drivers. A value of 0 indicates no additional information.
# **NIFGEN\_ATTRIBUTE\_OPERATION\_MODE**
## **IviFgenBase Attribute** 

|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|niFgen_ConfigureOperationMode|
## **Description**
Determines how the signal generator produces waveforms. NI signal generators currently support only one value. To control trigger mode, use NIFGEN_ATTRIBUTE_TRIGGER_MODE instead.

**Defined Value**: NIFGEN\_VAL\_OPERATE\_CONTINUOUS
# **NIFGEN\_ATTRIBUTE\_REF\_CLOCK\_SOURCE**
## **IviFgenBase Attribute** 

|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|niFgen_ConfigureRefClockSource|
## **Description**
Specifies the source for the Reference Clock. For example, when you set this attribute to "ClkIn," the signal generator uses the signal it receives at its CLK IN front panel connector as the Reference Clock.

The Reference Clock at the specified source phase-locks with the signal generator Sample Clock timebase to allow the frequency stability and accuracy of the Sample Clock timebase to match that of the Reference Clock.

**Note:**  The signal generator must not be in the Generating state when you change this attribute. To change the device configuration, call the niFgen Abort Generation function or wait for the generation to complete.

The following defined values are examples of possible Reference Clock sources. For a complete list of the Reference Clock sources available on your device, refer to the Routes topic for your device or the **Device Routes** tab in MAX.

**Defined Values**

|"None"|Specifies that a Reference Clock is not used.|
| :- | :- |
|"PXI\_Clk10"|Specifies that the 10 MHz Reference Clock signal provided by the PXI bus is used as the Reference Clock source.|
|"ClkIn"|Specifies that the CLK IN input signal from the front panel connector is used as the Reference Clock source.|
|"OnboardReferenceClock"|Specifies that the onboard reference clock is used as the Reference Clock source.|
|"RTSI7"|Specifies that the RTSI line 7 is used as the Reference Clock source.|
|"RefIn"|Specifies that the external signal on the REF IN front panel connector is used as the Reference Clock source.|

**Default Value**: "None"
# **NIFGEN\_ATTRIBUTE\_UPDATE\_CLOCK\_SOURCE**
## **Specific Attribute** 

|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the update clock source.

**Note:**  You cannot change this attribute while the device is generating a waveform. If you want to change the device configuration, call the niFgen_AbortGeneration function or wait for the generation to complete.

**Defined Values**

|NIFGEN\_VAL\_INTERNAL|Internal clock source|
| :- | :- |
|NIFGEN\_VAL\_EXTERNAL|External clock source|
|NIFGEN\_VAL\_CLK\_IN|CLK IN front panel connector|
|NIFGEN\_VAL\_DDC\_CLK\_IN|Digital Data & Control clock input|
|NIFGEN\_VAL\_PXI\_STAR|PXI star|
|NIFGEN\_VAL\_RTSI\_0|RTSI 0 or PXI\_Trig 0|
|NIFGEN\_VAL\_RTSI\_1|RTSI 1 or PXI\_Trig 1|
|NIFGEN\_VAL\_RTSI\_2|RTSI 2 or PXI\_Trig 2|
|NIFGEN\_VAL\_RTSI\_3|RTSI 3 or PXI\_Trig 3|
|NIFGEN\_VAL\_RTSI\_4|RTSI 4 or PXI\_Trig 4|
|NIFGEN\_VAL\_RTSI\_5|RTSI 5 or PXI\_Trig 5|
|NIFGEN\_VAL\_RTSI\_6|RTSI 6 or PXI\_Trig 6|
|NIFGEN\_VAL\_RTSI\_7|RTSI 7 or PXI\_Trig 7|

**Default Value**: NIFGEN\_VAL\_INTERNAL
# **NIFGEN\_ATTRIBUTE\_CYCLE\_COUNT**
## **Specific Attribute** 

|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the number of cycles that you want the signal generator to produce after it receives a trigger. 

For standard and arbitrary waveforms, a cycle is one period of the waveform.

An arbitrary sequence consists of multiple arbitrary waveforms in a sequence. Each waveform can be repeated a discrete number of times before the next waveform is produced. For arbitrary sequences, a cycle is one complete progression through the generation of all iterations of all waveforms in the sequence.

**Note:**  The NI 5411/5421 arbitrary waveform generators support only continuous generation.


# **NIFGEN\_ATTRIBUTE\_IO\_SESSION**
## **Specific Attribute** 

|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|ViSession|RO|N/A|None|None|
## **Description**
Specifies the I/O session that NI-FGEN uses to communicate with the instrument.
# **NIFGEN\_ATTRIBUTE\_NUM\_CHANNELS**
## **Specific Attribute** 

|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|RO|N/A|None|None|
## **Description**
Indicates the number of channels that the specific instrument driver supports. 

For each attribute for which IVI\_VAL\_MULTI\_CHANNEL is set, the IVI Engine maintains a separate cache value for each channel.
# **NIFGEN\_ATTRIBUTE\_ACTUAL\_ARB\_SAMPLE\_RATE**

## **Specific Attribute** 

|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|RO|N/A|None|None|
## **Description**
Specifies the actual sample rate value of the signal generator after any coercion or rounding.
# **NIFGEN\_ATTRIBUTE\_DAQMX\_TASK**
## **Specific Attribute** 

|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|RO|N/A|None|None|
## **Description**
The NI-DAQmx task that NI-FGEN uses for the NI 5421. For internal use only.
