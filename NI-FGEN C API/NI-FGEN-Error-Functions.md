# Error Functions
  - [**niFgen\_error\_query**](#niFgen_error_query)
  - [**niFgen\_ErrorHandler**](#niFgen_ErrorHandler)
  - [**niFgen\_error\_message**](#niFgen_error_message)
  - [**niFgen\_GetError**](#niFgen_GetError)
  - [**niFgen\_ClearError**](#niFgen_ClearError)
# **niFgen\_error\_query**
ViStatus niFgen\_error\_query (ViSession vi, ViInt32\* errorCode, ViChar[] Error\_Message);
## **Purpose**
Reads an error code and a message from the instrument error queue.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|errorCode|ViInt32\*|Returns the error code read from the instrument error queue. |
|errorMessage|ViChar[]|<p>Returns the error message string read from the instrument error message queue. </p><p>You must pass a ViChar array with at least 256 bytes.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_ErrorHandler**
ViStatus niFgen\_ErrorHandler (ViSession vi, ViStatus errorCode, ViChar[] errorMessage);
## **Purpose**
Converts a status code returned by an NI-FGEN function into a user-readable string and returns any error elaborations.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|<p>Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions functions and identifies a particular instrument session. </p><p>You can pass VI\_NULL for this parameter. Passing VI\_NULL is useful when one of the initialize functions fails.</p><p>**Default Value**: VI\_NULL</p>|
|errorCode|ViStatus|<p>Specifies the **status** parameter that is returned from any of the NI-FGEN functions. </p><p>**Default Value**: 0 (VI\_SUCCESS)</p>|
|*Output*|||
|Name|Type|Description|
|errorMessage|ViChar[]|<p>Returns the error message string read from the instrument error message queue. </p><p>You must pass a ViChar array with at least 256 bytes.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_error\_message**
ViStatus niFgen\_error\_message (ViSession vi, ViStatus errorCode, ViChar[] Error\_Message);
## **Purpose**
Converts a status code returned by an NI-FGEN function into a user-readable string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|<p>Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions functions and identifies a particular instrument session. </p><p>You can pass VI\_NULL for this parameter. Passing VI\_NULL is useful when one of the initialize functions fails.</p><p>**Default Value**: VI\_NULL</p>|
|errorCode|ViStatus|<p>Specifies the **status** parameter that is returned from any of the NI-FGEN functions. </p><p>**Default Value**: 0 (VI\_SUCCESS)</p>|
|*Output*|||
|Name|Type|Description|
|errorMessage|ViChar[]|<p>Returns the error message string read from the instrument error message queue. </p><p>You must pass a ViChar array with at least 256 bytes.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_GetError**
ViStatus niFgen\_GetError (ViSession vi, ViStatus\* errorCode, ViInt32 errorDescriptionBufferSize, ViChar[] errorDescription);
## **Purpose**
Returns the error information associated with an IVI session or with the current execution thread. If you specify a valid IVI session for the **vi** parameter, this function retrieves and then clears the error information for the session. If you pass VI\_NULL for the **vi** parameter, this function retrieves and then clears the error information for the current execution thread. 

The IVI Engine also maintains this error information separately for each thread. This feature is useful if you do not have a session handle to pass to the niFgen\_GetError or niFgen_ClearError functions. This situation occurs when a call to the niFgen_init, niFgen_InitWithOptions function fails.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|<p>Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions functions and identifies a particular instrument session. </p><p>You can pass VI\_NULL for this parameter. Passing VI\_NULL is useful when one of the initialize functions fail.</p><p>**Default Value**: VI\_NULL</p>|
|errorDescriptionBufferSize|ViInt32|<p>Specifies the size of the **errorDescription** array. </p><p>You can determine the array size needed to store the entire error description by setting this parameter to 0. The function then ignores the **errorDescription** buffer, which may be set to VI\_NULL, and gives as its return value the required buffer size. You can then call the function a second time using the correct buffer size.</p>|
|*Output*|||
|Name|Type|Description|
|errorCode|ViStatus\*|<p>The error code for the session or execution thread. </p><p>A value of VI\_SUCCESS (0) indicates that no error occurred. A positive value indicates a warning. A negative value indicates an error. </p><p>You can call niFgen_error_message to get a text description of the value.</p><p>If you are not interested in this value, you can pass VI\_NULL.</p>|
|errorDescription|ViChar[]|<p>The error description string for the session or execution thread. If the error code is nonzero, the description string can further describe the error or warning condition. </p><p>If you are not interested in this value, you can pass VI\_NULL. Otherwise, you must pass a ViChar array of a size specified with the **errorDescriptionBufferSize** parameter.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_ClearError**
ViStatus niFgen\_ClearError (ViSession vi);
## **Purpose**
Clears the error information for the current execution thread and the IVI session you specify. If you pass VI\_NULL for the **vi** parameter, this function clears the error information only for the current execution thread. 

This function sets the error code to VI\_SUCCESS (0), and sets the error description string to "" (empty string).

The IVI Engine also maintains this error information separately for each thread. This feature is useful if you do not have a session handle to pass to the niFgen_ClearError or the niFgen_GetError function. This situation occurs when a call to the niFgen_init, niFgen_InitWithOptions function fails.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



