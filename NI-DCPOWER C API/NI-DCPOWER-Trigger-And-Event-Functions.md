# Trigger And Event Functions
  - [**niDCPower\_ConfigureDigitalEdgeStartTriggerWithChannels**](#niDCPower_ConfigureDigitalEdgeStartTriggerWithChannels)
  - [**niDCPower\_ConfigureDigitalEdgeStartTrigger**](#niDCPower_ConfigureDigitalEdgeStartTrigger)
  - [**niDCPower\_ConfigureSoftwareEdgeStartTriggerWithChannels**](#niDCPower_ConfigureSoftwareEdgeStartTriggerWithChannels)
  - [**niDCPower\_ConfigureSoftwareEdgeStartTrigger**](#niDCPower_ConfigureSoftwareEdgeStartTrigger)
  - [**niDCPower\_DisableStartTriggerWithChannels**](#niDCPower_DisableStartTriggerWithChannels)
  - [**niDCPower\_DisableStartTrigger**](#niDCPower_DisableStartTrigger)
  - [**niDCPower\_ConfigureDigitalEdgeSourceTriggerWithChannels**](#niDCPower_ConfigureDigitalEdgeSourceTriggerWithChannels)
  - [**niDCPower\_ConfigureDigitalEdgeSourceTrigger**](#niDCPower_ConfigureDigitalEdgeSourceTrigger)
  - [**niDCPower\_ConfigureSoftwareEdgeSourceTriggerWithChannels**](#niDCPower_ConfigureSoftwareEdgeSourceTriggerWithChannels)
  - [**niDCPower\_ConfigureSoftwareEdgeSourceTrigger**](#niDCPower_ConfigureSoftwareEdgeSourceTrigger)
  - [**niDCPower\_DisableSourceTriggerWithChannels**](#niDCPower_DisableSourceTriggerWithChannels)
  - [**niDCPower\_DisableSourceTrigger**](#niDCPower_DisableSourceTrigger)
  - [**niDCPower\_ConfigureDigitalEdgeMeasureTriggerWithChannels**](#niDCPower_ConfigureDigitalEdgeMeasureTriggerWithChannels)
  - [**niDCPower\_ConfigureDigitalEdgeMeasureTrigger**](#niDCPower_ConfigureDigitalEdgeMeasureTrigger)
  - [**niDCPower\_ConfigureSoftwareEdgeMeasureTriggerWithChannels**](#niDCPower_ConfigureSoftwareEdgeMeasureTriggerWithChannels)
  - [**niDCPower\_ConfigureSoftwareEdgeMeasureTrigger**](#niDCPower_ConfigureSoftwareEdgeMeasureTrigger)
  - [**niDCPower\_ConfigureDigitalEdgeSequenceAdvanceTriggerWithChannels**](#niDCPower_ConfigureDigitalEdgeSequenceAdvanceTriggerWithChannels)
  - [**niDCPower\_ConfigureDigitalEdgeSequenceAdvanceTrigger**](#niDCPower_ConfigureDigitalEdgeSequenceAdvanceTrigger)
  - [**niDCPower\_ConfigureSoftwareEdgeSequenceAdvanceTriggerWithChannels**](#niDCPower_ConfigureSoftwareEdgeSequenceAdvanceTriggerWithChannels)
  - [**niDCPower\_ConfigureSoftwareEdgeSequenceAdvanceTrigger**](#niDCPower_ConfigureSoftwareEdgeSequenceAdvanceTrigger)
  - [**niDCPower\_DisableSequenceAdvanceTriggerWithChannels**](#niDCPower_DisableSequenceAdvanceTriggerWithChannels)
  - [**niDCPower\_DisableSequenceAdvanceTrigger**](#niDCPower_DisableSequenceAdvanceTrigger)
  - [**niDCPower\_ConfigureDigitalEdgePulseTriggerWithChannels**](#niDCPower_ConfigureDigitalEdgePulseTriggerWithChannels)
  - [**niDCPower\_ConfigureDigitalEdgePulseTrigger**](#niDCPower_ConfigureDigitalEdgePulseTrigger)
  - [**niDCPower\_ConfigureSoftwareEdgePulseTriggerWithChannels**](#niDCPower_ConfigureSoftwareEdgePulseTriggerWithChannels)
  - [**niDCPower\_ConfigureSoftwareEdgePulseTrigger**](#niDCPower_ConfigureSoftwareEdgePulseTrigger)
  - [**niDCPower\_DisablePulseTriggerWithChannels**](#niDCPower_DisablePulseTriggerWithChannels)
  - [**niDCPower\_DisablePulseTrigger**](#niDCPower_DisablePulseTrigger)
  - [**niDCPower\_ConfigureDigitalEdgeShutdownTriggerWithChannels**](#niDCPower_ConfigureDigitalEdgeShutdownTriggerWithChannels)
  - [**niDCPower\_ConfigureSoftwareEdgeShutdownTriggerWithChannels**](#niDCPower_ConfigureSoftwareEdgeShutdownTriggerWithChannels)
  - [**niDCPower\_DisableShutdownTriggerWithChannels**](#niDCPower_DisableShutdownTriggerWithChannels)
  - [**niDCPower\_ExportSignalWithChannels**](#niDCPower_ExportSignalWithChannels)
  - [**niDCPower\_ExportSignal**](#niDCPower_ExportSignal)
  - [**niDCPower\_SendSoftwareEdgeTriggerWithChannels**](#niDCPower_SendSoftwareEdgeTriggerWithChannels)
  - [**niDCPower\_SendSoftwareEdgeTrigger**](#niDCPower_SendSoftwareEdgeTrigger)
  - [**niDCPower\_WaitForEventWithChannels**](#niDCPower_WaitForEventWithChannels)
  - [**niDCPower\_WaitForEvent**](#niDCPower_WaitForEvent)
# **niDCPower\_ConfigureDigitalEdgeStartTriggerWithChannels**
ViStatus niDCPower\_ConfigureDigitalEdgeStartTriggerWithChannels(ViSession vi, ViConstString inputTerminal, ViInt32 edge);
## **Purpose**
Configures the Start trigger for digital edge triggering.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|inputTerminal|ViConstString|<p>Specifies the input terminal for the digital edge Start trigger. </p><p>You can specify any valid input terminal for this function. Valid terminals are listed in MAX under the **Device Routes** tab. For the PXIe-4147 and PXIe-4162/4163, refer to the Signal Routing topic for the device to determine which routes are available. This information is not available on a Device Routes tab in MAX.</p><p>Specify the input terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal. The input terminal can also be a terminal from another instrument or channel. For example, you can set the input terminal on Dev1 to be /Dev2/Engine0/SourceCompleteEvent, where Engine0 is channel 0.</p>|
|edge|ViInt32|Specifies whether to configure the Start trigger to assert on the rising or falling edge.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureDigitalEdgeStartTrigger**
ViStatus niDCPower\_ConfigureDigitalEdgeStartTrigger(ViSession vi, ViConstString inputTerminal, ViInt32 edge);
## **Purpose**
This function is deprecated. Use [niDCPower_ConfigureDigitalEdgeStartTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureDigitalEdgeStartTriggerWithChannels.html'\)) instead.

Configures the Start trigger for digital edge triggering.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|inputTerminal|ViConstString|<p>Specifies the input terminal for the digital edge Start trigger. </p><p>You can specify any valid input terminal for this function. Valid terminals are listed in MAX under the **Device Routes** tab. For the PXIe-4147 and PXIe-4162/4163, refer to the Signal Routing topic for the device to determine which routes are available. This information is not available on a Device Routes tab in MAX. </p><p>Input terminals can be specified in one of two ways. If the device is named Dev1 and your terminal is PXI\_Trig0, you can specify the terminal with the fully qualified terminal name, /Dev1/PXI\_Trig0, or with the shortened terminal name, PXI\_Trig0. The input terminal can also be a terminal from another device. For example, you can set the input terminal on Dev1 to be /Dev2/SourceCompleteEvent.</p>|
|edge|ViInt32|Specifies whether to configure the Start trigger to assert on the rising or falling edge.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureSoftwareEdgeStartTriggerWithChannels**
ViStatus niDCPower\_ConfigureSoftwareEdgeStartTriggerWithChannels(ViSession vi);
## **Purpose**
Configures the Start trigger for software edge triggering. Use the [niDCPower_SendSoftwareEdgeTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_SendSoftwareEdgeTriggerWithChannels.html'\)) function to assert the trigger condition.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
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

# **niDCPower\_ConfigureSoftwareEdgeStartTrigger**
ViStatus niDCPower\_ConfigureSoftwareEdgeStartTrigger(ViSession vi);
## **Purpose**
This function is deprecated. Use [niDCPower_ConfigureSoftwareEdgeStartTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureSoftwareEdgeStartTriggerWithChannels.html'\)) instead.

Configures the Start trigger for software triggering. Use the [niDCPower_SendSoftwareEdgeTrigger](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_SendSoftwareEdgeTrigger.html'\)) function to assert the trigger condition.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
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

# **niDCPower\_DisableStartTriggerWithChannels**
ViStatus niDCPower\_DisableStartTriggerWithChannels(ViSession vi);
## **Purpose**
Disables the Start trigger. The specified channel(s) do not wait for a Start trigger when starting generation or acquisition.

This function is necessary only if you configured a Start trigger in the past and now want to disable it.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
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

# **niDCPower\_DisableStartTrigger**
ViStatus niDCPower\_DisableStartTrigger(ViSession vi);
## **Purpose**
This function is deprecated. Use [niDCPower_DisableStartTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_DisableStartTriggerWithChannels.html'\)) instead.

Disables the Start trigger. The device does not wait for a Start trigger when starting generation or acquisition.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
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

# **niDCPower\_ConfigureDigitalEdgeSourceTriggerWithChannels**
ViStatus niDCPower\_ConfigureDigitalEdgeSourceTriggerWithChannels(ViSession vi, ViConstString inputTerminal, ViInt32 edge);
## **Purpose**
Configures the Source trigger for digital edge triggering.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||||
| :- | :- | :- | :- | :- |
|Name|Type|Description|||
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|||
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|||
|inputTerminal|ViConstString|<p>Specifies the input terminal for the digital edge Source trigger. </p><p>You can specify any valid input terminal for this function. Valid terminals are listed in MAX under the **Device Routes** tab. For the PXIe-4147 and PXIe-4162/4163, refer to the Signal Routing topic for the device to determine which routes are available. This information is not available on a Device Routes tab in MAX.</p><p>Specify the input terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal. The input terminal can also be a terminal from another instrument or channel. For example, you can set the input terminal on Dev1 to be /Dev2/Engine0/SourceCompleteEvent, where edge</p>|ViInt32|Specifies whether to configure the Source trigger to assert on the rising or falling edge.<br>**Defined Values:** |

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|

||||||
| :- | :- | :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureDigitalEdgeSourceTrigger**
ViStatus niDCPower\_ConfigureDigitalEdgeSourceTrigger(ViSession vi, ViConstString inputTerminal, ViInt32 edge);
## **Purpose**
This function is deprecated. Use [niDCPower_ConfigureDigitalEdgeSourceTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureDigitalEdgeSourceTriggerWithChannels.html'\)) instead.

Configures the Source trigger for digital edge triggering.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|inputTerminal|ViConstString|<p>Specifies the input terminal for the digital edge Source trigger. </p><p>You can specify any valid input terminal for this function. Valid terminals are listed in MAX under the **Device Routes** tab. For the PXIe-4147 and PXIe-4162/4163, refer to the Signal Routing topic for the device to determine which routes are available. This information is not available on a Device Routes tab in MAX. </p><p>Input terminals can be specified in one of two ways. If the device is named Dev1 and your terminal is PXI\_Trig0, you can specify the terminal with the fully qualified terminal name, /Dev1/PXI\_Trig0, or with the shortened terminal name, PXI\_Trig0. The input terminal can also be a terminal from another device. For example, you can set the input terminal on Dev1 to be /Dev2/SourceCompleteEvent.</p>|
|edge|ViInt32|Specifies whether to configure the Source trigger to assert on the rising or falling edge.<br>**Defined Values:** |

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureSoftwareEdgeSourceTriggerWithChannels**
ViStatus niDCPower\_ConfigureSoftwareEdgeSourceTriggerWithChannels(ViSession vi);
## **Purpose**
Configures the Source trigger for software edge triggering. Use the [niDCPower_SendSoftwareEdgeTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_SendSoftwareEdgeTriggerWithChannels.html'\)) function to assert the trigger condition.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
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

# **niDCPower\_ConfigureSoftwareEdgeSourceTrigger**
ViStatus niDCPower\_ConfigureSoftwareEdgeSourceTrigger(ViSession vi);
## **Purpose**
This function is deprecated. Use [niDCPower_ConfigureSoftwareEdgeSourceTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureSoftwareEdgeSourceTriggerWithChannels.html'\)) instead.

Configures the Source trigger for software triggering. Use the [niDCPower_SendSoftwareEdgeTrigger](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_SendSoftwareEdgeTrigger.html'\)) function to assert the trigger condition.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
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

# **niDCPower\_DisableSourceTriggerWithChannels**
ViStatus niDCPower\_DisableSourceTriggerWithChannels(ViSession vi);
## **Purpose**
Disables the Source trigger. The specified channel(s) do not wait for a source trigger before performing a source operation.

This function is necessary only if you configured a Source trigger in the past and now want to disable it.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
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

# **niDCPower\_DisableSourceTrigger**
ViStatus niDCPower\_DisableSourceTrigger(ViSession vi);
## **Purpose**
This function is deprecated. Use [niDCPower_DisableSourceTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_DisableSourceTriggerWithChannels.html'\)) instead.

Disables the Source trigger. The device does not wait for a source trigger before performing a source operation. Refer to the [Single Point Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Singlept.html'\)) and [Sequence Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Sequencing.html'\)) topics for more information about the Source trigger. 

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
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

# **niDCPower\_ConfigureDigitalEdgeMeasureTriggerWithChannels**
ViStatus niDCPower\_ConfigureDigitalEdgeMeasureTriggerWithChannels(ViSession vi, ViConstString inputTerminal, ViInt32 edge);
## **Purpose**
Configures the Measure trigger for digital edge triggering.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|inputTerminal|ViConstString|<p>Specifies the input terminal for the digital edge Measure trigger. </p><p>You can specify any valid input terminal for this function. Valid terminals are listed in MAX under the **Device Routes** tab. For the PXIe-4147 and PXIe-4162/4163, refer to the Signal Routing topic for the device to determine which routes are available. This information is not available on a Device Routes tab in MAX.</p><p>Specify the input terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal. The input terminal can also be a terminal from another instrument or channel. For example, you can set the input terminal on Dev1 to be /Dev2/Engine0/SourceCompleteEvent, where Engine0 is channel 0.</p>|
|edge|ViInt32|Specifies whether to configure the Measure trigger to assert on the rising or falling edge.<br>**Defined Values:** |

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureDigitalEdgeMeasureTrigger**
ViStatus niDCPower\_ConfigureDigitalEdgeMeasureTrigger(ViSession vi, ViConstString inputTerminal, ViInt32 edge);
## **Purpose**
This function is deprecated. Use [niDCPower_ConfigureDigitalEdgeMeasureTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureDigitalEdgeMeasureTriggerWithChannels.html'\)) instead.

Configures the Measure trigger for digital edge triggering.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|inputTerminal|ViConstString|<p>Specifies the input terminal for the digital edge Measure trigger. </p><p>You can specify any valid input terminal for this function. Valid terminals are listed in MAX under the **Device Routes** tab. For PXIe-4147 and PXIe-4162/4163, refer to the Signal Routing topic for the device to determine which routes are available. This information is not available on a Device Routes tab in MAX. </p><p>Input terminals can be specified in one of two ways. If the device is named Dev1 and your terminal is PXI\_Trig0, you can specify the terminal with the fully qualified terminal name, /Dev1/PXI\_Trig0, or with the shortened terminal name, PXI\_Trig0. The input terminal can also be a terminal from another device. For example, you can set the input terminal on Dev1 to be /Dev2/SourceCompleteEvent.</p>|
|edge|ViInt32|Specifies whether to configure the Measure trigger to assert on the rising or falling edge.<br>**Defined Values:** |

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureSoftwareEdgeMeasureTriggerWithChannels**
ViStatus niDCPower\_ConfigureSoftwareEdgeMeasureTriggerWithChannels(ViSession vi);
## **Purpose**
Configures the Measure trigger for software edge triggering. Use the [niDCPower_SendSoftwareEdgeTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_SendSoftwareEdgeTriggerWithChannels.html'\)) function to assert the trigger condition.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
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

# **niDCPower\_ConfigureSoftwareEdgeMeasureTrigger**
ViStatus niDCPower\_ConfigureSoftwareEdgeMeasureTrigger(ViSession vi);
## **Purpose**
This function is deprecated. Use [niDCPower_ConfigureSoftwareEdgeMeasureTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureSoftwareEdgeMeasureTriggerWithChannels.html'\)) instead.

Configures the Measure trigger for software triggering. Use the [niDCPower_SendSoftwareEdgeTrigger](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_SendSoftwareEdgeTrigger.html'\)) function to assert the trigger condition.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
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

# **niDCPower\_ConfigureDigitalEdgeSequenceAdvanceTriggerWithChannels**
ViStatus niDCPower\_ConfigureDigitalEdgeSequenceAdvanceTriggerWithChannels(ViSession vi, ViConstString inputTerminal, ViInt32 edge);
## **Purpose**
Configures the Sequence Advance trigger for digital edge triggering.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|inputTerminal|ViConstString|<p>Specifies the input terminal for the digital edge Sequence Advance trigger. </p><p>You can specify any valid input terminal for this function. Valid terminals are listed in MAX under the **Device Routes** tab. For the PXIe-4147 and PXIe-4162/4163, refer to the Signal Routing topic for the device to determine which routes are available. This information is not available on a Device Routes tab in MAX.</p><p>Specify the input terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal. The input terminal can also be a terminal from another instrument or channel. For example, you can set the input terminal on Dev1 to be /Dev2/Engine0/SourceCompleteEvent, where Engine0 is channel 0.</p>|
|edge|ViInt32|Specifies whether to configure the Sequence Advance trigger to assert on the rising or falling edge.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureDigitalEdgeSequenceAdvanceTrigger**
ViStatus niDCPower\_ConfigureDigitalEdgeSequenceAdvanceTrigger(ViSession vi, ViConstString inputTerminal, ViInt32 edge);
## **Purpose**
This function is deprecated. Use [niDCPower_ConfigureDigitalEdgeSequenceAdvanceTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureDigitalEdgeSequenceAdvanceTriggerWithChannels.html'\)) instead.

Configures the Sequence Advance trigger for digital edge triggering.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|inputTerminal|ViConstString|<p>Specifies the input terminal for the digital edge Sequence Advance trigger. </p><p>You can specify any valid input terminal for this function. Valid terminals are listed in MAX under the **Device Routes** tab. For PXIe-4147 and PXIe-4162/4163, refer to the Signal Routing topic for the device to determine which routes are available. This information is not available on a Device Routes tab in MAX. </p><p>Input terminals can be specified in one of two ways. If the device is named Dev1 and your terminal is PXI\_Trig0, you can specify the terminal with the fully qualified terminal name, /Dev1/PXI\_Trig0, or with the shortened terminal name, PXI\_Trig0. The input terminal can also be a terminal from another device. For example, you can set the input terminal on Dev1 to be /Dev2/SourceCompleteEvent.</p>|
|edge|ViInt32|Specifies whether to configure the Sequence Advance trigger to assert on the rising or falling edge.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureSoftwareEdgeSequenceAdvanceTriggerWithChannels**
ViStatus niDCPower\_ConfigureSoftwareEdgeSequenceAdvanceTriggerWithChannels(ViSession vi); 
## **Purpose**
Configures the Sequence Advance trigger for software edge triggering. Use the [niDCPower_SendSoftwareEdgeTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_SendSoftwareEdgeTriggerWithChannels.html'\)) function to assert the trigger condition.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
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

# **niDCPower\_ConfigureSoftwareEdgeSequenceAdvanceTrigger**
ViStatus niDCPower\_ConfigureSoftwareEdgeSequenceAdvanceTrigger(ViSession vi); 
## **Purpose**
This function is deprecated. Use [niDCPower_ConfigureSoftwareEdgeSequenceAdvanceTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureSoftwareEdgeSequenceAdvanceTriggerWithChannels.html'\)) instead.

Configures the Sequence Advance trigger for software triggering. Use the [niDCPower_SendSoftwareEdgeTrigger](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_SendSoftwareEdgeTrigger.html'\)) function to assert the trigger condition.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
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

# **niDCPower\_DisableSequenceAdvanceTriggerWithChannels**
ViStatus niDCPower\_DisableSequenceAdvanceTriggerWithChannels(ViSession vi);
## **Purpose**
Disables the Sequence Advance trigger. The specified channel(s) do not wait for a Sequence Advance trigger before advancing to the next iteration of the sequence.

This function is necessary only if you configured a Sequence Advance trigger in the past and now want to disable it.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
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

# **niDCPower\_DisableSequenceAdvanceTrigger**
ViStatus niDCPower\_DisableSequenceAdvanceTrigger(ViSession vi);
## **Purpose**
This function is deprecated. Use [niDCPower_DisableSequenceAdvanceTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_DisableSequenceAdvanceTriggerWithChannels.html'\)) instead.

Disables the Sequence Advance trigger. The device does not wait for a Sequence Advance trigger before advancing to the next iteration of the sequence. Refer to the [Sequence Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Sequencing.html'\)) topic for more information about the Sequence Advance trigger.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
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

# **niDCPower\_ConfigureDigitalEdgePulseTriggerWithChannels**
ViStatus niDCPower\_ConfigureDigitalEdgePulseTriggerWithChannels(ViSession vi, ViConstString inputTerminal, ViInt32 edge);
## **Purpose**
Configures the Pulse trigger for digital edge triggering.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|inputTerminal|ViConstString|<p>Specifies the input terminal for the digital edge Pulse trigger. </p><p>You can specify any valid input terminal for this function. Valid terminals are listed in MAX under the **Device Routes** tab. For the PXIe-4147 and PXIe-4162/4163, refer to the Signal Routing topic for the device to determine which routes are available. This information is not available on a Device Routes tab in MAX.</p><p>Specify the input terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal. The input terminal can also be a terminal from another instrument or channel. For example, you can set the input terminal on Dev1 to be /Dev2/Engine0/SourceCompleteEvent.</p>|
|edge|ViInt32|Specifies whether to configure the Pulse trigger to assert on the rising or falling edge. <br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureDigitalEdgePulseTrigger**
ViStatus niDCPower\_ConfigureDigitalEdgePulseTrigger(ViSession vi, ViConstString inputTerminal, ViInt32 edge);
## **Purpose**
This function is deprecated. Use [niDCPower_ConfigureDigitalEdgePulseTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureDigitalEdgePulseTriggerWithChannels.html'\)) instead.

Configures the Pulse trigger for digital edge triggering.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|inputTerminal|ViConstString|<p>Specifies the input terminal for the digital edge Pulse trigger. </p><p>You can specify any valid input terminal for this function. Valid terminals are listed in MAX under the **Device Routes** tab. </p><p>Input terminals can be specified in one of two ways. If the device is named Dev1 and your terminal is PXI\_Trig0, you can specify the terminal with the fully qualified terminal name, /Dev1/PXI\_Trig0, or with the shortened terminal name, PXI\_Trig0. The input terminal can also be a terminal from another device. For example, you can set the input terminal on Dev1 to be /Dev2/SourceCompleteEvent, where Engine0 is channel 0.</p>|
|edge|ViInt32|Specifies whether to configure the Pulse trigger to assert on the rising or falling edge. <br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureSoftwareEdgePulseTriggerWithChannels**
ViStatus niDCPower\_ConfigureSoftwareEdgePulseTriggerWithChannels(ViSession vi);
## **Purpose**
Configures the Pulse trigger for software edge triggering. Use the [niDCPower_SendSoftwareEdgeTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_SendSoftwareEdgeTriggerWithChannels.html'\)) function to assert the trigger condition.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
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

# **niDCPower\_ConfigureSoftwareEdgePulseTrigger**
ViStatus niDCPower\_ConfigureSoftwareEdgePulseTrigger(ViSession vi);
## **Purpose**
This function is deprecated. Use [niDCPower_ConfigureSoftwareEdgePulseTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureSoftwareEdgePulseTriggerWithChannels.html'\)) instead.

Configures the Pulse trigger for software triggering. Use the [niDCPower_SendSoftwareEdgeTrigger](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_SendSoftwareEdgeTrigger.html'\)) function to assert the trigger condition.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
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

# **niDCPower\_DisablePulseTriggerWithChannels**
ViStatus niDCPower\_DisablePulseTriggerWithChannels(ViSession vi);
## **Purpose**
Disables the Pulse trigger. The specified channel(s) do not wait for a pulse trigger before performing a pulse operation.

This function is necessary only if you configured a Pulse trigger in the past and now want to disable it.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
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

# **niDCPower\_DisablePulseTrigger**
ViStatus niDCPower\_DisablePulseTrigger(ViSession vi);
## **Purpose**
This function is deprecated. Use [niDCPower_DisablePulseTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_DisablePulseTriggerWithChannels.html'\)) instead.

Disables the Pulse trigger. The device does not wait for a pulse trigger before performing a pulse operation. Refer to [Pulse Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/PulseMode.html'\)) and [Sequence Source Mode](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Sequencing.html'\)) for more information about the Pulse trigger. 

This function is necessary only if you configured a Pulse trigger in the past and now want to disable it. 

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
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

# **niDCPower\_ConfigureDigitalEdgeShutdownTriggerWithChannels**
ViStatus niDCPower\_ConfigureDigitalEdgeShutdownTriggerWithChannels(ViSession vi, ViConstString inputTerminal, ViInt32 edge);
## **Purpose**
Configures the Shutdown trigger for digital edge triggering.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|inputTerminal|ViConstString|<p>Specifies the input terminal for the digital edge Shutdown trigger. </p><p>You can specify any valid input terminal for this function. Valid terminals are listed in MAX under the **Device Routes** tab. For the PXIe-4147 and PXIe-4162/4163, refer to the Signal Routing topic for the device to determine which routes are available. This information is not available on a Device Routes tab in MAX.</p><p>Specify the input terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal. The input terminal can also be a terminal from another instrument or channel. For example, you can set the input terminal on Dev1 to be /Dev2/Engine0/SourceCompleteEvent, where Engine0 is channel 0.</p>|
|edge|ViInt32|Specifies whether to configure the Shutdown trigger to assert on the rising or falling edge. <br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureSoftwareEdgeShutdownTriggerWithChannels**
ViStatus niDCPower\_ConfigureSoftwareEdgeShutdownTriggerWithChannels(ViSession vi); 
## **Purpose**
Configures the Shutdown trigger for software edge triggering. Use the [niDCPower_SendSoftwareEdgeTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_SendSoftwareEdgeTriggerWithChannels.html'\)) function to assert the trigger condition.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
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

# **niDCPower\_DisableShutdownTriggerWithChannels**
ViStatus niDCPower\_DisableShutdownTriggerWithChannels(ViSession vi);
## **Purpose**
Disables the Shutdown trigger. The specified channel(s) do not wait for a Shutdown trigger.

This function is necessary only if you configured a Shutdown trigger in the past and now want to disable it.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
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

# **niDCPower\_ExportSignalWithChannels**
ViStatus niDCPower\_ExportSignalWithChannels(ViSession vi, ViInt32 signal, ViConstString signalIdentifier, ViConstString outputTerminal);
## **Purpose**
Routes signals (triggers and events) to the output terminal you specify. The route is created when the specified channel is [committed](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_Commit.html'\)).

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
**Related Topics:**

[Triggers](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Trigger.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|signal|ViInt32|Specifies which trigger or event to export.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_SOURCE\_COMPLETE\_EVENT (1030)|Exports the Source Complete event. |
| :- | :- |
|NIDCPOWER\_VAL\_MEASURE\_COMPLETE\_EVENT (1031)|Exports the Measure Complete event. |
|NIDCPOWER\_VAL\_SEQUENCE\_ITERATION\_COMPLETE\_EVENT (1032)|Exports the Sequence Iteration Complete event. |
|NIDCPOWER\_VAL\_SEQUENCE\_ENGINE\_DONE\_EVENT (1033)|Exports the Sequence Engine Done event. |
|NIDCPOWER\_VAL\_PULSE\_COMPLETE\_EVENT (1051)|Exports the Pulse Complete event. |
|NIDCPOWER\_VAL\_READY\_FOR\_PULSE\_TRIGGER\_EVENT (1052)|Exports the Ready Pulse Trigger event. |
|NIDCPOWER\_VAL\_START\_TRIGGER (1034)|Exports the Start trigger. |
|NIDCPOWER\_VAL\_SOURCE\_TRIGGER (1035)|Exports the Source trigger. |
|NIDCPOWER\_VAL\_MEASURE\_TRIGGER (1036)|Exports the Measure trigger. |
|NIDCPOWER\_VAL\_SEQUENCE\_ADVANCE\_TRIGGER (1037)|Exports the Sequence Advance trigger. |
|NIDCPOWER\_VAL\_PULSE\_TRIGGER (1053)|Exports the Pulse trigger.|

||||
| :- | :- | :- |
|signalIdentifier|ViConstString|Reserved for future use. Pass in an empty string for this parameter. |
|outputTerminal|ViConstString |Specifies where to export the selected signal. <br><br>**Relative Terminals**: |

|""|Do not export signal|
| :- | :- |
|"PXI\_Trig0"|PXI trigger line 0|
|"PXI\_Trig1"|PXI trigger line 1|
|"PXI\_Trig2"|PXI trigger line 2|
|"PXI\_Trig3"|PXI trigger line 3|
|"PXI\_Trig4"|PXI trigger line 4|
|"PXI\_Trig5"|PXI trigger line 5|
|"PXI\_Trig6"|PXI trigger line 6|
|"PXI\_Trig7"|PXI trigger line 7|

|||You can also supply a fully qualified terminal name to this control, for example, /Dev1/PXI\_Trig0, or /Dev1/Engine0/PXI\_Trig0, where Engine0 is channel 0.|
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ExportSignal**
ViStatus niDCPower\_ExportSignal(ViSession vi, ViInt32 signal, ViConstString signalIdentifier, ViConstString outputTerminal);
## **Purpose**
This function is deprecated. Use [niDCPower_ExportSignalWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ExportSignalWithChannels.html'\)) instead.

Routes signals (triggers and events) to the output terminal you specify. The route is created when the session is [committed](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_Commit.html'\)).

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
**Related Topics:**

[Triggers](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Trigger.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|signal|ViInt32|Specifies which trigger or event to export.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_SOURCE\_COMPLETE\_EVENT (1030)|Exports the Source Complete event. |
| :- | :- |
|NIDCPOWER\_VAL\_MEASURE\_COMPLETE\_EVENT (1031)|Exports the Measure Complete event. |
|NIDCPOWER\_VAL\_SEQUENCE\_ITERATION\_COMPLETE\_EVENT (1032)|Exports the Sequence Iteration Complete event. |
|NIDCPOWER\_VAL\_SEQUENCE\_ENGINE\_DONE\_EVENT (1033)|Exports the Sequence Engine Done event. |
|NIDCPOWER\_VAL\_PULSE\_COMPLETE\_EVENT (1051)|Exports the Pulse Complete event. |
|NIDCPOWER\_VAL\_READY\_FOR\_PULSE\_TRIGGER\_EVENT (1052)|Exports the Ready Pulse Trigger event. |
|NIDCPOWER\_VAL\_START\_TRIGGER (1034)|Exports the Start trigger. |
|NIDCPOWER\_VAL\_SOURCE\_TRIGGER (1035)|Exports the Source trigger. |
|NIDCPOWER\_VAL\_MEASURE\_TRIGGER (1036)|Exports the Measure trigger. |
|NIDCPOWER\_VAL\_SEQUENCE\_ADVANCE\_TRIGGER (1037)|Exports the Sequence Advance trigger. |
|NIDCPOWER\_VAL\_PULSE\_TRIGGER (1053)|Exports the Pulse trigger.|

||||
| :- | :- | :- |
|signalIdentifier|ViConstString|Reserved for future use. Pass in an empty string for this parameter. |
|outputTerminal|ViConstString |Specifies where to export the selected signal. <br><br>**Relative Terminals**: |

|""|Do not export signal|
| :- | :- |
|"PXI\_Trig0"|PXI trigger line 0|
|"PXI\_Trig1"|PXI trigger line 1|
|"PXI\_Trig2"|PXI trigger line 2|
|"PXI\_Trig3"|PXI trigger line 3|
|"PXI\_Trig4"|PXI trigger line 4|
|"PXI\_Trig5"|PXI trigger line 5|
|"PXI\_Trig6"|PXI trigger line 6|
|"PXI\_Trig7"|PXI trigger line 7|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_SendSoftwareEdgeTriggerWithChannels**
ViStatus niDCPower\_SendSoftwareEdgeTriggerWithChannels(ViSession vi, ViInt32 trigger);
## **Purpose**
Asserts the specified trigger. This function can override an external edge trigger.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
**Related Topics:**

[Triggers](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Trigger.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|trigger|ViInt32|Specifies which trigger to assert.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_START\_TRIGGER (1034)|Asserts the Start trigger. |
| :- | :- |
|NIDCPOWER\_VAL\_SOURCE\_TRIGGER (1035)|Asserts the Source trigger. |
|NIDCPOWER\_VAL\_MEASURE\_TRIGGER (1036)|Asserts the Measure trigger. |
|NIDCPOWER\_VAL\_SEQUENCE\_ADVANCE\_TRIGGER (1037)|Asserts the Sequence Advance trigger. |
|NIDCPOWER\_VAL\_PULSE\_TRIGGER (1053)|Asserts the Pulse trigger. |
|NIDCPOWER\_VAL\_SHUTDOWN\_TRIGGER (1118)|Asserts the Shutdown trigger. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_SendSoftwareEdgeTrigger**
ViStatus niDCPower\_SendSoftwareEdgeTrigger(ViSession vi, ViInt32 trigger);
## **Purpose**
This function is deprecated. Use [niDCPower_SendSoftwareEdgeTriggerWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_SendSoftwareEdgeTriggerWithChannels.html'\)) instead.

Asserts the specified trigger. This function can override an external edge trigger.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function is not supported on all devices. Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
**Related Topics:**

[Triggers](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Trigger.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|trigger|ViInt32|Specifies which trigger to assert.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_START\_TRIGGER (1034)|Asserts the Start trigger. |
| :- | :- |
|NIDCPOWER\_VAL\_SOURCE\_TRIGGER (1035)|Asserts the Source trigger. |
|NIDCPOWER\_VAL\_MEASURE\_TRIGGER (1036)|Asserts the Measure trigger. |
|NIDCPOWER\_VAL\_SEQUENCE\_ADVANCE\_TRIGGER (1037)|Asserts the Sequence Advance trigger. |
|NIDCPOWER\_VAL\_PULSE\_TRIGGER (1053 |Asserts the Pulse trigger. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_WaitForEventWithChannels**
ViStatus niDCPower\_WaitForEventWithChannels(ViSession vi, ViInt32 eventId, ViReal64 timeout);
## **Purpose**
Waits until the specified channel(s) have generated the specified event.

The session monitors whether each type of event has occurred at least once for the specified channel(s) since the last time this function or the [niDCPower_InitiateWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitiateWithChannels.html'\)) function were called. If an event has only been generated once and you call this function successively, the function times out. Individual events must be generated between separate calls of this function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function should only be called when the specified channel(s) are in the Running state.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
### **Related topics:**
[Programming States](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|eventId|ViInt32|Specifies which event to wait for.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_SOURCE\_COMPLETE\_EVENT (1030)|Waits for the Source Complete event. |
| :- | :- |
|NIDCPOWER\_VAL\_MEASURE\_COMPLETE\_EVENT (1031)|Waits for the Measure Complete event. |
|NIDCPOWER\_VAL\_SEQUENCE\_ITERATION\_COMPLETE\_EVENT (1032)|Waits for the Sequence Iteration Complete event. |
|NIDCPOWER\_VAL\_SEQUENCE\_ENGINE\_DONE\_EVENT (1033)|Waits for the Sequence Engine Done event. |
|NIDCPOWER\_VAL\_PULSE\_COMPLETE\_EVENT (1051)|Waits for the Pulse Complete event. |
|NIDCPOWER\_VAL\_READY\_FOR\_PULSE\_TRIGGER\_EVENT (1052)|Waits for the Ready for Pulse Trigger event. |

||||
| :- | :- | :- |
|timeout|ViReal64|Specifies the maximum time allowed for this function to complete, in seconds. If the function does not complete within this time interval, NI-DCPower returns an error.|

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  When setting the timeout interval, ensure you take into account any triggers so that the timeout interval is long enough for your application.|
| :- | :- |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_WaitForEvent**
ViStatus niDCPower\_WaitForEvent(ViSession vi, ViInt32 eventId, ViReal64 timeout);
## **Purpose**
This function is deprecated. Use [niDCPower_WaitForEventWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_WaitForEventWithChannels.html'\)) instead.

Waits until the device has generated the specified event.

The session monitors whether each type of event has occurred at least once since the last time this function or the [niDCPower_Initiate](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_Initiate.html'\)) function were called. If an event has only been generated once and you call this function successively, the function times out. Individual events must be generated between separate calls of this function.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This function should only be called in the Running state. Refer to the [Programming States Diagram](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\)) for more information.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Refer to [Supported Functions by Device](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'supportedFunctions.html'\)) for more information about supported devices.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|eventId|ViInt32|Specifies which event to wait for.<br><br>**Defined Values:** |

|NIDCPOWER\_VAL\_SOURCE\_COMPLETE\_EVENT (1030)|Waits for the Source Complete event. |
| :- | :- |
|NIDCPOWER\_VAL\_MEASURE\_COMPLETE\_EVENT (1031)|Waits for the Measure Complete event. |
|NIDCPOWER\_VAL\_SEQUENCE\_ITERATION\_COMPLETE\_EVENT (1032)|Waits for the Sequence Iteration Complete event. |
|NIDCPOWER\_VAL\_SEQUENCE\_ENGINE\_DONE\_EVENT (1033)|Waits for the Sequence Engine Done event. |
|NIDCPOWER\_VAL\_PULSE\_COMPLETE\_EVENT (1051 )|Waits for the Pulse Complete event. |
|NIDCPOWER\_VAL\_READY\_FOR\_PULSE\_TRIGGER\_EVENT (1052)|Waits for the Ready for Pulse Trigger event. |

||||
| :- | :- | :- |
|timeout|ViReal64|Specifies the maximum time allowed for this function to complete, in seconds. If the function does not complete within this time interval, NI-DCPower returns an error.|

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  When setting the timeout interval, ensure you take into account any triggers so that the timeout interval is long enough for your application.|
| :- | :- |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

