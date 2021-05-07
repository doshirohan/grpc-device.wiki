# Horizontal Attributes
  - [**NISCOPE\_ATTRIBUTE\_MIN\_SAMPLE\_RATE**](#NISCOPE_ATTRIBUTE_MIN_SAMPLE_RATE)
  - [**NISCOPE\_ATTRIBUTE\_HORZ\_MIN\_NUM\_PTS**](#NISCOPE_ATTRIBUTE_HORZ_MIN_NUM_PTS)
  - [**NISCOPE\_ATTRIBUTE\_HORZ\_NUM\_RECORDS**](#NISCOPE_ATTRIBUTE_HORZ_NUM_RECORDS)
  - [**NISCOPE\_ATTRIBUTE\_HORZ\_RECORD\_REF\_POSITION**](#NISCOPE_ATTRIBUTE_HORZ_RECORD_REF_POSITION)
  - [**NISCOPE\_ATTRIBUTE\_HORZ\_SAMPLE\_RATE**](#NISCOPE_ATTRIBUTE_HORZ_SAMPLE_RATE)
  - [**NISCOPE\_ATTRIBUTE\_HORZ\_RECORD\_LENGTH**](#NISCOPE_ATTRIBUTE_HORZ_RECORD_LENGTH)
  - [**NISCOPE\_ATTRIBUTE\_ENABLE\_TIME\_INTERLEAVED\_SAMPLING**](#NISCOPE_ATTRIBUTE_ENABLE_TIME_INTERLEAVED_SAMPLING)
  - [**NISCOPE\_ATTRIBUTE\_HORZ\_ENFORCE\_REALTIME**](#NISCOPE_ATTRIBUTE_HORZ_ENFORCE_REALTIME)
  - [**NISCOPE\_ATTRIBUTE\_ALLOW\_MORE\_RECORDS\_THAN\_MEMORY**](#NISCOPE_ATTRIBUTE_ALLOW_MORE_RECORDS_THAN_MEMORY)
  - [**NISCOPE\_ATTRIBUTE\_RIS\_NUM\_AVERAGES**](#NISCOPE_ATTRIBUTE_RIS_NUM_AVERAGES)
  - [**NISCOPE\_ATTRIBUTE\_RIS\_METHOD**](#NISCOPE_ATTRIBUTE_RIS_METHOD)
  - [**NISCOPE\_ATTRIBUTE\_POLL\_INTERVAL**](#NISCOPE_ATTRIBUTE_POLL_INTERVAL)
  - [**NISCOPE\_ATTRIBUTE\_REF\_TRIG\_TDC\_ENABLE**](#NISCOPE_ATTRIBUTE_REF_TRIG_TDC_ENABLE)
  - [**NISCOPE\_ATTRIBUTE\_HORZ\_TIME\_PER\_RECORD**](#NISCOPE_ATTRIBUTE_HORZ_TIME_PER_RECORD)
  - [**NISCOPE\_ATTRIBUTE\_ACQUISITION\_START\_TIME**](#NISCOPE_ATTRIBUTE_ACQUISITION_START_TIME)
# **NISCOPE\_ATTRIBUTE\_MIN\_SAMPLE\_RATE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|niScope_ConfigureHorizontalTiming|
## **Description**
Specifies the sampling rate (in Samples/second) for the acquisition. This attribute is invalid when the device is configured to use an external sample clock timebase. When a DDC is enabled, this attribute specifices the IQ rate. When both the NISCOPE\_ATTRIBUTE\_HORZ\_TIME\_PER\_RECORD and NISCOPE\_ATTRIBUTE\_MIN\_SAMPLE\_RATE are set, the attribute that was set first is ignored.

Valid Values: The combination of sampling rate and minimum record length must allow the digitizer to sample at a valid sampling rate for the acquisition type specified in niScope_ConfigureAcquisition and not require more memory than the onboard memory module allows.
## **Related topics:**
- Sample Rate
- Coercions of Horizontal Parameters
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_HORZ\_MIN\_NUM\_PTS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the minimum number of points you require in the waveform record for each channel. NI-SCOPE uses the value you specify to configure the record length that the digitizer uses for waveform acquisition. NISCOPE_ATTRIBUTE_HORZ_RECORD_LENGTH returns the actual record length.

Valid Values: 1 – available onboard memory
## **Related topics:**
- Coercions of Horizontal Parameters
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_HORZ\_NUM\_RECORDS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the number of records to acquire. Can be used for multirecord acquisitions and single record acquisitions. Setting this attribute to 1 indicates a single record acquisition.
## **Related topics:**
- Making Multiple-Record Acquisitions
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_HORZ\_RECORD\_REF\_POSITION**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the position of the Reference Event in the waveform record. When the digitizer detects a trigger, it waits the length of time the NISCOPE_ATTRIBUTE_TRIGGER_DELAY_TIME attribute specifies. The event that occurs when the delay time elapses is the Reference Event. The Reference Event is relative to the start of the record and is a percentage of the record length. For example, the value 50.0 corresponds to the center of the waveform record and 0.0 corresponds to the first element in the waveform record.

Valid Values: 0.0 – 100.0
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_HORZ\_SAMPLE\_RATE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|RO|N/A|None|niScope_SampleRate|
## **Description**
Returns the effective sample rate using the current configuration. This attribute is only valid after a call to the one of the Configure Horizontal functions.

Units: hertz (Samples / Second)
## **Related topics:**
- Sample Clock
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_HORZ\_RECORD\_LENGTH**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|RO|N/A|None|niScope_ActualRecordLength|
## **Description**
Returns the actual number of points the digitizer acquires for each channel. The value is equal to or greater than the minimum number of points you specify with NISCOPE_ATTRIBUTE_HORZ_MIN_NUM_PTS.

Allocate a ViReal64 array of this size or greater to pass as the WaveformArray parameter of the Read and Fetch functions. This attribute is only valid after a call to the one of the Configure Horizontal functions. The value is equal to or greater than the minimum number of points you specify in niScope_ConfigureHorizontalTiming functions.
## **Related topics:**
- Coercions of Horizontal Parameters
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_ENABLE\_TIME\_INTERLEAVED\_SAMPLING**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|Channel|None|None|
## **Description**
Extends the maximum sample rate on the specified channel for devices that support Time Interleaved Sampling (TIS). TIS enables the device to use multiple ADCs to sample the same waveform at a higher effective real-time rate. 

Default Value: VI\_FALSE (0)
### **Defined Values**
VI\_TRUE (1)—Use multiple interleaved ADCs to acquire data for this channel.

VI\_FALSE (0)—Use only this channel's ADC to acquire data for this channel.
## **Related topics:**
- Time Interleaved Sampling
- Configuring the Horizontal Settings
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_HORZ\_ENFORCE\_REALTIME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|N/A|None|None|
## **Description**
Indicates whether the digitizer enforces real-time measurements or allows equivalent-time measurements.
### **Defined Values**
VI\_TRUE 

VI\_FALSE
## **Related topics:**
- Sampling Methods
- Real-Time Sampling
- Time Interleaved Sampling
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_ALLOW\_MORE\_RECORDS\_THAN\_MEMORY**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|N/A|None|niScope_ConfigureHorizontalTiming|
## **Description**
Indicates whether more records can be configured with niScope_ConfigureHorizontalTiming than fit in the onboard memory. If this attribute is set to VI\_TRUE, it is necessary to fetch records while the acquisition is in progress. Eventually, some of the records are overwritten. An error is returned from the fetch function if you attempt to fetch a record that has been overwritten.
### **Defined Values**
VI\_TRUE (1)

VI\_FALSE (0)
## **Related topics:**
- Continuously Acquiring Data
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_RIS\_NUM\_AVERAGES**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
The number of averages for each bin in an RIS acquisition. The number of averages times the oversampling factor is the minimum number of real-time acquisitions necessary to reconstruct the RIS waveform. Averaging is useful in RIS because the trigger times are not evenly spaced, so adjacent points in the reconstructed waveform cannot be accurately spaced. By averaging, the errors in both time and voltage are smoothed.
## **Related topics:**
- Equivalent-Time Sampling and Random Interleaved Sampling
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_RIS\_METHOD**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the algorithm for random-interleaved sampling, which is used if the sample rate exceeds the value of NISCOPE_ATTRIBUTE_MAX_REAL_TIME_SAMPLING_RATE. 
### **Defined Values**

|NISCOPE\_VAL\_RIS\_EXACT\_NUM\_AVERAGES |(1)|Acquires exactly the specified number of records for each bin in the RIS acquisition. An error is returned from the fetch function if the RIS acquisition does not successfully acquire the specified number of waveforms within the timeout period. You may call the fetch function again to allow more time for the acquisition to finish. |
| :- | :- | :- |
|NISCOPE\_VAL\_RIS\_MIN\_NUM\_AVERAGES |(2)|Each RIS sample is the average of at least Min Num Avg randomly distributed points. Any extra points taken are also averaged in. |
|NISCOPE\_VAL\_RIS\_INCOMPLETE|(3)|Returns the RIS waveform after the specified timeout even if it is incomplete. If no waveforms have been acquired in certain bins, these bins have an NaN (when fetching scaled data) or a zero (when fetching binary data). A warning (positive error code) is returned from the fetch function if the RIS acquisition did not finish. The acquisition aborts when data is returned.|
|NISCOPE\_VAL\_RIS\_LIMITED\_BIN\_WIDTH|(5)|Limits the waveforms in the various bins to be within 200 ps of the center of the bin.|
## **Related topics:**
- Equivalent-Time Sampling and Random Interleaved Sampling 
- Configuring the Horizontal Settings
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_POLL\_INTERVAL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the poll interval in milliseconds to use during RIS acquisitions to check whether the acquisition is complete.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_REF\_TRIG\_TDC\_ENABLE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|N/A|None|None|
## **Description**
This attribute controls whether the TDC is used to compute an accurate trigger.
### **Defined Values**
VI\_TRUE

VI\_FALSE
## **Related topics:**
- TDC
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_HORZ\_TIME\_PER\_RECORD**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the length of time (in seconds) that corresponds to the record length. This attribute is invalid when the device is configured to use an external sample clock timebase. This attribute is also invalid when a DDC is enabled. When both NISCOPE\_ATTRIBUTE\_HORZ\_TIME\_PER\_RECORD and NISCOPE\_ATTRIBUTE\_MIN\_SAMPLE\_RATE are set, the attribute that was set first is ignored.

Units: Seconds
## **Related topics:**
- Coercions of Horizontal Parameters
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_ACQUISITION\_START\_TIME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the length of time from the trigger event to the first point in the waveform record in seconds. If the value is positive, the first point in the waveform record occurs after the trigger event (same as specifying NISCOPE_ATTRIBUTE_TRIGGER_DELAY_TIME. If the value is negative, the first point in the waveform record occurs before the trigger event (same as specifying NISCOPE_ATTRIBUTE_HORZ_RECORD_REF_POSITION.
<br/>
<br/>

