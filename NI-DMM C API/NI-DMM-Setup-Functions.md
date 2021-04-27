# Setup Functions
  - [**niDMM\_init**](#niDMM_init)
  - [**niDMM\_InitWithOptions**](#niDMM_InitWithOptions)
  - [**niDMM\_close**](#niDMM_close)
# **niDMM\_init**
ViStatus = niDMM\_init(ViString Resource\_Name, ViBoolean ID\_Query, ViBoolean Reset\_Device, ViSession\* Instrument\_Handle)
## **Purpose**
This function completes the following tasks:

- Creates a new IVI instrument driver session.
- Opens a session to the device you specify for the **Resource\_Name** parameter. 
- If the **ID\_Query** parameter is set to VI\_TRUE (1), this function queries the instrument ID and checks that it is valid for this instrument driver.
- If the **Reset\_Device** parameter is set to VI\_TRUE (1), this function resets the instrument to a known state. Sends initialization commands to set the instrument to the state necessary for the operation of the instrument driver.
- Returns a ViSession handle that you use to identify the instrument in all subsequent instrument driver function calls.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Resource\_Name|ViString|<p>Contains the **Resource\_Name** of the device to initialize. The **Resource\_Name** is assigned in Measurement & Automation Explorer (MAX). Refer to Related Documentation for the *NI Digital Multimeters Getting Started Guide* for more information about configuring and testing the DMM in MAX.<br><br>Valid Syntax:</p><p>- NI-DAQmx name</p><p>- DAQ::NI-DAQmx name[::INSTR]</p><p>- DAQ::Traditional NI-DAQ device number[::INSTR]</p><p>- IVI logical name</p>|

**Caution**  All IVI names for the **Resource\_Name**, such as logical names or virtual names, are case-sensitive. If you use logical names, driver session names, or virtual names in your program, you must make sure that the name you use matches the name in the IVI Configuration Store file exactly, without any variations in the case of the characters in the name

|*Input*|||
| :- | :- | :- |
|ID\_Query|ViBoolean|Verifies that the device you initialize is one that the driver supports. NI-DMM automatically performs this query, so setting this parameter is not necessary.<br><br>|

**Defined Values:**
|VI\_TRUE (default)|1|Perform ID Query|
| :- | :- | :- |
|VI\_FALSE|0|Skip ID Query|

|*Input*|||
| :- | :- | :- |
|Reset\_Device|ViBoolean|Specifies whether to reset the instrument during the initialization procedure.<br><br>|

**Defined Values:**
|VI\_TRUE (default)|1|Reset Device|
| :- | :- | :- |
|VI\_FALSE|0|Don't Reset|

|*Input*|||
| :- | :- | :- |
|*Output*|||
|Name|Type|Description|
|Instrument\_Handle|ViSession\*|Returns a ViSession handle that you use to identify the instrument in all subsequent instrument driver function calls.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_InitWithOptions**
ViStatus = niDMM\_InitWithOptions(ViString Resource\_Name, ViBoolean ID\_Query, ViBoolean Reset\_Device, ViString Option\_String, ViSession\* Instrument\_Handle)
## **Purpose**
This function completes the following tasks:

- Creates a new IVI instrument driver session and, optionally, sets the initial state of the following session attributes: RangeCheck, QueryInstrStatus, Cache, Simulate, Recordcoercions.
- Opens a session to the device you specify for the **Resource\_Name** parameter. If the **ID\_Query** parameter is set to VI\_TRUE, this function queries the instrument ID and checks that it is valid for this instrument driver. 
- If the **Reset\_Device** parameter is set to VI\_TRUE, this function resets the instrument to a known state. Sends initialization commands to set the instrument to the state necessary for the operation of the instrument driver. 
- Returns a ViSession handle that you use to identify the instrument in all subsequent instrument driver function calls.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Resource\_Name|ViString|<p>Contains the **Resource\_Name** of the device to initialize. The **Resource\_Name** is assigned in Measurement & Automation Explorer (MAX). Refer to Related Documentation for the *NI Digital Multimeters Getting Started Guide* for more information about configuring and testing the DMM in MAX.<br><br>Valid Syntax:</p><p>- NI-DAQmx name</p><p>- DAQ::NI-DAQmx name[::INSTR]</p><p>- DAQ::Traditional NI-DAQ device number[::INSTR]</p><p>- IVI logical name</p>|

**Caution**  All IVI names for the **Resource\_Name**, such as logical names or virtual names, are case-sensitive. If you use logical names, driver session names, or virtual names in your program, you must make sure that the name you use matches the name in the IVI Configuration Store file exactly, without any variations in the case of the characters in the name

|*Input*|||
| :- | :- | :- |
|ID\_Query|ViBoolean|Verifies that the device you initialize is one that the driver supports. NI-DMM automatically performs this query, so setting this parameter is not necessary.<br><br>|

**Defined Values:**
|VI\_TRUE (default)|1|Perform ID Query|
| :- | :- | :- |
|VI\_FALSE|0|Skip ID Query|

|*Input*|||
| :- | :- | :- |
|Reset\_Device|ViBoolean|Specifies whether to reset the instrument during the initialization procedure.<br><br>|

**Defined Values:**
|VI\_TRUE (default)|1|Reset Device|
| :- | :- | :- |
|VI\_FALSE|0|Don't Reset|

|*Input*|||
| :- | :- | :- |
|Option\_String|ViString|Sets the initial value of certain attributes for the session. The following table specifies the attribute name, attribute constant, and default value for each attribute that you can use in this parameter: |

|Check|NIDMM\_ATTR\_RANGE\_CHECK|VI\_TRUE|1|
| :- | :- | :- | :- |
|QueryInstrStatus|NIDMM\_ATTR\_QUERY\_INSTR\_STATUS|VI\_FALSE|0|
|Cache|NIDMM\_ATTR\_CACHE|VI\_TRUE|1|
|Simulate|NIDMM\_ATTR\_SIMULATE|VI\_FALSE|0|
|RecordCoercions|NIDMM\_ATTR\_RECORD\_COERCIONS|VI\_FALSE|0|
|DriverSetup|NIDMM\_ATTR\_DRIVER\_SETUP|"" (empty string)|""|

<p>The format of this string is, "AttributeName=Value." To set multiple attributes, separate their assignments with a comma. </p><p>If you pass NULL or an empty string for this parameter, the session uses the default values for the attributes. You can override the default values by assigning a value explicitly in an **Option\_String** parameter. You do not have to specify all of the attributes and may leave any of them out (those left out use the default value).</p><p>Refer to Simulating NI Digital Multimeters for more information.</p>


**Output**
|Name|Type|Description|
| :- | :- | :- |
|Instrument\_Handle|ViSession\*|Returns a ViSession handle that you use to identify the instrument in all subsequent instrument driver function calls.|

## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_close**
ViStatus = niDMM\_close(ViSession Instrument\_Handle)
## **Purpose**
Closes the specified session and deallocates resources that it reserved.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

