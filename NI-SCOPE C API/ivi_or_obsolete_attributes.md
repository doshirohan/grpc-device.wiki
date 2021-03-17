# Ivi Or Obsolete Attributes
  - [**NISCOPE\_ATTR\_BANDWIDTH**](#NISCOPE_ATTR_BANDWIDTH)
  - [**NISCOPE\_ATTR\_CACHE**](#NISCOPE_ATTR_CACHE)
  - [**NISCOPE\_ATTR\_CHANNEL\_COUNT**](#NISCOPE_ATTR_CHANNEL_COUNT)
  - [**NISCOPE\_ATTR\_DRIVER\_SETUP**](#NISCOPE_ATTR_DRIVER_SETUP)
  - [**NISCOPE\_ATTR\_GROUP\_CAPABILITIES**](#NISCOPE_ATTR_GROUP_CAPABILITIES)
  - [**NISCOPE\_ATTR\_INSTRUMENT\_FIRMWARE\_REVISION**](#NISCOPE_ATTR_INSTRUMENT_FIRMWARE_REVISION)
  - [**NISCOPE\_ATTR\_INSTRUMENT\_MANUFACTURER**](#NISCOPE_ATTR_INSTRUMENT_MANUFACTURER)
  - [**NISCOPE\_ATTR\_INSTRUMENT\_MODEL**](#NISCOPE_ATTR_INSTRUMENT_MODEL)
  - [**NISCOPE\_ATTR\_INTERCHANGE\_CHECK**](#NISCOPE_ATTR_INTERCHANGE_CHECK)
  - [**NISCOPE\_ATTR\_LOGICAL\_NAME**](#NISCOPE_ATTR_LOGICAL_NAME)
  - [**NISCOPE\_ATTR\_MEAS\_HIGH\_REF**](#NISCOPE_ATTR_MEAS_HIGH_REF)
  - [**NISCOPE\_ATTR\_MEAS\_LOW\_REF**](#NISCOPE_ATTR_MEAS_LOW_REF)
  - [**NISCOPE\_ATTR\_MEAS\_MID\_REF**](#NISCOPE_ATTR_MEAS_MID_REF)
  - [**NISCOPE\_ATTR\_MEAS\_PERCENTAGE\_METHOD**](#NISCOPE_ATTR_MEAS_PERCENTAGE_METHOD)
  - [**NISCOPE\_ATTR\_MEAS\_REF\_LEVEL\_UNITS**](#NISCOPE_ATTR_MEAS_REF_LEVEL_UNITS)
  - [**NISCOPE\_ATTR\_NUM\_CHANNELS**](#NISCOPE_ATTR_NUM_CHANNELS)
  - [**NISCOPE\_ATTR\_QUERY\_INSTRUMENT\_STATUS**](#NISCOPE_ATTR_QUERY_INSTRUMENT_STATUS)
  - [**NISCOPE\_ATTR\_RANGE\_CHECK**](#NISCOPE_ATTR_RANGE_CHECK)
  - [**NISCOPE\_ATTR\_RECORD\_COERCIONS**](#NISCOPE_ATTR_RECORD_COERCIONS)
  - [**NISCOPE\_ATTR\_RESOURCE\_DESCRIPTOR**](#NISCOPE_ATTR_RESOURCE_DESCRIPTOR)
  - [**NISCOPE\_ATTR\_SIMULATE**](#NISCOPE_ATTR_SIMULATE)
  - [**NISCOPE\_ATTR\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MAJOR\_VERSION**](#NISCOPE_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION)
  - [**NISCOPE\_ATTR\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MINOR\_VERSION**](#NISCOPE_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION)
  - [**NISCOPE\_ATTR\_SPECIFIC\_DRIVER\_DESCRIPTION**](#NISCOPE_ATTR_SPECIFIC_DRIVER_DESCRIPTION)
  - [**NISCOPE\_ATTR\_SPECIFIC\_DRIVER\_PREFIX**](#NISCOPE_ATTR_SPECIFIC_DRIVER_PREFIX)
  - [**NISCOPE\_ATTR\_SPECIFIC\_DRIVER\_REVISION**](#NISCOPE_ATTR_SPECIFIC_DRIVER_REVISION)
  - [**NISCOPE\_ATTR\_SPECIFIC\_DRIVER\_VENDOR**](#NISCOPE_ATTR_SPECIFIC_DRIVER_VENDOR)
  - [**NISCOPE\_ATTR\_SUPPORTED\_INSTRUMENT\_MODELS**](#NISCOPE_ATTR_SUPPORTED_INSTRUMENT_MODELS)
# **NISCOPE\_ATTR\_BANDWIDTH**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R/W|Channel|None|None|
## **Description**
Specifies the bandwidth of the channel. Express this value as the frequency (in hertz) at which the input circuitry attenuates the input signal by 3 dB.

|![](notes.png)|**Note**   This attribute is obsolete. Use NISCOPE_ATTR_MAX_INPUT_FREQUENCY for future programs.|
| :- | :- |

<br/>
<br/>

# **NISCOPE\_ATTR\_CACHE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|N/A|None|None|
## **Description**
Specifies whether to cache the value of attributes. When caching is enabled, the instrument driver keeps track of the current instrument settings and avoids sending redundant commands to the instrument. Thus, you can significantly increase execution speed.
The instrument driver can choose to always cache or to never cache particular attributes regardless of the setting of this attribute.
The default value is VI\_TRUE. Use niScope_InitWithOptions to override the default.
### **Defined Values**
VI\_TRUE (1)

VI\_FALSE (0)
<br/>
<br/>

# **NISCOPE\_ATTR\_CHANNEL\_COUNT**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|RO|N/A|None|None|
## **Description**
Indicates the number of channels that the specific instrument driver supports. For channel-based properties, the IVI engine maintains a separate cache value for each channel.
<br/>
<br/>

# **NISCOPE\_ATTR\_DRIVER\_SETUP**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
This attribute indicates the Driver Setup string that you specified when initializing the driver.

Some cases exist where the end-user must specify instrument driver options at initialization. An example of this is specifying a particular instrument model from among a family of instruments that the driver supports. This is useful when using simulation. The end-user can specify driver-specific options through the DriverSetup keyword in the optionsString parameter in niScope_InitWithOptions, or through the IVI Configuration Utility.

If you do not specify a Driver Setup string, this attribute returns an empty string.
<br/>
<br/>

# **NISCOPE\_ATTR\_GROUP\_CAPABILITIES**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
A string that contains a comma-separated list of class extension groups that NI-SCOPE implements.
<br/>
<br/>

# **NISCOPE\_ATTR\_INSTRUMENT\_FIRMWARE\_REVISION**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
A string that contains the firmware revision information for the instrument.
<br/>
<br/>

# **NISCOPE\_ATTR\_INSTRUMENT\_MANUFACTURER**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
A string that contains the name of the instrument manufacturer.
<br/>
<br/>

# **NISCOPE\_ATTR\_INSTRUMENT\_MODEL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
A string that contains the model number of the current instrument.
<br/>
<br/>

# **NISCOPE\_ATTR\_INTERCHANGE\_CHECK**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|N/A|None|None|
## **Description**
NI-SCOPE does not generate interchange warnings and therefore ignores this attribute.
<br/>
<br/>

# **NISCOPE\_ATTR\_LOGICAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
A string containing the logical name you specified when opening the current IVI session. You can pass a logical name to niScope_Init or niScope_InitWithOptions. The IVI Configuration utility must contain an entry for the logical name. The logical name entry refers to a virtual instrument section in the IVI Configuration file. The virtual instrument section specifies a physical device and initial user options.
<br/>
<br/>

# **NISCOPE\_ATTR\_MEAS\_HIGH\_REF** 

|**Data Type**|**Access**|**Channel- Based**|**Description**|
| :- | :- | :- | :- |
|ViReal64|R/W|No|<p>An IVI-defined attribute that stores the high reference level used in many scalar measurements. You can use the function niScope_ConfigureRefLevels to write all the reference levels. </p><p>This attribute is not channel based according to the IVI definition, so NI-SCOPE implements a channel-based version called NISCOPE_ATTR_MEAS_CHAN_HIGH_REF_LEVEL. Writing NISCOPE\_ATTR\_MEAS\_HIGH\_REF actually writes the same value to all channels of the channel based versions.</p><p>**Default Value**</p><p>90%</p>|

<br/>
<br/>

# **NISCOPE\_ATTR\_MEAS\_LOW\_REF** 

|**Data Type**|**Access**|**Channel- Based**|**Description**|
| :- | :- | :- | :- |
|ViReal64|R/W|No|<p>This is an IVI-defined attribute that stores the low reference level used in many scalar measurements. You can use the function niScope_ConfigureRefLevels to write all the reference levels. </p><p>This attribute is not channel based according to the IVI definition, so NI-SCOPE implements a channel-based version called NISCOPE_ATTR_MEAS_CHAN_LOW_REF_LEVEL Writing NISCOPE\_ATTR\_MEAS\_LOW\_REF actually writes the same value to all channels of the channel based versions. </p><p>**Default Value**</p><p>10%</p>|

<br/>
<br/>

# **NISCOPE\_ATTR\_MEAS\_MID\_REF** 

|**Data Type**|**Access**|**Channel- Based**|**Description**|
| :- | :- | :- | :- |
|ViReal64|R/W|No|<p>This is an IVI-defined attribute that stores the mid reference level used in many scalar measurement. You can use the function niScope_ConfigureRefLevels to write all the reference levels. </p><p>This attribute is not channel based according to the IVI definition, so NI-SCOPE implements a Channel-Based version called NISCOPE_ATTR_MEAS_CHAN_MID_REF_LEVEL. Writing NISCOPE\_ATTR\_MEAS\_MID\_REF actually writes the same value to all channels of the channel based versions. </p><p>**Default Value**</p><p>50%</p>|

<br/>
<br/>

# **NISCOPE\_ATTR\_MEAS\_PERCENTAGE\_METHOD**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the method used to map percentage reference units to voltages for the reference.

Default Value: NISCOPE\_VAL\_MEAS\_BASE\_TOP
### **Defined Values**
NISCOPE\_VAL\_MEAS\_LOW\_HIGH 

NISCOPE\_VAL\_MEAS\_MIN\_MAX 

NISCOPE\_VAL\_MEAS\_BASE\_TOP 
<br/>
<br/>

# **NISCOPE\_ATTR\_MEAS\_REF\_LEVEL\_UNITS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the units for the waveform measurement reference levels. If you choose percentage, the measurement routine uses the NISCOPE_ATTR_MEAS_PERCENTAGE_METHOD attribute to map the percentage values to voltages. Choosing voltage units allows you to set the voltage thresholds directly and avoids extra calculations. 

Default Value: Percentage
### **Defined Values**
NISCOPE\_VAL\_MEAS\_VOLTAGE—The reference levels are given in units of volts.

NISCOPE\_VAL\_MEAS\_PERCENTAGE—Percentage, where the measurements voltage low and voltage high represent 0% and 100%, respectively.
<br/>
<br/>

# **NISCOPE\_ATTR\_NUM\_CHANNELS** 

|**Data Type**|**Access**|**Channel- Based**|**Description**|
| :- | :- | :- | :- |
|ViInt32|R/O|No|Indicates the number of channels that the specific instrument driver supports. For each attribute for which the IVI\_VAL\_MULTI\_CHANNEL flag attribute is set, the IVI engine maintains a separate cache value for each channel.|

<br/>
<br/>

# **NISCOPE\_ATTR\_QUERY\_INSTRUMENT\_STATUS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|N/A|None|None|
## **Description**
Specifies whether the instrument driver queries the instrument status after each operation. Querying the instrument status is very useful for debugging. After you validate your program, you can set this attribute to VI\_FALSE to disable status checking and maximize performance.

The instrument driver can choose to ignore status checking for particular attributes regardless of the setting of this attribute. The default value is VI\_TRUE. Use niScope_InitWithOptions to override the default.
### **Defined Values**
VI\_TRUE 

VI\_FALSE
<br/>
<br/>

# **NISCOPE\_ATTR\_RANGE\_CHECK**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|N/A|None|None|
## **Description**
Specifies whether to validate attribute values and function parameters. If enabled, the instrument driver validates the parameters values that you pass to driver functions. Range checking parameters is very useful for debugging. After you validate your program, you can set this attribute to VI\_FALSE to disable range checking and maximize performance.
The default value is VI\_TRUE. Use niScope_InitWithOptions to override the default.
### **Defined Values**
VI\_TRUE 

VI\_FALSE
<br/>
<br/>

# **NISCOPE\_ATTR\_RECORD\_COERCIONS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|N/A|None|None|
## **Description**
Specifies whether the IVI engine keeps a list of the value coercions it makes for ViInt32 and ViReal64 attributes. all Ivi\_GetNextCoercionInfo to extract and delete the oldest coercion record from the list. Use niScope_InitWithOptions to override the default value.

Default Value: VI\_FALSE
### **Defined Values**
VI\_TRUE 

VI\_FALSE
## **Related topics:**
- Coercions of Horizontal Parameters
<br/>
<br/>

# **NISCOPE\_ATTR\_RESOURCE\_DESCRIPTOR**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
Indicates the resource descriptor the driver uses to identify the physical device. If you initialize the driver with a logical name, this attribute contains the resource descriptor that corresponds to the entry in the IVI Configuration utility. If you initialize the instrument driver with the resource descriptor, this attribute contains that value. You can pass a logical name to niScope_Init or niScope_InitWithOptions. The IVI Configuration utility must contain an entry for the logical name. The logical name entry refers to a virtual instrument section in the IVI Configuration file. The virtual instrument section specifies a physical device and initial user options.
<br/>
<br/>

# **NISCOPE\_ATTR\_SIMULATE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|N/A|None|None|
## **Description**
Specifies whether to simulate instrument driver I/O operations. If simulation is enabled, instrument driver functions perform range checking and call Ivi\_GetAttribute and Ivi\_SetAttribute functions, but they do not perform instrument I/O. For output parameters that represent instrument data, the instrument driver functions return calculated values.
Use niScope_InitWithOptions to override this value.

Default Value: VI\_FALSE 
### **Defined Values**
VI\_TRUE (1)

VI\_FALSE (0)
<br/>
<br/>

# **NISCOPE\_ATTR\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MAJOR\_VERSION**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|RO|N/A|None|None|
## **Description**
The major version number of the class specification with which this driver is compliant.
<br/>
<br/>

# **NISCOPE\_ATTR\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MINOR\_VERSION**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|RO|N/A|None|None|
## **Description**
The minor version number of the class specification with which this driver is compliant.
<br/>
<br/>

# **NISCOPE\_ATTR\_SPECIFIC\_DRIVER\_DESCRIPTION**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
A string that contains a brief description of the specific driver
<br/>
<br/>

# **NISCOPE\_ATTR\_SPECIFIC\_DRIVER\_PREFIX**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
A string that contains the prefix for the instrument driver. The name of each user-callable function in this driver starts with this prefix.
<br/>
<br/>

# **NISCOPE\_ATTR\_SPECIFIC\_DRIVER\_REVISION**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
A string that contains additional version information about this instrument driver.
<br/>
<br/>

# **NISCOPE\_ATTR\_SPECIFIC\_DRIVER\_VENDOR**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
A string that contains the name of the vendor that supplies this driver.
<br/>
<br/>

# **NISCOPE\_ATTR\_SUPPORTED\_INSTRUMENT\_MODELS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
A string that contains a comma-separated list of the instrument model numbers supported by this driver.
<br/>
<br/>

