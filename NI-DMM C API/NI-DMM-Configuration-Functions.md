# Configuration Functions
  - [**niDMM\_ConfigureMeasurementDigits**](#niDMM_ConfigureMeasurementDigits)
  - [**niDMM\_ConfigureMeasurementAbsolute**](#niDMM_ConfigureMeasurementAbsolute)
  - [**niDMM\_ConfigureMultiPoint**](#niDMM_ConfigureMultiPoint)
  - [**niDMM\_ConfigureWaveformAcquisition**](#niDMM_ConfigureWaveformAcquisition)
# **niDMM\_ConfigureMeasurementDigits**
ViStatus = niDMM\_ConfigureMeasurementDigits(ViSession Instrument\_Handle, ViInt32 Measurement\_Function, ViReal64 Range, ViReal64 Resolution\_Digits)
## **Purpose**
Configures the common attributes of the measurement. These attributes include NIDMM_ATTR_FUNCTION, NIDMM_ATTR_RANGE, and NIDMM_ATTR_RESOLUTION_DIGITS. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Measurement\_Function|ViInt32|Specifies the **Measurement\_Function** used to acquire the measurement. The driver sets NIDMM_ATTR_FUNCTION to this value. |
|Range|ViReal64|Specifies the range for the function specified in the **Measurement\_Function** parameter. When frequency is specified in the **Measurement\_Function** parameter, you must supply the minimum frequency expected in the **Range** parameter. For example, you must type in 100 Hz if you are measuring 101 Hz or higher. <br><br>For all other functions, you must supply a range that exceeds the value that you are measuring. For example, you must type in 10 V if you are measuring 9 V. Range values are coerced up to the closest input range. Refer to the Devices Overview for a list of valid ranges. The driver sets NIDMM_ATTR_RANGE to this value. The default is 0.02 V.|

**Note**  The NI 4050, NI 4060, and NI 4065 only support Auto Range when the trigger and sample trigger are set to IMMEDIATE


||||
| :- | :- | :- |

|NIDMM\_VAL\_AUTO\_RANGE\_ON|-1.0|NI-DMM performs an Auto Range before acquiring the measurement.|
| :- | :- | :- |
|NIDMM\_VAL\_AUTO\_RANGE\_OFF|-2.0|NI-DMM sets the Range to the current NIDMM_ATTR_AUTO_RANGE_VALUE and uses this range<br>for all subsequent measurements until the measurement configuration is changed.|
|NIDMM\_VAL\_AUTO\_RANGE\_ONCE|-3.0|NI-DMM performs an Auto Range before acquiring the measurement. The NIDMM_ATTR_AUTO_RANGE_VALUE is stored and used for all subsequent measurements until the measurement configuration is changed.|

||||
| :- | :- | :- |
|Resolution\_Digits|ViReal64|Specifies the resolution of the measurement in digits. The driver sets the Devices Overview for a list of valid ranges. The driver sets NIDMM_ATTR_RESOLUTION_DIGITS. The default is 5½.|

**Note**  NI-DMM ignores this parameter for capacitance and inductance measurements on the NI 4072. To achieve better resolution for such measurements, use the NIDMM_ATTR_LC_NUMBER_MEAS_TO_AVERAGE attribute


||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureMeasurementAbsolute**
ViStatus = niDMM\_ConfigureMeasurementAbsolute(ViSession Instrument\_Handle, ViInt32 Measurement\_Function, ViReal64 Range, ViReal64 Resolution\_Absolute)
## **Purpose**
Configures the common attributes of the measurement. These attributes include NIDMM_ATTR_FUNCTION, NIDMM_ATTR_RANGE, and NIDMM_ATTR_RESOLUTION_ABSOLUTE. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Measurement\_Function|ViInt32|Specifies the **Measurement\_Function** used to acquire the measurement. The driver sets NIDMM_ATTR_FUNCTION to this value. |
|Range|ViReal64|Specifies the **Range** for the function specified in the **Measurement\_Function** parameter. When frequency is specified in the **Measurement\_Function** parameter, you must supply the minimum frequency expected in the **Range** parameter. For example, you must type in 100 Hz if you are measuring 101 Hz or higher. <br><br>For all other functions, you must supply a **Range** that exceeds the value that you are measuring. For example, you must type in 10 V if you are measuring 9 V. **Range** values are coerced up to the closest input **Range**. Refer to the Devices Overview for a list of valid ranges. The driver sets NIDMM_ATTR_RANGE to this value. The default is 0.02 V.|

**Note**  The NI 4050, NI 4060, and NI 4065 only support Auto Range when the trigger and sample trigger are set to IMMEDIATE


||||
| :- | :- | :- |

|NIDMM\_VAL\_AUTO\_RANGE\_ON|-1.0|NI-DMM performs an Auto Range before acquiring the measurement.|
| :- | :- | :- |
|NIDMM\_VAL\_AUTO\_RANGE\_OFF|-2.0|NI-DMM sets the Range to the current NIDMM_ATTR_AUTO_RANGE_VALUE and uses this range<br>for all subsequent measurements until the measurement configuration is changed.|
|NIDMM\_VAL\_AUTO\_RANGE\_ONCE|-3.0|NI-DMM performs an Auto Range before acquiring the measurement. The NIDMM_ATTR_AUTO_RANGE_VALUE is stored and used for all subsequent measurements until the measurement configuration is changed.|

||||
| :- | :- | :- |
|Resolution\_Absolute|ViReal64|Specifies the absolute resolution for the measurement. NI-DMM sets NIDMM_ATTR_RESOLUTION_ABSOLUTE. The default is 0.001 V.|

**Note**  NI-DMM ignores this parameter for capacitance and inductance measurements on the NI 4072. To achieve better resolution for such measurements, use the NIDMM_ATTR_LC_NUMBER_MEAS_TO_AVERAGE attribute


||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureMultiPoint**
ViStatus = niDMM\_ConfigureMultiPoint(ViSession Instrument\_Handle, ViInt32 Trigger\_Count, ViInt32 Sample\_Count, ViInt32 Sample\_Trigger, ViReal64 Sample\_Interval)
## **Purpose**
Configures the attributes for multipoint measurements. These attributes include NIDMM_ATTR_TRIGGER_COUNT, NIDMM_ATTR_SAMPLE_COUNT, NIDMM_ATTR_SAMPLE_TRIGGER, and NIDMM_ATTR_SAMPLE_INTERVAL.

For continuous acquisitions, set NIDMM_ATTR_TRIGGER_COUNT or NIDMM_ATTR_SAMPLE_COUNT to zero. For more information, refer to Multiple Point Acquisitions, Triggering, and Using Switches. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Trigger\_Count|ViInt32|Sets the number of triggers you want the DMM to receive before returning to the Idle state. The driver sets NIDMM_ATTR_TRIGGER_COUNT to this value. The default value is 1. |
|Sample\_Count|ViInt32|Sets the number of measurements the DMM makes in each measurement sequence initiated by a trigger. The driver sets NIDMM_ATTR_SAMPLE_COUNT to this value. The default value is 1. |
|Sample\_Trigger|ViInt32|Specifies the **Sample\_Trigger** source you want to use. The driver sets [NIDMM_ATTR_SAMPLE_TRIGGER](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_SAMPLE_TRIGGER.html'\)) to this value. The default is Immediate.|

**Note**  To determine which values are supported by each device, refer to the LabWindows/CVI Trigger Routing section


||||
| :- | :- | :- |
|Sample\_Interval|ViReal64|<p>Sets the amount of time in seconds the DMM waits between measurement cycles. The driver sets [NIDMM_ATTR_SAMPLE_INTERVAL](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_SAMPLE_INTERVAL.html'\)) to this value. Specify a sample interval to add settling time between measurement cycles or to decrease the measurement rate. **Sample\_Interval** only applies when the **Sample\_Trigger** is set to INTERVAL.</p><p>On the NI 4060, the **Sample\_Interval** value is used as the settling time. When sample interval is set to 0, the DMM does not settle between measurement cycles. The NI 4065 and NI 4070/4071/4072 use the value specified in **Sample\_Interval** as additional delay. The default value (-1) ensures that the DMM settles for a recommended time. This is the same as using an Immediate trigger.</p>|

**Note**  This attribute is not used on the NI 4080/4081/4082 and the NI 4050


||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureWaveformAcquisition**
ViStatus = niDMM\_ConfigureWaveformAcquisition(ViSession Instrument\_Handle, ViInt32 Measurement\_Function, ViReal64 Range, ViReal64 Rate, ViInt32 Waveform\_Points)
## **Purpose**
Configures the DMM for waveform acquisitions. This feature is supported on the NI 4080/4081/4082 and the NI 4070/4071/4072.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Measurement\_Function|ViInt32|Specifies the **Measurement\_Function** used in a waveform acquisition. The driver sets [NIDMM_ATTR_FUNCTION](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_FUNCTION.html'\)) to this value. |

|NIDMM\_VAL\_WAVEFORM\_VOLTAGE (default)|1003|Voltage Waveform|
| :- | :- | :- |
|NIDMM\_VAL\_WAVEFORM\_CURRENT|1004|Current Waveform|

||||
| :- | :- | :- |
|Range|ViReal64|<p>Specifies the expected maximum amplitude of the input signal and sets the **Range** for the **Measurement\_Function**. NI-DMM sets [NIDMM_ATTR_RANGE](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_RANGE.html'\)) to this value. **Range** values are coerced up to the closest input **Range**. The default is 10.0. </p><p>For valid ranges refer to the topics in Devices.</p><p>Auto-ranging is not supported during waveform acquisitions.</p>|
|Rate|ViReal64|<p>Specifies the **Rate** of the acquisition in samples per second. NI-DMM sets [NIDMM_ATTR_WAVEFORM_RATE](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_WAVEFORM_RATE.html'\)) to this value. </p><p>The valid **Range** is 10.0–1,800,000 S/s. **Rate** values are coerced to the closest integer divisor of 1,800,000. The default value is 1,800,000.</p>|
|Waveform\_Points|ViInt32|<p>Specifies the number of points to acquire before the waveform acquisition completes. NI-DMM sets [NIDMM_ATTR_WAVEFORM_POINTS](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_WAVEFORM_POINTS.html'\)) to this value. </p><p>To calculate the maximum and minimum number of waveform points that you can acquire in one acquisition, refer to the Waveform Acquisition Measurement Cycle.</p><p>The default value is 500.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

