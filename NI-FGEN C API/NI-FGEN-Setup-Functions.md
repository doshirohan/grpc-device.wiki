# Setup Functions
  - [**niFgen\_init**](#niFgen_init)
  - [**niFgen\_InitializeWithChannels**](#niFgen_InitializeWithChannels)
  - [**niFgen\_InitWithOptions**](#niFgen_InitWithOptions)
  - [**niFgen\_close**](#niFgen_close)
# **niFgen\_init**
ViStatus niFgen\_init (ViRsrc resourceName, ViBoolean idQuery, ViBoolean resetDevice, ViSession\* vi);
## **Purpose**
Performs the following initialization actions:

- Creates a new IVI instrument driver session.
- Opens a session to the specified device using the interface and address that you specify for the **resourceName** parameter.
- If the **IDQuery** parameter is set to VI\_TRUE, this function queries the device ID and checks that the ID is valid for NI-FGEN.
- If the **resetDevice** parameter is set to VI\_TRUE, this function resets the device to a known state.
- Sends initialization commands to set the device to the state necessary for the operation of NI-FGEN.
- Returns a session handle that you can use to identify the device in all subsequent NI-FGEN function calls.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|ViRsrc|Specifies the resource name of the device to initialize.<p></p><p>For NI-DAQmx devices, the syntax is just the device name specified in MAX, as shown in Example 1. Typical default names for NI-DAQmx devices in MAX are Dev1 or PXI1Slot1. You can rename an NI-DAQmx device by right-clicking on the name in MAX and entering a new name.</p><p>An alternate syntax for NI-DAQmx devices consists of DAQ::*NI-DAQmx device name*, as shown in Example 2. This naming convention allows for the use of an NI-DAQmx device in an application that was originally designed for a Traditional NI-DAQ device. For example, if the application expects DAQ::1, you can rename the NI-DAQmx device to 1 in MAX and pass in DAQ::1 for the resource name, as shown in Example 3. </p><p>If you use the DAQ::*n* syntax and an NI-DAQmx device name already exists with that same name, the NI-DAQmx device is matched first.</p><p>You can also pass in the name of an IVI logical name or an IVI virtual name configured with the IVI Configuration utility, as shown in Example 4. A logical name identifies a particular virtual instrument. A virtual name identifies a specific device and specifies the initial settings for the session. </p><p>**Caution:**  Traditional NI-DAQ and NI-DAQmx device names are not case-sensitive. However, all IVI names, such as logical names, are case-sensitive. If you use logical names, driver session names, or virtual names in your program, you must ensure that the name you use matches the name in the IVI Configuration Store file exactly, without any variations in the case of the characters.</p>|

|**Example #**|**Device Type**|**Syntax**|**Variable**|
| :-: | :-: | :-: | :-: |
|1|NI-DAQmx device|myDAQmxDevice|(myDAQmxDevice = device name)|
|2|NI-DAQmx device|DAQ::myDAQmxDevice|(myDAQmxDevice = device name)|
|3|NI-DAQmx device|DAQ::2|(2 = device name)|
|4|IVI logical name or IVI virtual name|myLogicalName|(myLogicalName = name)|


|Name|Type|Description|
| :- | :- | :- |
|idQuery|ViBoolean|<p>Specifies whether you want NI-FGEN to perform an ID query. </p><p>When you set this parameter to VI\_TRUE, NI-FGEN verifies that the device that you initialize is supported.</p><p>Circumstances can arise where sending an ID query to the device is undesirable. When you set this parameter to VI\_FALSE, the function initializes the device without performing an ID query.</p><p></p>**Default Value**: VI\_TRUE<p>**Defined Values**</p>|

|VI\_TRUE|Perform ID query|
| :- | :- |
|VI\_FALSE|Skip ID query|


|Name|Type|Description|
| :- | :- | :- |
|resetDevice|ViBoolean|<p>Specifies whether you want to reset the device during the initialization procedure. VI\_TRUE specifies that the device is reset and performs the same function as the niFgen_reset function. </p><p>**Default Value**: VI\_TRUE</p><p>**Defined Values**</p>|

|VI\_TRUE|Reset device|
| :- | :- |
|VI\_FALSE|Do not reset device|


|*Output*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession\*|Returns a session handle that you can use to identify the device in all subsequent NI-FGEN function calls.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_InitializeWithChannels**
ViStatus niFgen\_InitializeWithChannels (ViRsrc resourceName, ViConstString channelName, ViBoolean resetDevice, ViConstString optionString, ViSession \*vi);
## **Purpose**
Creates and returns a new NI-FGEN session to the specified channel of a waveform generator that is used in all subsequent NI-FGEN function calls. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|ViRsrc|Specifies the resource name of the device to initialize.<p></p><p>For NI-DAQmx devices, the syntax is just the device name specified in MAX, as shown in Example 1. Typical default names for NI-DAQmx devices in MAX are Dev1 or PXI1Slot1. You can rename an NI-DAQmx device by right-clicking on the name in MAX and entering a new name.</p><p>An alternate syntax for NI-DAQmx devices consists of DAQ::*NI-DAQmx device name*, as shown in Example 2. This naming convention allows for the use of an NI-DAQmx device in an application that was originally designed for a Traditional NI-DAQ device. For example, if the application expects DAQ::1, you can rename the NI-DAQmx device to 1 in MAX and pass in DAQ::1 for the resource name, as shown in Example 3. </p><p>If you use the DAQ::*n* syntax and an NI-DAQmx device name already exists with that same name, the NI-DAQmx device is matched first.</p><p>You can also pass in the name of an IVI logical name or an IVI virtual name configured with the IVI Configuration utility, as shown in Example 4. A logical name identifies a particular virtual instrument. A virtual name identifies a specific device and specifies the initial settings for the session. </p><p>**Caution:**  Traditional NI-DAQ and NI-DAQmx device names are not case-sensitive. However, all IVI names, such as logical names, are case-sensitive. If you use logical names, driver session names, or virtual names in your program, you must ensure that the name you use matches the name in the IVI Configuration Store file exactly, without any variations in the case of the characters.</p> |

|**Example #**|**Device Type**|**Syntax**|**Variable**|
| :-: | :-: | :-: | :-: |
|1|NI-DAQmx device|myDAQmxDevice|(myDAQmxDevice = device name)|
|2|NI-DAQmx device|DAQ::myDAQmxDevice|(myDAQmxDevice = device name)|
|3|NI-DAQmx device|DAQ::2|(2 = device name)|
|4|IVI logical name or IVI virtual name|myLogicalName|(myLogicalName = name)|


|Name|Type|Description|
| :- | :- | :- |
|channelName|ViConstString|<p>Specifies the channel that this VI uses. </p><p>**Default Value**: "0"</p>|
|resetDevice|ViBoolean|<p>Specifies whether you want to reset the device during the initialization procedure. VI\_TRUE specifies that the device is reset and performs the same function as the niFgen_reset function. </p><p>**Default Value**: VI\_FALSE</p><p>**Defined Values**</p>|

|VI\_TRUE|Reset device|
| :- | :- |
|VI\_FALSE|Do not reset device|


|Name|Type|Description|
| :- | :- | :- |
|optionString|ViConstString|<p>Sets the initial value of certain session attributes. </p><p>The syntax for **optionString** is</p><p><*attributeName*> = <*value*></p><p>where</p><p>*attributeName* is the name of the attribute and *value* is the value to which the attribute is set</p><p>To set multiple attributes, separate them with a comma.</p><p>If you pass NULL or an empty string for this parameter, the session uses the default values for these attributes. You can override the default values by assigning a value explicitly in a string that you pass for this parameter.</p><p>You do not have to specify all of the attributes and may leave any of them out. However, if you do not specify one of the attributes, its default value is used.</p><p>If simulation is enabled (Simulate=1), you may specify the device that you want to simulate. To specify a device, enter the following syntax in **optionString**.</p><p>DriverSetup=Model:<*driver model number*>;Channels:<*channel names*>;BoardType:<*module type*>;MemorySize:<*size of onboard memory in bytes*><p>**Default Values**: "Simulate=0,RangeCheck=1,QueryInstrStatus=1,Cache=1"</p></p><p>**Syntax Examples**</p>|

|**Device**|**optionString Syntax**|
| :-: | :-: |
|NI PXI-5404|DriverSetup=Model:5404;BoardType:PXI|
|NI PCI-5411|DriverSetup=Model:5411;BoardType:PCI;MemorySize:8000000|
|NI PXIe-5450|DriverSetup=Model:5450;Channels:0-1;BoardType:PXIe;MemorySize:8000000|

**Attributes and Defined Values**



|**Attribute Name**|**Attribute**|**Values**|
| :-: | :-: | :-: |
|RangeCheck|NIFGEN\_ATTR\_RANGE\_CHECK|VI\_TRUE, VI\_FALSE|
|QueryInstrStatus|NIFGEN\_ATTR\_QUERY\_INSTRUMENT\_STATUS|VI\_TRUE, VI\_FALSE|
|Cache|NIFGEN\_ATTR\_CACHE|VI\_TRUE, VI\_FALSE|
|Simulate|NIFGEN\_ATTR\_SIMULATE|VI\_TRUE, VI\_FALSE|


|*Output*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Returns a session handle that you can use to identify the device in all subsequent NI-FGEN function calls.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_InitWithOptions**
ViStatus niFgen\_InitWithOptions (ViRsrc resourceName, ViBoolean idQuery, ViBoolean resetDevice, ViString optionString, ViSession \*vi);
## **Purpose**
Performs the following initialization actions:

- Creates a new IVI instrument session and optionally sets the initial state of the following session attributes: NIFGEN_ATTRIBUTE_RANGE_CHECK, NIFGEN_ATTRIBUTE_QUERY_INSTRUMENT_STATUS, NIFGEN_ATTRIBUTE_CACHE, NIFGEN_ATTRIBUTE_SIMULATE, and NIFGEN_ATTRIBUTE_RECORD_COERCIONS.
- Opens a session to the specified device using the interface and address that you specify for **resourceName**.
- If **IDQuery** is set to VI\_TRUE, this function queries the device ID and checks that it is valid for NI-FGEN.
- If **resetDevice** is set to VI\_TRUE, this function resets the device to a known state.
- Sends initialization commands to set the instrument to the state necessary for NI-FGEN operation.
- Returns a session handle that you can use to identify the device in all subsequent NI-FGEN function calls.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|ViRsrc|Specifies the resource name of the device to initialize.<p></p><p>For NI-DAQmx devices, the syntax is just the device name specified in MAX, as shown in Example 1. Typical default names for NI-DAQmx devices in MAX are Dev1 or PXI1Slot1. You can rename an NI-DAQmx device by right-clicking on the name in MAX and entering a new name.</p><p>An alternate syntax for NI-DAQmx devices consists of DAQ::*NI-DAQmx device name*, as shown in Example 2. This naming convention allows for the use of an NI-DAQmx device in an application that was originally designed for a Traditional NI-DAQ device. For example, if the application expects DAQ::1, you can rename the NI-DAQmx device to 1 in MAX and pass in DAQ::1 for the resource name, as shown in Example 3. </p><p>If you use the DAQ::*n* syntax and an NI-DAQmx device name already exists with that same name, the NI-DAQmx device is matched first.</p><p>You can also pass in the name of an IVI logical name or an IVI virtual name configured with the IVI Configuration utility, as shown in Example 4. A logical name identifies a particular virtual instrument. A virtual name identifies a specific device and specifies the initial settings for the session. </p><p>**Caution:**  Traditional NI-DAQ and NI-DAQmx device names are not case-sensitive. However, all IVI names, such as logical names, are case-sensitive. If you use logical names, driver session names, or virtual names in your program, you must ensure that the name you use matches the name in the IVI Configuration Store file exactly, without any variations in the case of the characters.</p> |

|**Example #**|**Device Type**|**Syntax**|**Variable**|
| :-: | :-: | :-: | :-: |
|1|NI-DAQmx device|myDAQmxDevice|(myDAQmxDevice = device name)|
|2|NI-DAQmx device|DAQ::myDAQmxDevice|(myDAQmxDevice = device name)|
|3|NI-DAQmx device|DAQ::2|(2 = device name)|
|4|IVI logical name or IVI virtual name|myLogicalName|(myLogicalName = name)|






|Name|Type|Description|
| :- | :- | :- |
|idQuery|ViBoolean|<p>Specifies whether you want NI-FGEN to perform an ID query. </p><p>When you set this parameter to VI\_TRUE, NI-FGEN verifies that the device that you initialize is a type that it supports.</p><p>Circumstances can arise where sending an ID query to the device is undesirable. When you set this parameter to VI\_FALSE, the function initializes the device without performing an ID query.</p><p>**Default Value**: VI\_TRUE</p><p>**Defined Values**</p>|

|VI\_TRUE|Perform ID query|
| :- | :- |
|VI\_FALSE|Skip ID query|


|Name|Type|Description|
| :- | :- | :- |
|resetDevice|ViBoolean|<p>Specifies whether you want to reset the device during the initialization procedure. VI\_TRUE specifies that the device is reset and performs the same function as the niFgen_reset function. </p><p>**Default Value**: VI\_TRUE</p><p>**Defined Values**</p>|

|VI\_TRUE|Reset device|
| :- | :- |
|VI\_FALSE|Do not reset device|


|Name|Type|Description|
| :- | :- | :- |
|optionString|ViString|<p>Sets the initial value of certain session attributes. </p><p>The syntax for **optionString** is</p><p><*attributeName*> = <*value*></p><p>where</p><p>*attributeName* is the name of the attribute and *value* is the value to which the attribute is set</p><p>To set multiple attributes, separate them with a comma.</p><p>If you pass NULL or an empty string for this parameter, the session uses the default values for these attributes. You can override the default values by assigning a value explicitly in a string that you pass for this parameter.</p><p>You do not have to specify all of the attributes and may leave any of them out. However, if you do not specify one of the attributes, its default value is used.</p><p>If simulation is enabled (Simulate=1), you may specify the device that you want to simulate. To specify a device, enter the following syntax in **optionString**.</p><p>DriverSetup=Model:<*driver model number*>;Channels:<*channel names*>;BoardType:<*module type*>;MemorySize:<*size of onboard memory in bytes*></p><p>**Default Values**: "Simulate=0,RangeCheck=1,QueryInstrStatus=1,Cache=1"</p><p>**Syntax Examples**</p>|

|**Device**|**optionString Syntax**|
| :-: | :-: |
|NI PXI-5404|DriverSetup=Model:5404;BoardType:PXI|
|NI PCI-5411|DriverSetup=Model:5411;BoardType:PCI;MemorySize:8000000|
|NI PXIe-5450|DriverSetup=Model:5450;Channels:0-1;BoardType:PXIe;MemorySize:8000000|

**Attributes and Defined Values**


|**Attribute Name**|**Attribute**|**Values**|
| :-: | :-: | :-: |
|RangeCheck|NIFGEN\_ATTR\_RANGE\_CHECK|VI\_TRUE, VI\_FALSE|
|QueryInstrStatus|NIFGEN\_ATTR\_QUERY\_INSTRUMENT\_STATUS|VI\_TRUE, VI\_FALSE|
|Cache|NIFGEN\_ATTR\_CACHE|VI\_TRUE, VI\_FALSE|
|Simulate|NIFGEN\_ATTR\_SIMULATE|VI\_TRUE, VI\_FALSE|


|*Output*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Returns a session handle that you can use to identify the device in all subsequent NI-FGEN function calls.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_close**
ViStatus niFgen\_close (ViSession vi);
## **Purpose**
Performs the following operations:

- Closes the instrument I/O session.
- Destroys the NI-FGEN session and all of its attributes.
- Deallocates any memory resources NI-FGEN uses.

**Note:**  After calling niFgen\_close, you cannot use NI-FGEN again until you call the niFgen_init or niFgen_InitWithOptions functions.

Not all signal routes established by calling the niFgen_ExportSignal and niFgen_RouteSignalOut functions are released when the NI-FGEN session is closed. The following table shows what happens to a signal route on your device when you call the niFgen\_close function.

|**Routes To**|**NI 5401/5411/5431**|**Other Devices**|
| :-: | :-: | :-: |
|Front Panel|Remain connected|Remain connected|
|RTSI/PXI Backplane|Remain connected|Disconnected|
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from theniFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



