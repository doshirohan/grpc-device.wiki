# IVI Inherited Attributes
  - [**NIDIGITAL\_ATTRIBUTE\_CACHE**](#NIDIGITAL_ATTRIBUTE_CACHE)
  - [**NIDIGITAL\_ATTRIBUTE\_RANGE\_CHECK**](#NIDIGITAL_ATTRIBUTE_RANGE_CHECK)
  - [**NIDIGITAL\_ATTRIBUTE\_QUERY\_INSTRUMENT\_STATUS**](#NIDIGITAL_ATTRIBUTE_QUERY_INSTRUMENT_STATUS)
  - [**NIDIGITAL\_ATTRIBUTE\_RECORD\_COERCIONS**](#NIDIGITAL_ATTRIBUTE_RECORD_COERCIONS)
  - [**NIDIGITAL\_ATTRIBUTE\_SIMULATE**](#NIDIGITAL_ATTRIBUTE_SIMULATE)
  - [**NIDIGITAL\_ATTRIBUTE\_INTERCHANGE\_CHECK**](#NIDIGITAL_ATTRIBUTE_INTERCHANGE_CHECK)
  - [**NIDIGITAL\_ATTRIBUTE\_LOGICAL\_NAME**](#NIDIGITAL_ATTRIBUTE_LOGICAL_NAME)
  - [**NIDIGITAL\_ATTRIBUTE\_GROUP\_CAPABILITIES**](#NIDIGITAL_ATTRIBUTE_GROUP_CAPABILITIES)
  - [**NIDIGITAL\_ATTRIBUTE\_SUPPORTED\_INSTRUMENT\_MODELS**](#NIDIGITAL_ATTRIBUTE_SUPPORTED_INSTRUMENT_MODELS)
# **NIDIGITAL\_ATTRIBUTE\_CACHE**
## **Specific Attribute:**

|**Numeric Value**|1050004|
| :- | :- |
|**Datatype**|ViBoolean|
|**Access**|R/W|
|**Applies to**|Device|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Specifies whether to cache the value of attributes. When caching is enabled, the instrument driver keeps track of the current instrument settings and avoids sending redundant commands to the instrument. This significantly increases execution speed. Caching is always enabled in the driver, regardless of the value of this attribute.

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

niDigital_BurstPatternSynchronized
# **NIDIGITAL\_ATTRIBUTE\_RANGE\_CHECK**
## **Specific Attribute:**

|**Numeric Value**|1050002|
| :- | :- |
|**Datatype**|ViBoolean|
|**Access**|R/W|
|**Applies to**|Device|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Checks the range and validates parameter and attribute values you pass to NI-Digital Pattern Driver functions.

Ranges are always checked, regardless of the attribute setting.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **NIDIGITAL\_ATTRIBUTE\_QUERY\_INSTRUMENT\_STATUS**
## **Specific Attribute:**

|**Numeric Value**|1050003|
| :- | :- |
|**Datatype**|ViBoolean|
|**Access**|R/W|
|**Applies to**|Device|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Specifies whether the NI-Digital Pattern Driver queries the digital pattern instrument status after each operation.

The instrument status is always queried, regardless of the attribute setting.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **NIDIGITAL\_ATTRIBUTE\_RECORD\_COERCIONS**
## **Specific Attribute:**

|**Numeric Value**|1050006|
| :- | :- |
|**Datatype**|ViBoolean|
|**Access**|R/W|
|**Applies to**|Device|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Specifies whether the IVI engine keeps a list of the value coercions it makes for integer and real type attributes. Enabling record value coercions is not supported.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **NIDIGITAL\_ATTRIBUTE\_SIMULATE**
## **Specific Attribute:**

|**Numeric Value**|1050005|
| :- | :- |
|**Datatype**|ViBoolean|
|**Access**|R|
|**Applies to**|Device|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Simulates I/O operations. After you open a session, you cannot change the simulation state. Use the niDigital\_InitWithOptions function to enable simulation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **NIDIGITAL\_ATTRIBUTE\_INTERCHANGE\_CHECK**
## **Specific Attribute:**

|**Numeric Value**|1050021|
| :- | :- |
|**Datatype**|ViBoolean|
|**Access**|R/W|
|**Applies to**|Device|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
This attribute is not supported.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **NIDIGITAL\_ATTRIBUTE\_LOGICAL\_NAME**
## **Specific Attribute:**

|**Numeric Value**|1050305|
| :- | :- |
|**Datatype**|ViString|
|**Access**|R|
|**Applies to**|Device|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Returns a string containing the logical name that you specified when opening the current IVI session. This attribute is not supported.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **NIDIGITAL\_ATTRIBUTE\_GROUP\_CAPABILITIES**
## **Specific Attribute:**

|**Numeric Value**|1050401|
| :- | :- |
|**Datatype**|ViString|
|**Access**|R|
|**Applies to**|Device|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Returns a string that contains a comma-separated list of class-extension groups that the driver implements.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **NIDIGITAL\_ATTRIBUTE\_SUPPORTED\_INSTRUMENT\_MODELS**
## **Specific Attribute:**

|**Numeric Value**|1050327|
| :- | :- |
|**Datatype**|ViString|
|**Access**|R|
|**Applies to**|Device|
|**Coercion**|None|
|**High-level Functions**|N/A|
|||
|||
## **Description:**
Returns a comma delimited string that contains the supported digital pattern instrument models for the specific driver.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
