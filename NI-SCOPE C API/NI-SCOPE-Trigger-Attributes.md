# Trigger Attributes
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_TYPE**](#NISCOPE_ATTRIBUTE_TRIGGER_TYPE)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_SOURCE**](#NISCOPE_ATTRIBUTE_TRIGGER_SOURCE)
  - [**NISCOPE\_ATTRIBUTE\_END\_OF\_RECORD\_TO\_ADVANCE\_TRIGGER\_HOLDOFF**](#NISCOPE_ATTRIBUTE_END_OF_RECORD_TO_ADVANCE_TRIGGER_HOLDOFF)
  - [**NISCOPE\_ATTRIBUTE\_EXPORTED\_REF\_TRIGGER\_OUTPUT\_TERMINAL**](#NISCOPE_ATTRIBUTE_EXPORTED_REF_TRIGGER_OUTPUT_TERMINAL)
  - [**NISCOPE\_ATTRIBUTE\_REF\_TRIGGER\_TERMINAL\_NAME**](#NISCOPE_ATTRIBUTE_REF_TRIGGER_TERMINAL_NAME)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_LEVEL**](#NISCOPE_ATTRIBUTE_TRIGGER_LEVEL)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_MODIFIER**](#NISCOPE_ATTRIBUTE_TRIGGER_MODIFIER)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_AUTO\_TRIGGERED**](#NISCOPE_ATTRIBUTE_TRIGGER_AUTO_TRIGGERED)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_HYSTERESIS**](#NISCOPE_ATTRIBUTE_TRIGGER_HYSTERESIS)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_DELAY\_TIME**](#NISCOPE_ATTRIBUTE_TRIGGER_DELAY_TIME)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_HOLDOFF**](#NISCOPE_ATTRIBUTE_TRIGGER_HOLDOFF)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_SLOPE**](#NISCOPE_ATTRIBUTE_TRIGGER_SLOPE)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_COUPLING**](#NISCOPE_ATTRIBUTE_TRIGGER_COUPLING)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_IMPEDANCE**](#NISCOPE_ATTRIBUTE_TRIGGER_IMPEDANCE)
  - [**NISCOPE\_ATTRIBUTE\_START\_TO\_REF\_TRIGGER\_HOLDOFF**](#NISCOPE_ATTRIBUTE_START_TO_REF_TRIGGER_HOLDOFF)
  - [**NISCOPE\_ATTRIBUTE\_GLITCH\_CONDITION**](#NISCOPE_ATTRIBUTE_GLITCH_CONDITION)
  - [**NISCOPE\_ATTRIBUTE\_GLITCH\_POLARITY**](#NISCOPE_ATTRIBUTE_GLITCH_POLARITY)
  - [**NISCOPE\_ATTRIBUTE\_GLITCH\_WIDTH**](#NISCOPE_ATTRIBUTE_GLITCH_WIDTH)
  - [**NISCOPE\_ATTRIBUTE\_RUNT\_HIGH\_THRESHOLD**](#NISCOPE_ATTRIBUTE_RUNT_HIGH_THRESHOLD)
  - [**NISCOPE\_ATTRIBUTE\_RUNT\_LOW\_THRESHOLD**](#NISCOPE_ATTRIBUTE_RUNT_LOW_THRESHOLD)
  - [**NISCOPE\_ATTRIBUTE\_RUNT\_POLARITY**](#NISCOPE_ATTRIBUTE_RUNT_POLARITY)
  - [**NISCOPE\_ATTRIBUTE\_RUNT\_TIME\_CONDITION**](#NISCOPE_ATTRIBUTE_RUNT_TIME_CONDITION)
  - [**NISCOPE\_ATTRIBUTE\_RUNT\_TIME\_HIGH\_LIMIT**](#NISCOPE_ATTRIBUTE_RUNT_TIME_HIGH_LIMIT)
  - [**NISCOPE\_ATTRIBUTE\_RUNT\_TIME\_LOW\_LIMIT**](#NISCOPE_ATTRIBUTE_RUNT_TIME_LOW_LIMIT)
  - [**NISCOPE\_ATTRIBUTE\_WIDTH\_CONDITION**](#NISCOPE_ATTRIBUTE_WIDTH_CONDITION)
  - [**NISCOPE\_ATTRIBUTE\_WIDTH\_HIGH\_THRESHOLD**](#NISCOPE_ATTRIBUTE_WIDTH_HIGH_THRESHOLD)
  - [**NISCOPE\_ATTRIBUTE\_WIDTH\_LOW\_THRESHOLD**](#NISCOPE_ATTRIBUTE_WIDTH_LOW_THRESHOLD)
  - [**NISCOPE\_ATTRIBUTE\_WIDTH\_POLARITY**](#NISCOPE_ATTRIBUTE_WIDTH_POLARITY)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_WINDOW\_MODE**](#NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_MODE)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_WINDOW\_LOW\_LEVEL**](#NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_LOW_LEVEL)
  - [**NISCOPE\_ATTRIBUTE\_TRIGGER\_WINDOW\_HIGH\_LEVEL**](#NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_HIGH_LEVEL)
  - [**NISCOPE\_ATTRIBUTE\_TV\_TRIGGER\_SIGNAL\_FORMAT**](#NISCOPE_ATTRIBUTE_TV_TRIGGER_SIGNAL_FORMAT)
  - [**NISCOPE\_ATTRIBUTE\_TV\_TRIGGER\_LINE\_NUMBER**](#NISCOPE_ATTRIBUTE_TV_TRIGGER_LINE_NUMBER)
  - [**NISCOPE\_ATTRIBUTE\_TV\_TRIGGER\_POLARITY**](#NISCOPE_ATTRIBUTE_TV_TRIGGER_POLARITY)
  - [**NISCOPE\_ATTRIBUTE\_TV\_TRIGGER\_EVENT**](#NISCOPE_ATTRIBUTE_TV_TRIGGER_EVENT)
  - [**NISCOPE\_ATTRIBUTE\_ENABLE\_DC\_RESTORE**](#NISCOPE_ATTRIBUTE_ENABLE_DC_RESTORE)
  - [**NISCOPE\_ATTRIBUTE\_REF\_TRIGGER\_DETECTOR\_LOCATION**](#NISCOPE_ATTRIBUTE_REF_TRIGGER_DETECTOR_LOCATION)
  - [**NISCOPE\_ATTRIBUTE\_REF\_TRIGGER\_MINIMUM\_QUIET\_TIME**](#NISCOPE_ATTRIBUTE_REF_TRIGGER_MINIMUM_QUIET_TIME)
# **NISCOPE\_ATTRIBUTE\_TRIGGER\_TYPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the type of trigger to use.
### **Defined Values**
NISCOPE\_VAL\_DIGITAL\_TRIGGER

NISCOPE\_VAL\_EDGE\_TRIGGER

NISCOPE\_VAL\_GLITCH\_TRIGGER

NISCOPE\_VAL\_HYSTERESIS\_TRIGGER

NISCOPE\_VAL\_IMMEDIATE\_TRIGGER

NISCOPE\_VAL\_RUNT\_TRIGGER

NISCOPE\_VAL\_SOFTWARE\_TRIGGER

NISCOPE\_VAL\_TV\_TRIGGER

NISCOPE\_VAL\_WIDTH\_TRIGGER

NISCOPE\_VAL\_WINDOW\_TRIGGER
## **Related topics:**
- Trigger Types
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_SOURCE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|niScope_ConfigureTriggerDigital<br>niScope_ConfigureTriggerEdge<br>niScope_ConfigureTriggerGlitch<br>niScope_ConfigureTriggerHysteresis<br>niScope_ConfigureTriggerRunt<br>niScope_ConfigureTriggerVideo<br>niScope_ConfigureTriggerWidth<br>niScope_ConfigureTriggerWindow|
## **Description**
Specifies the source the digitizer monitors for the trigger event. Trigger sources vary for each digitizer model. 
### **Defined Values** 
"0"

"1"

"2"

"3"

"4"

"5"

"6"

"7"

NISCOPE\_VAL\_IMMEDIATE ("VAL\_IMMEDIATE")

NISCOPE\_VAL\_EXTERNAL ("VAL\_EXTERNAL")

NISCOPE\_VAL\_SW\_TRIG\_FUNC ("VAL\_SW\_TRIG\_FUNC")

NISCOPE\_VAL\_RTSI\_0 ("VAL\_RTSI\_0")

NISCOPE\_VAL\_RTSI\_1 ("VAL\_RTSI\_1")

NISCOPE\_VAL\_RTSI\_2 ("VAL\_RTSI\_2")

NISCOPE\_VAL\_RTSI\_3 ("VAL\_RTSI\_3") 

NISCOPE\_VAL\_RTSI\_4 ("VAL\_RTSI\_4")

NISCOPE\_VAL\_RTSI\_5 ("VAL\_RTSI\_5")

NISCOPE\_VAL\_RTSI\_6 ("VAL\_RTSI\_6")

NISCOPE\_VAL\_PFI\_0 ("VAL\_PFI\_0")

NISCOPE\_VAL\_PFI\_1 ("VAL\_PFI\_1")

NISCOPE\_VAL\_PFI\_2 ("VAL\_PFI\_2")

NISCOPE\_VAL\_PFI\_3 ("VAL\_PFI\_3")

NISCOPE\_VAL\_PFI\_4 ("VAL\_PFI\_4")

NISCOPE\_VAL\_PFI\_5 ("VAL\_PFI\_5")

NISCOPE\_VAL\_PFI\_6 ("VAL\_PFI\_6")

NISCOPE\_VAL\_PFI\_7 ("VAL\_PFI\_7")

NISCOPE\_VAL\_PXI\_STAR ("VAL\_PXI\_STAR")
## **Related topics:**
- Trigger Types
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_END\_OF\_RECORD\_TO\_ADVANCE\_TRIGGER\_HOLDOFF**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the adjustable period of time between records that allows for fetching data from the digitizer during a multi-record acquisition. This attribute disables sampling and triggering. 

|![](notes.png)|**Note** This attribute is only valid for the NI 5185/5186.|
| :- | :- |
## **Related topics:**
- Record Advance Holdoff
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_EXPORTED\_REF\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Data type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|None|
## **Description**
Specifies the destination export for the Reference (Stop) trigger. Refer to the device specifications document for a list of valid destinations. 
### **Defined Values**

|NISCOPE\_VAL\_RTSI\_0|("VAL\_RTSI\_0") |
| :- | :- |
|NISCOPE\_VAL\_RTSI\_1|("VAL\_RTSI\_1")|
|NISCOPE\_VAL\_RTSI\_2|("VAL\_RTSI\_2")|
|NISCOPE\_VAL\_RTSI\_3|("VAL\_RTSI\_3")|
|NISCOPE\_VAL\_RTSI\_4|("VAL\_RTSI\_4")|
|NISCOPE\_VAL\_RTSI\_5 |("VAL\_RTSI\_5")|
|NISCOPE\_VAL\_RTSI\_6|("VAL\_RTSI\_6")|
|NISCOPE\_VAL\_PFI\_0|("VAL\_PFI\_0")|
|NISCOPE\_VAL\_PFI\_1 |("VAL\_PFI\_1")|
|NISCOPE\_VAL\_PFI\_2 |("VAL\_PFI\_2")|
|NISCOPE\_VAL\_PFI\_3 |("VAL\_PFI\_3")|
|NISCOPE\_VAL\_PFI\_4 |("VAL\_PFI\_4")|
|NISCOPE\_VAL\_PFI\_5 |("VAL\_PFI\_5")|
|NISCOPE\_VAL\_PFI\_6 |("VAL\_PFI\_6")|
|NISCOPE\_VAL\_PFI\_7 |("VAL\_PFI\_7")|
|NISCOPE\_VAL\_PXI\_STAR|("VAL\_PXI\_STAR")|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_REF\_TRIGGER\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R|N/A|None|N/A|
## **Description**
Returns the fully qualified name for the Reference Trigger terminal.

You can use this terminal as the source for a trigger.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_LEVEL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|niScope_ConfigureTriggerEdge<br>niScope_ConfigureTriggerGlitch<br>niScope_ConfigureTriggerHysteresis<br>niScope_ConfigureTriggerWidth|
## **Description**
Specifies the voltage threshold for the trigger subsystem in volts. This attribute affects instrument behavior only when the NISCOPE_ATTRIBUTE_TRIGGER_TYPE is set to NISCOPE\_VAL\_EDGE, NISCOPE\_VAL\_HYSTERESIS, or NISCOPE\_VAL\_WINDOW.

Valid Values: The values of the range and offset parameters in niScope_ConfigureVertical determine the valid range for the trigger level on the channel you use as the Trigger Source. The value you pass for this parameter must meet the following conditions: 

*Trigger Level* <= (*Vertical Range*/2) + *Vertical Offset*

*Vertical Range* >= (*–Vertical Range*/2) + *Vertical Offset*
## **Related topics:**
- Edge Triggers
- Window Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_MODIFIER**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Configures whether the device automatically completes an acquisition if a trigger is not received after a period of time.

|![](notes.png)|**Note**  When NISCOPE\_VAL\_AUTO is selected, you may need to modify the timeout on calls to fetch data to ensure that the acquisition does not time out before the auto trigger time elapses.|
| :- | :- |
### **Defined Values**
NISCOPE\_VAL\_NO\_TRIGGER\_MOD (1)

NISCOPE\_VAL\_AUTO (2)
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_AUTO\_TRIGGERED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|RO|N/A|None|None|
## **Description**
Specifies whether the acquisition was triggered automatically. Auto triggering occurs if the Trigger Modifier property is set to Auto Trigger and no trigger has been received for a certain amount of time.
### **Defined Values**
TRUE

FALSE
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_HYSTERESIS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies, in volts, the size of the hysteresis window on either side of the trigger level. The digitizer triggers when the trigger signal passes through the threshold you specify with the **level** control, has the slope you specify with the **slope** control, and passes through the hysteresis window that you specify with this attribute.

Valid Values

|Positive trigger slope|0 ≤ *Hysteresis* ≤ *Trigger Level* + (*Vertical Range* / 2) - *Vertical Offset*|
| :- | :- |
|Negative trigger slope|0 ≤ *Hysteresis* ≤ (*Vertical Range* / 2) + *Vertical Offset* - *Trigger Level*|
## **Related topics:**
- Hysteresis Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_DELAY\_TIME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|niScope_ConfigureTriggerDigital<br>niScope_ConfigureTriggerEdge<br>niScope_ConfigureTriggerGlitch<br>niScope_ConfigureTriggerHysteresis<br>niScope_ConfigureTriggerRunt<br>ConfigureTriggerSoftware<br>ConfigureTriggerVideo<br>ConfigureTriggerWidth<br>ConfigureTriggerWindow|
## **Description**
Specifies the trigger delay time in seconds. The trigger delay time is the length of time the digitizer waits after receiving the trigger. The event that occurs when the trigger delay elapses is the Reference Event.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_HOLDOFF**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|niScope_ConfigureTriggerDigital<br>niScope_ConfigureTriggerEdge<br>niScope_ConfigureTriggerGlitch<br>niScope_ConfigureTriggerHysteresis<br>niScope_ConfigureTriggerRunt<br>ConfigureTriggerSoftware<br>ConfigureTriggerVideo<br>ConfigureTriggerWidth<br>ConfigureTriggerWindow|
## **Description**
Specifies the length of time (in seconds) the digitizer waits after detecting a trigger before enabling the trigger subsystem to detect another trigger. This attribute affects instrument operation only when the digitizer requires multiple acquisitions to build a complete waveform. The digitizer requires multiple waveform acquisitions when it uses equivalent-time sampling or when the digitizer is configured for a multirecord acquisition through a call to niScope_ConfigureHorizontalTiming.

Valid Values: 0.0 – 171.8
## **Related topics:**
- Trigger Holdoff
- Trigger Parameters
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_SLOPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|niScope_ConfigureTriggerDigital<br>niScope_ConfigureTriggerEdge<br>niScope_ConfigureTriggerHysteresis|
## **Description**
Specifies whether rising or a falling edge triggers the digitizer. This attribute affects instrument operation only when NISCOPE_ATTRIBUTE_TRIGGER_TYPE is set to NISCOPE\_VAL\_EDGE\_TRIGGER, NISCOPE\_VAL\_HYSTERESIS\_TRIGGER, or NISCOPE\_VAL\_DIGITAL\_TRIGGER.
### **Defined Values**
NISCOPE\_VAL\_POSITIVE

NISCOPE\_VAL\_NEGATIVE 
## **Related topics:**
- Edge Triggers
- Window Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_COUPLING**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies how the digitizer couples the trigger source. This attribute affects instrument operation only when NISCOPE_ATTRIBUTE_TRIGGER_TYPE is set to NISCOPE\_VAL\_EDGE, NISCOPE\_VAL\_HYSTERESIS, or NISCOPE\_VAL\_WINDOW.
### **Defined Values**
NISCOPE\_VAL\_AC (0) 

NISCOPE\_VAL\_DC (1) 

NISCOPE\_VAL\_HF\_REJECT (2) 

NISCOPE\_VAL\_LF\_REJECT (3) 

NISCOPE\_VAL\_AC\_PLUS\_HF\_REJECT (1001) 
## **Related topics:**
- Input Coupling
- Trigger Coupling
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_IMPEDANCE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the input impedance for the external analog trigger channel in Ohms.
### **Defined Values**
NISCOPE\_VAL\_50\_OHMS (50)

NISCOPE\_VAL\_1\_MEG\_OHM (1000000)
### **Supported Devices**
- PXIe5160
- PXIe5162
## **Related topics:**
- Impedance and Impedance Matching
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_START\_TO\_REF\_TRIGGER\_HOLDOFF**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|None|
## **Description**
The length of time you want the digitizer to wait after it starts acquiring data until the digitizer enables the trigger system to detect a reference (stop) trigger.

Units: Seconds

Valid Values: 0.0 – 171.8
## **Related topics:**
- SMC-Based Digitizers Acquisition Engine State Diagram
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_GLITCH\_CONDITION**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|niScope_ConfigureTriggerGlitch|
## **Description**
Specifies whether the oscilloscope triggers on pulses of duration less than or greater than the value specified by the NISCOPE_ATTRIBUTE_GLITCH_WIDTH attribute.

Default Value: NISCOPE\_VAL\_GLITCH\_GREATER\_THAN
### **Defined Values**

|NISCOPE\_VAL\_GLITCH\_GREATER\_THAN|(1)|The oscilloscope triggers on pulses with a duration longer than the specified glitch width.|
| :- | :- | :- |
|NISCOPE\_VAL\_GLITCH\_LESS\_THAN|(2)|The oscilloscope triggers on pulses with a duration shorter than the specified glitch width.|
## **Related topics:**
- Glitch Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_GLITCH\_POLARITY**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|niScope_ConfigureTriggerGlitch|
## **Description**
Specifies the polarity of pulses that trigger the oscilloscope for glitch triggering.

Default Value: NISCOPE\_VAL\_GLITCH\_POSITIVE
### **Defined Values**

|NISCOPE\_VAL\_GLITCH\_POSITIVE|(1)|The oscilloscope triggers on pulses of positive polarity relative to the trigger threshold.|
| :- | :- | :- |
|NISCOPE\_VAL\_GLITCH\_NEGATIVE|(2)|The oscilloscope triggers on pulses of negative polarity relative to the trigger threshold.|
|NISCOPE\_VAL\_GLITCH\_EITHER|(3)|The oscilloscope triggers on pulses of either positive or negative polarity.|
## **Related topics:**
- Glitch Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_GLITCH\_WIDTH**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|niScope_ConfigureTriggerGlitch|
## **Description**
Specifies the glitch duration, in seconds.

The oscilloscope triggers when it detects a pulse of duration either less than or greater than this value depending on the value of the NISCOPE_ATTRIBUTE_GLITCH_CONDITION attribute.

Default Value: 0.0
## **Related topics:**
- Glitch Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_RUNT\_HIGH\_THRESHOLD**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|niScope_ConfigureTriggerRunt|
## **Description**
Specifies the higher of two thresholds, in volts, that bound the vertical range to examine for runt pulses.

The runt threshold that causes the oscilloscope to trigger depends on the runt polarity you select. Refer to the NISCOPE_ATTRIBUTE_RUNT_POLARITY attribute for more information.

Default Value: 0.0
## **Related topics:**
- Runt Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_RUNT\_LOW\_THRESHOLD**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|niScope_ConfigureTriggerRunt|
## **Description**
Specifies the lower of two thresholds, in volts, that bound the vertical range to examine for runt pulses.

The runt threshold that causes the oscilloscope to trigger depends on the runt polarity you select. Refer to the NISCOPE_ATTRIBUTE_RUNT_POLARITY attribute for more information.

Default Value: 0.0
## **Related topics:**
- Runt Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_RUNT\_POLARITY**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|niScope_ConfigureTriggerRunt|
## **Description**
Specifies the polarity of pulses that trigger the oscilloscope for runt triggering.

This attribute determines how the oscilloscope triggers relative to the runt thresholds you set.

When set to NISCOPE\_VAL\_RUNT\_POSITIVE, the oscilloscope triggers when the following conditions are met:

- The leading edge of a pulse crosses the NISCOPE_ATTRIBUTE_RUNT_LOW_THRESHOLD in a positive direction;
- The trailing edge of the pulse crosses the NISCOPE_ATTRIBUTE_RUNT_LOW_THRESHOLD in a negative direction; and
- No portion of the pulse crosses the NISCOPE_ATTRIBUTE_RUNT_HIGH_THRESHOLD.

When set to NISCOPE\_VAL\_RUNT\_NEGATIVE, the oscilloscope triggers when the following conditions are met:

- The leading edge of a pulse crosses the NISCOPE_ATTRIBUTE_RUNT_HIGH_THRESHOLD in a negative direction;
- The trailing edge of the pulse crosses the NISCOPE_ATTRIBUTE_RUNT_HIGH_THRESHOLD in a positive direction; and
- No portion of the pulse crosses the NISCOPE_ATTRIBUTE_RUNT_LOW_THRESHOLD.

When set to NISCOPE\_VAL\_RUNT\_EITHER, the oscilloscope triggers in either case.

Default Value: NISCOPE\_VAL\_RUNT\_POSITIVE
### **Defined Values**

|NISCOPE\_VAL\_RUNT\_POSITIVE|(1)|The oscilloscope triggers on pulses of positive polarity relative to NISCOPE_ATTRIBUTE_RUNT_LOW_THRESHOLD that do not cross NISCOPE_ATTRIBUTE_RUNT_HIGH_THRESHOLD.|
| :- | :- | :- |
|NISCOPE\_VAL\_RUNT\_NEGATIVE|(2)|The oscilloscope triggers on pulses of negative polarity relative to NISCOPE_ATTRIBUTE_RUNT_HIGH_THRESHOLD that do not cross NISCOPE_ATTRIBUTE_RUNT_LOW_THRESHOLD.|
|NISCOPE\_VAL\_RUNT\_EITHER|(3)|The oscilloscope triggers on pulses of either positive or negative polarity.|
## **Related topics:**
- Runt Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_RUNT\_TIME\_CONDITION**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies whether runt triggers are time qualified, and if so, how the oscilloscope triggers in relation to the duration range bounded by the NISCOPE_ATTRIBUTE_RUNT_TIME_LOW_LIMIT and NISCOPE_ATTRIBUTE_RUNT_TIME_HIGH_LIMIT attributes.

Default Value: NISCOPE\_VAL\_RUNT\_TIME\_CONDITION\_NONE
### **Defined Values**

|NISCOPE\_VAL\_RUNT\_TIME\_CONDITION\_NONE|(0)|Time qualification is disabled. The oscilloscope triggers on runt pulses based solely on the voltage level of the pulses.|
| :- | :- | :- |
|NISCOPE\_VAL\_RUNT\_TIME\_CONDITION\_WITHIN|(1)|The oscilloscope triggers on pulses that, in addition to meeting runt voltage criteria, have a duration within the range bounded by NISCOPE_ATTRIBUTE_RUNT_TIME_LOW_LIMIT and NISCOPE_ATTRIBUTE_RUNT_TIME_HIGH_LIMIT.|
|NISCOPE\_VAL\_RUNT\_TIME\_CONDITION\_OUTSIDE|(2)|The oscilloscope triggers on pulses that, in addition to meeting runt voltage criteria, have a duration not within the range bounded by NISCOPE_ATTRIBUTE_RUNT_TIME_LOW_LIMIT and NISCOPE_ATTRIBUTE_RUNT_TIME_HIGH_LIMIT.|
## **Related topics:**
- Runt Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_RUNT\_TIME\_HIGH\_LIMIT**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies, in seconds, the high runt threshold time.

This attribute sets the upper bound on the duration of runt pulses that may trigger the oscilloscope. The NISCOPE_ATTRIBUTE_RUNT_TIME_CONDITION attribute determines how the oscilloscope triggers in relation to the runt time limits.

Default Value: 0.0
## **Related topics:**
- Runt Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_RUNT\_TIME\_LOW\_LIMIT**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies, in seconds, the low runt threshold time.

This attribute sets the lower bound on the duration of runt pulses that may trigger the oscilloscope. The NISCOPE_ATTRIBUTE_RUNT_TIME_CONDITION attribute determines how the oscilloscope triggers in relation to the runt time limits.

Default Value: 0.0
## **Related topics:**
- Runt Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_WIDTH\_CONDITION**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|niScope_ConfigureTriggerWidth|
## **Description**
Specifies whether the oscilloscope triggers on pulses within or outside the duration range bounded by the NISCOPE_ATTRIBUTE_WIDTH_LOW_THRESHOLD and NISCOPE_ATTRIBUTE_WIDTH_HIGH_THRESHOLD attributes.

Default Value: NISCOPE\_VAL\_WIDTH\_WITHIN
### **Defined Values**

|NISCOPE\_VAL\_WIDTH\_WITHIN|(1)|The oscilloscope triggers on pulses with a duration within the range bounded by NISCOPE_ATTRIBUTE_WIDTH_LOW_THRESHOLD and NISCOPE_ATTRIBUTE_WIDTH_HIGH_THRESHOLD.|
| :- | :- | :- |
|NISCOPE\_VAL\_WIDTH\_OUTSIDE|(2)|The oscilloscope triggers on pulses with a duration not within the range bounded by NISCOPE_ATTRIBUTE_WIDTH_LOW_THRESHOLD and NISCOPE_ATTRIBUTE_WIDTH_HIGH_THRESHOLD.|
## **Related topics:**
- Width Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_WIDTH\_HIGH\_THRESHOLD**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|niScope_ConfigureTriggerWidth|
## **Description**
Specifies the high width threshold, in seconds.

This attribute sets the upper bound on the duration range that triggers the oscilloscope. The NISCOPE_ATTRIBUTE_WIDTH_CONDITION attribute determines how the oscilloscope triggers in relation to the width thresholds.

Default Value: 0.0
## **Related topics:**
- Width Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_WIDTH\_LOW\_THRESHOLD**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|niScope_ConfigureTriggerWidth|
## **Description**
Specifies the low width threshold, in seconds.

This attribute sets the lower bound on the duration range that triggers the oscilloscope. The NISCOPE_ATTRIBUTE_WIDTH_CONDITION attribute determines how the oscilloscope triggers in relation to the width thresholds.

Default Value: 0.0
## **Related topics:**
- Width Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_WIDTH\_POLARITY**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|niScope_ConfigureTriggerWidth|
## **Description**
Specifies the polarity of pulses that trigger the oscilloscope for width triggering.

Default Value: NISCOPE\_VAL\_POSITIVE
### **Defined Values**

|NISCOPE\_VAL\_WIDTH\_POSITIVE|(1)|The oscilloscope triggers on pulses of positive polarity relative to the trigger threshold.|
| :- | :- | :- |
|NISCOPE\_VAL\_WIDTH\_NEGATIVE|(2)|The oscilloscope triggers on pulses of negative polarity relative to the trigger threshold.|
|NISCOPE\_VAL\_WIDTH\_EITHER|(3)|The oscilloscope triggers on pulses of either positive or negative polarity.|
## **Related topics:**
- Width Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_WINDOW\_MODE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|niScope_ConfigureTriggerWindow|
## **Description**
Specifies whether you want a trigger to occur when the signal enters or leaves the window specified by NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_LOW_LEVEL, or NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_HIGH_LEVEL.
### **Defined Values**
NISCOPE\_VAL\_ENTERING\_WINDOW (0)

NISCOPE\_VAL\_LEAVING\_WINDOW (1)
## **Related topics:**
- Window Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_WINDOW\_LOW\_LEVEL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|niScope_ConfigureTriggerWindow|
## **Description**
The lower voltage threshold you want the digitizer to use for window triggering.

The digitizer triggers when the trigger signal enters or leaves the window you specify with this attribute and NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_HIGH_LEVEL.

Valid Values: The value you pass for this attribute must meet the following conditions:

*Low Trigger Level* <= *Vertical Range*/2 + *Vertical Offset*

*Low Trigger Level* >= (*–Vertical Range*/2) + *Vertical Offset*

*Low Trigger Level* < *High Trigger Level*
## **Related topics:**
- Window Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TRIGGER\_WINDOW\_HIGH\_LEVEL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|niScope_ConfigureTriggerWindow|
## **Description**
The upper voltage threshold you want the digitizer to use for window triggering.

The digitizer triggers when the trigger signal enters or leaves the window you specify with NISCOPE_ATTRIBUTE_TRIGGER_WINDOW_LOW_LEVEL and this attribute.

Valid Values: The value you pass for this parameter must meet the following conditions:

*High Trigger Level* <= *Vertical Range*/2 + *Vertical Offset*

*High Trigger Level* >= (*–Vertical Range*/2) + *Vertical Offset*

*High Trigger Level* > *Low Trigger Level*
## **Related topics:**
- Window Triggers
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TV\_TRIGGER\_SIGNAL\_FORMAT**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|niScope_ConfigureTriggerVideo|
## **Description**
Specifies the type of video signal.
### **Defined Values**
**SDTV**

NISCOPE\_VAL\_NTSC (1)

NISCOPE\_VAL\_PAL (2)

NISCOPE\_VAL\_SECAM (3) 

NISCOPE\_VAL\_M\_PAL (1001)

**EDTV**

NISCOPE\_VAL\_480I\_59\_94\_FIELDS\_PER\_SECOND (1010)

NISCOPE\_VAL\_480I\_60\_FIELDS\_PER\_SECOND (1011)

NISCOPE\_VAL\_480P\_59\_94\_FRAMES\_PER\_SECOND (1015)

NISCOPE\_VAL\_480P\_60\_FRAMES\_PER\_SECOND (1016)

NISCOPE\_VAL\_576I\_50\_FIELDS\_PER\_SECOND (1020)

NISCOPE\_VAL\_576P\_50\_FRAMES\_PER\_SECOND (1025)

**HDTV**

NISCOPE\_VAL\_720P\_50\_FRAMES\_PER\_SECOND (1031)

NISCOPE\_VAL\_720P\_59\_94\_FRAMES\_PER\_SECOND (1032)

NISCOPE\_VAL\_720P\_60\_FRAMES\_PER\_SECOND (1033)

NISCOPE\_VAL\_1080I\_50\_FIELDS\_PER\_SECOND (1040)

NISCOPE\_VAL\_1080I\_59\_94\_FIELDS\_PER\_SECOND (1041)

NISCOPE\_VAL\_1080I\_60\_FIELDS\_PER\_SECOND (1042)

NISCOPE\_VAL\_1080P\_24\_FRAMES\_PER\_SECOND (1045)
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TV\_TRIGGER\_LINE\_NUMBER**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|niScope_ConfigureTriggerVideo|
## **Description**
Specifies the line on which to trigger, if NISCOPE_ATTRIBUTE_TV_TRIGGER_EVENT is set to NISCOPE\_VAL\_TV\_EVENT\_LINE\_NUMBER. The valid range of the attribute depends on the signal format selected.

|**Signal Format**|**Line Numbers**|
| :-: | :-: |
|M-NTSC, 480i, 480p|1 to 525|
|BG/PAL, SECAM, 576i, 576p |1 to 625|
|720p|1 to 750|
|1080i,1080p |1 to 1,125|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TV\_TRIGGER\_POLARITY**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|niScope_ConfigureTriggerVideo|
## **Description**
Specifies whether the video signal sync is positive or negative.
### **Defined Values**
NISCOPE\_VAL\_TV\_POSITIVE (1)

NISCOPE\_VAL\_TV\_NEGATIVE (2)
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_TV\_TRIGGER\_EVENT**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|niScope_ConfigureTriggerVideo|
## **Description**
Specifies the condition in the video signal that causes the digitizer to trigger.
### **Defined Values**
NISCOPE\_VAL\_TV\_EVENT\_FIELD1 (1)

NISCOPE\_VAL\_TV\_EVENT\_FIELD2 (2)

NISCOPE\_VAL\_TV\_EVENT\_ANY\_FIELD (3)

NISCOPE\_VAL\_TV\_EVENT\_ANY\_LINE (4)

NISCOPE\_VAL\_TV\_EVENT\_LINE\_NUMBER (5)
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_ENABLE\_DC\_RESTORE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|N/A|None|niScope_ConfigureTriggerVideo|
## **Description**
Restores the video-triggered data retrieved by the digitizer to the video signal's zero reference point.
### **Defined Values**
VI\_TRUE—Enable DC restore.

VI\_FALSE—Disable DC restore.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_REF\_TRIGGER\_DETECTOR\_LOCATION**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Indicates which reference trigger detection circuitry to use on the device. 

|![](notes.png)|**Note**  This attribute can be used only with high-speed digitizers that support onboard signal processing (OSP). NI-SCOPE returns an error if you use this attribute with a device that does not support OSP. |
| :- | :- |
Default Value: NISCOPE\_VAL\_ANALOG\_DETECTION\_CIRCUIT
### **Valid Values**
NISCOPE\_VAL\_DDC\_OUTPUT—Use the onboard signal processing logic to implement the reference trigger. This option detects trigger conditions by analyzing the processed digital signal. 

NISCOPE\_VAL\_ANALOG\_DETECTION\_CIRCUIT—Use the hardware analog circuitry to implement the reference trigger. This option detects trigger conditions by analyzing the unprocessed analog signal. 
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_REF\_TRIGGER\_MINIMUM\_QUIET\_TIME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the amount of time (in seconds) the trigger circuit must not detect a signal above the trigger level (or below the trigger level if the trigger slope is negative) before the trigger is armed. This attribute is useful for triggering at the beginning of signal bursts instead of in the middle of signal bursts. 

|![](notes.png)|**Note**  This attribute can be used only with high-speed digitizers that support onboard signal processing (OSP). NI-SCOPE returns an error if you use this attribute with a device that does not support OSP. |
| :- | :- |
Default value: 0
### **Valid Values**
Any value greater than or equal to 0.
### **Related Topics**
Burst Triggers
<br/>
<br/>

