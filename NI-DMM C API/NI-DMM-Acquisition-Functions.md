# Acquisition Functions
  - [**niDMM\_Read**](#niDMM_Read)
  - [**niDMM\_ReadMultiPoint**](#niDMM_ReadMultiPoint)
  - [**niDMM\_ReadWaveform**](#niDMM_ReadWaveform)
  - [**niDMM\_IsOverRange**](#niDMM_IsOverRange)
  - [**niDMM\_IsUnderRange**](#niDMM_IsUnderRange)
  - [**niDMM\_Initiate**](#niDMM_Initiate)
  - [**niDMM\_Fetch**](#niDMM_Fetch)
  - [**niDMM\_FetchMultiPoint**](#niDMM_FetchMultiPoint)
  - [**niDMM\_FetchWaveform**](#niDMM_FetchWaveform)
  - [**niDMM\_Abort**](#niDMM_Abort)
  - [**niDMM\_ReadStatus**](#niDMM_ReadStatus)
  - [**niDMM\_Control**](#niDMM_Control)
# **niDMM\_Read**
ViStatus = niDMM\_Read(ViSession Instrument\_Handle, ViInt32 Maximum\_Time, ViReal64 \*Reading)
## **Purpose**
Acquires a single measurement and returns the measured value.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Maximum\_Time|ViInt32|<p>Specifies the **Maximum\_Time** allowed for this function to complete in milliseconds. If the function does not complete within this time interval, the function returns the NIDMM\_ERROR\_MAX\_TIME\_EXCEEDED error code. This may happen if an external trigger has not been received, or if the specified timeout is not long enough for the acquisition to complete.</p><p>The valid range is 0–86400000. The default value is NIDMM\_VAL\_TIME\_LIMIT\_AUTO (-1). The DMM calculates the timeout automatically. </p>|
|*Output*|||
|Name|Type|Description|
|Reading|ViReal64\*|The measured value returned from the DMM. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ReadMultiPoint**
ViStatus = niDMM\_ReadMultiPoint(ViSession Instrument\_Handle, ViInt32 Maximum\_Time, ViInt32 Array\_Size, ViReal64 Reading\_Array[], ViInt32 \*Actual\_Number\_Of\_Points)
## **Purpose**
Acquires multiple measurements and returns an array of measured values. The number of measurements the DMM makes is determined by the values you specify for the **Trigger\_Count** and **Sample\_Count** parameters in niDMM_ConfigureMultiPoint.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Maximum\_Time|ViInt32|<p>Specifies the **Maximum\_Time** allowed for this function to complete in milliseconds. If the function does not complete within this time interval, the function returns the NIDMM\_ERROR\_MAX\_TIME\_EXCEEDED error code. This may happen if an external trigger has not been received, or if the specified timeout is not long enough for the acquisition to complete.</p><p>The valid range is 0–86400000. The default value is NIDMM\_VAL\_TIME\_LIMIT\_AUTO (-1). The DMM calculates the timeout automatically. </p>|
|Array\_Size|ViInt32|<p>Specifies the number of measurements to acquire. The maximum number of measurements for a finite acquisition is the (**Trigger Count** x **Sample Count**) parameters in niDMM_ConfigureMultiPoint. </p><p>For continuous acquisitions, up to 100,000 points can be returned at once. The number of measurements can be a subset. The valid range is any positive ViInt32. The default value is 1.</p>|
|*Output*|||
|Name|Type|Description|
|Reading\_Array|ViReal64[]|An array of measurement values. |

" :**Note**   The size of the **Reading\_Array** must be at least the size that you specify for the **Array\_Size** parameter


||||
| :- | :- | :- |
|Actual\_Number\_Of\_Points|ViInt32\*|Indicates the number of measured values actually retrieved from the DMM. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ReadWaveform**
ViStatus = niDMM\_ReadWaveform(ViSession Instrument\_Handle, ViInt32 Maximum\_Time, ViInt32 Array\_Size, ViReal64 Waveform\_Array[], ViInt32 \*Actual\_Number\_Of\_Points)
## **Purpose**
For the NI 4080/4081/4082 and the NI 4070/4071/4072, acquires a waveform and returns data as an array of values or as a waveform data type. The number of elements in the **Waveform\_Array** is determined by the values you specify for the **Waveform\_Points** parameter in niDMM_ConfigureWaveformAcquisition.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Maximum\_Time|ViInt32|<p>Specifies the **Maximum\_Time** allowed for this function to complete in milliseconds. If the function does not complete within this time interval, the function returns the NIDMM\_ERROR\_MAX\_TIME\_EXCEEDED error code. This may happen if an external trigger has not been received, or if the specified timeout is not long enough for the acquisition to complete.</p><p>The valid range is 0–86400000. The default value is NIDMM\_VAL\_TIME\_LIMIT\_AUTO (-1). The DMM calculates the timeout automatically. </p>|
|Array\_Size|ViInt32|Specifies the number of waveform points to return. You specify the total number of points that the DMM acquires in the **Waveform Points** parameter of niDMM_ConfigureWaveformAcquisition. The default value is 1. |
|*Output*|||
|Name|Type|Description|
|Waveform\_Array|ViReal64[]|An array of measurement values. |

" :**Note**   The size of the **Waveform\_Array** must be at least the size that you specify for the **Array\_Size** parameter


||||
| :- | :- | :- |
|Actual\_Number\_Of\_Points|ViInt32\*|Indicates the number of measured values actually retrieved from the DMM. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_IsOverRange**
ViStatus = niDMM\_IsOverRange(ViSession Instrument\_Handle, ViReal64 Measurement\_Value, ViBoolean \*Is\_Over\_Range)
## **Purpose**
Takes a **Measurement\_Value** and determines if the value is a valid measurement or a value indicating that an overrange condition occurred.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Measurement\_Value|ViReal64|The measured value returned from the DMM. |

" :**Note**   If an overrange condition occurs, the **Measurement\_Value** contains an IEEE-defined NaN (Not a Number) value


||||
| :- | :- | :- |
|*Output*|||
|Name|Type|Description|
|Is\_Over\_Range|ViBoolean\*|Returns whether the measurement value is a valid measurement or an overrange condition. |

|VI\_TRUE|1|The value indicates that an overrange condition occurred.|
| :- | :- | :- |
|VI\_FALSE|0|The value is a valid measurement.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_IsUnderRange**
ViStatus = niDMM\_IsUnderRange(ViSession Instrument\_Handle, ViReal64 Measurement\_Value, ViBoolean \*Is\_Under\_Range)
## **Purpose**
Takes a **Measurement\_Value** and determines if the value is a valid measurement or a value indicating that an underrange condition occurred.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Measurement\_Value|ViReal64|The measured value returned from the DMM. |

" :**Note**   If an overrange condition occurs, the **Measurement\_Value** contains an IEEE-defined NaN (Not a Number) value


||||
| :- | :- | :- |
|*Output*|||
|Name|Type|Description|
|Is\_Under\_Range|ViBoolean\*|Returns whether the **Measurement\_Value** is a valid measurement or an underrange condition. |

|VI\_TRUE|1|The value indicates that an underrange condition occurred.|
| :- | :- | :- |
|VI\_FALSE|0|The value is a valid measurement.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_Initiate**
ViStatus = niDMM\_Initiate(ViSession Instrument\_Handle)
## **Purpose**
Initiates an acquisition. After you call this function, the DMM leaves the Idle state and enters the Wait-for-Trigger state. If trigger is set to Immediate mode, the DMM begins acquiring measurement data. Use [niDMM_Fetch](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'cviniDMM_Fetch.html'\)), [niDMM_FetchMultiPoint](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'cviniDMM_FetchMultiPoint.html'\)), or [niDMM_FetchWaveform](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'cviniDMM_FetchWaveform.html'\)) to retrieve the measurement data. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_Fetch**
niDMM\_Fetch(ViSession Instrument\_Handle, ViInt32 Maximum\_Time, ViReal64 \*Reading)
## **Purpose**
Returns the value from a previously initiated measurement. You must call [niDMM_Initiate](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'cviniDMM_Initiate.html'\)) before calling this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Maximum\_Time|ViInt32|<p>Specifies the **Maximum\_Time** allowed for this function to complete in milliseconds. If the function does not complete within this time interval, the function returns the NIDMM\_ERROR\_MAX\_TIME\_EXCEEDED error code. This may happen if an external trigger has not been received, or if the specified timeout is not long enough for the acquisition to complete.</p><p>The valid range is 0–86400000. The default value is NIDMM\_VAL\_TIME\_LIMIT\_AUTO (-1). The DMM calculates the timeout automatically. </p>|
|*Output*|||
|Name|Type|Description|
|Reading|ViReal64\*|The measured value returned from the DMM. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_FetchMultiPoint**
ViStatus = niDMM\_FetchMultiPoint(ViSession Instrument\_Handle, ViInt32 Maximum\_Time, ViInt32 Array\_Size, ViReal64 Reading\_Array[], ViInt32 \*Actual\_Number\_Of\_Points)
## **Purpose**
Returns an array of values from a previously initiated multipoint measurement. The number of measurements the DMM makes is determined by the values you specify for the **Trigger\_Count** and **Sample\_Count** parameters of [niDMM_ConfigureMultiPoint](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'cviniDMM_ConfigureMultiPoint.html'\)). You must first call [niDMM_Initiate](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'cviniDMM_Initiate.html'\)) to initiate a measurement before calling this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Maximum\_Time|ViInt32|<p>Specifies the **Maximum\_Time** allowed for this function to complete in milliseconds. If the function does not complete within this time interval, the function returns the NIDMM\_ERROR\_MAX\_TIME\_EXCEEDED error code. This may happen if an external trigger has not been received, or if the specified timeout is not long enough for the acquisition to complete.</p><p>The valid range is 0–86400000. The default value is NIDMM\_VAL\_TIME\_LIMIT\_AUTO (-1). The DMM calculates the timeout automatically. </p>|
|Array\_Size|ViInt32|<p>Specifies the number of measurements to acquire. The maximum number of measurements for a finite acquisition is the (**Trigger Count** x **Sample Count**) parameters in niDMM_ConfigureMultiPoint. </p><p>For continuous acquisitions, up to 100,000 points can be returned at once. The number of measurements can be a subset. The valid range is any positive ViInt32. The default value is 1.</p>|
|*Output*|||
|Name|Type|Description|
|Reading\_Array|ViReal64[]|An array of measurement values. |

" :**Note**   The size of the **Reading\_Array** must be at least the size that you specify for the **Array\_Size** parameter


||||
| :- | :- | :- |
|Actual\_Number\_Of\_Points|ViInt32\*|Indicates the number of measured values actually retrieved from the DMM. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_FetchWaveform**
ViStatus = niDMM\_FetchWaveform(ViSession Instrument\_Handle, ViInt32 Maximum\_Time, ViInt32 Array\_Size, ViReal64 Waveform\_Array[], ViInt32 \*Actual\_Number\_Of\_Points)
## **Purpose**
For the NI 4080/4081/4082 and the NI 4070/4071/4072, returns an array of values from a previously initiated waveform acquisition. You must call niDMM_Initiate before calling this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Maximum\_Time|ViInt32|<p>Specifies the **Maximum\_Time** allowed for this function to complete in milliseconds. If the function does not complete within this time interval, the function returns the NIDMM\_ERROR\_MAX\_TIME\_EXCEEDED error code. This may happen if an external trigger has not been received, or if the specified timeout is not long enough for the acquisition to complete.</p><p>The valid range is 0–86400000. The default value is NIDMM\_VAL\_TIME\_LIMIT\_AUTO (-1). The DMM calculates the timeout automatically. </p>|
|Array\_Size|ViInt32|Specifies the number of waveform points to return. You specify the total number of points that the DMM acquires in the **Waveform Points** parameter of niDMM_ConfigureWaveformAcquisition. The default value is 1. |
|*Output*|||
|Name|Type|Description|
|Waveform\_Array|ViReal64 []|**Waveform Array** is an array of measurement values stored in waveform data type. |
|Actual\_Number\_Of\_Points|ViInt32\*|Indicates the number of measured values actually retrieved from the DMM. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_Abort**
ViStatus = niDMM\_Abort(ViSession Instrument\_Handle)
## **Purpose**
Aborts a previously initiated measurement and returns the DMM to the Idle state.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ReadStatus**
ViStatus = niDMM\_ReadStatus(ViSession Instrument\_Handle, ViInt32 \*Acquisition\_Backlog, ViInt16 \*Acquisition\_Status)
## **Purpose**
Returns measurement backlog and acquisition status. Use this function to determine how many measurements are available before calling niDMM_Fetch, niDMM_FetchMultipoint, or niDMM_FetchWaveform.

" :**Note**  The NI 4050 is not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Acquisition\_Backlog|ViInt32\*|The number of measurements available to be read. If the backlog continues to increase, data is eventually overwritten, resulting in an error. |

" :**Note**  On the NI 4060, the **Backlog** does not increase when autoranging. On the NI 4065, the **Backlog** does not increase when Range is set to AUTO RANGE ON (-1), or before the first point is fetched when Range is set to AUTO RANGE ONCE (-3). These behaviors are due to the autorange model of the devices.

||||
| :- | :- | :- |
|Acquisition\_Status|ViInt16\*|Indicates status of the acquisition. The following table shows the acquisition states: |

|0|Running|
| :- | :- |
|1|Finished with backlog|
|2|Finished with no backlog|
|3|Paused|
|4|No acquisition in progress|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_Control**
ViStatus = niDMM\_Control(ViSession Instrument\_Handle, ViInt32 Control\_Action)
## **Purpose**
Controls the DMM. Use this function if you want a parameter change to be immediately reflected in the hardware. Use this function before calling niDMM_Initiate to make the initiate call as quickly as possible.

" :**Notes**  The NI 4050 and NI 4060 are not supported.<br><br>Calling this function while the DMM is taking measurements results in an error. After the DMM is finished taking measurements, calling this function will make any unfetched data points unavailable.

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Control Action|ViInt32|The action you want the driver to perform. Only NIDMM\_VAL\_CONTROL\_COMMIT (0) is supported, which commits to hardware all of the configured attributes associated with the session. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

