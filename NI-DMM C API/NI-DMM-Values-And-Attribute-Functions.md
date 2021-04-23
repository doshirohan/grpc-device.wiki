# Values And Attribute Functions
  - [**niDMM\_GetAutoRangeValue**](#niDMM_GetAutoRangeValue)
  - [**niDMM\_GetApertureTimeInfo**](#niDMM_GetApertureTimeInfo)
  - [**niDMM\_GetMeasurementPeriod**](#niDMM_GetMeasurementPeriod)
  - [**niDMM\_SetAttributeViBoolean**](#niDMM_SetAttributeViBoolean)
  - [**niDMM\_SetAttributeViInt32**](#niDMM_SetAttributeViInt32)
  - [**niDMM\_SetAttributeViReal64**](#niDMM_SetAttributeViReal64)
  - [**niDMM\_SetAttributeViSession**](#niDMM_SetAttributeViSession)
  - [**niDMM\_SetAttributeViString**](#niDMM_SetAttributeViString)
  - [**niDMM\_GetAttributeViBoolean**](#niDMM_GetAttributeViBoolean)
  - [**niDMM\_GetAttributeViInt32**](#niDMM_GetAttributeViInt32)
  - [**niDMM\_GetAttributeViReal64**](#niDMM_GetAttributeViReal64)
  - [**niDMM\_GetAttributeViSession**](#niDMM_GetAttributeViSession)
  - [**niDMM\_GetAttributeViString**](#niDMM_GetAttributeViString)
  - [**niDMM\_CheckAttributeViBoolean**](#niDMM_CheckAttributeViBoolean)
  - [**niDMM\_CheckAttributeViInt32**](#niDMM_CheckAttributeViInt32)
  - [**niDMM\_CheckAttributeViReal64**](#niDMM_CheckAttributeViReal64)
  - [**niDMM\_CheckAttributeViSession**](#niDMM_CheckAttributeViSession)
  - [**niDMM\_CheckAttributeViString**](#niDMM_CheckAttributeViString)
  - [**niDMM\_ImportAttributeConfigurationFile**](#niDMM_ImportAttributeConfigurationFile)
  - [**niDMM\_ExportAttributeConfigurationFile**](#niDMM_ExportAttributeConfigurationFile)
  - [**niDMM\_ImportAttributeConfigurationBuffer**](#niDMM_ImportAttributeConfigurationBuffer)
# **niDMM\_GetAutoRangeValue**
ViStatus = niDMM\_GetAutoRangeValue(ViSession Instrument\_Handle, ViReal64 \*Actual\_Range)
## **Purpose**
Returns the **Actual\_Range** that the DMM is using, even when Auto Range is off.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Actual\_Range|ViReal64\*|Indicates the **Actual\_Range** the DMM is using. Returns the value of the NIDMM_ATTR_AUTO_RANGE_VALUE attribute. The units of the returned value depend on the function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetApertureTimeInfo**
ViStatus = niDMM\_GetApertureTimeInfo(ViSession Instrument\_Handle, ViReal64 \*Aperture\_Time, ViInt32 \*Aperture\_Time\_Units)
## **Purpose**
Returns the DMM **Aperture\_Time** and **Aperture\_Time\_Units**.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Aperture\_Time|ViReal64\*|Specifies the amount of time the DMM digitizes the input signal for a single measurement. This parameter does not include settling time. Returns the value of the NIDMM_ATTR_APERTURE_TIME attribute. The units of this attribute depend on the value of the NIDMM_ATTR_APERTURE_TIME_UNITS within the minimum and maximum ranges is allowed on the NI 4070/4071/4072.<br><br>On the NI 4065 the minimum aperture time is 333 µs, and the maximum aperture time is 78.2 s. If setting the number of averages directly, the total measurement time is aperture time X the number of averages, which must be less than 72.8 s. The aperture times allowed are 333 µs, 667 µs, or multiples of 1.11 ms—for example 1.11 ms, 2.22 ms, 3.33 ms, and so on. If you set an aperture time other than 333 µs, 667 µs, or multiples of 1.11 ms, the value will be coerced up to the next supported aperture time.<br><br>On the NI 4060, when the powerline frequency is 60, the PLCs allowed are 1 PLC, 6 PLC, 12 PLC, and 120 PLC. When the powerline frequency is 50, the PLCs allowed are 1 PLC, 5 PLC, 10 PLC, and 100 PLC. |
|Aperture\_Time\_Units|ViInt32\*|Indicates the units of aperture time as powerline cycles (PLCs) or seconds. Returns the value of the NIDMM_ATTR_APERTURE_TIME_UNITS attribute. |

|NIDMM\_VAL\_SECONDS|0|Seconds|
| :- | :- | :- |
|NIDMM\_VAL\_POWER\_LINE\_CYCLES|1|Powerline Cycles|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetMeasurementPeriod**
ViStatus = niDMM\_GetMeasurementPeriod(ViSession Instrument\_Handle, ViReal64 \*Period)
## **Purpose**
Returns the measurement **Period**, which is the amount of time it takes to complete one measurement with the current configuration. Use this function right before you begin acquiring data—after you have completely configured the measurement and after all configuration functions have been called.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Period|ViReal64\*|<p>Returns the number of seconds it takes to make one measurement. </p><p>The first measurement in a multipoint acquisition requires additional settling time. This function does not include this additional time or any NIDMM_ATTR_TRIGGER_DELAY associated with the first measurement. Time required for internal measurements, such as NIDMM_ATTR_AUTO_ZERO, is included.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_SetAttributeViBoolean**
ViStatus = niDMM\_SetAttributeViBoolean(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViBoolean Attribute\_Value)
## **Purpose**
This function sets the value of a ViBoolean attribute. 

This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. 

If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled, and the currently cached value is invalid or is different than the value you specify. 

This instrument driver contains high-level functions that set most of the instrument attributes. It is best to use the high-level driver functions as much as possible. They handle order dependencies and multithread locking for you. In addition, they perform status checking only after setting all of the attributes. 

In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|Attribute\_Value|ViBoolean|Pass the value that you want to set the attribute to. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_SetAttributeViInt32**
ViStatus = niDMM\_SetAttributeViInt32(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViInt32 Attribute\_Value)
## **Purpose**
This function sets the value of a ViInt32 attribute. 

This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. 

If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled, and the currently cached value is invalid or is different than the value you specify. 

This instrument driver contains high-level functions that set most of the instrument attributes. It is best to use the high-level driver functions as much as possible. They handle order dependencies and multithread locking for you. In addition, they perform status checking only after setting all of the attributes. 

In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|Attribute\_Value|ViInt32|Pass the value that you want to set the attribute to. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_SetAttributeViReal64**
ViStatus = niDMM\_SetAttributeViReal64(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViReal64 Attribute\_Value)
## **Purpose**
This function sets the value of a ViReal64 attribute. 

This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. 

If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled, and the currently cached value is invalid or is different than the value you specify. 

This instrument driver contains high-level functions that set most of the instrument attributes. It is best to use the high-level driver functions as much as possible. They handle order dependencies and multithread locking for you. In addition, they perform status checking only after setting all of the attributes. 

In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|Attribute\_Value|ViReal64|Pass the value that you want to set the attribute to. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_SetAttributeViSession**
ViStatus = niDMM\_SetAttributeViSession(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViSession Attribute\_Value
## **Purpose**
This function sets the value of a ViSession attribute. 

This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. 

If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled, and the currently cached value is invalid or is different than the value you specify.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|Attribute\_Value|ViSession|Pass the value that you want to set the attribute to. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_SetAttributeViString**
ViStatus = niDMM\_SetAttributeViString(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViString Attribute\_Value[])
## **Purpose**
This function sets the value of a ViString attribute. 

This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. 

If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled, and the currently cached value is invalid or is different than the value you specify. 

This instrument driver contains high-level functions that set most of the instrument attributes. It is best to use the high-level driver functions as much as possible. They handle order dependencies and multithread locking for you. In addition, they perform status checking only after setting all of the attributes. 

In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|Attribute\_Value|ViString|Pass the value that you want to set the attribute to. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetAttributeViBoolean**
ViStatus = niDMM\_GetAttributeViBoolean(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViBoolean \*Attribute\_Value)
## **Purpose**
Queries the value of a ViBoolean attribute. You can use this function to get the values of instrument-specific attributes and inherent IVI attributes. 

If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled, and the currently cached value is invalid.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|*Output*|||
|Name|Type|Description|
|Attribute\_Value|ViBoolean\*|Returns the current value of the attribute. Pass the address of a ViBoolean variable. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetAttributeViInt32**
ViStatus = niDMM\_GetAttributeViInt32(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViInt32 \*Attribute\_Value)
## **Purpose**
Queries the value of a ViInt32 attribute. You can use this function to get the values of instrument-specific attributes and inherent IVI attributes. 

If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled, and the currently cached value is invalid.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|*Output*|||
|Name|Type|Description|
|Attribute\_Value|ViInt32\*|Returns the current value of the attribute. Pass the address of a ViInt32 variable. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetAttributeViReal64**
ViStatus = niDMM\_GetAttributeViReal64(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViReal64 \*Attribute\_Value)
## **Purpose**
Queries the value of a ViReal64 attribute. You can use this function to get the values of instrument-specific attributes and inherent IVI attributes. 

If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled, and the currently cached value is invalid.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|*Output*|||
|Name|Type|Description|
|Attribute\_Value|ViReal64\*|Returns the current value of the attribute. Pass the address of a ViReal64 variable. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetAttributeViSession**
ViStatus = niDMM\_GetAttributeViSession(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViSession \*Attribute\_Value)
## **Purpose**
Queries the value of a ViSession attribute. You can use this function to get the values of instrument-specific attributes and inherent IVI attributes. 

If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled, and the currently cached value is invalid.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|*Output*|||
|Name|Type|Description|
|Attribute\_Value|ViSession\*|Returns the current value of the attribute. Pass the address of a ViSession variable. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetAttributeViString**
ViStatus = niDMM\_GetAttributeViString(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViInt32 Buffer\_Size, ViChar Attribute\_Value[])
## **Purpose**
Queries the value of a ViString attribute. You can use this function to get the values of instrument-specific attributes and inherent IVI attributes. 

If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled, and the currently cached value is invalid. You must provide a ViChar array to serve as a buffer for the value. You pass the number of bytes in the buffer as the Array Size parameter. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|Buffer\_Size|ViInt32|<p>Pass the number of bytes in the ViChar array you specify for the **Attribute\_Value** parameter. </p><p>If the current value of the attribute, including the terminating NULL byte, contains more bytes that you indicate in this parameter, the function copies **Buffer\_Size**—1 bytes into the buffer, places an ASCII NUL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the **Buffer\_Size** is 4, the function places "123" into the buffer and returns 7. </p><p>If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value. If you pass 0, you can pass VI\_NULL for the **Attribute\_Value** buffer parameter.</p>|
|*Output*|||
|Name|Type|Description|
|Attribute\_Value|ViChar[ ]|<p>The buffer in which the function returns the current value of the attribute. The buffer must be of type ViChar and have at least as many bytes as indicated in the **Buffer\_Size** parameter. </p><p>If you specify 0 for the **Buffer\_Size** parameter, you can pass VI\_NULL for this parameter.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_CheckAttributeViBoolean**
ViStatus = niDMM\_CheckAttributeViBoolean(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViBoolean Attribute\_Value)
## **Purpose**
This function checks the validity of a value you specify for a ViBoolean attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|Attribute\_Value|ViBoolean|Pass the value that you want to set the attribute to. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_CheckAttributeViInt32**
ViStatus = niDMM\_CheckAttributeViInt32(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViInt32 Attribute\_Value)
## **Purpose**
This function checks the validity of a value you specify for a ViInt32 attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|Attribute\_Value|ViInt32|Pass the value that you want to set the attribute to. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_CheckAttributeViReal64**
ViStatus = niDMM\_CheckAttributeViReal64(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViReal64 Attribute\_Value)
## **Purpose**
This function checks the validity of a value you specify for a ViReal64 attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|Attribute\_Value|ViReal64|Pass the value that you want to set the attribute to. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_CheckAttributeViSession**
ViStatus = niDMM\_CheckAttributeViSession(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViSession Attribute\_Value)
## **Purpose**
This function checks the validity of a value you specify for a ViSession attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|Attribute\_Value|ViSession|Pass the value that you want to set the attribute to. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_CheckAttributeViString**
ViStatus = niDMM\_CheckAttributeViString(ViSession Instrument\_Handle, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViChar Attribute\_Value[])
## **Purpose**
This function checks the validity of a value you specify for a ViString attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Channel\_Name|ViConstString|<p>This parameter is ignored. National Instruments DMMs do not support channel names since they only have a single channel. This parameter is included in order to support interchangeability and upgradability to multiple channel DMMs. </p><p>The default value is " " (an empty string).</p>|
|Attribute\_ID|ViAttr|Pass the ID of an attribute. |
|Attribute\_Value|ViChar[]|Pass the value that you want to set the attribute to. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ImportAttributeConfigurationFile**
ViStatus niDMM\_ImportAttributeConfigurationFile (ViSession Instrument\_Handle, ViConstString File\_Path);
## **Purpose**
Imports an attribute configuration to the session from the specified file.

You can export and import session attribute configurations only between devices with identical model numbers.

***Note**  You cannot call this function while the session is in a running state, such as while acquiring a waveform.

***Note**  Not supported on the PCMCIA4050 or the PXI/PCI4060.

**Coercion Behavior for Certain Devices**

Imported and exported attribute configurations contain coerced values for the following NIDMM devices:

- PXI/PCI/PCIe/USB4065
- PXI/PCI4070
- PXI4071
- PXI4072

NIDMM coerces attribute values when the value you set is within the allowed range for the attribute but is not one of the discrete valid values the attribute supports. For example, for an attribute that coerces values up, if you choose a value of 4 when the adjacent valid values are 1 and 10, the attribute coerces the value to 10.

**Related Topics:**

Using Attributes and Properties with NIDMM

Setting Attributes Before Reading Attributes
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|File\_Path|ViConstString|Specifies the absolute path to the file containing the attribute configuration to import. If you specify an empty or relative path, this function returns an error.<br><br>**Default File Extension:** .nidmmconfig|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ExportAttributeConfigurationFile**
ViStatus niDMM\_ExportAttributeConfigurationBuffer (ViSession Instrument\_Handle, ViInt32 Size, ViAddr Configuration);
## **Purpose**
Exports the attribute configuration of the session to the specified configuration buffer.

You can export and import session attribute configurations only between devices with identical model numbers.

This function verifies that the attributes you have configured for the session are valid. If the configuration is invalid, NIDMM returns an error.

***Note**  Not supported on the PCMCIA4050 or the PXI/PCI4060.
**Coercion Behavior for Certain Devices**

Imported and exported attribute configurations contain coerced values for the following NIDMM devices:

- PXI/PCI/PCIe/USB4065
- PXI/PCI4070
- PXI4071
- PXI4072

NIDMM coerces attribute values when the value you set is within the allowed range for the attribute but is not one of the discrete valid values the attribute supports. For example, for an attribute that coerces values up, if you choose a value of 4 when the adjacent valid values are 1 and 10, the attribute coerces the value to 10.

**Related Topics:**

Using Attributes and Properties with NIDMM

Setting Attributes Before Reading Attributes
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Size|ViInt32|Specifies the size, in bytes, of the byte array to export. If you enter 0, this function returns the needed size.|
|Configuration|ViAddr|Specifies the byte array buffer to be populated with the exported attribute configuration.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ImportAttributeConfigurationBuffer**
ViStatus niDMM\_ImportAttributeConfigurationBuffer (ViSession Instrument\_Handle, ViInt32 Size, ViAddr Configuration);
## **Purpose**
Imports an attribute configuration to the session from the specified configuration buffer.

You can export and import session attribute configurations only between devices with identical model numbers.

***Note**  You cannot call this function while the session is in a running state, such as while acquiring a waveform.
***Note**  Not supported on the PCMCIA4050 or the PXI/PCI4060.|
**Coercion Behavior for Certain Devices**

Imported and exported attribute configurations contain coerced values for the following NIDMM devices:

- PXI/PCI/PCIe/USB4065
- PXI/PCI4070
- PXI4071
- PXI4072

NIDMM coerces attribute values when the value you set is within the allowed range for the attribute but is not one of the discrete valid values the attribute supports. For example, for an attribute that coerces values up, if you choose a value of 4 when the adjacent valid values are 1 and 10, the attribute coerces the value to 10.

**Related Topics:**

Using Attributes and Properties with NIDMM

Setting Attributes Before Reading Attributes
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Size|ViInt32|Specifies the size, in bytes, of the byte array to import. If you enter 0, this function returns the needed size.|
|Configuration|ViAddr|Specifies the byte array buffer that contains the attribute configuration to import.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

