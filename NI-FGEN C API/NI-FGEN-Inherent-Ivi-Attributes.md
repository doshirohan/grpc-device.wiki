# Inherent Ivi Attributes
  - [**NIFGEN\_ATTRIBUTE\_DRIVER\_SETUP**](#NIFGEN_ATTRIBUTE_DRIVER_SETUP)
  - [**NIFGEN\_ATTRIBUTE\_LOGICAL\_NAME**](#NIFGEN_ATTRIBUTE_LOGICAL_NAME)
  - [**NIFGEN\_ATTRIBUTE\_IO\_RESOURCE\_DESCRIPTOR**](#NIFGEN_ATTRIBUTE_IO_RESOURCE_DESCRIPTOR)
  - [**NIFGEN\_ATTRIBUTE\_CHANNEL\_COUNT**](#NIFGEN_ATTRIBUTE_CHANNEL_COUNT)
  - [**NIFGEN\_ATTRIBUTE\_GROUP\_CAPABILITIES**](#NIFGEN_ATTRIBUTE_GROUP_CAPABILITIES)
  - [**NIFGEN\_ATTRIBUTE\_SUPPORTED\_INSTRUMENT\_MODELS**](#NIFGEN_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS)
  - [**NIFGEN\_ATTRIBUTE\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MAJOR\_VERSION**](#NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION)
  - [**NIFGEN\_ATTRIBUTE\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MINOR\_VERSION**](#NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION)
  - [**NIFGEN\_ATTRIBUTE\_SPECIFIC\_DRIVER\_DESCRIPTION**](#NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_DESCRIPTION)
  - [**NIFGEN\_ATTRIBUTE\_SPECIFIC\_DRIVER\_PREFIX**](#NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_PREFIX)
  - [**NIFGEN\_ATTRIBUTE\_SPECIFIC\_DRIVER\_VENDOR**](#NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_VENDOR)
  - [**NIFGEN\_ATTRIBUTE\_SPECIFIC\_DRIVER\_REVISION**](#NIFGEN_ATTRIBUTE_SPECIFIC_DRIVER_REVISION)
  - [**NIFGEN\_ATTRIBUTE\_INSTRUMENT\_MANUFACTURER**](#NIFGEN_ATTRIBUTE_INSTRUMENT_MANUFACTURER)
  - [**NIFGEN\_ATTRIBUTE\_INSTRUMENT\_MODEL**](#NIFGEN_ATTRIBUTE_INSTRUMENT_MODEL)
  - [**NIFGEN\_ATTRIBUTE\_INSTRUMENT\_FIRMWARE\_REVISION**](#NIFGEN_ATTRIBUTE_INSTRUMENT_FIRMWARE_REVISION)
  - [**NIFGEN\_ATTRIBUTE\_MODULE\_REVISION**](#NIFGEN_ATTRIBUTE_MODULE_REVISION)
  - [**NIFGEN\_ATTRIBUTE\_CACHE**](#NIFGEN_ATTRIBUTE_CACHE)
  - [**NIFGEN\_ATTRIBUTE\_INTERCHANGE\_CHECK**](#NIFGEN_ATTRIBUTE_INTERCHANGE_CHECK)
  - [**NIFGEN\_ATTRIBUTE\_QUERY\_INSTRUMENT\_STATUS**](#NIFGEN_ATTRIBUTE_QUERY_INSTRUMENT_STATUS)
  - [**NIFGEN\_ATTRIBUTE\_RANGE\_CHECK**](#NIFGEN_ATTRIBUTE_RANGE_CHECK)
  - [**NIFGEN\_ATTRIBUTE\_RECORD\_COERCIONS**](#NIFGEN_ATTRIBUTE_RECORD_COERCIONS)  
  - [**NIFGEN\_ATTRIBUTE\_SIMULATE**](#NIFGEN_ATTRIBUTE_SIMULATE)

# **NIFGEN\_ATTRIBUTE\_DRIVER\_SETUP**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050007|ViString|R/W|N/A|None|None|
## **Description**
Specifies the driver setup string portion of the option string that was passed into the niFgen_InitWithOptions function.
# **NIFGEN\_ATTRIBUTE\_LOGICAL\_NAME**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050305|ViString|RO|N/A|None|None|
## **Description**
Returns a string containing the logical name that you specified when opening the current IVI session.

You may pass a logical name to the niFgen_init function or the niFgen_InitWithOptions function. The IVI Configuration Utility must contain an entry for the logical name. The logical name entry refers to a virtual instrument section in the IVI Configuration file. The virtual instrument section specifies a physical device and initial user options.
# **NIFGEN\_ATTRIBUTE\_IO\_RESOURCE\_DESCRIPTOR**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050304|ViString|RO|N/A|None|None|
## **Description**
Indicates the resource descriptor that NI-FGEN uses to identify the physical device.

If you initialize NI-FGEN with a logical name, this attribute contains the resource descriptor that corresponds to the entry in the IVI Configuration Utility.

If you initialize NI-FGEN with the resource descriptor, this attribute contains that value.
# **NIFGEN\_ATTRIBUTE\_CHANNEL\_COUNT**
## **IviFgenBase Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050203|ViInt32|RO|N/A|None|None|
## **Description**
Returns the number of channels that the specific instrument driver supports. For each attribute for which IVI\_VAL\_MULTI\_CHANNEL is set, the IVI Engine maintains a separate cache value for each channel.
# **NIFGEN\_ATTRIBUTE\_GROUP\_CAPABILITIES**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050401|ViString|RO|N/A|None|None|
## **Description**
Returns a string that contains a comma-separated list of class-extension groups that NI-FGEN implements.
# **NIFGEN\_ATTRIBUTE\_SUPPORTED\_INSTRUMENT\_MODELS**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050327|ViString|RO|N/A|None|None|
## **Description**
Returns a model code of the device. For NI-FGEN versions that support more than one device, this attribute contains a comma-separated list of supported device models.
# **NIFGEN\_ATTRIBUTE\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MAJOR\_VERSION**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050515|ViInt32|RO|N/A|None|None|
## **Description**
Returns the major version number of the class specification with which NI-FGEN is compliant.
# **NIFGEN\_ATTRIBUTE\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MINOR\_VERSION**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050516|ViInt32|RO|N/A|None|None|
## **Description**
Returns the minor version number of the class specification with which NI-FGEN is compliant.
# **NIFGEN\_ATTRIBUTE\_SPECIFIC\_DRIVER\_DESCRIPTION**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050514|ViString|RO|N/A|None|None|
## **Description**
Returns a brief description of the specific driver.
# **NIFGEN\_ATTRIBUTE\_SPECIFIC\_DRIVER\_PREFIX**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050302|ViString|RO|N/A|None|None|
## **Description**
Returns a string that contains the prefix for NI-FGEN. The name of each user-callable function in NI-FGEN starts with this prefix.
# **NIFGEN\_ATTRIBUTE\_SPECIFIC\_DRIVER\_VENDOR**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050513|ViString|RO|N/A|None|None|
## **Description**
Returns a string that contains the name of the vendor that supplies NI-FGEN.
# **NIFGEN\_ATTRIBUTE\_SPECIFIC\_DRIVER\_REVISION**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050551|ViString|RO|N/A|None|None|
## **Description**
Returns a string that contains additional version information about NI-FGEN.
# **NIFGEN\_ATTRIBUTE\_INSTRUMENT\_MANUFACTURER**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050511|ViString|RO|N/A|None|None|
## **Description**
Returns a string that contains the name of the device manufacturer you are currently using.
# **NIFGEN\_ATTRIBUTE\_INSTRUMENT\_MODEL**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050512|ViString|RO|N/A|None|None|
## **Description**
Returns a string that contains the model number or name of the device that you are currently using.
# **NIFGEN\_ATTRIBUTE\_INSTRUMENT\_FIRMWARE\_REVISION**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050510|ViString|RO|N/A|None|None|
## **Description**
Returns a string that contains the firmware revision information for the device that you are currently using.
# **NIFGEN\_ATTRIBUTE\_MODULE\_REVISION**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150390|ViString|RO|N/A|None|None|
## **Description**
Returns the revision letter of the module you are using.
# **NIFGEN\_ATTRIBUTE\_CACHE**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050004|ViBoolean|R/W|N/A|None|None|
## **Description**
Specifies whether to cache the value of attributes. When caching is enabled, NI-FGEN keeps track of the current device settings and avoids sending redundant commands to the device. Thus, you can significantly increase execution speed.

NI-FGEN can choose to always cache or to never cache particular attributes regardless of the setting of this attribute. Use the niFgen_InitWithOptions function to override the default value.

**Defined Values** 

|VI\_TRUE|Caching is enabled.|
| :- | :- |
|VI\_FALSE|Caching is disabled.|

**Default Value**: VI\_TRUE
# **NIFGEN\_ATTRIBUTE\_INTERCHANGE\_CHECK**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050021|ViBoolean|R/W|N/A|None|None|
## **Description**
Specifies whether to perform interchangeability checking and retrieve interchangeability warnings when you call the niFgen_InitiateGeneration function. 

Interchangeability warnings indicate that using your application with a different device might cause different behavior. Call the niFgen_GetNextInterchangeWarning function to extract interchange warnings. Call the niFgen_ClearInterchangeWarnings function to clear the list of interchangeability warnings without reading them.

Interchangeability checking examines the attributes in a capability group only if you specify a value for at least one attribute within that group. Interchangeability warnings can occur when an attribute affects the behavior of the device and you have not set that attribute, or the attribute has been invalidated since you set it.

**Defined Values**

|VI\_TRUE|The signal generator performs interchangeability checking.|
| :- | :- |
|VI\_FALSE|The signal generators does not perform interchangeability checking.|

**Default Value**: VI\_FALSE
# **NIFGEN\_ATTRIBUTE\_QUERY\_INSTRUMENT\_STATUS**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050003|ViBoolean|R/W|N/A|None|None|
## **Description**
Specifies whether NI-FGEN queries the device status after each operation. Querying the device status is very useful for debugging. After you validate your program, you can set this attribute to VI\_FALSE to disable status checking and maximize performance. However, the effect on NI-FGEN is minor. 

NI-FGEN can choose to ignore status checking for particular attributes regardless of the setting of this attribute.

Use the niFgen_InitWithOptions function to override the default value.

**Defined Values**

|VI\_TRUE|Enables NI-FGEN device status queries.|
| :- | :- |
|VI\_FALSE|Disables NI-FGEN device status queries.|

**Default Value**: VI\_TRUE
# **NIFGEN\_ATTRIBUTE\_RANGE\_CHECK**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050002|ViBoolean|R/W|N/A|None|None|
## **Description**
Specifies whether to validate attribute values and function parameters. If enabled, NI-FGEN validates the parameter values that you pass to NI-FGEN functions. Range-checking parameters is useful for debugging. After you validate your program, you can set this attribute to VI\_FALSE to disable range checking and maximize performance.

Use the niFgen_InitWithOptions function to override the default value.

**Defined Values**

|VI\_TRUE|Enables range checking.|
| :- | :- |
|VI\_FALSE|Disables range checking.|

**Default Value**: VI\_TRUE

# **NIFGEN\_ATTRIBUTE\_RECORD\_COERCIONS**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050006|ViBoolean|R/W|N/A|None|None|
## **Description**
Specifies whether the IVI Engine keeps a list of the value coercions it makes for ViInt32 and ViReal64 attributes. Call the niFgen_GetNextCoercionRecord function to extract and delete the oldest coercion record from the list.

Use the niFgen_InitWithOptions function to override the default value.

**Defined Values**

|VI\_TRUE|The IVI Engine keeps a list of value coercions.|
| :- | :- |
|VI\_FALSE|The IVI Engine does not keep a list of value coercions.|

**Default Value**: VI\_FALSE

# **NIFGEN\_ATTRIBUTE\_SIMULATE**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1050005|ViBoolean|R/W|N/A|None|None|
## **Description**
Specifies whether to simulate NI-FGEN I/O operations. If simulation is enabled, NI-FGEN functions perform range checking and call Get Attribute and Set Attribute functions, but they do not perform device I/O. For output parameters that represent device data, NI-FGEN functions return calculated values.

Use the niFgen_InitWithOptions function to override the default value.

**Defined Values**

|VI\_TRUE|NI-FGEN simulates I/O operations.|
| :- | :- |
|VI\_FALSE|NI-FGEN does not simulate I/O operations.|

**Default Value**: VI\_FALSE
