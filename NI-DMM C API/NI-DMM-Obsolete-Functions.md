# Obsolete Functions
  These functions are obsolete and are no longer encouraged to use.
  - [**niDMM\_error\_message**](#[OBSOLETE]niDMM_error_message)

**Note** niDMM_GetErrorMessage is the supported function replacing the above function.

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

