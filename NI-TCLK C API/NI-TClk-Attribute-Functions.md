# Attribute Functions
  - [**niTClk\_GetAttributeViReal64**](#niTClk_GetAttributeViReal64)
  - [**niTClk\_GetAttributeViSession**](#niTClk_GetAttributeViSession)
  - [**niTClk\_GetAttributeViString**](#niTClk_GetAttributeViString)
  - [**niTClk\_SetAttributeViReal64**](#niTClk_SetAttributeViReal64)
  - [**niTClk\_SetAttributeViSession**](#niTClk_SetAttributeViSession)
  - [**niTClk\_SetAttributeViString**](#niTClk_SetAttributeViString)
# **niTClk\_GetAttributeViReal64**
ViStatus niTClk\_GetAttributeViReal64 (ViSession session, ViConstString channelName, ViAttr attributeId, ViReal64 \*value);
## **Purpose**
Queries the value of an NI-TClk ViReal64 attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name |Type |Description |
|**session**|ViSession [] |Specifies the sessions that are being synchronized. |
|**channelName**|ViConstString |Pass VI\_NULL or an empty string. |
|**attributeId**|ViAttr |Specifies the ID of the attribute that you want to query. **Supported Attribute** |NITCLK_ATTR_SAMPLE_CLOCK_DELAY|
|*Output*|||
|**value**|ViReal64 |Returns the value of the attribute. |
## **Return Value**
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.
# **niTClk\_GetAttributeViSession**
ViStatus niTClk\_GetAttributeViSession (ViSession session, ViConstString channelName, ViAttr attributeId, ViSession \*value);
## **Purpose**
Queries the value of an NI-TClk ViSession attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name |Type |Description |
|**session**|ViSession [] |Specifies the sessions that are being synchronized. |
|**channelName**|ViConstString|Pass VI\_NULL or an empty string, except for the [NITCLK_ATTR_SCRIPT_TRIGGER_MASTER_SESSION attribute. For this attribute, you must specify scriptTrigger0, scriptTrigger1, scriptTrigger2, or scriptTrigger3 in the **channelName** parameter. VI\_NULL and the empty string are treated as scriptTrigger0 for the NITCLK\_ATTR\_SCRIPT\_TRIGGER\_MASTER\_SESSION attribute. |
|**attributeId**|ViAttr|Specifies the ID of the attribute that you want to query. **Supported Attributes** |NITCLK_ATTR_START_TRIGGER_MASTER_SESSION NITCLK_ATTR_SEQUENCER_FLAG_MASTER_SESSION NITCLK_ATTR_REF_TRIGGER_MASTER_SESSION [NITCLK_ATTR_SCRIPT_TRIGGER_MASTER_SESSION NITCLK_ATTR_PAUSE_TRIGGER_MASTER_SESSION|
|*Output*|||
|**value**|ViSession|Returns the value of the attribute.|
## **Return Value**
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.
# **niTClk\_GetAttributeViString**
ViStatus niTClk\_GetAttributeViString (ViSession session, ViConstString channelName, ViAttr attributeId, ViInt32 bufSize, ViChar value []);
## **Purpose**
Queries the value of an NI-TClk ViString attribute.

You must provide a ViChar array to serve as a buffer for the value. Pass the number of bytes in the buffer to the function using the **bufSize** parameter. 

If the current value of the attribute, including the terminating NULL byte, is larger than the size that you specify using the **bufSize** parameter, the function copies **bufSize** minus 1 bytes into the buffer. The function then places an ASCII NULL byte at the end of the buffer, and returns the array size that you must pass to get the entire value. 

For example, if the value is "123456" and the value that you specify in the **bufSize** parameter is 4, the function places "123" into the buffer and returns 7.

If you want to call the niTClk\_GetAttributeViString function only to get the required array size, specify 0 in the **bufSize** parameter and VI\_NULL in the **value** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name |Type |Description |
|**session**|ViSession [] |Specifies the sessions that are being synchronized. |
|**channelName**|ViConstString |Pass VI\_NULL or an empty string. |
|**attributeId**|ViAttr |Specifies the ID of the attribute that you want to query. **Supported Attributes** |NITCLK_ATTR_SYNC_PULSE_SOURCE NITCLK_ATTR_SYNC_PULSE_CLOCK_SOURCE NITCLK_ATTR_EXPORTED_SYNC_PULSE_OUTPUT_TERMINAL|
|**bufSize**|ViInt32 |The number of bytes in the ViChar array that you specify for the **value** parameter. |
|*Output*|||
|**value**|ViChar [] |Returns the value for the attribute. |
## **Return Value**
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.
If you pass NULL for the value or 0 for the buffer size, or if the size of value prevents the function from reporting the entire value, this function returns the number of characters needed to report the value. 
# **niTClk\_SetAttributeViReal64**
ViStatus niTClk\_SetAttributeViReal64 (ViSession session, ViConstString channelName, ViAttr attributeId, ViReal64 value); 
## **Purpose**
Sets the value of an NI-TClk VIReal64 attribute.

niTClk\_SetAttributeViReal64 is a low-level function that you can use to set the values of NI-TClk attributes.

NI-TClk contains high-level functions that set most of the attributes. NI recommends using the high-level functions as much as possible.
## **Parameters**

|*Input*|
| :- |


|Name |Type |Description |
| :- | :- | :- |
|**session**|ViSession |Specifies the sessions that are being synchronized. |
|**channelName**|ViConstString |Pass VI\_NULL or an empty string. |
|**attributeId**|ViAttr |Specifies the ID of the attribute that you want to set. **Supported Attribute** |NITCLK_ATTR_SAMPLE_CLOCK_DELAY|
|**value**|ViReal64 |Specifies the value of the attribute. |
## **Return Value**
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.
# **niTClk\_SetAttributeViSession**
ViStatus niTClk\_SetAttributeViSession (ViSession session, ViConstString channelName, ViAttr attributeId, ViSession value);
## **Purpose**
Sets the value of an NI-TClk ViSession attribute.

niTClk\_SetAttributeViSession is a low-level function that you can use to set the values of NI-TClk attributes.

NI-TClk contains high-level functions that set most of the attributes. NI recommends using the high-level functions as much as possible.
## **Parameters**

|*Input*|
| :- |


|Name |Type |Description |
| :- | :- | :- |
|**session**|ViSession |Specifies the references that are being synchronized. |
|**channelName**|ViConstString |Pass VI\_NULL or an empty string, except for the [NITCLK_ATTR_SCRIPT_TRIGGER_MASTER_SESSION attribute. For this attribute, you must specify scriptTrigger0, scriptTrigger1, scriptTrigger2, or scriptTrigger3 in the **channelName** parameter. VI\_NULL and the empty string are treated as scriptTrigger0 for the NITCLK\_ATTR\_SCRIPT\_TRIGGER\_MASTER\_SESSION attribute. |
|**attributeId**|ViAttr |Specifies the ID of the attribute that you want to set. **Supported Attributes** |NITCLK_ATTR_START_TRIGGER_MASTER_SESSION NITCLK_ATTR_SEQUENCER_FLAG_MASTER_SESSION NITCLK_ATTR_REF_TRIGGER_MASTER_SESSION NITCLK_ATTR_SCRIPT_TRIGGER_MASTER_SESSION NITCLK_ATTR_PAUSE_TRIGGER_MASTER_SESSION|
|**value**|ViSession |Specifies the value of the attribute. |
## **Return Value**
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.
# **niTClk\_SetAttributeViString**
ViStatus niTClk\_SetAttributeViString (ViSession session, ViConstString channelName, ViAttr attributeId, ViConstString value);
## **Purpose**
Sets the value of an NI-TClk ViString attribute.

niTClk\_SetAttributeViString is a low-level function that you can use to set the values of NI-TClk attributes.

NI-TClk contains high-level functions that set most of the attributes. NI recommends using the high-level functions as much as possible.
## **Parameters**

|*Input*|
| :- |


|Name |Type |Description |
| :- | :- | :- |
|**session**|ViSession |Specifies the sessions that are being synchronized. |
|**channelName**|ViConstString |Specifies VI\_NULL or an empty string. |
|**attributeId**|ViAttr |Specifies the ID of the attribute that you want to set. **Supported Attributes** |NITCLK_ATTR_SYNC_PULSE_SOURCE NITCLK_ATTR_SYNC_PULSE_CLOCK_SOURCE NITCLK_ATTR_EXPORTED_SYNC_PULSE_OUTPUT_TERMINAL|
|**value**|ViConstString |Specifies the value of the attribute. |
## **Return Value**
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.
The status code returned by the function.
- A value of 0 indicates success.
- A negative value indicates an error.
- A value greater than 0 indicates a warning.

Use niTClk_GetExtendedErrorInfo to get detailed information about individual errors and warnings.