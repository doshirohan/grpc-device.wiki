# Waveform Measurements Attributes
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_OTHER\_CHANNEL**](#NISCOPE_ATTRIBUTE_MEAS_OTHER_CHANNEL)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_ARRAY\_GAIN**](#NISCOPE_ATTRIBUTE_MEAS_ARRAY_GAIN)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_ARRAY\_OFFSET**](#NISCOPE_ATTRIBUTE_MEAS_ARRAY_OFFSET)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_HYSTERESIS\_PERCENT**](#NISCOPE_ATTRIBUTE_MEAS_HYSTERESIS_PERCENT)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_LAST\_ACQ\_HISTOGRAM\_SIZE**](#NISCOPE_ATTRIBUTE_MEAS_LAST_ACQ_HISTOGRAM_SIZE)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_VOLTAGE\_HISTOGRAM\_SIZE**](#NISCOPE_ATTRIBUTE_MEAS_VOLTAGE_HISTOGRAM_SIZE)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_VOLTAGE\_HISTOGRAM\_LOW\_VOLTS**](#NISCOPE_ATTRIBUTE_MEAS_VOLTAGE_HISTOGRAM_LOW_VOLTS)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_VOLTAGE\_HISTOGRAM\_HIGH\_VOLTS**](#NISCOPE_ATTRIBUTE_MEAS_VOLTAGE_HISTOGRAM_HIGH_VOLTS)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_TIME\_HISTOGRAM\_SIZE**](#NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_SIZE)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_TIME\_HISTOGRAM\_LOW\_VOLTS**](#NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_LOW_VOLTS)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_TIME\_HISTOGRAM\_HIGH\_VOLTS**](#NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_HIGH_VOLTS)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_TIME\_HISTOGRAM\_LOW\_TIME**](#NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_LOW_TIME)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_TIME\_HISTOGRAM\_HIGH\_TIME**](#NISCOPE_ATTRIBUTE_MEAS_TIME_HISTOGRAM_HIGH_TIME)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_POLYNOMIAL\_INTERPOLATION\_ORDER**](#NISCOPE_ATTRIBUTE_MEAS_POLYNOMIAL_INTERPOLATION_ORDER)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_INTERPOLATION\_SAMPLING\_FACTOR**](#NISCOPE_ATTRIBUTE_MEAS_INTERPOLATION_SAMPLING_FACTOR)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_TYPE**](#NISCOPE_ATTRIBUTE_MEAS_FILTER_TYPE)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_TAPS**](#NISCOPE_ATTRIBUTE_MEAS_FILTER_TAPS)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_FIR\_FILTER\_WINDOW**](#NISCOPE_ATTRIBUTE_MEAS_FIR_FILTER_WINDOW)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_WIDTH**](#NISCOPE_ATTRIBUTE_MEAS_FILTER_WIDTH)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_ORDER**](#NISCOPE_ATTRIBUTE_MEAS_FILTER_ORDER)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_CUTOFF\_FREQ**](#NISCOPE_ATTRIBUTE_MEAS_FILTER_CUTOFF_FREQ)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_CENTER\_FREQ**](#NISCOPE_ATTRIBUTE_MEAS_FILTER_CENTER_FREQ)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_RIPPLE**](#NISCOPE_ATTRIBUTE_MEAS_FILTER_RIPPLE)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_TRANSIENT\_WAVEFORM\_PERCENT**](#NISCOPE_ATTRIBUTE_MEAS_FILTER_TRANSIENT_WAVEFORM_PERCENT)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_CHAN\_LOW\_REF\_LEVEL**](#NISCOPE_ATTRIBUTE_MEAS_CHAN_LOW_REF_LEVEL)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_CHAN\_MID\_REF\_LEVEL**](#NISCOPE_ATTRIBUTE_MEAS_CHAN_MID_REF_LEVEL)
  - [**NISCOPE\_ATTRIBUTE\_MEAS\_CHAN\_HIGH\_REF\_LEVEL**](#NISCOPE_ATTRIBUTE_MEAS_CHAN_HIGH_REF_LEVEL)
# **NISCOPE\_ATTRIBUTE\_MEAS\_OTHER\_CHANNEL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|Channel|None|None|
## **Description**
Specifies the second channel for two-channel measurements. If processing steps are registered with this channel, the processing is done before the waveform is used in a two-channel measurement.

Default Value: 0
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_ARRAY\_GAIN**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Every element of an array is multiplied by this scalar value during the Array Gain measurement.

Default Value: 1.0
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_ARRAY\_OFFSET**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Every element of an array is added to this scalar value during the Array Offset measurement. 

Default Value: 0.0
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_HYSTERESIS\_PERCENT**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Digital hysteresis that is used in several of the scalar waveform measurements. This attribute specifies the percentage of the full-scale vertical range for the hysteresis window size.

Default Value: 2%
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_LAST\_ACQ\_HISTOGRAM\_SIZE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the number of bins in the last acquisition histogram. This histogram is used to determine several scalar measurements, such as voltage low and voltage high.

Default Value: 256
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_VOLTAGE\_HISTOGRAM\_SIZE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|None|
## **Description**
Determines the multiple acquisition voltage histogram size. The size is set the first time a voltage histogram measurement is called after clearing the measurement history with the function niScope_ClearWaveformMeasurementStats. 

Default Value: 256
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_VOLTAGE\_HISTOGRAM\_LOW\_VOLTS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the lowest voltage value included in the multiple-acquisition voltage histogram.

Default Value: –10.0 V
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_VOLTAGE\_HISTOGRAM\_HIGH\_VOLTS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the highest voltage value included in the multiple acquisition voltage histogram.

Default Value: 10.0 V
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_TIME\_HISTOGRAM\_SIZE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|None|
## **Description**
Determines the multiple acquisition voltage histogram size. The size is set during the first call to a time histogram measurement after clearing the measurement history with niScope_ClearWaveformMeasurementStats.

Default Value: 256
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_TIME\_HISTOGRAM\_LOW\_VOLTS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the lowest voltage value included in the multiple acquisition time histogram.

Default Value: –10.0 V
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_TIME\_HISTOGRAM\_HIGH\_VOLTS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the highest voltage value included in the multiple-acquisition time histogram.

Default Value: 10.0 V
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_TIME\_HISTOGRAM\_LOW\_TIME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the lowest time value n seconds included in the multiple-acquisition time histogram.

Default Value: –5.0e-4 seconds
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_TIME\_HISTOGRAM\_HIGH\_TIME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the highest time value included in the multiple acquisition time histogram. The units are always seconds.

Default Value: 5.0e-4 seconds
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_POLYNOMIAL\_INTERPOLATION\_ORDER**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the polynomial order used for the polynomial interpolation measurement. For example, an order of 1 is linear interpolation whereas an order of 2 specifies parabolic interpolation. Any positive integer is valid.

Default Value: 1
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_INTERPOLATION\_SAMPLING\_FACTOR**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Indirectly specifies the new number of points for polynomial interpolation measurements. The new number of points is the input number of points times the sampling factor. 

Default Value: 2.0
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_TYPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the type of filter, for both IIR and FIR filters. 

Default Value: Lowpass
### **Defined Values**
NISCOPE\_VAL\_MEAS\_LOWPASS (0)

NISCOPE\_VAL\_MEAS\_HIGHPASS (1)

NISCOPE\_VAL\_MEAS\_BANDPASS (2)

NISCOPE\_VAL\_MEAS\_BANDSTOP (3)
## **Related topics:**
- Reference Levels
- Measuring Reference-Level Crossings
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_TAPS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|None|
## **Description**
Defines the number of taps (coefficients) for an FIR filter.

Default Value: 25
## **Related topics:**
- Reference Levels
- Measuring Reference-Level Crossings
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_FIR\_FILTER\_WINDOW**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the FIR window type. The symmetric windows are applied to the FIR filter coefficients to limit passband ripple in FIR filters. 

Default Value: NISCOPE\_VAL\_NONE 
### **Defined Values**
NISCOPE\_VAL\_NONE (0)

NISCOPE\_VAL\_HANNING\_WINDOW (409)

NISCOPE\_VAL\_FLAT\_TOP\_WINDOW (410)

NISCOPE\_VAL\_HAMMING\_WINDOW (420)

NISCOPE\_VAL\_TRIANGLE\_WINDOW (423)

NISCOPE\_VAL\_BLACKMAN\_WINDOW (424)
## **Related topics:**
- Reference Levels
- Measuring Reference-Level Crossings
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_WIDTH**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the width of bandpass and bandstop type filters in hertz. The cutoff frequencies occur at NISCOPE_ATTRIBUTE_MEAS_FILTER_CENTER_FREQ ±one-half width. 

Default Value: 1.0e3 Hz
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_ORDER**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the order of an IIR filter. All positive integers are valid. 

Default Value: 2
## **Related topics:**
- Reference Levels
- Measuring Reference-Level Crossings
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_CUTOFF\_FREQ**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the cutoff frequency in hertz for filters of type lowpass and highpass. The cutoff frequency definition varies depending on the filter.

Default Value: 1.0e6 Hz
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_CENTER\_FREQ**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
The center frequency in hertz for bandpass and bandstop filters. The width of the filter is specified by NISCOPE_ATTRIBUTE_MEAS_FILTER_WIDTH, where the cutoff frequencies are the center ±width.

Default Value: 1.0e6 Hz
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_RIPPLE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the amount of passband ripple in decibels (positive values) for Chebyshev filters. 

Default Value: 0.1 dB
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_FILTER\_TRANSIENT\_WAVEFORM\_PERCENT**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
The percentage (0 - 100%) of the IIR filtered waveform to eliminate from the beginning of the waveform. This allows eliminating the transient portion of the waveform that is undefined due to the assumptions necessary at the boundary condition.

Default Value: 20.0%
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_CHAN\_LOW\_REF\_LEVEL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Stores the low reference level used in many scalar measurements. Different channels may have different reference levels. 

Default Value: 10%
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_CHAN\_MID\_REF\_LEVEL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Stores the mid reference level used in many scalar measurements. Different channels may have different reference levels. 

Default Value: 50%
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MEAS\_CHAN\_HIGH\_REF\_LEVEL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Stores the high reference level used in many scalar measurements. Different channels may have different reference levels. 

Default Value: 90%
<br/>
<br/>

