# Vertical Attributes
  - [**NISCOPE\_ATTRIBUTE\_CHANNEL\_ENABLED**](#NISCOPE_ATTRIBUTE_CHANNEL_ENABLED)
  - [**NISCOPE\_ATTRIBUTE\_VERTICAL\_RANGE**](#NISCOPE_ATTRIBUTE_VERTICAL_RANGE)
  - [**NISCOPE\_ATTRIBUTE\_VERTICAL\_OFFSET**](#NISCOPE_ATTRIBUTE_VERTICAL_OFFSET)
  - [**NISCOPE\_ATTRIBUTE\_MAX\_INPUT\_FREQUENCY**](#NISCOPE_ATTRIBUTE_MAX_INPUT_FREQUENCY)
  - [**NISCOPE\_ATTRIBUTE\_VERTICAL\_COUPLING**](#NISCOPE_ATTRIBUTE_VERTICAL_COUPLING)
  - [**NISCOPE\_ATTRIBUTE\_INPUT\_IMPEDANCE**](#NISCOPE_ATTRIBUTE_INPUT_IMPEDANCE)
  - [**NISCOPE\_ATTRIBUTE\_PROBE\_ATTENUATION**](#NISCOPE_ATTRIBUTE_PROBE_ATTENUATION)
  - [**NISCOPE\_ATTRIBUTE\_CHANNEL\_TERMINAL\_CONFIGURATION**](#NISCOPE_ATTRIBUTE_CHANNEL_TERMINAL_CONFIGURATION)
  - [**NISCOPE\_ATTRIBUTE\_DIGITAL\_GAIN**](#NISCOPE_ATTRIBUTE_DIGITAL_GAIN)
  - [**NISCOPE\_ATTRIBUTE\_DIGITAL\_OFFSET**](#NISCOPE_ATTRIBUTE_DIGITAL_OFFSET)
  - [**NISCOPE\_ATTRIBUTE\_BANDPASS\_FILTER\_ENABLED**](#NISCOPE_ATTRIBUTE_BANDPASS_FILTER_ENABLED)
  - [**NISCOPE\_ATTRIBUTE\_DITHER\_ENABLED**](#NISCOPE_ATTRIBUTE_DITHER_ENABLED)
  - [**NISCOPE\_ATTRIBUTE\_FLEX\_FIR\_ANTIALIAS\_FILTER\_TYPE**](#NISCOPE_ATTRIBUTE_FLEX_FIR_ANTIALIAS_FILTER_TYPE)
  - [**NISCOPE\_ATTRIBUTE\_HIGH\_PASS\_FILTER\_FREQUENCY**](#NISCOPE_ATTRIBUTE_HIGH_PASS_FILTER_FREQUENCY)
  - [**NISCOPE\_ATTRIBUTE\_INTERLEAVING\_OFFSET\_CORRECTION\_ENABLED**](#NISCOPE_ATTRIBUTE_INTERLEAVING_OFFSET_CORRECTION_ENABLED)
# **NISCOPE\_ATTRIBUTE\_CHANNEL\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|Channel|None|niScope_ConfigureVertical|
## **Description**
Specifies whether the digitizer acquires a waveform for the channel.
### **Defined Values**
VI\_TRUE (1)—Acquire data on this channel.

VI\_FALSE (0)— Do not acquire data on this channel.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_VERTICAL\_RANGE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|Yes|niScope_ConfigureVertical|
## **Description**
Specifies the absolute value of the input range for a channel in volts. For example, to acquire a sine wave that spans between –5 and +5 V, set this attribute to 10.0 V. 

Refer to the *NI High-Speed Digitizers Help* for a list of supported vertical ranges for each device. If the specified range is not supported by a device, the value is coerced up to the next valid range.
## **Related topics:**
- Coercions of Vertical Parameters
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_VERTICAL\_OFFSET**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|niScope_ConfigureVertical|
## **Description**
Specifies the location of the center of the range with respect to ground in volts. For example, to acquire a sine wave that spans between 0.0 and 10.0 V, set this attribute to 5.0 V.

|![](notes.png)|**Note**   This attribute is not supported by all digitizers. Refer to the Features Supported by Device for a list of vertical offsets supported for each device.|
| :- | :- |

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MAX\_INPUT\_FREQUENCY**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|niScope_ConfigureChanCharacteristics|
## **Description**
Specifies the bandwidth of the channel. Express this value as the frequency at which the input circuitry attenuates the input signal by 3 dB. The units are hertz.

Refer to the *NI High-Speed Digitizers Help* for a list of bandwidths supported for each device.
### **Defined Values**
NISCOPE\_VAL\_BANDWIDTH\_FULL (–1.0)

NISCOPE\_VAL\_BANDWIDTH\_DEVICE\_DEFAULT (0.0)

NISCOPE\_VAL\_20MHZ\_BANDWIDTH (20000000.0)

NISCOPE\_VAL\_100MHZ\_BANDWIDTH (100000000.0)

NISCOPE\_VAL\_20MHZ\_MAX\_INPUT\_FREQUENCY (20000000.0)

NISCOPE\_VAL\_100MHZ\_MAX\_INPUT\_FREQUENCY (100000000.0)
## **Related topics:**
- Bandwidth
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_VERTICAL\_COUPLING**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|niScope_ConfigureVertical|
## **Description**
Specifies how the digitizer couples the input signal for the channel. When input coupling changes, the input stage takes a finite amount of time to settle.
### **Defined Values**
NISCOPE\_VAL\_AC (0)

NISCOPE\_VAL\_DC (1)

NISCOPE\_VAL\_GND (2)
## **Related topics:**
- Input Coupling
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_INPUT\_IMPEDANCE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|niScope_ConfigureChanCharacteristics|
## **Description**
Specifies the input impedance for the channel in Ohms.
### **Defined Values**
NISCOPE\_VAL\_50\_OHMS (50)

NISCOPE\_VAL\_1\_MEG\_OHM (1000000)
## **Related topics:**
- Impedance and Impedance Matching
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_PROBE\_ATTENUATION**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|niScope_ConfigureVertical|
## **Description**
Specifies the probe attenuation for the input channel. For example, for a 10:1 probe, set this attribute to 10.0.

Valid Values: Any positive real number. Typical values are 1, 10, and 100.
## **Related topics:**
- Probes and Their Effects
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_CHANNEL\_TERMINAL\_CONFIGURATION**
## **Specific Attribute** 

|**Datatype**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|N/A|
## **Description**
Specifies the terminal configuration for the channel.
### **Defined Values**
NISCOPE\_VAL\_SINGLE\_ENDED (0)

NISCOPE\_VAL\_UNBALANCED\_DIFFERENTIAL (1)

NISCOPE\_VAL\_DIFFERENTIAL (2)
## **Related topics:**
- NI 5922 Channel Terminal Configuration
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_DIGITAL\_GAIN**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Applies gain to the specified channel in hardware before any onboard signal processing occurs. The output of the digital gain/offset block is as follows:

(*ADC value* × *digital gain*) + *digital offset*

|![](notes.png)|**Note**  This attribute can be used only with high-speed digitizers that support onboard signal processing (OSP). NI-SCOPE returns an error if you use this attribute with a device that does not support OSP.|
| :- | :- |
Units: Unitless 

Default Value: 1
### **Valid Values**
–1.5 to 1.5
## **Related topics:**
- NI 5622 Onboard Signal Processing (OSP)
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_DIGITAL\_OFFSET**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Applies offset to the specified channel in hardware before any onboard signal processing occurs. The output of the digital gain/offset block is as follows:

(*ADC value* × *digital gain*) + *digital offset*

|![](notes.png)|**Note**  This attribute can be used only with high-speed digitizers that support onboard signal processing (OSP). NI-SCOPE returns an error if you use this attribute with a device that does not support OSP.|
| :- | :- |
Units: Volts 

Default Value: 0
### **Valid Values**
±(Vertical Range × 0.4)
## **Related topics:**
- NI 5622 Onboard Signal Processing (OSP)
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_BANDPASS\_FILTER\_ENABLED**
## **Specific Attribute**

|**Datatype**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|Channel|None|None|
## **Description**
Enables the bandpass filter on the specified channel. For the NI PXIe-5622, set the value to TRUE to enable the IF filtered path 50MHz bandpass filter centered at 187MHz. 

|Default Value:|VI\_FALSE|
| :- | :- |
|Valid Values:|VI\_TRUE or VI\_FALSE|
## **Related topics:**
- Bandwidth
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_DITHER\_ENABLED**
## **Specific Attribute** 

|**Datatype**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|Channel|None|None|
## **Description**
Enables or disables the analog dither on the device.

Using dither can improve the spectral performance of the device by reducing the effects of quantization. However, adding dither increases the power level to the ADC, so you may need to either decrease the signal level or increase the vertical range.

|Default Value:|VI\_FALSE|
| :- | :- |
|Valid Values:|VI\_TRUE or VI\_FALSE|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_FLEX\_FIR\_ANTIALIAS\_FILTER\_TYPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|None|
## **Description**
The NI 5922 flexible-resolution digitizer uses an onboard FIR lowpass antialias filter. Use this attribute to select from several types of filters to achieve desired filtering characteristics. For most applications, the default value of this property is recommended. The other available filters are useful for optimizing settling time measurements of step responses.

Default Value: NISCOPE\_VAL\_48\_TAP\_STANDARD
### **Defined Values**

|![](notes.png)|**Note**  Settling time values refer to the FIR filter only and do not take into account settling time caused by the analog front end. Refer to the *NI PXI-5922 Specifications* for combined digital and analog settling times.|
| :- | :- |


|NISCOPE\_VAL\_48\_TAP\_STANDARD (0) |<p>This filter is optimized for alias protection and frequency-domain flatness. </p><p>- Alias protection: ranges from 80 dB to 100 dB depending on sample rate</p><p>- Settling time: within 14 samples from a 50% vertical trigger point </p><p>- Cutoff frequency: 0.43 × sample rate</p><p>- Flatness: Ripple ranges from 0.005 dB to 0.120 dB depending of selected sample rate (refer to the *NI PXI-5922 Specifications* for more information)</p><p>- Rise time: Approximately 0.75/(sample rate) </p>|
| :- | :- |
|NISCOPE\_VAL\_48\_TAP\_HANNING (1)|<p>This filter is optimized for the lowest possible bandwidth for a 48 tap filter and maximizes the signal-to-noise ratio (SNR). </p><p>- Settling time: within 14 samples from a 50% vertical trigger point </p><p>- Cutoff frequency: 0.030 × sample rate</p><p>- Flatness: 0 to –3 dB within cutoff frequency</p><p>- Rise time: 11.6/(sample rate)</p>|
|NISCOPE\_VAL\_16\_TAP\_HANNING (2)|<p>This filter is optimized for the lowest possible bandwidth for a 16 tap filter and maximizes the SNR. </p><p>- Settling time: 6 samples from a 50% vertical trigger point </p><p>- Cutoff frequency: 0.08 × sample rate </p><p>- Flatness: 0 to –3 dB within cutoff frequency</p><p>- Rise time: 7.7/(sample rate)</p>|
|NISCOPE\_VAL\_8\_TAP\_HANNING (3) |<p>This filter is optimized for the lowest possible bandwidth for an 8 tap filter and maximizes the SNR. </p><p>- Settling time: 4 samples from a 50% vertical trigger point </p><p>- Cutoff frequency: 0.15 × sample rate </p><p>- Flatness: 0 to –3 dB within cutoff frequency </p><p>- Rise time: 3.9/(sample rate) </p>|
## **Related topics:**
- Aliasing
- FIR Filters
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_HIGH\_PASS\_FILTER\_FREQUENCY**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the frequency for the highpass filter. The device uses one of the valid values listed below. If an invalid value is specified, no coercion occurs.

Units: Hz 

Default Value: 0
### **Valid Values**
**(PXIe-5164)**

- 0
- 90
- 450
## **Related topics:**
- Digital Filtering
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_INTERLEAVING\_OFFSET\_CORRECTION\_ENABLED**
## **Specific Attribute**

|**Datatype**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|Channel|None|None|
## **Description**
Enables the interleaving offset correction on the specified channel. 

|!Note|**Note**  If disabled, warranted specifications are not guaranteed.|
| :- | :- |


|Default Value:|VI\_TRUE|
| :- | :- |
|Valid Values:|VI\_TRUE or VI\_FALSE|
## **Related topics:**
- Timed Interleaved Sampling
<br/>
<br/>

