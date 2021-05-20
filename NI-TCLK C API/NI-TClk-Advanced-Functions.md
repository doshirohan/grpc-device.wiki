# Advanced Functions
  - [**niTClk\_IsDone**](#niTClk_IsDone)
  - [**niTClk\_SetupForSyncPulseSenderSynchronize**](#niTClk_SetupForSyncPulseSenderSynchronize)
  - [**niTClk\_SynchronizeToSyncPulseSender**](#niTClk_SynchronizeToSyncPulseSender)
  - [**niTClk\_FinishSyncPulseSenderSynchronize**](#niTClk_FinishSyncPulseSenderSynchronize)
# **niTClk\_IsDone**
## **Specific Function** 
ViStatus niTClk\_IsDone (ViUInt32 sessionCount, ViSession sessions [], ViBoolean \*done);
## **Purpose**
Reports the progress of the acquisitions and/or generations, corresponding to the sessions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name |Type |Description |
|**sessionCount**|ViUInt32 |Specifies the number of elements in the **sessions** array. |
|**sessions**|ViSession [] |Specifies the array of session references that are being synchronized. Obtain session references from the instrument driver by using the *<driver name>* Get Session Reference function, where *<driver name>* is the name of the instrument driver. Example: niScope\_GetSessionReference. |
|*Output*|||
|**done**|ViBoolean\*|Indicates whether the operation is done. The operation is done when each session has completed without any errors, or when any one of the sessions reports an error. |
## Return Value
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.
# **niTClk\_SetupForSyncPulseSenderSynchronize**
ViStatus \_VI\_FUNC niTClk\_SetupForSyncPulseSenderSynchronize (ViUInt32 sessionCount, ViSession sessions[], ViReal64 minTime); 
## **Purpose**
Configures the TClks on all the devices and prepares the Sync Pulse Sender for synchronization. 
## **Parameters**

|*Input*|
| :- |


|Name |Type |Description |
| :- | :- | :- |
|**sessionCount**|ViUInt32 |Specifies the number of elements in the sessions array. |
|**sessions**|ViSession [] |Specifies the array of session references that are being synchronized. Obtain session references from the instrument driver by using the *<driver name>* Get Session Reference function, where *<driver name>* is the name of the instrument driver. Example: niScope\_GetSessionReference. |
|**minTime**|ViReal64 |Specifies the minimum TClk period, in seconds. Valid values are 0.0 to 0.050 s (50 ms), inclusive. The minimum period for a single chassis/PC is 200 ns. If the specified value is less than 200 ns, NI-TClk automatically coerces the minimum TClk period to 200 ns. For multichassis synchronization, adjust this value to account for the propagation delays through the various devices and cables. |
## Return Value
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.
# **niTClk\_SynchronizeToSyncPulseSender**
ViStatus \_VI\_FUNC niTClk\_SynchronizeToSyncPulseSender (ViUInt32 sessionCount, ViSession sessions[], ViReal64 minTime);
## **Purpose**
Synchronizes the other devices to the Sync Pulse Sender. 
## **Parameters**

|*Input*|
| :- |


|Name |Type |Description |
| :- | :- | :- |
|**sessionCount**|ViUInt32 |Specifies the number of elements in the sessions array. |
|**sessions[]**|ViSession |Specifies an array of session references that are being synchronized. Obtain session references from the instrument driver by using the *<driver name>* Get Session Reference function, where *<driver name>* is the name of the instrument driver. Example: niScope\_GetSessionReference. |
|**minTime**|ViReal64 |Specifies the minimum TClk period, in seconds. Valid values are 0.0 to 0.050 s (50 ms), inclusive. The minimum period for a single chassis/PC is 200 ns. If the specified value is less than 200 ns, NI-TClk automatically coerces the minimum TClk period to 200 ns. For multichassis synchronization, adjust this value to account for the propagation delays through the various devices and cables. |
## Return Value
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.
# **niTClk\_FinishSyncPulseSenderSynchronize**
## **C Function Prototype**
ViStatus \_VI\_FUNC niTClk\_FinishSyncPulseSenderSynchronize (ViUInt32 sessionCount, ViSession sessions[], ViReal64 minTime);
## **Purpose**
Finishes synchronizing the Sync Pulse Sender. 
## **Parameters**

|*Input*|
| :- |


|Name |Type |Description |
| :- | :- | :- |
|**sessionCount**|ViUInt32 |Specifies the number of elements in the sessions array. |
|**sessions**|ViSession [] |Specifies the array of session references that are being synchronized. Obtain session references from the instrument driver by using the *<driver name>* Get Session Reference function, where *<driver name>* is the name of the instrument driver. Example: niScope\_GetSessionReference. |
|**minTime**|ViReal64 |Specifies the minimum TClk period, in seconds. Valid values are 0.0 to 0.050 s (50 ms), inclusive. The minimum period for a single chassis/PC is 200 ns. If the specified value is less than 200 ns, NI-TClk automatically coerces the minimum TClk period to 200 ns. For multichassis synchronization, adjust this value to account for the propagation delays through the various devices and cables. |
## Return Value
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.