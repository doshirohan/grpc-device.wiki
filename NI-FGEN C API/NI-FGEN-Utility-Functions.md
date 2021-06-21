# Utility Functions
  - [**niFgen\_GetHardwareState**](#niFgen_GetHardwareState)
  - [**niFgen\_WaitUntilDone**](#niFgen_WaitUntilDone)
  - [**niFgen\_IsDone**](#niFgen_IsDone)
  - [**niFgen\_ResetWithDefaults**](#niFgen_ResetWithDefaults)
  - [**niFgen\_ResetDevice**](#niFgen_ResetDevice)
  - [**niFgen\_Disable**](#niFgen_Disable)
  - [**niFgen\_self\_test**](#niFgen_self_test)
  - [**niFgen\_revision\_query**](#niFgen_revision_query)
  - [**niFgen\_GetNextCoercionRecord**](#niFgen_GetNextCoercionRecord)
  - [**niFgen\_LockSession**](#niFgen_LockSession)
  - [**niFgen\_UnlockSession**](#niFgen_UnlockSession)
  - [**niFgen\_Commit**](#niFgen_Commit)
  - [**niFgen\_reset**](#niFgen_reset)
# **niFgen\_Commit**
ViStatus niFgen\_Commit (ViSession vi);
## **Purpose**
Causes a transition to the Committed state. This function verifies attribute values, reserves the device, and commits the attribute values to the device. If the attribute values are all valid, NI-FGEN sets the device hardware configuration to match the session configuration. This function does not support the NI 5401/5404/5411/5431 signal generators. 

In the Committed state, you can load waveforms, scripts, and sequences into memory. If any attributes are changed, NI-FGEN implicitly transitions back to the Idle state, where you can program all session properties before applying them to the device. This function has no effect if the device is already in the Committed or Generating state and returns a successful status value.

Calling this VI before the niFgen Initiate Generation VI is optional but has the following benefits:

- Routes are committed, so signals are exported or imported.
- Any Reference Clock and external clock circuits are phase-locked.
- A subsequent niFgen_InitiateGeneration function can run faster because the device is already configured.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call theniFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_reset**
ViStatus niFgen\_reset (ViSession vi);
## **Purpose**
Resets the instrument to a known state. This function aborts the generation, clears all routes, and resets session attributes to the default values. This function does not, however, commit the session properties or configure the device hardware to its default state. 

**Note:**  For the NI 5401/5404/5411/5431, this function exhibits the same behavior as the niFgen_ResetDevice function.

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call theniFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_GetHardwareState**
ViStatus niFgen\_GetHardwareState (ViSession vi, ViInt32\* state);
## **Purpose**
Returns the current hardware state of the device and, if the device is in the hardware error state, the current hardware error. 

**Note:**   Hardware states do not necessarily correspond to NI-FGEN states.

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|state|ViInt32\*|<p>Returns the hardware state of the signal generator.</p><p>**Defined Values**</p>|

|NIFGEN\_VAL\_IDLE|The device is in the Idle state.|
| :- | :- |
|NIFGEN\_VAL\_WAITING\_FOR\_START\_TRIGGER|The device is waiting for Start Trigger.|
|NIFGEN\_VAL\_RUNNING|The device is in the Running state.|
|NIFGEN\_VAL\_DONE|The generation has completed successfully.|
|NIFGEN\_VAL\_HARDWARE\_ERROR|There is a hardware error.|

## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call theniFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_WaitUntilDone**
ViStatus niFgen\_WaitUntilDone (ViSession vi, ViInt32 maxtime);
## **Purpose**
Waits until the device is done generating or until the maximum time has expired.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|maxTime|ViInt32|Specifies the timeout value in milliseconds.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call theniFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_IsDone**
ViStatus niFgen\_IsDone (ViSession vi, ViBoolean\* done);
## **Purpose**
Determines whether the current generation is complete. This function sets the **done** parameter to VI\_TRUE if the session is in the Idle or Committed states.

**Note:**  NI-FGEN only reports the **done** parameter as VI\_TRUE after the current generation is complete in Single trigger mode.

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|done|ViBoolean\*|<p>Returns information about the completion of waveform generation. </p><p>**Defined Values**</p>|

|VI\_TRUE|Generation is complete.|
| :- | :- |
|VI\_FALSE|Generation is not complete.|


## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call theniFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_ResetWithDefaults**
ViStatus niFgen\_ResetWithDefaults (ViSession vi);
## **Purpose**
Resets the instrument and reapplies initial user–specified settings from the logical name that was used to initialize the session. If the session was created without a logical name, this function is equivalent to the niFgen_reset function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call theniFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_ResetDevice**
ViStatus niFgen\_ResetDevice (ViSession vi);
## **Purpose**
Performs a hard reset on the device. Generation is stopped, all routes are released, external bidirectional terminals are tristated, FPGAs are reset, hardware is configured to its default state, and all session attributes are reset to their default states.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call theniFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_Disable**
ViStatus niFgen\_Disable (ViSession vi);
## **Purpose**
Places the instrument in a quiescent state where it has minimal or no impact on the system to which it is connected. The analog output and all exported signals are disabled. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call theniFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_self\_test**
ViStatus niFgen\_self\_test (ViSession vi, ViInt16\* selfTestResult, ViChar[] selfTestMessage);
## **Purpose**
Runs the instrument self-test routine and returns the test result(s).

**Note:**  When used on some signal generators, the device is reset after the niFgen\_self\_test function runs. If you use the niFgen\_self\_test function, your device may not be in its previously configured state after the function runs. 

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|selfTestResult|ViInt16|Contains the value returned from the instrument self-test. A value of 0 indicates success. |

|**Self-Test Code** |**Description**|
| :-: | :-: |
|0|Passed self-test|
|1|Self-test failed|

|Name|Type|Description|
| :- | :- | :- |
|selfTestMessage|ViChar[]|<p>Returns the self-test response string from the instrument. </p><p>You must pass a ViChar array with at least 256 bytes.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call theniFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_revision\_query**
ViStatus niFgen\_revision\_query (ViSession vi, ViChar[] instrumentDriverRevision, ViChar[] firmwareRevision);
## **Purpose**
Returns the revision numbers of the NI-FGEN and instrument firmware.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|instrumentDriverRevision|ViChar[]|<p>Returns the NI-FGEN software revision numbers in the form of a string. </p><p>You must pass a ViChar array with at least 256 bytes.</p>|
|firmwareRevision|ViChar[]|<p>Returns the instrument firmware revision numbers in the form of a string. </p><p>You must pass a ViChar array with at least 256 bytes.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call theniFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_GetNextCoercionRecord**
ViStatus niFgen\_GetNextCoercionRecord (ViSession vi, ViInt32 bufferSize, ViChar[] coercionRecord);
## **Purpose**
Returns the coercion information associated with the IVI session. This function retrieves and clears the oldest instance in which the NI-FGEN coerced a value you specified to another value.

If you set the NIFGEN_ATTR_RECORD_COERCIONS attribute to VI\_TRUE, NI-FGEN keeps a list of all coercions it makes on ViInt32 or ViReal64 values that you pass to NI-FGEN functions. You use this function to retrieve information from that list.

If the next coercion record string, including the terminating NUL byte, contains more bytes than you indicate in this parameter, the function copies **bufferSize** – 1 bytes into the buffer, places an ASCII NUL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is 123456 and **bufferSize** is 4, the function places 123 into the buffer and returns 7.

If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value.

If you pass 0, you can pass VI\_NULL for the **coercionRecord** buffer parameter.

The function returns an empty string in the **coercionRecord** parameter if no coercion records remain for the session.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|bufferSize|ViInt32|<p>Specifies the number of bytes in the ViChar array you specify for the **coercionRecord** parameter. </p><p>If the next coercion record string, including the terminating NUL byte, contains more bytes than you indicate in this parameter, the function copies **bufferSize** – 1 bytes into the buffer, places an ASCII NUL byte at the end of the buffer, and returns the buffer size that you must pass to get the entire value. For example, if the value is 123456 and the buffer size is 4, the function places 123 into the buffer and returns 7.</p><p>If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value.</p><p>If you pass 0, you can pass VI\_NULL for the **coercionRecord** buffer parameter.</p><p>**Default Value**: None </p>|
|*Output*|||
|Name|Type|Description|
|coercionRecord|ViChar[]|<p>Returns the next coercion record for the IVI session. If there are no coercion records, the function returns an empty string. </p><p>The buffer must contain at least as many elements as the value you specify with the **bufferSize** parameter. If the next coercion record string, including the terminating NUL byte, contains more bytes than you indicate with the **bufferSize** parameter, the function copies **bufferSize** – 1 bytes into the buffer, places an ASCII NUL byte at the end of the buffer, and returns the buffer size that you must pass to get the entire value. For example, if the value is "123456" and **bufferSize** is 4, the function places "123" into the buffer and returns 7.</p><p>This parameter returns an empty string if no coercion records remain for the session.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call niFgen_error_message. To obtain additional information about the error condition, call niFgen_GetError. To clear the error information from NI-FGEN, call niFgen_ClearError. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_LockSession**
ViStatus niFgen\_LockSession (ViSession vi, ViBoolean\* callerHasLock);
## **Purpose**
Obtains a multithread lock on the instrument session. Before it does so, this function waits until all other execution threads have released their locks on the instrument session. 

Other threads might have obtained a lock on this session in the following ways:

- Your application called the niFgen\_LockSession function.
- A call to the NI-FGEN locked the session.
- A call to the IVI Engine locked the session.

After your call to the niFgen\_LockSession function returns successfully, no other threads can access the instrument session until you call the niFgen_UnlockSession function.

Use the niFgen\_LockSession function and the niFgen\_UnlockSession function around a sequence of calls to NI-FGEN functions if you require that the instrument retain its settings through the end of the sequence.

You can safely make nested calls to the niFgen\_LockSession function within the same thread. To completely unlock the session, you must balance each call to the niFgen\_LockSession function with a call to the niFgen\_UnlockSession function. If, however, you use the **callerHasLock** parameter in all calls to the niFgen\_LockSession function and the niFgen\_UnlockSession function within a function, the IVI Engine locks the session only once within the function regardless of the number of calls you make to the niFgen\_LockSession function. This configuration allows you to call the niFgen\_UnlockSession function just once at the end of the function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|callerHasLock|ViBoolean\*|<p>Keeps track of whether you obtained a lock and therefore need to unlock the session. Pass the address of a local ViBoolean variable. In the declaration of the local variable, initialize it to VI\_FALSE. Pass the address of the same local variable to any other calls you make to the niFgen\_LockSession function or the niFgen_UnlockSession function in the same function. </p><p>This parameter serves as a convenience. If you do not want to use this parameter, pass VI\_NULL.</p><p>This parameter is an input/output parameter. The niFgen\_LockSession function and the niFgen\_UnlockSession function each inspect the current value and take the following actions:</p><p>- If the value is VI\_TRUE, the niFgen\_LockSession function does not lock the session again. If the value is VI\_FALSE, the niFgen\_LockSession function obtains the lock and sets the value of the parameter to VI\_TRUE.</p><p>- If the value is VI\_FALSE, the niFgen\_UnlockSession function does not attempt to unlock the session. If the value is VI\_TRUE, the niFgen\_UnlockSession function releases the lock and sets the value of the parameter to VI\_FALSE.</p><p>Thus, you can call the niFgen\_UnlockSession function at the end of your function without worrying about whether you actually have the lock.</p><p>Example:</p><p>ViStatus TestFunc (ViSession vi, ViInt32 flags)<br>{ </p><p>ViStatus error = VI\_SUCCESS;<br>ViBoolean haveLock = VI\_FALSE;<br><br>if (flags & BIT\_1)<br>{</p><p>viCheckErr( niFgen\_LockSession(vi, &haveLock));<br>viCheckErr( TakeAction1(vi));<br>if (flags & BIT\_2)<br>{</p><p>viCheckErr( niFgen\_UnlockSession(vi, &haveLock));<br>viCheckErr( TakeAction2(vi));<br>viCheckErr( niFgen\_LockSession(vi, &haveLock);</p><p>}<br>if (flags & BIT\_3)</p><p>viCheckErr( TakeAction3(vi));</p><p>}</p><p>Error:</p><p></p><p>/\*<br>At this point, you cannot really be sure that <br>you have the lock. Fortunately, the haveLock <br>variable takes care of that for you. <br>\*/<br>niFgen\_UnlockSession(vi, &haveLock);<br>return error;</p><p>}</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call theniFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_UnlockSession**
ViStatus niFgen\_UnlockSession (ViSession vi, ViBoolean\* callerHasLock);
## **Purpose**
Releases a lock that you acquired on an instrument session using the niFgen_LockSession function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|callerHasLock|ViBoolean\*|<p>Keeps track of whether you obtain a lock and therefore need to unlock the session. </p><p>This parameter serves as a convenience. If you do not want to use this parameter, pass VI\_NULL.</p><p>Pass the address of a local ViBoolean variable. In the declaration of the local variable, initialize it to VI\_FALSE. Pass the address of the same local variable to any other calls you make to the niFgen_LockSession function or the niFgen\_UnlockSession function in the same function.</p><p>The parameter is an input/output parameter. The niFgen\_LockSession function and the niFgen\_UnlockSession function each inspect the current value and take the following actions:</p><p>- If the value is VI\_TRUE, the niFgen\_LockSession function does not lock the session again. If the value is VI\_FALSE, the niFgen\_LockSession function obtains the lock and sets the value of the parameter to VI\_TRUE.</p><p>- If the value is VI\_FALSE, the niFgen\_UnlockSession function does not attempt to unlock the session. If the value is VI\_TRUE, the niFgen\_UnlockSession function releases the lock and sets the value of the parameter to VI\_FALSE.</p><p>Thus, you can, call the niFgen\_UnlockSession function at the end of your function without worrying about whether you actually have the lock.</p><p>Example:</p><p>ViStatus TestFunc (ViSession vi, ViInt32 flags)<br>{ </p><p>ViStatus error = VI\_SUCCESS;<br>ViBoolean haveLock = VI\_FALSE;<br><br>if (flags & BIT\_1)<br>{</p><p>viCheckErr(niFgen\_LockSession(vi, &haveLock));<br>viCheckErr( TakeAction1(vi));<br>if (flags & BIT\_2)<br>{</p><p>viCheckErr( niFgen\_UnlockSession(vi, &haveLock));<br>viCheckErr( TakeAction2(vi));<br>viCheckErr( niFgen\_LockSession(vi, &haveLock);</p><p>}<br>if (flags & BIT\_3)</p><p>viCheckErr( TakeAction3(vi));</p><p>}</p><p>Error:</p><p></p><p>/\*<br>At this point, you cannot really be sure that <br>you have the lock. Fortunately, the haveLock <br>variable takes care of that for you. <br>\*/<br>niFgen\_UnlockSession(vi, &haveLock);<br>return error;</p><p>}</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call theniFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


