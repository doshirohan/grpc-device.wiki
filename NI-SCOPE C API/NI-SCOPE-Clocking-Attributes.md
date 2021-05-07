# Clocking Attributes
  - [**NISCOPE\_ATTRIBUTE\_INPUT\_CLOCK\_SOURCE**](#NISCOPE_ATTRIBUTE_INPUT_CLOCK_SOURCE)
  - [**NISCOPE\_ATTRIBUTE\_REF\_CLK\_RATE**](#NISCOPE_ATTRIBUTE_REF_CLK_RATE)
  - [**NISCOPE\_ATTRIBUTE\_OUTPUT\_CLOCK\_SOURCE**](#NISCOPE_ATTRIBUTE_OUTPUT_CLOCK_SOURCE)
  - [**NISCOPE\_ATTRIBUTE\_SAMP\_CLK\_TIMEBASE\_SRC**](#NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_SRC)
  - [**NISCOPE\_ATTRIBUTE\_SAMP\_CLK\_TIMEBASE\_RATE**](#NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_RATE)
  - [**NISCOPE\_ATTRIBUTE\_SAMP\_CLK\_TIMEBASE\_DIV**](#NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_DIV)
  - [**NISCOPE\_ATTRIBUTE\_SAMP\_CLK\_TIMEBASE\_MULT**](#NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_MULT)
  - [**NISCOPE\_ATTRIBUTE\_EXPORTED\_SAMPLE\_CLOCK\_OUTPUT\_TERMINAL**](#NISCOPE_ATTRIBUTE_EXPORTED_SAMPLE_CLOCK_OUTPUT_TERMINAL)
  - [**NISCOPE\_ATTRIBUTE\_CLOCK\_SYNC\_PULSE\_SOURCE**](#NISCOPE_ATTRIBUTE_CLOCK_SYNC_PULSE_SOURCE)
  - [**NISCOPE\_ATTRIBUTE\_PLL\_LOCK\_STATUS**](#NISCOPE_ATTRIBUTE_PLL_LOCK_STATUS)
  - [**NISCOPE\_ATTRIBUTE\_OSCILLATOR\_PHASE\_DAC\_VALUE**](#NISCOPE_ATTRIBUTE_OSCILLATOR_PHASE_DAC_VALUE)
# **NISCOPE\_ATTRIBUTE\_INPUT\_CLOCK\_SOURCE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A |None|niScope_ConfigureClock|
## **Description**
Specifies the input source for the PLL reference clock.
### **Defined Values**

|NISCOPE\_VAL\_NO\_SOURCE|("VAL\_NO\_SOURCE")|
| :- | :- |
|NISCOPE\_VAL\_PFI\_1|("VAL\_PFI\_1")|
|NISCOPE\_VAL\_PFI\_2|("VAL\_PFI\_2") |
|NISCOPE\_VAL\_EXTERNAL|("VAL\_EXTERNAL")|
|NISCOPE\_VAL\_CLK\_IN|("VAL\_CLK\_IN")|
|NISCOPE\_VAL\_PXI\_CLOCK|("VAL\_PXI\_CLOCK")|
|NISCOPE\_VAL\_RTSI\_CLOCK|("VAL\_RTSI\_CLOCK")|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_REF\_CLK\_RATE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|None|
## **Description**
If NISCOPE_ATTRIBUTE_INPUT_CLOCK_SOURCE is an external source, this attribute specifies the frequency of the input, or reference clock, to which the internal sample clock timebase is synchronized. The frequency is in hertz.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_OUTPUT\_CLOCK\_SOURCE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|niScope_ConfigureClock|
## **Description**
Exports the reference clock to the specified output terminal.
### **Defined Values**
NISCOPE\_VAL\_NO\_SOURCE

NISCOPE\_VAL\_RTSI\_CLOCK

NISCOPE\_VAL\_PFI\_0

NISCOPE\_VAL\_PFI\_1

NISCOPE\_VAL\_PFI\_2

NISCOPE\_VAL\_CLK\_OUT
## **Related topics:**
- Sample Clock
- NI-TClk Overview
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_SAMP\_CLK\_TIMEBASE\_SRC**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|None|
## **Description**
Specifies the source of the sample clock timebase, which is the timebase used to control waveform sampling. The actual sample rate may be the timebase itself or a divided version of the timebase, depending on the NISCOPE_ATTRIBUTE_MIN_SAMPLE_RATE attribute (for internal sources) or the NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_DIV and NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_MULT attributes (for external sources).
### **Defined Values**
NISCOPE\_VAL\_CLK\_IN 

NISCOPE\_VAL\_NO\_SOURCE 

NISCOPE\_VAL\_PXI\_STAR 

NISCOPE\_VAL\_PFI\_0

NISCOPE\_VAL\_PFI\_1 

VAL\_ONBOARD\_CONFIGURABLE\_RATE\_CLK
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_SAMP\_CLK\_TIMEBASE\_RATE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies, in hertz, the frequency of the external clock used as the timebase source if NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_SRC is an external source or, if the timebase source is the internal clock for oscilloscopes that support multiple onboard clock rates, of the internal clock.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_SAMP\_CLK\_TIMEBASE\_DIV**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
If NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_SRC is an external source, specifies the ratio between the sample clock timebase rate and the actual sample rate, which can be slower.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_SAMP\_CLK\_TIMEBASE\_MULT**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
If NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_SRC is an external source, this attribute specifies the ratio between the NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_RATE and the actual sample rate, which can be higher. This property can be used in conjunction with the NISCOPE_ATTRIBUTE_SAMP_CLK_TIMEBASE_DIV attribute. 

Some devices use multiple ADCs to sample the same channel at an effective sample rate that is greater than the specified clock rate. When providing an external sample clock use this property to indicate when you want a higher sample rate. Valid values for this attribute vary by device and current configuration.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_EXPORTED\_SAMPLE\_CLOCK\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|niScope_ExportSignal|
## **Description**
Exports the sample clock to the specified terminal.
### **Defined Values**

|NISCOPE\_VAL\_NO\_SOURCE|("VAL\_NO\_SOURCE")|
| :- | :- |
|NISCOPE\_VAL\_RTSI\_0 |("VAL\_RTSI\_0")|
|NISCOPE\_VAL\_RTSI\_1|("VAL\_RTSI\_1")|
|NISCOPE\_VAL\_RTSI\_2|("VAL\_RTSI\_2")|
|NISCOPE\_VAL\_RTSI\_3|("VAL\_RTSI\_3")|
|NISCOPE\_VAL\_RTSI\_4 |("VAL\_RTSI\_4")|
|NISCOPE\_VAL\_RTSI\_5 |("VAL\_RTSI\_5")|
|NISCOPE\_VAL\_RTSI\_6 |("VAL\_RTSI\_6")|
|NISCOPE\_VAL\_PXI\_STAR |("VAL\_PXI\_STAR")|
|NISCOPE\_VAL\_PFI\_0 |("VAL\_PFI\_0")|
|NISCOPE\_VAL\_PFI\_1 |("VAL\_PFI\_1")|
|NISCOPE\_VAL\_CLK\_OUT |("VAL\_CLK\_OUT")|
## **Related topics:**
- Sample Clock
- NI-TClk Overview
- Reference Clock/Phase-Lock Loop
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_CLOCK\_SYNC\_PULSE\_SOURCE**
## **Specific Attribute** 

|**Datatype**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|niScope_ConfigureClock|
## **Description**
Specifies the line on which the sample clock or the one-time sync pulse is sent or received. This line should be the same for all devices to be synchronized.
### **Defined Values**
NISCOPE\_VAL\_NO\_SOURCE

NISCOPE\_VAL\_RTSI\_0

NISCOPE\_VAL\_RTSI\_1

NISCOPE\_VAL\_RTSI\_2

NISCOPE\_VAL\_RTSI\_3

NISCOPE\_VAL\_RTSI\_4

NISCOPE\_VAL\_RTSI\_5 

NISCOPE\_VAL\_RTSI\_6

NISCOPE\_VAL\_PFI\_1

NISCOPE\_VAL\_PFI\_2
## **Related topics:**
- Sample Clock
- NI-TClk Overview
- Reference Clock/Phase-Lock Loop
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_PLL\_LOCK\_STATUS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|RO|N/A|None|None|
## **Description**
If TRUE, the PLL has remained locked to the external reference clock since it was last checked. If FALSE, the PLL has become unlocked from the external reference clock since it was last checked.
### **Defined Values**
VI\_TRUE

VI\_FALSE
## **Related topics:**
- Reference Clock/Phase-Lock Loop
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_OSCILLATOR\_PHASE\_DAC\_VALUE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Gets or sets the binary phase DAC value that controls the delay added to the phase-locked loop (PLL) of the sample clock.

**Valid Values**: [0, 65535]

**Default Value**: " "

Use this attribute when performing manual adjustment to correct for skew and jitter between oscilloscopes synchronized with NI-TClk.

1. Apply time offset with the niScope_AdjustSampleClockRelativeDelay function.
1. Use this attribute to convert the time offset into a value that can apply the manual adjustment across sessions and improve synchronization repeatability.

For details on performing manual adjustment, refer to Improving NI-TClk Synchronization of Oscilloscopes with Manual Adjustment.

|![](notes.png)|**Note**  If this value is set, sample clock adjust and TClk cannot do any sub-sample adjustment of the timebase sample clock.|
| :- | :- |

<br/>
<br/>

