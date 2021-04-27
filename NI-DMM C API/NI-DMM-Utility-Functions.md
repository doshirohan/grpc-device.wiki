# Utility Functions
  - [**niDMM\_reset**](#niDMM_reset)
  - [**niDMM\_ResetWithDefaults**](#niDMM_ResetWithDefaults)
  - [**niDMM\_self\_test**](#niDMM_self_test)
  - [**niDMM\_revision\_query**](#niDMM_revision_query)
  - [**niDMM\_FormatMeasAbsolute**](#niDMM_FormatMeasAbsolute)
  - [**niDMM\_Disable**](#niDMM_Disable)
  - [**niDMM\_GetChannelName**](#niDMM_GetChannelName)
  - [**niDMM\_ClearError**](#niDMM_ClearError)
  - [**niDMM\_GetError**](#niDMM_GetError)
  - [**niDMM\_GetErrorMessage**](#niDMM_GetErrorMessage)
  - [**niDMM\_error\_query**](#niDMM_error_query)
  - [**niDMM\_LockSession**](#niDMM_LockSession)
  - [**niDMM\_UnlockSession**](#niDMM_UnlockSession)
  - [**niDMM\_GetNextInterchangeWarning**](#niDMM_GetNextInterchangeWarning)
  - [**niDMM\_ClearInterchangeWarnings**](#niDMM_ClearInterchangeWarnings)
  - [**niDMM\_ResetInterchangeCheck**](#niDMM_ResetInterchangeCheck)
  - [**niDMM\_GetNextCoercionRecord**](#niDMM_GetNextCoercionRecord)
  - [**niDMM\_4022Control**](#niDMM_4022Control)
# **niDMM\_reset**
ViStatus = niDMM\_reset(ViSession Instrument\_Handle)
## **Purpose**
Resets the instrument to a known state and sends initialization commands to the instrument. The initialization commands set instrument settings to the state necessary for the operation of the instrument driver.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ResetWithDefaults**
ViStatus = niDMM\_ResetWithDefaults(ViSession Instrument\_Handle)
## **Purpose**
Resets the instrument to a known state and sends initialization commands to the DMM. The initialization commands set the DMM settings to the state necessary for the operation of NI-DMM. All user-defined default values associated with a logical name are applied after setting the DMM.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_self\_test**
ViStatus = niDMM\_self\_test(ViSession Instrument\_Handle, ViInt16 \*Self\_Test\_Result, ViChar Self\_-\_Test\_Message[])
## **Purpose**
Performs a self-test on the DMM to ensure that the DMM is functioning properly. Self-test does not calibrate the DMM.

**Note**  This function calls niDMM_reset, and any configurations previous to the call will be lost. All attributes will be set to their default values after the call returns.

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Self\_Test\_Result|ViInt16\*|<p>Contains the value returned from the instrument self-test. Zero indicates success. </p><p>On the NI 4080/4082 and NI 4070/4072, the error code 1013 indicates that you should check the fuse and replace it, if necessary.</p>|

**Note**  Self-test does not check the fuse on the NI 4065, NI 4071, and NI 4081. Hence, even if the fuse is blown on the device, self-test does not return error code 1013.|

|*Output*|||
| :- | :- | :- |
|Name|Type|Description|
|Self\_-\_Test\_Message|ViChar[ ]|<p>This parameter contains the string returned from the instrument self-test. The array must contain at least 256 elements. </p><p>For the NI 4050 and NI 4060, the error codes returned for self-test failures include the following:</p><p>- NIDMM\_ERROR\_AC\_TEST\_FAILURE</p><p>- NIDMM\_ERROR\_DC\_TEST\_FAILURE</p><p>- NIDMM\_ERROR\_RESISTANCE\_TEST\_FAILURE</p><p>These error codes indicate that the DMM should be repaired.</p><p>For the NI 4080/4081/4082 and the NI 4070/4071/4072, the error code returned for a self-test failure is NIDMM\_ERROR\_SELF\_TEST\_FAILURE. This error code indicates that the DMM should be repaired.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_revision\_query**
ViStatus = niDMM\_revision\_query(ViSession Instrument\_Handle, ViChar Instrument\_Driver\_Revision[], ViChar Firmware\_Revision[])
## **Purpose**
Returns the revision numbers of the instrument driver and instrument firmware.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Instrument\_Driver\_Revision|ViChar[]|Returns a string containing the instrument driver software revision numbers. |

**Note**   The array must contain at least 256 elements ViChar[256].

|*Output*|||
| :- | :- | :- |
|Name|Type|Description|
|Firmware\_Revision|ViChar[]|Returns a string containing the instrument **Firmware\_Revision** numbers. |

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

# **niDMM\_Disable**
ViStatus = niDMM\_Disable(ViSession Instrument\_Handle)
## **Purpose**
Places the instrument in a quiescent state where it has minimal or no impact on the system to which it is connected. If a measurement is in progress when this function is called, the measurement is aborted.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetChannelName**
ViStatus = niDMM\_GetChannelName(ViSession Instrument\_Handle, ViInt32 Index, ViInt32 Buffer\_Size, ViChar Channel\_String[])
## **Purpose**
Returns the **Channel\_String** that is in the channel table at an **Index** you specify. Not applicable to National Instruments DMMs. Included for compliance with the *IviDmm Class Specification*.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Index|ViInt32|A 1–based **Index** into the channel table. |
|Buffer\_Size|ViInt32|<p>Passes the number of bytes in the ViChar array you specify for the **Channel\_String** parameter. If the next **Channel\_String**, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **Buffer\_Size** –1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. </p><p>For example, if the value is "123456" and the **Buffer\_Size** is 4, the function places "123" into the buffer and returns 7. If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value. If you pass 0, you can pass VI\_NULL for the **Channel\_String** buffer parameter. The default value is None.</p>|
|*Output*|||
|Name|Type|Description|
|Channel\_String|ViChar[ ]|Returns the **Channel\_String** that is in the channel table at the **Index** you specify. Do not modify the contents of the **Channel\_String**. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ClearError**
ViStatus = niDMM\_ClearError(ViSession Instrument\_Handle)
## **Purpose**
Clears the error information for the current execution thread and the IVI session you specify. If you pass VI\_NULL for the **Instrument\_Handle** parameter, this function clears the error information only for the current execution thread.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetError**
ViStatus = niDMM\_GetError(ViSession Instrument\_Handle, ViStatus \*Error Code, ViInt32 Buffer\_Size, ViChar Description[])
## **Purpose**
Returns the error information associated with the **Instrument\_Handle**. This function retrieves and then clears the error information for the session. If you leave the **Instrument\_Handle** unwired, this function retrieves and then clears the error information for the process.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Buffer\_Size|ViInt32|<p>Passes the number of bytes in the ViChar array you specify for the **Description** parameter. If the error description, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **Buffer\_Size** –1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the **Buffer\_Size** you must pass to get the entire value. </p><p>For example, if the value is "123456" and the **Buffer\_Size** is 4, the function places "123" into the buffer and returns 7. If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value. If you pass 0, you can pass VI\_NULL for the **Description** buffer parameter. The default value is None.</p>|
|*Output*|||
|Name|Type|Description|
|Error\_Code|ViStatus\*|Returns the **Error\_Code** for the session or execution thread. If you pass 0 for the **Buffer\_Size**, you can pass VI\_NULL for this parameter. |
|Description|ViChar[]|Returns the error **Description** for the IVI session or execution thread. If there is no **Description**, the function returns an empty string. The buffer must contain at least as many elements as the value you specify with the **Buffer\_Size** parameter. If you pass 0 for the **Buffer\_Size**, you can pass VI\_NULL for this parameter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetErrorMessage**
ViStatus = niDMM\_GetErrorMessage (ViSession Instrument\_Handle, ViStatus Error\_Code, ViInt32 Buffer\_Size, ViChar Error\_Message[])
## **Purpose**
Returns the **Error\_Message** as a user-readable string for the provided **Error\_Code**. Calling this function with a **Buffer\_Size** of 0 returns the size needed for the **Error\_Message**.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. You can also use VI\_NULL if you do not have a valid **Instrument\_Handle**.|
|Error\_Code|ViStatus|The error code returned from the instrument for which you want to get a user-readable string. |
|Buffer\_Size|ViInt32|Specifies the number of bytes allocated for the **Error\_Message** ViChar array. If the error description that this function returns (including terminating NULL byte) is larger than you indicated in **Buffer\_Size**, the error description will be truncated to fit. If you pass 0 for **Buffer\_Size**, the function returns the buffer size needed for **Error\_Message**.|
|*Output*|||
|Name|Type|Description|
|Error\_Message|ViChar[]|Contains the error information formatted into a user-readable string. The buffer must contain at least as many elements as the value you specify with the **Buffer\_Size** parameter. If you pass 0 for **Buffer\_Size**, you can pass VI\_NULL for this parameter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. If the **Buffer\_Size** parameter is 0, the buffer size needed for **Error\_Message** is returned.|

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

# **niDMM\_LockSession**
ViStatus = niDMM\_LockSession(ViSession Instrument\_Handle, ViBoolean \*Caller\_Has\_Lock)
## **Purpose**
This function obtains a multithread lock on the instrument session. Before it does so, it waits until all other execution threads have released their locks on the instrument session.

Other threads might have obtained a lock on this session in the following ways: 

- The user application called this function.
- A call to the instrument driver locked the session.
- A call to the IVI Library locked the session.

After your call to this function returns successfully, no other threads can access the instrument session until you call niDMM_UnlockSession. 

Use this function and niDMM_UnlockSession around a sequence of calls to instrument driver functions if you require that the instrument retain its settings through the end of the sequence. You can safely make nested calls to this function within the same thread.

To completely unlock the session, you must balance each call to this function with a call to niDMM_UnlockSession. If, however, you use the **Caller\_Has\_Lock** parameter in all calls to this function and niDMM_UnlockSession within a function, the IVI Library locks the session only once within the function regardless of the number of calls you make to this function. This feature allows you to call niDMM_UnlockSession just once at the end of the function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Caller\_Has\_Lock|ViBoolean\*|<p>This parameter serves as a convenience. If you do not want to use this parameter, pass VI\_NULL. Use this parameter in complex functions to keep track of whether you obtain a lock and, therefore, need to unlock the session. To use this parameter, complete the following steps: </p><p>1. Pass the address of a local ViBoolean variable. </p><p>2. In the declaration of the local variable, initialize it to VI\_FALSE (0). </p><p>3. Pass the address of the same local variable to any other calls you make to this function or niDMM_UnlockSession in the same function. </p><p>The parameter is an input/output parameter. This function and niDMM_UnlockSession, this function does not lock the session again. If the value is VI\_FALSE, this function obtains the lock and sets the value of the parameter to VI\_TRUE. </p><p>If the value is VI\_FALSE, niDMM_UnlockSession does not attempt to unlock the session. If the value is VI\_TRUE, niDMM_UnlockSession releases the lock and sets the value of the parameter to VI\_FALSE. Thus, you can, call niDMM_UnlockSession; </p><p>return error; </p><p>}</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_UnlockSession**
ViStatus = niDMM\_UnlockSession(ViSession Instrument\_Handle, ViBoolean \*Caller\_Has\_Lock)
## **Purpose**
This function releases a lock that you acquired on an instrument session using niDMM\_LockSession. Refer to niDMM_LockSession for additional information on session locks.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Caller\_Has\_Lock|ViBoolean\*|<p>This parameter serves as a convenience. If you do not want to use this parameter, pass VI\_NULL. </p><p>Use this parameter in complex functions to keep track of whether you obtain a lock and, therefore, need to unlock the session. </p><p>To use this parameter, complete the following steps:</p><p>1. Pass the address of a local ViBoolean variable. </p><p>2. In the declaration of the local variable, initialize it to VI\_FALSE (0). </p><p>3. Pass the address of the same local variable to any other calls you make to niDMM_LockSession or this function in the same function. </p><p>The parameter is an input/output parameter. niDMM_LockSession, niDMM_LockSession does not lock the session again. If the value is VI\_FALSE, niDMM_LockSession; </p><p>return error; </p><p>}</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetNextInterchangeWarning**
ViStatus = niDMM\_GetNextInterchangeWarning(ViSession Instrument\_Handle, ViInt32 Buffer\_Size, ViChar Interchange\_Warning[])
## **Purpose**
This function returns the interchangeability warnings associated with the IVI session. It retrieves and clears the oldest instance in which the class driver recorded an interchangeability warning. Interchangeability warnings indicate that using your application with a different instrument might cause different behavior.

The driver performs interchangeability checking when NIDMM_ATTR_INTERCHANGE_CHECK. The function returns an empty string in the **Interchange\_Warning** parameter if no interchangeability warnings remain for the session. In general, the instrument driver generates interchangeability warnings when an attribute that affects the behavior of the instrument is in a state that you did not specify.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Buffer\_Size|ViInt32|<p>Passes the number of bytes in the ViChar array you specify for the **Interchange\_Warning** parameter. If the next interchangeability warning string, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **Buffer\_Size** –1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. </p><p>For example, if the value is "123456" and the **Buffer\_Size** is 4, the function places "123" into the buffer and returns 7. If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value. If you pass 0, you can pass VI\_NULL for the **Interchange\_Warning** buffer parameter. The default value is None.</p>|
|*Output*|||
|Name|Type|Description|
|Interchange\_Warning|ViChar[]|Returns the next interchange warning for the IVI session. If there are no interchange warnings, the function returns an empty string. The buffer must contain at least as many elements as the value you specify with the **Buffer\_Size** parameter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ClearInterchangeWarnings**
ViStatus = niDMM\_ClearInterchangeWarnings(ViSession Instrument\_Handle)
## **Purpose**
Clears the list of current interchange warnings.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ResetInterchangeCheck**
ViStatus = niDMM\_ResetInterchangeCheck(ViSession Instrument\_Handle)
## **Purpose**
When developing a complex test system that consists of multiple test modules, it is generally a good idea to design the test modules so that they can run in any order. To do so requires ensuring that each test module completely configures the state of each instrument it uses.

If a particular test module does not completely configure the state of an instrument, the state of the instrument depends on the configuration from a previously executed test module. If you execute the test modules in a different order, the behavior of the instrument and therefore the entire test module is likely to change. This change in behavior is generally instrument specific and represents an interchangeability problem. You can use this function to test for such cases. After you call this function, the interchangeability checking algorithms in NI-DMM ignore all previous configuration operations. By calling this function at the beginning of a test module, you can determine whether the test module has dependencies on the operation of previously executed test modules.

This function does not clear the interchangeability warnings from the list of previously recorded interchangeability warnings. If you want to guarantee that niDMM_GetNextInterchangeWarning only returns those interchangeability warnings that are generated after calling this function, you must clear the list of interchangeability warnings. You can clear the interchangeability warnings list by repeatedly calling niDMM_GetNextInterchangeWarning until no more interchangeability warnings are returned. If you are not interested in the content of those warnings, you can call niDMM_ClearInterchangeWarnings.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetNextCoercionRecord**
ViStatus = niDMM\_GetNextCoercionRecord(ViSession Instrument\_Handle, ViInt32 Buffer\_Size, ViChar Coercion\_Record[])
## **Purpose**
This function returns the coercion information associated with the IVI session, and it retrieves and clears the oldest instance in which NI-DMM coerced a value you specified to another value.

If you set NIDMM_ATTR_RECORD_COERCIONS, NI-DMM keeps a list of all coercions it makes on ViInt32 or ViReal64 values that you pass to NI-DMM functions. Use this function to retrieve information from that list.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Buffer\_Size|ViInt32|<p>Passes the number of bytes in the ViChar array you specify for the **Coercion\_Record** parameter. If the next coercion record string, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **Buffer\_Size** – 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. </p><p>For example, if the value is "123456" and the **Buffer\_Size** is 4, the function places "123" into the buffer and returns 7. If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value. </p><p>If you pass 0, you can pass VI\_NULL for the **Coercion\_Record** buffer parameter.</p><p>The default value is None.</p>|
|*Output*|||
|Name|Type|Description|
|Coercion\_Record|ViChar[]|<p>Returns the next **Coercion\_Record** for the IVI session. </p><p>If there are no coercions records, the function returns an empty string. The buffer must contain at least as many elements as the value you specify with the **Buffer\_Size** parameter.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM_4022Control**
ViStatus = niDMM_4022Control(ViString  resourceName, ViInt32 configuration)
## **Purpose**
Configures the NI 4022 Guard and Current Amplifier module.
Supported Devices: NI PXI-4022

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|ViString|Contains the Resource_Name of the device to initialize. The Resource_Name is assigned in Measurement & Automation Explorer (MAX). Refer to Related Documentation for the NI Digital Multimeters Getting Started Guide for more information about configuring and testing the DMM in MAX. Refer **Valid Syntax** below.|
|configuration|ViInt32|Configuration specifies the operating mode of the Guard and Current Amplifier module. The driver by default sets the module to operate as a guard output.

## Valid Syntax
- NI-DAQmx name
- DAQ::NI-DAQmx name[::INSTR]
- DAQ::Traditional NI-DAQ device number[::INSTR]
- IVI logical name

**Caution**  All IVI names for the Resource_Name, such as logical names or virtual names, are case-sensitive. If you use logical names, driver session names, or virtual names in your program, you must make sure that the name you use matches the name in the IVI Configuration Store file exactly, without any variations in the case of the characters in the name.

## Configurations

|Operating Mode|Behavior|
| :- | :- |
|NIDMM_4022_CONFIG_GUARD| Enables the internal amplifier to be a unity gain buffer for performing 6-wire guarded measurements.|
|NIDMM_4022_CONFIG_CURRENT_100_NANOAMP| Enables the low current amplifier and applies a gain of 1E8 V/A.|
|NIDMM_4022_CONFIG_CURRENT_10_MICROAMP| Enables the low current amplifier and applies a gain of 1E6 V/A.|
|NIDMM_4022_CONFIG_CURRENT_1_MILLIAMP| Enables the low current amplifier and applies a gain of 1E4 V/A.|
|NIDMM_4022_CONFIG_DISCONNECT_AGND| When one of the current amplification ranges is selected, the +INPUT of the amplifier is tied to analog ground. This is the default case. This default configuration can be overridden by selecting this option to disconnect the +INPUT, and allow the user to provide an external reference. Calling one of the current amplification ranges after calling this VI will reconnect the +INPUT to analog ground.|

## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the Status of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|
