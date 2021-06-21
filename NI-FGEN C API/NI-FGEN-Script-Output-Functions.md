# Script Output Functions
  - [**niFgen\_AllocateNamedWaveform**](#niFgen_AllocateNamedWaveform)
  - [**niFgen\_SetNamedWaveformNextWritePosition**](#niFgen_SetNamedWaveformNextWritePosition)
  - [**niFgen\_WriteNamedWaveformF64**](#niFgen_WriteNamedWaveformF64)
  - [**niFgen\_WriteNamedWaveformI16**](#niFgen_WriteNamedWaveformI16)
  - [**niFgen\_WriteNamedWaveformComplexF64**](#niFgen_WriteNamedWaveformComplexF64)
  - [**niFgen\_WriteNamedComplexWaveformI16**](#niFgen_WriteNamedComplexWaveformI16)
  - [**niFgen\_DeleteNamedWaveform**](#niFgen_DeleteNamedWaveform)
  - [**niFgen\_WriteScript**](#niFgen_WriteScript)
  - [**niFgen\_DeleteScript**](#niFgen_DeleteScript)
# **niFgen\_AllocateNamedWaveform**
ViStatus niFgen\_AllocateNamedWaveform (ViSession vi, ViConstString channelName, ViConstString waveformName, ViInt32 waveformSize);
## **Purpose**
Specifies the size of a named waveform up front so that it can be allocated in onboard memory before loading the associated data. Data can then be loaded in smaller blocks with the niFgen Write (Binary16) Waveform functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel name for which you want to allocate the named waveform. </p><p>**Default Value**: "0"</p>|
|waveformName|ViConstString|Specifies the name to associate with the allocated waveform.|
|waveformSize|ViInt32|<p>Specifies the size of the waveform to allocate in samples. </p><p>**Default Value**: "4096"</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_SetNamedWaveformNextWritePosition**
ViStatus niFgen\_SetNamedWaveformNextWritePosition (ViSession vi, ViConstString channelName, ViConstString waveformName, ViInt32 relativeto, ViInt32 offset);
## **Purpose**
Sets the position in the waveform to which data is written at the next write. This function allows you to write to arbitrary locations within the waveform. These settings apply only to the next write to the waveform specified by the **waveformHandle** parameter. Subsequent writes to that waveform begin where the last write left off, unless this function is called again. The **waveformHandle** passed in must have been created with a call to one of the following functions:

- niFgen_AllocateWaveform
- niFgen_CreateWaveformF64
- niFgen_CreateWaveformI16
- niFgen_CreateWaveformFromFileI16
- niFgen_CreateWaveformFromFileF64
- niFgen_CreateWaveformFromFileHWS
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel onto which the waveform data should be loaded. </p><p>**Default Value**: "0"</p>|
|waveformName|ViConstString|Specifies the name to associate with the allocated waveform.|
|relativeTo|ViInt32|<p>Specifies the reference position in the waveform. This position and **offset** together determine where to start loading data into the waveform. </p><p>**Defined Values**</p>|

|NIFGEN\_VAL\_WAVEFORM\_POSITION\_START (0) |Use the start of the waveform as the reference position.|
| :- | :- |
|NIFGEN\_VAL\_WAVEFORM\_POSITION\_CURRENT (1)|Use the current position within the waveform as the reference position.|

|Name|Type|Description|
| :- | :- | :- |
|offset|ViInt32|Specifies the offset from the **relativeTo** parameter at which to start loading the data into the waveform. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_WriteNamedWaveformF64**
ViStatus niFgen\_WriteNamedWaveformF64 (ViSession vi, ViConstString channelName, ViConstString waveformName, ViInt32 size, ViReal64[] data);
## **Purpose**
Writes floating-point data to the waveform in onboard memory. The waveform handle passed in must have been created by a call to the niFgen_AllocateWaveform function or to one of the following niFgen Create Waveform functions: 

- niFgen_CreateWaveformF64
- niFgen_CreateWaveformI16
- niFgen_CreateWaveformFromFileI16
- niFgen_CreateWaveformFromFileF64
- niFgen_CreateWaveformFromFileHWS

By default, the subsequent call to the niFgen\_WriteNamedWaveformF64 function continues writing data from the position of the last sample written. You can set the write position and offset by calling the niFgen_SetNamedWaveformNextWritePosition function. If streaming is enabled, you can write more data than the allocated waveform size in onboard memory. Refer to the Streaming topic for more information about streaming data.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel onto which the waveform data should be loaded. </p><p>**Default Value**: "0"</p>|
|waveformName|ViConstString|Specifies the name to associate with the allocated waveform.|
|size|ViInt32|<p>Specifies the number of samples to load into the waveform. </p><p>**Default Value**: 0</p>|
|data|ViReal64 []|Specifies the array of data to load into the waveform. The array must have at least as many elements as the value in **size**.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_WriteNamedWaveformI16**
ViStatus niFgen\_WriteNamedWaveformI16 (ViSession vi, ViConstString channelName, ViConstString waveformName, ViInt32 size, ViInt16[] data);
## **Purpose**
Writes binary data to the named waveform in onboard memory. 

By default, the subsequent call to the niFgen\_WriteNamedWaveformI16 function continues writing data from the position of the last sample written. You can set the write position and offset by calling the niFgen_SetNamedWaveformNextWritePosition function. If streaming is enabled, you can write more data than the allocated waveform size in onboard memory. Refer to the Streaming topic for more information about streaming data.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel onto which the waveform data should be loaded. </p><p>**Default Value**: "0"</p>|
|waveformName|ViConstString|Specifies the name to associate with the allocated waveform.|
|size|ViInt32|<p>Specifies the number of samples to load into the waveform. </p><p>**Default Value**: 0</p>|
|data|ViInt16 []|Specifies the array of data to load into the waveform. The array must have at least as many elements as the value in **size**.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_WriteNamedWaveformComplexF64**
ViStatus niFgen\_WriteNamedWaveformComplexF64 (ViSession vi, ViConstString channelName, ViConstString waveformName, ViInt32 size, NIComplexNumber[] data);
## **Purpose**
Writes complex floating–point data to the named waveform in onboard memory on devices with the NIFGEN_ATTRIBUTE_OSP_ENABLED attribute set to VI\_TRUE and the NIFGEN_ATTRIBUTE_OSP_DATA_PROCESSING_MODE attribute set to NIFGEN\_VAL\_OSP\_COMPLEX. The waveform handle passed in must have been created by a call to the niFgen_AllocateWaveform function or to one of the following niFgen Create Waveform functions:

- niFgen_CreateWaveformF64
- niFgen_CreateWaveformI16
- niFgen_CreateWaveformFromFileI16
- niFgen_CreateWaveformFromFileF64
- niFgen_CreateWaveformFromFileHWS

By default, the subsequent call to the niFgen\_WriteNamedWaveformComplexF64 function continues writing data from the position of the last sample written. You can set the write position and offset by calling the niFgen_SetNamedWaveformNextWritePosition function. If streaming is enabled, you can write more data than the allocated waveform size in onboard memory. Refer to the Streaming topic for more information about streaming data.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel onto which the waveform data should be loaded. </p><p>**Default Value**: "0"</p>|
|waveformName|ViConstString|Specifies the name to associate with the allocated waveform.|
|size|ViInt32|<p>Specifies the number of samples to load into the waveform. </p><p>**Default Value**: 0</p>|
|data|NIComplexNumber []|Specifies the array of data to load into the waveform. The array must have at least as many elements as the value in **size**.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_WriteNamedComplexWaveformI16**
ViStatus niFgen\_WriteNamedComplexWaveformI16 (ViSession vi, ViConstString channelName, ViConstString waveformName, ViInt32 size, NIComplexI16[] data);
## **Purpose**
Writes complex binary data to the named waveform in onboard memory on devices with the NIFGEN_ATTRIBUTE_OSP_ENABLED attribute set to VI\_TRUE and the NIFGEN_ATTRIBUTE_OSP_DATA_PROCESSING_MODE attribute set to NIFGEN\_VAL\_OSP\_COMPLEX. The waveform handle passed in must have been created by a call to the niFgen_AllocateWaveform function or to one of the following niFgen Create Waveform functions: 

- niFgen_CreateWaveformF64
- niFgen_CreateWaveformI16
- niFgen_CreateWaveformFromFileI16
- niFgen_CreateWaveformFromFileF64
- niFgen_CreateWaveformFromFileHWS

By default, the subsequent call to the niFgen\_WriteNamedWaveformComplexi16 function continues writing data from the position of the last sample written. You can set the write position and offset by calling the niFgen_SetNamedWaveformNextWritePosition function. If streaming is enabled, you can write more data than the allocated waveform size in onboard memory. Refer to the Streaming topic for more information about streaming data.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel onto which the waveform data should be loaded. </p><p>**Default Value**: "0"</p>|
|waveformName|ViConstString|Specifies the name to associate with the allocated waveform.|
|size|ViInt32|<p>Specifies the number of samples to load into the waveform. </p><p>**Default Value**: 0</p>|
|data|NIComplexI16 []|Specifies the array of data to load into the waveform. The array must have at least as many elements as the value in **size**.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_DeleteNamedWaveform**
ViStatus niFgen\_DeleteNamedWaveform (ViSession vi, ViConstString channelName, ViConstString waveformName);
## **Purpose**
Removes a previously created arbitrary waveform from the signal generator memory and invalidates the waveform handle. 

**Note:**  The signal generator must not be in the Generating state when you call this function.

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel onto which the named waveform is loaded. </p><p>**Default Value**: "0"</p>|
|waveformName|ViConstString|Specifies the name to associate with the allocated waveform.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_WriteScript**
ViStatus niFgen\_WriteScript (ViSession vi, ViConstString channelName, ViConstString script);
## **Purpose**
Writes a string containing one or more scripts that govern the generation of waveforms.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel on which the script is loaded. </p><p>**Default Value**: "0"</p>|
|script|ViConstString|Contains the text of the script you want to use for your generation operation. Refer to Scripting Instructions for more information about writing scripts.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_DeleteScript**
ViStatus niFgen\_DeleteScript (ViSession vi, ViConstString channelName, ViConstString scriptName);
## **Purpose**
Deletes the specified script from onboard memory.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the channel onto which the script is loaded. </p><p>**Default Value**: "0"</p>|
|scriptName|ViConstString|Specifies the name of the script you want to delete. The script name appears in the text of the script following the script keyword.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


