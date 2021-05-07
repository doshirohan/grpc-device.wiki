# Multi Point Acquisition Attributes
  - [**NIDMM\_ATTRIBUTE\_BUFFER\_SIZE**](#NIDMM_ATTRIBUTE_BUFFER_SIZE)
  - [**NIDMM\_ATTRIBUTE\_LATENCY**](#NIDMM_ATTRIBUTE_LATENCY)
  - [**NIDMM\_ATTRIBUTE\_SAMPLE\_COUNT**](#NIDMM_ATTRIBUTE_SAMPLE_COUNT)
  - [**NIDMM\_ATTRIBUTE\_SAMPLE\_DELAY\_MODE**](#NIDMM_ATTRIBUTE_SAMPLE_DELAY_MODE)
  - [**NIDMM\_ATTRIBUTE\_SAMPLE\_INTERVAL**](#NIDMM_ATTRIBUTE_SAMPLE_INTERVAL)
  - [**NIDMM\_ATTRIBUTE\_SAMPLE\_TRIGGER\_SLOPE**](#NIDMM_ATTRIBUTE_SAMPLE_TRIGGER_SLOPE)
  - [**NIDMM\_ATTRIBUTE\_SAMPLE\_TRIGGER**](#NIDMM_ATTRIBUTE_SAMPLE_TRIGGER)
  - [**NIDMM\_ATTRIBUTE\_TRIGGER\_COUNT**](#NIDMM_ATTRIBUTE_TRIGGER_COUNT)
  - [**NIDMM\_ATTRIBUTE\_MEAS\_COMPLETE\_DEST**](#NIDMM_ATTRIBUTE_MEAS_COMPLETE_DEST)
  - [**NIDMM\_ATTRIBUTE\_MEAS\_DEST\_SLOPE**](#NIDMM_ATTRIBUTE_MEAS_DEST_SLOPE)
  - [**NIDMM\_ATTRIBUTE\_TRIGGER\_DELAY**](#NIDMM_ATTRIBUTE_TRIGGER_DELAY)
  - [**NIDMM\_ATTRIBUTE\_TRIGGER\_SLOPE**](#NIDMM_ATTRIBUTE_TRIGGER_SLOPE)
  - [**NIDMM\_ATTRIBUTE\_TRIGGER\_SOURCE**](#NIDMM_ATTRIBUTE_TRIGGER_SOURCE)
  - [**NIDMM\_ATTRIBUTE\_WAVEFORM\_COUPLING**](#NIDMM_ATTRIBUTE_WAVEFORM_COUPLING)
  - [**NIDMM\_ATTRIBUTE\_WAVEFORM\_POINTS**](#NIDMM_ATTRIBUTE_WAVEFORM_POINTS)
  - [**NIDMM\_ATTRIBUTE\_WAVEFORM\_RATE**](#NIDMM_ATTRIBUTE_WAVEFORM_RATE)
# **NIDMM\_ATTRIBUTE\_BUFFER\_SIZE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|None|
### **Description**
Size in samples of the internal data buffer. Maximum is 134,217,727 (0X7FFFFFF) samples. When set to NIDMM\_VAL\_BUFFER\_SIZE\_AUTO(–1), NI-DMM chooses the buffer size.
# **NIDMM\_ATTRIBUTE\_LATENCY**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|None|
### **Description**
Specifies the number of measurements transferred at a time from the instrument to an internal buffer. When set to NIDMM\_VAL\_LATENCY\_AUTO (-1), NI-DMM chooses the transfer size.
# **NIDMM\_ATTRIBUTE\_SAMPLE\_COUNT**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|[niDMM_ConfigureMultiPoint](#chmtopic7)|
### **Description**
Specifies the number of measurements the DMM takes each time it receives a trigger in a [multiple point acquisition](dmm.chm::/multi_point.html).
# **NIDMM\_ATTRIBUTE\_SAMPLE\_DELAY\_MODE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|None|
### **Description**
For the NI 4060 only, specifies a delay interval after an external sample trigger.
### **Defined Values**

|0 (default)|IVI compliant|[NIDMM_ATTRIBUTE_SAMPLE_INTERVAL](#chmtopic179) is only used when the Sample Trigger is set to INTERVAL.|
| :- | :- | :- |
|1|Not IVI compliant|[NIDMM_ATTRIBUTE_SAMPLE_INTERVAL](#chmtopic179) is used as a delay after *any* type of Sample Trigger.|

# **NIDMM\_ATTRIBUTE\_SAMPLE\_INTERVAL**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViReal64|R/W|None|[niDMM_ConfigureMultiPoint](#chmtopic7)|
### **Description**
Specifies the amount of time in seconds the DMM waits between measurement cycles. This attribute only applies when the [NIDMM_ATTRIBUTE_SAMPLE_TRIGGER](#chmtopic181) attribute is set to INTERVAL. The default value (–1) ensures that the DMM settles for a recommended time, which is the same as using an immediate trigger.

The NI 4065, NI 4070/4071/4072, and the NI 4080/4081/4082 use the value specified in this attribute as additional delay. On these devices, the onboard timing resolution is 34.72 ns and the valid range is 0–149 s.

On the NI 4060, the value for this attribute is used as the settling time. When this attribute is set to 0, the NI 4060 does not settle between measurement cycles. The onboard timing resolution is 1 µs on the NI 4060.

Only positive values are valid when setting the sample interval.

**Note**  The NI 4050 is not supported.

# **NIDMM\_ATTRIBUTE\_SAMPLE\_TRIGGER\_SLOPE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|None|
### **Description**
Specifies the edge of the signal from the specified sample trigger source on which the DMM is triggered.
### **Defined Values**

|Rising Edge|0|NIDMM\_VAL\_POSITIVE|The driver triggers on the rising edge of the trigger signal.|
| :- | :- | :- | :- |
|Falling Edge (default)|1|NIDMM\_VAL\_NEGATIVE|The driver triggers on the falling edge of the trigger signal.|

# **NIDMM\_ATTRIBUTE\_SAMPLE\_TRIGGER**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|[niDMM_ConfigureMultiPoint](#chmtopic7)|
### **Description**
Specifies the sample trigger source.

**Note**  To determine which values are supported by each device, refer to the [LabWindows/CVI Trigger Routing](dmm.chm::/CVItrigger_routing.html) section.

# **NIDMM\_ATTRIBUTE\_TRIGGER\_COUNT**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|[niDMM_ConfigureMultiPoint](#chmtopic7)|
### **Description**
Specifies the number of triggers the DMM receives before returning to the Idle state. This attribute can be set to any positive ViInt32 value for the NI 4065, NI 4070/4071/4072 and NI 4080/4081/4082. 

The NI 4050 and NI 4060 only support this attribute being set to 1. 

Refer to the [Multiple Point Acquisitions](dmm.chm::/multi_point.html) section for more information.
# **NIDMM\_ATTRIBUTE\_MEAS\_COMPLETE\_DEST**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|[niDMM_ConfigureMeasCompleteDest](#chmtopic31)|
### **Description**
Specifies the destination of the measurement complete signal.

**Notes**  The NI 4050 is not supported.<br><br>To determine which values are supported by each device, refer to the [LabWindows/CVI Trigger Routing](dmm.chm::/CVItrigger_routing.html) section.

# **NIDMM\_ATTRIBUTE\_MEAS\_DEST\_SLOPE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|None|
### **Description**
Specifies the polarity of the generated measurement complete signal.
### **Defined Values**

|Rising Edge|0|NIDMM\_VAL\_POSITIVE|The driver triggers on the rising edge of the trigger signal.|
| :- | :- | :- | :- |
|Falling Edge (default)|1|NIDMM\_VAL\_NEGATIVE|The driver triggers on the falling edge of the trigger signal.|

# **NIDMM\_ATTRIBUTE\_TRIGGER\_DELAY**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViReal64|R/W|None|None|
### **Description**
Specifies the time (in seconds) that the DMM waits after it has received a trigger before taking a measurement. The default value is AUTO DELAY (-1), which means that the DMM waits an appropriate settling time before taking the measurement. (–1) signifies that AUTO DELAY is on, and (–2) signifies that AUTO DELAY is off.

The NI 4080/4081/4082 uses the value specified in this attribute as additional settling time. The valid range for Trigger Delay is 0.0 - 10.0 seconds, and the onboard timing resolution is 10.0 ns.

The NI 4065, NI 4070/4071/4072, and NI 4080/4081/4082 use the value specified in this attribute as additional settling time. For the The valid range for Trigger Delay is AUTO DELAY (-1) or 0.0-149.0 seconds and the onboard timing resolution is 34.72 ns.

On the NI 4060, if this attribute is set to 0, the DMM does not settle before taking the measurement. On the NI 4060, the valid range for AUTO DELAY (-1) is 0.0-12.0 seconds and the onboard timing resolution is 100 ms.

When using the NI 4050, this attribute must be set to AUTO DELAY (-1).

Use positive values to set the trigger delay in seconds.
# **NIDMM\_ATTRIBUTE\_TRIGGER\_SLOPE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|[niDMM_ConfigureTriggerSlope](#chmtopic32)<br>[niDMM_ConfigureSampleTriggerSlope](#chmtopic33)|
### **Description**
Specifies the edge of the signal from the specified trigger source on which the DMM is triggered.
### **Defined Values**

|NIDMM\_VAL\_POSITIVE|0|POSITIVE|The driver triggers on the rising edge of the trigger signal.|
| :- | :- | :- | :- |
|NIDMM\_VAL\_NEGATIVE (default)|1|NEGATIVE|The driver triggers on the falling edge of the trigger signal.|

# **NIDMM\_ATTRIBUTE\_TRIGGER\_SOURCE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|[niDMM_ConfigureTrigger](#chmtopic29)|
### **Description**
Specifies the trigger source. When [niDMM_Initiate](#chmtopic62) is called, the DMM waits for the trigger specified with this attribute. After it receives the trigger, the DMM waits the length of time specified with the [NIDMM_ATTRIBUTE_TRIGGER_DELAY](#chmtopic185) attribute. The DMM then takes a measurement.

**Note**  To determine which values are supported by each device, refer to the [LabWindows/CVI Trigger Routing](dmm.chm::/CVItrigger_routing.html) section.

# **NIDMM\_ATTRIBUTE\_WAVEFORM\_COUPLING**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|[niDMM_ConfigureWaveformCoupling](#chmtopic28)|
### **Description**
For the NI 4080/4081/4082 and NI 4070/4071/4072, specifies the coupling during a waveform acquisition.
### **Defined Values**

|NIDMM\_VAL\_WAVEFORM\_COUPLING\_AC|0|AC coupling|
| :- | :- | :- |
|NIDMM\_VAL\_WAVEFORM\_COUPLING\_DC (default)|1|DC coupling|

# **NIDMM\_ATTRIBUTE\_WAVEFORM\_POINTS**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|R/W|None|[niDMM_ConfigureWaveformAcquisition](#chmtopic8)|
### **Description**
For the NI 4080/4081/4082 and NI 4070/4071/4072 only, specifies the number of points to acquire in a waveform acquisition.
# **NIDMM\_ATTRIBUTE\_WAVEFORM\_RATE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViReal64|R/W|Yes|[niDMM_ConfigureWaveformAcquisition](#chmtopic8)|
### **Description**
For the NI 4080/4081/4082 and NI 4070/4071/4072 only, specifies the rate of the waveform acquisition in Samples per second (S/s). The valid range is 10.0–1,800,000 S/s. Values are coerced to the closest integer divisor of 1,800,000. The default value is 1,800,000.
