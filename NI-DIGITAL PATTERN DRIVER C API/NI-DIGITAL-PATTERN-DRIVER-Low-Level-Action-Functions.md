# Low Level Action Functions
  - [**niDigital\_Commit**](#niDigital_Commit)
  - [**niDigital\_Initiate**](#niDigital_Initiate)
  - [**niDigital\_IsDone**](#niDigital_IsDone)
  - [**niDigital\_WaitUntilDone**](#niDigital_WaitUntilDone)
  - [**niDigital\_Abort**](#niDigital_Abort)
  - [**niDigital\_AbortKeepAlive**](#niDigital_AbortKeepAlive)
# **niDigital\_Commit**
Low Level Action Group 

Applies all previously configured pin levels, termination modes, clocks, triggers, and pattern timing to a digital pattern instrument. If you do not call the niDigital\_Commit function, then the niDigital\_Initiate function or the niDigital\_BurstPattern function will implicitly call this function for you. Calling this function moves the session from the Uncommitted state to the Committed state. 

C Function Prototype: ViStatus niDigital\_Commit (ViSession vi)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_Initiate**
Low Level Action Group 

Starts bursting the pattern. If you do not call the niDigital\_Commit function, this function implicitly calls the niDigital\_Commit function for you. 

C Function Prototype: ViStatus niDigital\_Initiate (ViSession vi)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

NIDIGITAL_ATTRIBUTE_START_TRIGGER_TYPE
# **niDigital\_IsDone**
Low Level Action Group 

Checks the hardware to determine if the pattern burst has completed or if any errors have occurred. 

C Function Prototype: ViStatus niDigital\_IsDone (ViSession vi, ViBoolean\* done)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**done**|A Boolean that indicates whether the pattern burst completed. |

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_WaitUntilDone**
Low Level Action Group 

Waits until the pattern burst has completed or the timeout has expired. 

C Function Prototype: ViStatus niDigital\_WaitUntilDone (ViSession vi, ViReal64 timeout)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**timeout**|Maximum time (in seconds) allowed for this function to complete. If this function does not complete within this time interval, this function returns an error. |

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_Abort**
Low Level Action Group 

Stops bursting the pattern. 

C Function Prototype: ViStatus niDigital\_Abort (ViSession vi)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_AbortKeepAlive**
Low Level Action Group 

Stops the keep alive pattern if it is currently running.

If a pattern burst is in progress, the function aborts the pattern burst. If you start a new pattern burst while a keep alive pattern is running, the keep alive pattern runs to the last keep alive vector, and the new pattern burst starts on the next cycle. 

C Function Prototype: ViStatus niDigital\_AbortKeepAlive (ViSession vi)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
