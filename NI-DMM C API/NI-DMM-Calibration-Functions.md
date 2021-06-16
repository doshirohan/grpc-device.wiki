# Calibration Functions
  - [**niDMM\_SelfCal**](#niDMM_SelfCal)
  - [**niDMM\_GetCalDateAndTime**](#niDMM_GetCalDateAndTime)
  - [**niDMM\_GetDevTemp**](#niDMM_GetDevTemp)
  - [**niDMM\_GetLastCalTemp**](#niDMM_GetLastCalTemp)
  - [**niDMM\_GetExtCalRecommendedInterval**](#niDMM_GetExtCalRecommendedInterval)
  - [**niDMM\_GetSelfCalSupported**](#niDMM_GetSelfCalSupported)
# **niDMM\_SelfCal**
ViStatus = niDMM\_SelfCal(ViSession Instrument\_Handle)
## **Purpose**
For the NI 4080/4081/4082 and the NI 4070/4071/4072, executes the self-calibration routine to maintain measurement accuracy.

**Note**  This function calls niDMM_reset, and any configurations previous to the call will be lost. All attributes will be set to their default values after the call returns.

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetCalDateAndTime**
ViStatus = niDMM\_GetCalDateAndTime(ViSession Instrument\_Handle, ViInt32 Cal\_Type, ViInt32 \*Month, ViInt32 \*Day, ViInt32 \*Year, ViInt32 \*Hour, ViInt32 \*Minute)
## **Purpose**
Returns the date and time of the last calibration performed.

**Note**  The NI 4050 and NI 4060 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Cal\_Type|ViInt32|Specifies the type of calibration performed (external or self-calibration). See table below.|

| Action taken | Calibration performed |
| :- | :- |
|NIDMM\_VAL\_INTERNAL\_AREA (default) **Note**  The NI 4065 does not support self-calibration|0|Self-Calibration|
|NIDMM\_VAL\_EXTERNAL\_AREA|1|External Calibration|


|*Output*|||
| :- | :- | :- |
|Name|Type|Description|
|Month|ViInt32\*|Indicates the **Month** of the last calibration. |
|Day|ViInt32\*|Indicates the **Day** of the last calibration. |
|Year|ViInt32\*|Indicates the **Year** of the last calibration. |
|Hour|ViInt32\*|Indicates the **Hour** of the last calibration. |
|Minute|ViInt32\*|Indicates the **Minute** of the last calibration. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetDevTemp**
ViStatus = niDMM\_GetDevTemp(ViSession Instrument\_Handle, ViString Options, ViReal64 \*Temperature)
## **Purpose**
Returns the current **Temperature** of the device.

**Note**  The NI 4050 and NI 4060 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Options|ViString|Reserved. |
|*Output*|||
|Name|Type|Description|
|Temperature|ViReal64\*|Returns the current **Temperature** of the device. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetLastCalTemp**
ViStatus = niDMM\_GetLastCalTemp(ViSession Instrument\_Handle, ViInt32 Cal\_Type, ViReal64 \*Temperature)
## **Purpose**
Returns the **Temperature** during the last calibration procedure.

**Note**  The NI 4050 and NI 4060 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Cal\_Type|ViInt32|Specifies the type of calibration performed (external or self-calibration). See table below. |

| Action taken | Calibration type |
| :- | :- |
|NIDMM\_VAL\_INTERNAL\_AREA (default) **Note**  The NI 4065 does not support self-calibration|0|Self-Calibration|
|NIDMM\_VAL\_EXTERNAL\_AREA|1|External Calibration|


|*Output*|||
| :- | :- | :- |
|Name|Type|Description|
|Temperature|ViReal64\*|Returns the **Temperature** during the last calibration. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetExtCalRecommendedInterval**
ViStatus = niDMM\_GetExtCalRecommendedInterval(ViSession Instrument\_Handle, ViInt32 \*Months)
## **Purpose**
Returns the recommended interval between external recalibration in **Months**.

**Note**  The NI 4050 and NI 4060 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Months|ViInt32\*|Returns the recommended number of **Months** between external calibrations. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetSelfCalSupported**
ViStatus = niDMM\_GetSelfCalSupported(ViSession Instrument\_Handle, ViBoolean \*Self\_Cal\_Supported)
## **Purpose**
Returns a Boolean value that expresses whether or not the DMM that you are using can perform self-calibration.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Self\_Cal\_Supported|ViBoolean\*|Returns whether Self Cal is supported for the device specified by the given session.|

|VI\_TRUE |1|The DMM that you are using can perform self-calibration.|
| :- | :- | :- |
|VI\_FALSE|0|The DMM that you are using cannot perform self-calibration.|


## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|
