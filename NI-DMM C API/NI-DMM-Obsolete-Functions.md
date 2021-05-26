# Obsolete Functions
  These functions are obsolete. NI recommends no longer using them.
  - [**niDMM\_error\_message**](#[OBSOLETE]niDMM_error_message)
  - [**niDMM\_error\_query**](#[OBSOLETE]niDMM_error_query)
  - [**niDMM\_FormatMeasAbsolute**](#[OBSOLETE]niDMM_FormatMeasAbsolute)

**Note** Use niDMM_GetErrorMessage to replace niDMM_error_message.

# **niDMM\_error\_message**
ViStatus = niDMM\_error\_message(ViSession Instrument\_Handle, ViStatus Error\_Code, ViChar Error\_Message[])
## **Purpose**
Takes the **Error\_Code** returned by the instrument driver functions, interprets it, and returns it as a user-readable string.

**Note** Use niDMM_GetErrorMessage instead of this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Error\_Code|ViStatus|The **Error\_Code** returned from the instrument. The default is 0, indicating VI\_SUCCESS. |
|*Output*|||
|Name|Type|Description|
|Error\_Message|ViChar[]|The error information formatted into a string. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_error\_query**
ViStatus = niDMM\_error\_query(ViSession Instrument\_Handle, ViStatus \*Error\_Code, ViChar Error\_Message[])
## **Purpose**
Reads an **Error\_Code** and message from the DMM error queue. National Instruments DMMs do not contain an error queue. Errors are reported as they occur. Therefore, this function does not detect errors; it is included for compliance with the *IviDmm Class Specification*.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Error\_Code|ViStatus\*|<p>The **Error\_Code** returned from the instrument. </p><p>The default value is VI\_SUCCESS (0).</p>|
|Error\_Message|ViChar[]|Formats the **Error\_Code** into a user-readable message string. |

**Note**   The array must contain at least 256 elements ViChar[256].

## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|


# **niDMM\_FormatMeasAbsolute**
ViStatus = niDMM\_FormatMeasAbsolute(ViInt32 Measurement\_Function, ViReal64 Range, ViReal64 Resolution, ViReal64 Measurement, ViChar Mode\_String[], ViChar Range\_String[], ViChar Data\_String[])
## **Purpose**
Formats the **Measurement** to the proper number of displayed digits according to the **Measurement\_Function**, **Range**, and **Resolution**. Returns the formatted data, range, and mode strings.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Measurement\_Function|ViInt32|Specifies the **Measurement\_Function** used to acquire the measurement. The driver sets NIDMM_ATTR_FUNCTION to this value. |
|Range|ViReal64|Specifies the NIDMM_ATTR_RANGE used to acquire the **Measurement**. |
|Resolution|ViReal64|Specifies the NIDMM_ATTR_RESOLUTION_ABSOLUTE of the **Measurement**. |
|Measurement|ViReal64|Specifies the measured value returned from the DMM. |
|*Output*|||
|Name|Type|Description|
|Mode\_String|ViChar[]|Returns a string containing the units of the **Measurement** mode. |
|Range\_String|ViChar]|Returns the [NIDMM_ATTR_RANGE of the **Measurement**, formatted into a string with the correct number of display digits. |
|Data\_String|ViChar]|Returns the **Measurement**, formatted according to the [NIDMM_ATTR_FUNCTION, NIDMM_ATTR_RANGE, and NIDMM_ATTR_RESOLUTION_ABSOLUTE. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|
