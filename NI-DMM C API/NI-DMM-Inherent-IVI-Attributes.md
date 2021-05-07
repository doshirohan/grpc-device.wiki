# Inherent IVI Attributes
  - [**NIDMM\_ATTRIBUTE\_RESOURCE\_DESCRIPTOR**](#NIDMM_ATTRIBUTE_RESOURCE_DESCRIPTOR)
  - [**NIDMM\_ATTRIBUTE\_LOGICAL\_NAME**](#NIDMM_ATTRIBUTE_LOGICAL_NAME)
  - [**NIDMM\_ATTRIBUTE\_CHANNEL\_COUNT**](#NIDMM_ATTRIBUTE_CHANNEL_COUNT)
  - [**NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_PREFIX**](#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_PREFIX)
  - [**NIDMM\_ATTRIBUTE\_INSTRUMENT\_FIRMWARE\_REVISION**](#NIDMM_ATTRIBUTE_INSTRUMENT_FIRMWARE_REVISION)
  - [**NIDMM\_ATTRIBUTE\_INSTRUMENT\_MANUFACTURER**](#NIDMM_ATTRIBUTE_INSTRUMENT_MANUFACTURER)
  - [**NIDMM\_ATTRIBUTE\_INSTRUMENT\_MODEL**](#NIDMM_ATTRIBUTE_INSTRUMENT_MODEL)
  - [**NIDMM\_ATTRIBUTE\_INSTR\_SERIAL\_NUMBER**](#NIDMM_ATTRIBUTE_INSTR_SERIAL_NUMBER)
  - [**NIDMM\_ATTRIBUTE\_GROUP\_CAPABILITIES**](#NIDMM_ATTRIBUTE_GROUP_CAPABILITIES)
  - [**NIDMM\_ATTRIBUTE\_SUPPORTED\_INSTRUMENT\_MODELS**](#NIDMM_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS)
  - [**NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MAJOR\_VERSION**](#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION)
  - [**NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MINOR\_VERSION**](#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION)
  - [**NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_DESCRIPTION**](#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_DESCRIPTION)
  - [**NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_VENDOR**](#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_VENDOR)
  - [**NIDMM\_ATTRIBUTE\_CACHE**](#NIDMM_ATTRIBUTE_CACHE)
  - [**NIDMM\_ATTRIBUTE\_DRIVER\_SETUP**](#NIDMM_ATTRIBUTE_DRIVER_SETUP)
  - [**NIDMM\_ATTRIBUTE\_INTERCHANGE\_CHECK**](#NIDMM_ATTRIBUTE_INTERCHANGE_CHECK)
  - [**NIDMM\_ATTRIBUTE\_QUERY\_INSTRUMENT\_STATUS**](#NIDMM_ATTRIBUTE_QUERY_INSTRUMENT_STATUS)
  - [**NIDMM\_ATTRIBUTE\_RANGE\_CHECK**](#NIDMM_ATTRIBUTE_RANGE_CHECK)
  - [**NIDMM\_ATTRIBUTE\_RECORD\_COERCIONS**](#NIDMM_ATTRIBUTE_RECORD_COERCIONS)
  - [**NIDMM\_ATTRIBUTE\_SIMULATE**](#NIDMM_ATTRIBUTE_SIMULATE)
  - [**NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_MAJOR\_VERSION**](#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_MAJOR_VERSION)
  - [**NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_MINOR\_VERSION**](#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_MINOR_VERSION)
  - [**NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_REVISION**](#NIDMM_ATTRIBUTE_SPECIFIC_DRIVER_REVISION)
  - [**NIDMM\_ATTRIBUTE\_ID\_QUERY\_RESPONSE**](#NIDMM_ATTRIBUTE_ID_QUERY_RESPONSE)
# **NIDMM\_ATTRIBUTE\_RESOURCE\_DESCRIPTOR**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
### **Description**
A string containing the resource descriptor of the instrument.
# **NIDMM\_ATTRIBUTE\_LOGICAL\_NAME**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
### **Description**
A string containing the logical name of the instrument.
# **NIDMM\_ATTRIBUTE\_CHANNEL\_COUNT**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|RO|None|None|
### **Description**
Indicates the number of channels that the specific instrument driver supports. For each attribute for which the IVI\_VAL\_MULTI\_CHANNEL flag attribute is set, the IVI engine maintains a separate cache value for each channel.
# **NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_PREFIX**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
### **Description**
The prefix for the specific instrument driver. The name of each user-callable function in this driver starts with this prefix. The prefix can be up to a maximum of eight characters.
# **NIDMM\_ATTRIBUTE\_INSTRUMENT\_FIRMWARE\_REVISION**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|niDMM_revision_query|
### **Description**
A string containing the instrument firmware revision number.
# **NIDMM\_ATTRIBUTE\_INSTRUMENT\_MANUFACTURER**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
### **Description**
A string containing the manufacturer of the instrument.
# **NIDMM\_ATTRIBUTE\_INSTRUMENT\_MODEL**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
### **Description**
A string containing the instrument model.
# **NIDMM\_ATTRIBUTE\_INSTR\_SERIAL\_NUMBER**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
### **Description**
A string containing the serial number of the instrument. This attribute corresponds to the serial number label that is attached to most products.
# **NIDMM\_ATTRIBUTE\_GROUP\_CAPABILITIES**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
### **Description**
A string containing the capabilities and extension groups supported by the specific driver.
# **NIDMM\_ATTRIBUTE\_SUPPORTED\_INSTRUMENT\_MODELS**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
### **Description**
A string containing the instrument models supported by the specific driver.
# **NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MAJOR\_VERSION**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|RO|None|None|
### **Description**
The major version number of the class specification for the specific driver.
# **NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_CLASS\_SPEC\_MINOR\_VERSION**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|RO|None|None|
### **Description**
The minor version number of the class specification for the specific driver.
# **NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_DESCRIPTION**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
### **Description**
A string containing a description of the specific driver.
# **NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_VENDOR**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
### **Description**
A string containing the vendor of the specific driver.
# **NIDMM\_ATTRIBUTE\_CACHE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViBoolean|R/W|None|[InitWithOptions|

### **ViBoolean Description**
Specifies whether to cache the value of attributes. When caching is enabled, the instrument driver keeps track of the current instrument settings and avoids sending redundant commands to the instrument. Thus, it significantly increases execution speed. The instrument driver can choose to always cache or to never cache particular attributes regardless of the setting of this attribute. The default value is VI\_TRUE (1). Use the niDMM_InitWithOptions function to override this setting.
# **NIDMM\_ATTRIBUTE\_DRIVER\_SETUP**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|niDMM_InitWithOptions|
### **Description**
This attribute indicates the Driver Setup string that the user specified when initializing the driver. Some cases exist where the end-user must specify instrument driver options at initialization time. An example of this is specifying a particular instrument model from among a family of instruments that the driver supports. This is useful when using simulation. The end-user can specify driver-specific options through the DriverSetup keyword in the **Option\_String** parameter in niDMM_InitWithOptions. If the user does not specify a Driver Setup string, this attribute returns an empty string.
# **NIDMM\_ATTRIBUTE\_INTERCHANGE\_CHECK**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViBoolean|R/W|None|niDMM_GetNextInterchangeWarning|
### **Description**
Specifies whether to perform interchangeability checking and log interchangeability warnings when you call niDMM functions. Interchangeability warnings indicate that using your application with a different instrument might cause different behavior. Use niDMM_GetNextInterchangeWarning to clear the list of interchangeability warnings without reading them. Interchangeability checking examines the attributes in a capability group only if you specify a value for at least one attribute within that group. Interchangeability warnings can occur when an attribute affects the behavior of the instrument and you have not set that attribute, or the attribute has been invalidated since you set it.
### **Defined Values**

|VI\_FALSE (default)|0|False|
| :- | :- | :- |
|VI\_TRUE|1|True|

# **NIDMM\_ATTRIBUTE\_QUERY\_INSTRUMENT\_STATUS**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViBoolean|R/W|None|niDMM_InitWithOptions|
### **Description**
Specifies whether the instrument driver queries the instrument status after each operation. Querying the instrument status is very useful for debugging. After the user program is validated, this attribute can be set to VI\_FALSE (0) to disable status checking and maximize performance. The instrument driver can choose to ignore status checking for particular attributes regardless of the setting of this attribute. The default value is VI\_TRUE (1). Use niDMM_InitWithOptions to override this setting.
# **NIDMM\_ATTRIBUTE\_RANGE\_CHECK**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViBoolean|R/W|None|niDMM_InitWithOptions|
### **Description**
Specifies whether to validate attribute values and function parameters. If enabled, the instrument driver validates the parameter values passed to driver functions. Range checking parameters is very useful for debugging. After the user program is validated, this attribute can be set to VI\_FALSE (0) to disable range checking and maximize performance. The default value is VI\_TRUE (1). Use the niDMM_InitWithOptions function to override this setting.
# **NIDMM\_ATTRIBUTE\_RECORD\_COERCIONS**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViBoolean|R/W|None|None|
### **Description**
Specifies whether the IVI engine keeps a list of the value coercions it makes for ViInt32 and ViReal64 attributes. Call niDMM_GetNextCoercionRecord function to override this setting.
# **NIDMM\_ATTRIBUTE\_SIMULATE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViBoolean|R/W|None|[InitWithOptions|
### **Description**
Specifies whether or not to simulate instrument driver I/O operations. If simulation is enabled, instrument driver functions perform range checking and call IVI Get and Set functions, but they do not perform instrument I/O. For output parameters that represent instrument data, the instrument driver functions return calculated values. The default value is VI\_FALSE (0). Use the [InitWithOptions function to override this setting.

**Note**  Simulate can only be set within the [InitWithOptions function. The attribute value cannot be changed outside of the function


# **NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_MAJOR\_VERSION**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|RO|None|None|
### **Description**
Returns the major version number of this instrument driver.
# **NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_MINOR\_VERSION**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViInt32|RO|None|None|
### **Description**
The minor version number of this instrument driver.
# **NIDMM\_ATTRIBUTE\_SPECIFIC\_DRIVER\_REVISION**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
### **Description**
A string that contains additional version information about this instrument driver.
# **NIDMM\_ATTRIBUTE\_ID\_QUERY\_RESPONSE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**Coercion**|**High-Level Function**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
### **Description**
A string containing the type of instrument used in the current session.
