# Session Locking Functions
  - [**niDigital\_LockSession**](#niDigital_LockSession)
  - [**niDigital\_UnlockSession**](#niDigital_UnlockSession)
# **niDigital\_LockSession**
Session Locking Group 

Obtains the multithreaded lock on the instrument session. Before doing so, the function waits until all other execution threads have released the lock on the instrument session. Other threads might have obtained the lock on this session in the following ways: 

- Your application called niDigital\_LockSession
- A call to the digital pattern instrument driver locked the session 
- A call to the IVI engine locked the session 

After the call to niDigital\_LockSession returns successfully, no other threads can access the instrument session until you call niDigital\_UnlockSession. Use niDigital\_LockSession and niDigital\_UnlockSession around a sequence of calls to instrument driver functions if you require exclusive access through the end of the sequence.

You can safely make nested calls to niDigital\_LockSession within the same thread. To completely unlock the session, you must balance each call to niDigital\_LockSession with a call to niDigital\_UnlockSession. If, however, you use the **callerHasLock** parameter in all calls to niDigital\_LockSession and niDigital\_UnlockSession within a function, the IVI Library locks the session only once within the function, regardless of the number of calls you make to niDigital\_LockSession. This functionality allows you to call niDigital\_UnlockSession just once at the end of the function.

C Function Prototype: ViStatus niDigital\_LockSession (ViSession vi, ViBoolean\* callerHasLock)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**callerHasLock**|This parameter serves as a convenience. If you do not want to use this parameter, pass VI\_NULL. You can use this parameter in complex functions to track lock status and the need to unlock the session. Pass the address of a local ViBoolean variable in the declaration of the local variable and initialize it to VI\_FALSE. Also, pass the address of the same local variable to any other calls you make to niDigital\_LockSession or niDigital\_UnlockSession in the same function.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_UnlockSession**
Session Locking Group 

Releases a lock that you acquired on an instrument session using the niDigital\_LockSession function. 

C Function Prototype: ViStatus niDigital\_UnlockSession (ViSession vi, ViBoolean\* callerHasLock)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**callerHasLock**|This parameter serves as a convenience. If you do not want to use this parameter, pass VI\_NULL. You can use this parameter in complex functions to track lock status and the need to unlock the session. Pass the address of a local ViBoolean variable in the declaration of the local variable and initialize it to VI\_FALSE. Also, pass the address of the same local variable to any other calls you make to niDigital\_LockSession or niDigital\_UnlockSession in the same function.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
