# Trigger Functions
  - [**niDMM\_ConfigureTrigger**](#niDMM_ConfigureTrigger)
  - [**niDMM\_SendSoftwareTrigger**](#niDMM_SendSoftwareTrigger)
  - [**niDMM\_ConfigureMeasCompleteDest**](#niDMM_ConfigureMeasCompleteDest)
  - [**niDMM\_ConfigureTriggerSlope**](#niDMM_ConfigureTriggerSlope)
  - [**niDMM\_ConfigureSampleTriggerSlope**](#niDMM_ConfigureSampleTriggerSlope)
  - [**niDMM\_ConfigureMeasCompleteSlope**](#niDMM_ConfigureMeasCompleteSlope)
# **niDMM\_ConfigureTrigger**
ViStatus = niDMM\_ConfigureTrigger(ViSession Instrument\_Handle, ViInt32 Trigger\_Source, ViReal64 Trigger\_Delay)
## **Purpose**
Configures the DMM **Trigger\_Source** and **Trigger\_Delay**. Refer to Triggering and Using Switches for more information.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Trigger\_Source|ViInt32|Specifies the **Trigger\_Source** that initiates the acquisition. The driver sets [NIDMM_ATTR_TRIGGER_SOURCE](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_TRIGGER_SOURCE.html'\)) to this value. Software configures the DMM to wait until [niDMM_SendSoftwareTrigger](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'cviniDMM_SendSoftwareTrigger.html'\)) is called before triggering the DMM. |

**Note**  To determine which values are supported by each device, refer to the LabWindows/CVI Trigger Routing section.

||||
| :- | :- | :- |
|Trigger\_Delay|ViReal64|Specifies the time that the DMM waits after it has received a trigger before taking a measurement. The driver sets the NIDMM_ATTR_TRIGGER_DELAY, which means the DMM waits an appropriate settling time before taking the measurement. On the NI 4060, if you set **Trigger\_Delay** to 0, the DMM does not settle before taking the measurement. The NI 4065 and NI 4070/4071/4072 use the value specified in **Trigger\_Delay** as additional settling time. |

**Note**  When using the NI 4050, **Trigger\_Delay** must be set to NIDMM\_VAL\_AUTO\_DELAY (-1).

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_SendSoftwareTrigger**
ViStatus = niDMM\_SendSoftwareTrigger(ViSession Instrument\_Handle)
## **Purpose**
Sends a command to trigger the DMM. Call this function if you have configured either the [NIDMM_ATTR_TRIGGER_SOURCE](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_TRIGGER_SOURCE.html'\)) or [NIDMM_ATTR_SAMPLE_TRIGGER](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_SAMPLE_TRIGGER.html'\)) attributes. If the [NIDMM_ATTR_TRIGGER_SOURCE](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_TRIGGER_SOURCE.html'\)) and/or [NIDMM_ATTR_SAMPLE_TRIGGER](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_SAMPLE_TRIGGER.html'\)) attributes are set to NIDMM\_VAL\_EXTERNAL or NIDMM\_VAL\_TTL*n*, you can use this function to override the trigger source that you configured and trigger the device. The NI 4050 and NI 4060 are not supported.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureMeasCompleteDest**
ViStatus = niDMM\_ConfigureMeasCompleteDest(ViSession Instrument\_Handle, ViInt32 Meas\_Complete\_Destination)
## **Purpose**
Specifies the destination of the DMM Measurement Complete (MC) signal. Refer to Triggering for more information.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Meas\_Complete\_Destination|ViInt32|Specifies the destination of the Measurement Complete signal. This signal is issued when the DMM completes a single measurement. The driver sets the NIDMM_ATTR_MEAS_COMPLETE_DEST attribute to this value. This signal is commonly referred to as Voltmeter Complete. |

**Note**  To determine which values are supported by each device, refer to the LabWindows/CVI Trigger Routing section.

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureTriggerSlope**
ViStatus = niDMM\_ConfigureTriggerSlope(ViSession Instrument\_Handle, ViInt32 Trigger\_Slope)
## **Purpose**
Sets the NIDMM_ATTR_TRIGGER_SLOPE polarity.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Trigger\_Slope|ViInt32|Specifies the polarity of the trigger signal on which the measurement is triggered for values of either NIDMM\_VAL\_POSITIVE or NIDMM\_VAL\_NEGATIVE. The driver sets the NIDMM_ATTR_TRIGGER_SLOPE attribute to this value. |

|NIDMM\_VAL\_POSITIVE|0|The driver triggers on the rising edge of the trigger signal.|
| :- | :- | :- |
|NIDMM\_VAL\_NEGATIVE (default)|1|The driver triggers on the falling edge of the trigger signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureSampleTriggerSlope**
ViStatus = niDMM\_ConfigureSampleTriggerSlope(ViSession Instrument\_Handle, ViInt32 Sample\_Trigger\_Slope)
## **Purpose**
Sets the NIDMM_ATTR_SAMPLE_TRIGGER_SLOPE polarity.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Sample\_Trigger\_Slope|ViInt32|Specifies the polarity of the Trigger signal on which the measurement is triggered for values of either NIDMM\_VAL\_POSITIVE or NIDMM\_VAL\_NEGATIVE. The driver sets NIDMM_ATTR_SAMPLE_TRIGGER_SLOPE to this value. |

|Rising Edge|0|NIDMM\_VAL\_POSITIVE|The driver triggers on the rising edge of the trigger signal.|
| :- | :- | :- | :- |
|Falling Edge (default)|1|NIDMM\_VAL\_NEGATIVE|The driver triggers on the falling edge of the trigger signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureMeasCompleteSlope**
ViStatus = niDMM\_ConfigureMeasCompleteSlope(ViSession Instrument\_Handle, ViInt32 Meas\_Complete\_Slope)
## **Purpose**
Sets the Measurement Complete signal to either rising edge (positive) or falling edge (negative) polarity.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Meas\_Complete\_Slope|ViInt32|Specifies the polarity of the signal that is generated. The driver sets NIDMM_ATTR_MEAS_DEST_SLOPE to this value. |

|Rising Edge|0|NIDMM\_VAL\_POSITIVE|The driver triggers on the rising edge of the trigger signal.|
| :- | :- | :- | :- |
|Falling Edge (default)|1|NIDMM\_VAL\_NEGATIVE|The driver triggers on the falling edge of the trigger signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

