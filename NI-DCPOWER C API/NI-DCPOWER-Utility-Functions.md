# Utility Functions
  - [**niDCPower\_Disable**](#niDCPower_Disable)
  - [**niDCPower\_ResetWithChannels**](#niDCPower_ResetWithChannels)
  - [**niDCPower\_reset**](#niDCPower_reset)
  - [**niDCPower\_ResetDevice**](#niDCPower_ResetDevice)
  - [**niDCPower\_self\_test**](#niDCPower_self_test)
  - [**niDCPower\_ImportAttributeConfigurationFile**](#niDCPower_ImportAttributeConfigurationFile)
  - [**niDCPower\_ExportAttributeConfigurationFile**](#niDCPower_ExportAttributeConfigurationFile)
  - [**niDCPower\_ImportAttributeConfigurationBuffer**](#niDCPower_ImportAttributeConfigurationBuffer)
  - [**niDCPower\_ExportAttributeConfigurationBuffer**](#niDCPower_ExportAttributeConfigurationBuffer)
  - [**niDCPower\_revision\_query**](#niDCPower_revision_query)
  - [**niDCPower\_ResetWithDefaults**](#niDCPower_ResetWithDefaults)
  - [**niDCPower\_GetChannelName**](#niDCPower_GetChannelName)
  - [**niDCPower\_GetChannelNameFromString**](#niDCPower_GetChannelNameFromString)
  - [**niDCPower\_GetNextCoercionRecord**](#niDCPower_GetNextCoercionRecord)
  - [**niDCPower\_ClearInterchangeWarnings**](#niDCPower_ClearInterchangeWarnings)
  - [**niDCPower\_ResetInterchangeCheck**](#niDCPower_ResetInterchangeCheck)
  - [**niDCPower\_GetNextInterchangeWarning**](#niDCPower_GetNextInterchangeWarning)
  - [**niDCPower\_GetError**](#niDCPower_GetError)
  - [**niDCPower\_ClearError**](#niDCPower_ClearError)
  - [**niDCPower\_error\_message**](#niDCPower_error_message)
  - [**niDCPower\_LockSession**](#niDCPower_LockSession)
  - [**niDCPower\_UnlockSession**](#niDCPower_UnlockSession)
# **niDCPower\_Disable**
ViStatus niDCPower\_Disable(ViSession vi);
## **Purpose**
This function performs the same actions as the [niDCPower_ResetWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ResetWithChannels.html'\)) function, except that this function also immediately sets the [NIDCPOWER_ATTR_OUTPUT_ENABLED](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_OUTPUT_ENABLED.html'\)) attribute to VI\_FALSE.

This function opens the output relay on instruments that have an output relay.

This function applies to all channels and instruments in the session.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ResetWithChannels**
ViStatus niDCPower\_ResetWithChannels(ViSession vi);
## **Purpose**
Resets the specified channel(s) to a known state. This function disables power generation, resets channel attributes to their default values, commits the channel attributes, and leaves the channel(s) in the Uncommitted state.
### **Related topics:**
[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_reset**
ViStatus niDCPower\_reset(ViSession vi);
## **Purpose**
This function is deprecated. Use [niDCPower_ResetWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ResetWithChannels.html'\)) instead.

Resets the device to a known state. This function disables power generation, resets session attributes to their default values, commits the session attributes, and leaves the session in the Uncommitted state. Refer to the [Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\)) topic for more information about NI-DCPower software states.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ResetDevice**
ViStatus niDCPower\_ResetDevice(ViSession vi);
## **Purpose**
Resets all instruments in the session to a known state. The function disables power generation, resets all attributes for all instruments included in the session to their default values, clears errors such as overtemperature and unexpected loss of auxiliary power, commits the instrument attributes, and leaves the instrument(s) in the Uncommitted state. This function also performs a hard reset on the instrument(s) and driver software. This function has the same functionality as using reset in Measurement & Automation Explorer (MAX).

This also opens the output relay on instruments that have an output relay.
### **Related topics:**
[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_self\_test**
ViStatus niDCPower\_self\_test(ViSession vi, ViInt16 \*selfTestResult, ViChar selfTestMessage[]);
## **Purpose**
Performs the device self-test routine and returns the test result(s). Calling this function implicitly calls the [niDCPower_ResetWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ResetWithChannels.html'\)) function.

When calling this function with the PXIe-4162/4163, specify all channels of your PXIe-4162/4163 with the **resourceName** input of the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function. You cannot self test a subset of PXIe-4162/4163 channels.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|*Output*|||
|Name|Type|Description|
|selfTestResult|ViInt16\*|Returns the value result from the device self-test.|

|**Self-Test Code**|**Description**|
| :-: | :-: |
|0|Self test passed.|
|1|Self test failed.|

||||
| :- | :- | :- |
|selfTestMessage|ViChar[]|Returns the self-test result message. The size of this array must be at least 256 bytes.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ImportAttributeConfigurationFile**
ViStatus niDCPower\_ImportAttributeConfigurationFile(ViSession vi, ViConstString filePath); 
## **Purpose**
Imports a configuration to the session from the specified file.

You can export and import supported configurations only between NIDCPower devices with identical model numbers and the same number of configured channels.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  You cannot call this function while any channel is in the [Running](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html#running'\)) state.|
| :- | :- |
**Supported Configurations**

You can export and import the following configurations between NIDCPower sessions:

- Attribute configurations
- Advanced sequences

**Support for this Function**

You must set the session source mode to NIDCPOWER\_VAL\_SEQUENCE in order to configure or export and import advanced sequences.

Configuration exports from sessions created with the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function cannot be imported into sessions created with deprecated initialize functions.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Exporting and importing simple sequences in Sequence source mode is unsupported.|
| :- | :- |
**Channel Mapping Behavior**

When importing and exporting session attribute configurations between NIDCPower sessions that were initialized with different channels, the configurations of the exporting channels are mapped to the importing channels based on the order of the resources you specify in the **resourceName** input to the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.

Refer to [Import/Export Attribute Configuration Mapping Behavior](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/import-export-mapping-behavior.html'\)) for details.

**Related Topics:**

[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\))

[Using Properties and Attributes](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Using_Properties_And_Attributes.html'\))

[Setting Properties and Attributes Before Reading Them](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/setting_before_reading_attributes.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|filePath|ViConstString|The absolute path to the file that contains the configuration to import. If you specify an empty or relative path, this function returns an error.<br><br>**Default File Extension:** .nidcpowerconfig|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ExportAttributeConfigurationFile**
ViStatus niDCPower\_ExportAttributeConfigurationFile(ViSession vi, ViConstString filePath);
## **Purpose**
Exports a session configuration to the specified file.

You can export and import supported configurations only between NIDCPower devices with identical model numbers and the same number of configured channels.

This function verifies that the attributes you have configured for the session are valid. If the configuration is invalid, NIDCPower returns an error.

**Supported Configurations**

You can export and import the following configurations between NIDCPower sessions:

- Attribute configurations
- Advanced sequences

**Support for this Function**

You must set the source mode to NIDCPOWER\_VAL\_SEQUENCE in order to configure or export and import advanced sequences.

Configuration exports from sessions created with the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function cannot be imported into sessions created with deprecated initialize functions.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Exporting and importing simple sequences in Sequence source mode is unsupported.|
| :- | :- |
**Channel Mapping Behavior**

When importing and exporting session attribute configurations between NIDCPower sessions that were initialized with different channels, the configurations of the exporting channels are mapped to the importing channels based on the order of the resources you specify in the **resourceName** input to the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.

Refer to [Import/Export Attribute Configuration Mapping Behavior](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/import-export-mapping-behavior.html'\)) for details.

**Related Topics:**

[Using Properties and Attributes](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Using_Properties_And_Attributes.html'\))

[Setting Properties and Attributes Before Reading Them](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/setting_before_reading_attributes.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|filePath|ViConstString|The absolute path to a placeholder file you must create to contain the configuration you want to export. If you specify an empty or relative path, this function returns an error.<br><br>**Default file extension:** .nidcpowerconfig|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ImportAttributeConfigurationBuffer**
ViStatus niDCPower\_ImportAttributeConfigurationBuffer (ViSession vi, ViInt32 size, ViAddr configuration);
## **Purpose**
Imports a configuration to the session from the specified buffer.

You can export and import supported configurations only between NIDCPower devices with identical model numbers and the same number of configured channels.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  You cannot call this function while any channel is in the [Running](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html#running'\)) state.|
| :- | :- |
**Supported Configurations**

You can export and import the following configurations between NIDCPower sessions:

- Attribute configurations
- Advanced sequences

**Support for this Function**

You must set the source mode to NIDCPOWER\_VAL\_SEQUENCE in order to configure or export and import advanced sequences.

Configuration exports from sessions created with the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function cannot be imported into sessions created with deprecated initialize functions.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Exporting and importing simple sequences in Sequence source mode is unsupported.|
| :- | :- |
**Channel Mapping Behavior**

When importing and exporting session attribute configurations between NIDCPower sessions that were initialized with different channels, the configurations of the exporting channels are mapped to the importing channels based on the order of the resources you specify in the **resourceName** input to the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.

Refer to [Import/Export Attribute Configuration Mapping Behavior](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/import-export-mapping-behavior.html'\)) for details.

**Related Topics:**

[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\))

[Using Properties and Attributes](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Using_Properties_And_Attributes.html'\))

[Setting Properties and Attributes Before Reading Them](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/setting_before_reading_attributes.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|size|ViInt32|Specifies the size, in bytes, of the byte array to import. If you enter 0, this function returns the needed size.|
|configuration|ViAddr|Specifies the byte array buffer that contains the attribute configuration to import.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ExportAttributeConfigurationBuffer**
ViStatus niDCPower\_ExportAttributeConfigurationBuffer (ViSession vi, ViInt32 size, ViAddr configuration);
## **Purpose**
Exports a session configuration to a buffer.

You can export and import supported configurations only between NIDCPower devices with identical model numbers and the same number of configured channels.

This function verifies that the attributes you have configured for the session are valid. If the configuration is invalid, NIDCPower returns an error.

**Supported Configurations**

You can export and import the following configurations between NIDCPower sessions:

- Attribute configurations
- Advanced sequences

**Support for this Function**

You must set the source mode to NIDCPOWER\_VAL\_SEQUENCE in order to configure or export and import advanced sequences.

Configuration exports from sessions created with the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function cannot be imported into sessions created with deprecated initialize functions.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Exporting and importing simple sequences in Sequence source mode is unsupported.|
| :- | :- |
**Channel Mapping Behavior**

When importing and exporting session attribute configurations between NIDCPower sessions that were initialized with different channels, the configurations of the exporting channels are mapped to the importing channels based on the order of the resources you specify in the **resourceName** input to the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.

Refer to [Import/Export Attribute Configuration Mapping Behavior](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/import-export-mapping-behavior.html'\)) for details.

**Related Topics:**

[Using Properties and Attributes](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Using_Properties_And_Attributes.html'\))

[Setting Properties and Attributes Before Reading Them](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/setting_before_reading_attributes.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|size|ViInt32|Specifies the size, in bytes, of the byte array to export. If you enter 0, this function returns the needed size.|
|configuration|ViAddr|Specifies the byte array buffer to be populated with the exported attribute configuration.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_revision\_query**
ViStatus niDCPower\_revision\_query(ViSession vi, ViChar instrumentDriverRevision[], ViChar firmwareRevision[]);
## **Purpose**
Returns the revision information of NI-DCPower and the device firmware.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|*Output*|||
|Name|Type|Description|
|instrumentDriverRevision|ViChar[]|<p>Returns the driver revision information for NI-DCPower. </p><p>In multi-instrument sessions, this function returns an error if any instruments have different firmware revisions. In this case, instead of using this function, read the NIDCPOWER\_ATTR\_INSTRUMENT\_FIRMWARE\_REVISION attribute for the instrument you specify.</p>|
|firmwareRevision|ViChar[]|Returns firmware revision information for the device you are using. The size of this array must be at least 256 bytes.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ResetWithDefaults**
ViStatus niDCPower\_ResetWithDefaults(ViSession vi);
## **Purpose**
Resets all channels in the session to a known state. This function disables power generation, resets session attributes to their default values, commits the session attributes, and leaves the session in the [Running](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html#running'\)) state. In addition to exhibiting the behavior of the [niDCPower_ResetWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ResetWithChannels.html'\)) function, this function can assign user-defined default values for configurable attributes from the IVI configuration.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_GetChannelName**
ViStatus niDCPower\_GetChannelName(ViSession vi, ViInt32 index, ViInt32 bufferSize, ViChar channelName[]);
## **Purpose**
Returns channel name(s) from a one-based index. Use the [NIDCPOWER_ATTR_CHANNEL_COUNT](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CHANNEL_COUNT.html'\)) attribute to determine the upper bound of valid values for **index**. 

Use this function to identify the fully qualified names of channels. Fully qualified channel names are required to access channels in multi-instrument sessions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|index|ViInt32|Specifies which output channel name to return. The index values begin at 1.|
|bufferSize|ViInt32|Specifies the number of bytes in the ViChar array you specify for **channelName**. If the **channelName**, including the terminating NUL byte, contains more bytes than you indicate in this attribute, the function copies (buffer size - 1) bytes into the buffer, places an ASCII NUL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is 123456 and the buffer size is 4, the function places 123 into the buffer and returns 7.<br><br>If you pass 0, you can pass VI\_NULL for **channelName**.|
|*Output*|||
|Name|Type|Description|
|channelName|ViChar[]|Returns a string of the channel name(s).|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)). To obtain additional information concerning the error condition, call [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)). |

# **niDCPower\_GetChannelNameFromString**
ViStatus niDCPower\_GetChannelNameFromString(ViSession vi, ViInt32 index, ViInt32 bufferSize, ViChar channelName[]);
## **Purpose**
Returns a comma-separated list of channel names from a string index list.

Use this function to identify the fully qualified names of channels. Fully qualified channel names are required to access channels in multi-instrument sessions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|index|ViChar|<p>Specifies an index list for the channels in the session. </p><p>Valid values are from zero to the total number of channels in the session minus one. The index string can be one of the following formats:</p><p>- A comma-separated list - for example, "0,2,3,1"</p><p>- A range using a hyphen - for example, "0-3"</p><p>- A range using a colon - for example, "0:3"</p><p>You can combine comma-separated lists and ranges that use a hyphen or colon. Both out-of-order and repeated indices are supported ("2,3,0", "1,2,2,3"). White space characters, including spaces, tabs, feeds, and carriage returns, are allowed between characters. Ranges can be incrementing or decrementing.</p>|
|bufferSize|ViInt32|Specifies the number of bytes in the ViChar array you specify for **channelName**. If the **channelName**, including the terminating NUL byte, contains more bytes than you indicate in this attribute, the function copies (buffer size - 1) bytes into the buffer, places an ASCII NUL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is 123456 and the buffer size is 4, the function places 123 into the buffer and returns 7.<br><br>If you pass 0, you can pass VI\_NULL for **channelName**.|
|*Output*|||
|Name|Type|Description|
|channelName|ViChar[]|Returns a string of the channel name(s).|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)). To obtain additional information concerning the error condition, call [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)). |

# **niDCPower\_GetNextCoercionRecord**
ViStatus niDCPower\_GetNextCoercionRecord(ViSession vi, ViInt32 bufferSize, ViChar coercionRecord[]);
## **Purpose**
Returns the coercion information associated with the IVI session and clears the earliest instance in which NI-DCPower coerced a value you specified.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|bufferSize|ViInt32|Specifies the number of bytes in the ViChar array you specify for **coercionRecord**. If the next coercion record string, including the terminating NUL byte, contains more bytes than you indicate in this attribute, the function copies (buffer size - 1) bytes into the buffer, places an ASCII NUL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is 123456 and the buffer size is 4, the function places 123 into the buffer and returns 7.<br><br>If you pass 0, you can pass VI\_NULL for **coercionRecord**.|
|*Output*|||
|Name|Type|Description|
|coercionRecord|ViChar[]|Returns the next **coercionRecord** for the IVI session. If there are no **coercionRecords**, the function returns an empty string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)). To obtain additional information concerning the error condition, call [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)). |

# **niDCPower\_ClearInterchangeWarnings**
ViStatus niDCPower\_ClearInterchangeWarnings(ViSession vi);
## **Purpose**
Clears the list of current interchange warnings.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ResetInterchangeCheck**
ViStatus niDCPower\_ResetInterchangeCheck(ViSession vi);
## **Purpose**
When developing a complex test system that consists of multiple test modules, it is generally a good idea to design the test modules so that they can run in any order. To do so requires ensuring that each test module completely configures the state of each instrument it uses. If a particular test module does not completely configure the state of an instrument, the state of the instrument depends on the configuration from a previously executed test module. If you execute the test modules in a different order, the behavior of the instrument and therefore the entire test module is likely to change. This change in behavior is generally instrument specific and represents an interchangeability problem.

You can use this function to test for such cases. After you call this function, the interchangeability checking algorithms in the specific driver ignore all previous configuration operations. By calling this function at the beginning of a test module, you can determine whether the test module has dependencies on the operation of previously executed test modules.

This function does not clear the interchangeability warnings from the list of previously recorded interchangeability warnings. If you want to guarantee that the [niDCPower_GetNextInterchangeWarning](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetNextInterchangeWarning.html'\)) function only returns those interchangeability warnings that are generated after calling this function, you must clear the list of interchangeability warnings. You can clear the interchangeability warnings list by repeatedly calling the niDCPower\_GetNextInterchangeWarning function until no more interchangeability warnings are returned. If you are not interested in the content of those warnings, you can call the [niDCPower_ClearInterchangeWarnings](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ClearInterchangeWarnings.html'\)) function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  niDCPower\_GetNextInterchangeWarning does not mark any attributes for an interchange check.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_GetNextInterchangeWarning**
ViStatus niDCPower\_GetNextInterchangeWarning(ViSession vi, ViInt32 bufferSize, ViChar interchangeWarning[]);
## **Purpose**
This function returns the interchangeability warning associated with the IVI session. It retrieves and clears the earliest instance in which the class driver recorded an interchangeability warning. Interchangeability warnings indicate that using your application with a different device may cause a different behavior.

NI-DCPower performs interchangeability checking when the [NIDCPOWER_ATTR_INTERCHANGE_CHECK](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm','NIDCPOWER_ATTR_INTERCHANGE_CHECK.html'\)) attribute is set to VI\_TRUE. This function returns an empty string in warning if no interchangeability warnings remain for the session. In general, NI-DCPower generates interchangeability warnings when an attribute that affects the behavior of the device is in a state that you did not specify.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|bufferSize|ViInt32|Specifies the number of bytes in the ViChar array you specify for **interchangeWarning**. If the next interchangeability warning string, including the terminating NUL byte, contains more bytes than you indicate in this attribute, the function copies (buffer size - 1) bytes into the buffer, places an ASCII NUL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is 123456 and the buffer size is 4, the function places 123 into the buffer and returns 7. <br><br>If you pass 0, you can pass VI\_NULL for **interchangeWarning**.|
|*Output*|||
|Name|Type|Description|
|interchangeWarning|ViChar[]|Returns the next interchange warning for the IVI session. If there are no interchange warnings, the function returns an empty string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)). To obtain additional information concerning the error condition, call [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)). |

# **niDCPower\_GetError**
ViStatus niDCPower\_GetError(ViSession vi, ViStatus \*code, ViInt32 bufferSize, ViChar description[]);
## **Purpose**
Retrieves and then clears the IVI error information for the session or the current execution thread unless **bufferSize** is 0, in which case the function does not clear the error information. By passing 0 for the buffer size, you can ascertain the buffer size required to get the entire error description string and then call the function again with a sufficiently large buffer size.

If the user specifies a valid IVI session for **vi**, this function retrieves and then clears the error information for the session. If the user passes VI\_NULL for **vi**, this function retrieves and then clears the error information for the current execution thread. If **vi** is an invalid session, the function does nothing and returns an error. Normally, the error information describes the first error that occurred since the user last called niDCPower\_GetError or [niDCPower_ClearError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ClearError.html'\)).
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|bufferSize|ViInt32|Specifies the number of bytes in the ViChar array you specify for **description**.<br><br>If the error description, including the terminating NUL byte, contains more bytes than you indicate in this attribute, the function copies (buffer size - 1) bytes into the buffer, places an ASCII NUL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is 123456 and the buffer size is 4, the function places 123 into the buffer and returns 7.<br><br>If you pass 0 for this attribute, you can pass VI\_NULL for **description**.|
|*Output*|||
|Name|Type|Description|
|Code|ViStatus\*|Returns the error code for the session or execution thread.|
|description|ViChar[]|Returns the error description for the IVI session or execution thread. If there is no description, the function returns an empty string.<br><br>The buffer must contain at least as many elements as the value you specify with **bufferSize**. If the error description, including the terminating NUL byte, contains more bytes than you indicate with **bufferSize**, the function copies (buffer size - 1) bytes into the buffer, places an ASCII NUL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is 123456 and the buffer size is 4, the function places 123 into the buffer and returns 7.<br><br>If you pass 0 for **bufferSize**, you can pass VI\_NULL for this attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)). To obtain additional information concerning the error condition, call niDCPower\_GetError. |

# **niDCPower\_ClearError**
ViStatus niDCPower\_ClearError(ViSession vi);
## **Purpose**
Clears the error code and error description for the IVI session. If the user specifies a valid IVI session for **vi**, this function clears the error information for the session. If the user passes VI\_NULL for **vi**, this function clears the error information for the current execution thread. If the ViSession parameter is an invalid session, the function does nothing and returns an error.
The function clears the error code by setting it to VI\_SUCCESS. If the error description string is non-NULL, the function de-allocates the error description string and sets the address to VI\_NULL.

Maintaining the error information separately for each thread is useful if the user does not have a session handle to pass to the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function, which occurs when a call to [niDCPower_InitializeWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithChannels.html'\)) fails.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_error\_message**
ViStatus niDCPower\_error\_message(ViSession vi, ViStatus errorCode, ViChar errorMessage[256]);
## **Purpose**
Converts a status code returned by an instrument driver function into a user-readable string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|errorCode|ViStatus|Specifies the **status** parameter that is returned from any of the NI-DCPower functions.|
|*Output*|||
|Name|Type|Description|
|error\_message|ViChar[]|Returns the user-readable message string that corresponds to the status code you specify.<br><br>You must pass a ViChar array with at least 256 bytes.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_LockSession**
ViStatus niDCPower\_LockSession(ViSession vi, ViBoolean \*callerHasLock);
## **Purpose**
Obtains a multithread lock on the device session. Before doing so, the software waits until all other execution threads release their locks on the device session.

Other threads may have obtained a lock on this session for the following reasons:

- The application called the niDCPower\_LockSession function.
- A call to NI-DCPower locked the session.
- A call to the IVI engine locked the session.
- After a call to the niDCPower\_LockSession function returns successfully, no other threads can access the device session until you call the [niDCPower_UnlockSession](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_UnlockSession.html'\)) function.
- Use the niDCPower\_LockSession function and the niDCPower\_UnlockSession function around a sequence of calls to instrument driver functions if you require that the device retain its settings through the end of the sequence.

You can safely make nested calls to the niDCPower\_LockSession function within the same thread. To completely unlock the session, you must balance each call to the niDCPower\_LockSession function with a call to the niDCPower\_UnlockSession function. If, however, you use **Caller\_Has\_Lock** in all calls to the niDCPower\_LockSession and niDCPower\_UnlockSession function within a function, the IVI Library locks the session only once within the function regardless of the number of calls you make to the niDCPower\_LockSession function. This behavior allows you to call the niDCPower\_UnlockSession function just once at the end of the function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|*Output*|||
|Name|Type|Description|
|callerHasLock|ViBoolean\*|<p>This parameter is optional. If you do not want to use this parameter, pass VI\_NULL. <br><br>Use this parameter in complex functions to keep track of whether you obtain a lock and therefore need to unlock the session. Pass the address of a local ViBoolean variable. In the declaration of the local variable, initialize it to VI\_FALSE. Pass the address of the same local variable to any other calls you make to the niDCPower\_LockSession function or the niDCPower\_UnlockSession function in the same function.<br><br>The parameter is an input/output parameter. The niDCPower\_LockSession and niDCPower\_UnlockSession functions each inspect the current value and take the following actions. </p><p>- If the value is VI\_TRUE, the niDCPower\_LockSession function does not lock the session again.</p><p>- If the value is VI\_FALSE, the niDCPower\_LockSession function obtains the lock and sets the value of the parameter to VI\_TRUE.</p><p>- If the value is VI\_FALSE, the niDCPower\_UnlockSession function does not attempt to unlock the session.</p><p>- If the value is VI\_TRUE, the niDCPower\_UnlockSession function releases the lock and sets the value of the parameter to VI\_FALSE.</p><p>Thus, you can, call the niDCPower\_UnlockSession function at the end of your function without worrying about whether you actually have the lock, as shown in the following example.<br><br>ViStatus TestFunc (ViSession vi, ViInt32 flags)<br>{<br>ViStatus error = VI\_SUCCESS;<br>ViBoolean haveLock = VI\_FALSE;<br><br>if (flags & BIT\_1)<br>{<br>viCheckErr( niDCPower\_LockSession(vi, &haveLock));<br>viCheckErr( TakeAction1(vi));<br>if (flags & BIT\_2)<br>{<br>viCheckErr( niDCPower\_UnlockSession(vi, &haveLock));<br>viCheckErr( TakeAction2(vi));<br>viCheckErr( niDCPower\_LockSession(vi, &haveLock);<br>} <br>if (flags & BIT\_3)<br>viCheckErr( TakeAction3(vi));<br>}<br><br>Error:<br>/\*At this point, you cannot really be sure that you have the lock. Fortunately, the haveLock variable takes care of that for you.\*/<br>niDCPower\_UnlockSession(vi, &haveLock);<br>return error;<br>}</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_UnlockSession**
ViStatus niDCPower\_UnlockSession(ViSession vi, ViBoolean \*callerHasLock);
## **Purpose**
Releases a lock that you acquired on an device session using [niDCPower_LockSession](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_LockSession.html'\)). Refer to niDCPower\_LockSession for additional information on session locks.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|*Output*|||
|Name|Type|Description|
|callerHasLock|ViBoolean\*|<p>This attribute is optional. If you do not want to use this attribute, pass VI\_NULL. <br><br>Use this attribute in complex functions to keep track of whether you obtain a lock and therefore need to unlock the session.<br><br>Pass the address of a local ViBoolean variable. In the declaration of the local variable, initialize it to VI\_FALSE. Pass the address of the same local variable to any other calls you make to niDCPower\_LockSession or niDCPower\_UnlockSessionin the same function.<br><br>The parameter is an input/output parameter. niDCPower\_LockSession and niDCPower\_UnlockSessioneach inspect the current value and take the following actions. </p><p>- If the value is VI\_TRUE, niDCPower\_LockSession does not lock the session again.</p><p>- If the value is VI\_FALSE, niDCPower\_LockSession obtains the lock and sets the value of the parameter to VI\_TRUE.</p><p>- If the value is VI\_FALSE, niDCPower\_UnlockSessiondoes not attempt to unlock the session.</p><p>- If the value is VI\_TRUE, niDCPower\_UnlockSessionreleases the lock and sets the value of the parameter to VI\_FALSE.</p><p>Thus, you can, call niDCPower\_UnlockSession at the end of your function without worrying about whether you actually have the lock, as the following example shows.<br><br>ViStatus TestFunc (ViSession vi, ViInt32 flags)<br>{<br>ViStatus error = VI\_SUCCESS;<br>ViBoolean haveLock = VI\_FALSE;<br><br>if (flags & BIT\_1)<br>{<br>viCheckErr( niDCPower\_LockSession(vi, &haveLock));<br>viCheckErr( TakeAction1(vi));<br>if (flags & BIT\_2)<br>{<br>viCheckErr( niDCPower\_UnlockSession(vi, &haveLock));<br>viCheckErr( TakeAction2(vi));<br>viCheckErr( niDCPower\_LockSession(vi, &haveLock);<br>} <br>if (flags & BIT\_3)<br>viCheckErr( TakeAction3(vi));<br>}<br><br>Error:<br>/\*At this point, you cannot really be sure that you have the lock. Fortunately, the haveLock variable takes care of that for you.\*/<br>niDCPower\_UnlockSession(vi, &haveLock);<br>return error;<br>}</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

