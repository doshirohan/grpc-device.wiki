# Trigger Attributes
  - [**NIDCPOWER\_ATTR\_START\_TRIGGER\_TYPE**](#NIDCPOWER_ATTR_START_TRIGGER_TYPE)
  - [**NIDCPOWER\_ATTR\_EXPORTED\_START\_TRIGGER\_OUTPUT\_TERMINAL**](#NIDCPOWER_ATTR_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_EDGE**](#NIDCPOWER_ATTR_DIGITAL_EDGE_START_TRIGGER_EDGE)
  - [**NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_INPUT\_TERMINAL**](#NIDCPOWER_ATTR_DIGITAL_EDGE_START_TRIGGER_INPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_SOURCE\_TRIGGER\_TYPE**](#NIDCPOWER_ATTR_SOURCE_TRIGGER_TYPE)
  - [**NIDCPOWER\_ATTR\_EXPORTED\_SOURCE\_TRIGGER\_OUTPUT\_TERMINAL**](#NIDCPOWER_ATTR_EXPORTED_SOURCE_TRIGGER_OUTPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_SOURCE\_TRIGGER\_EDGE**](#NIDCPOWER_ATTR_DIGITAL_EDGE_SOURCE_TRIGGER_EDGE)
  - [**NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_SOURCE\_TRIGGER\_INPUT\_TERMINAL**](#NIDCPOWER_ATTR_DIGITAL_EDGE_SOURCE_TRIGGER_INPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_MEASURE\_TRIGGER\_TYPE**](#NIDCPOWER_ATTR_MEASURE_TRIGGER_TYPE)
  - [**NIDCPOWER\_ATTR\_EXPORTED\_MEASURE\_TRIGGER\_OUTPUT\_TERMINAL**](#NIDCPOWER_ATTR_EXPORTED_MEASURE_TRIGGER_OUTPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_MEASURE\_TRIGGER\_EDGE**](#NIDCPOWER_ATTR_DIGITAL_EDGE_MEASURE_TRIGGER_EDGE)
  - [**NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_MEASURE\_TRIGGER\_INPUT\_TERMINAL**](#NIDCPOWER_ATTR_DIGITAL_EDGE_MEASURE_TRIGGER_INPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_SEQUENCE\_ADVANCE\_TRIGGER\_TYPE**](#NIDCPOWER_ATTR_SEQUENCE_ADVANCE_TRIGGER_TYPE)
  - [**NIDCPOWER\_ATTR\_EXPORTED\_SEQUENCE\_ADVANCE\_TRIGGER\_OUTPUT\_TERMINAL**](#NIDCPOWER_ATTR_EXPORTED_SEQUENCE_ADVANCE_TRIGGER_OUTPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_SEQUENCE\_ADVANCE\_TRIGGER\_EDGE**](#NIDCPOWER_ATTR_DIGITAL_EDGE_SEQUENCE_ADVANCE_TRIGGER_EDGE)
  - [**NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_SEQUENCE\_ADVANCE\_TRIGGER\_INPUT\_TERMINAL**](#NIDCPOWER_ATTR_DIGITAL_EDGE_SEQUENCE_ADVANCE_TRIGGER_INPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_PULSE\_TRIGGER\_TYPE**](#NIDCPOWER_ATTR_PULSE_TRIGGER_TYPE)
  - [**NIDCPOWER\_ATTR\_EXPORTED\_PULSE\_TRIGGER\_OUTPUT\_TERMINAL**](#NIDCPOWER_ATTR_EXPORTED_PULSE_TRIGGER_OUTPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_PULSE\_TRIGGER\_EDGE**](#NIDCPOWER_ATTR_DIGITAL_EDGE_PULSE_TRIGGER_EDGE)
  - [**NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_PULSE\_TRIGGER\_INPUT\_TERMINAL**](#NIDCPOWER_ATTR_DIGITAL_EDGE_PULSE_TRIGGER_INPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_SHUTDOWN\_TRIGGER\_TYPE**](#NIDCPOWER_ATTR_SHUTDOWN_TRIGGER_TYPE)
  - [**NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_SHUTDOWN\_TRIGGER\_EDGE**](#NIDCPOWER_ATTR_DIGITAL_EDGE_SHUTDOWN_TRIGGER_EDGE)
  - [**NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_SHUTDOWN\_TRIGGER\_INPUT\_TERMINAL**](#NIDCPOWER_ATTR_DIGITAL_EDGE_SHUTDOWN_TRIGGER_INPUT_TERMINAL)
# **NIDCPOWER\_ATTR\_START\_TRIGGER\_TYPE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150021|ViInt32|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeStartTriggerWithChannels](#chmtopic53)<br>[niDCPower_ConfigureSoftwareEdgeStartTriggerWithChannels](#chmtopic55)<br>[niDCPower_DisableStartTriggerWithChannels](#chmtopic57)|
## **Description**
Specifies the behavior of the Start trigger.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_NONE (1012)|No trigger is configured.|
| :- | :- |
|NIDCPOWER\_VAL\_DIGITAL\_EDGE (1014)|The data operation starts when a digital edge is detected.|
|NIDCPOWER\_VAL\_SOFTWARE\_EDGE (1015)|The data operation starts when a software trigger occurs.|
**Default Value:** NIDCPOWER\_VAL\_NONE

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_EXPORTED\_START\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150024|ViString|R/W|Channel|None|[niDCPower_ExportSignalWithChannels](#chmtopic84)|
## **Description**
Specifies the output terminal for exporting the Start trigger.

Refer to the **Device Routes** tab in Measurement & Automation Explorer (MAX) for a list of the terminals available on your device. For the PXIe-4147, PXIe-4162, and PXIe-4163, refer to the Signal Routing topic for the instrument to determine which routes are available (this information is not available on a Device Routes tab in MAX).

Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_EDGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150022|ViInt32|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeStartTriggerWithChannels](#chmtopic53)|
## **Description**
Specifies whether to configure the Start trigger to assert on the rising or falling edge.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|
**Default Value:** NIDCPOWER\_VAL\_RISING

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_START\_TRIGGER\_INPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150023|ViString|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeStartTriggerWithChannels](#chmtopic53)|
## **Description**
Specifies the input terminal for the Start trigger. Use this attribute only when the NIDCPOWER\_ATTR\_START\_TRIGGER\_TYPE attribute is set to NIDCPOWER\_VAL\_DIGITAL\_EDGE.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
You can specify any valid terminal for this attribute, and the driver will create a route between it and the Start trigger terminal at Commit. Valid terminals are listed in Measurement & Automation Explorer under the **Device Routes** tab. For the PXIe-4147, PXIe-4162, and PXIe-4163, refer to the Signal Routing topic for the instrument to determine which routes are available (this information is not available on a Device Routes tab in MAX).

Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal. The input terminal can also be a terminal from another instrument. For example, you can set the input terminal on Dev1 to be /Dev2/Engine0/SourceCompleteEvent, where Engine0 is channel 0.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  You must specify the input terminal for a PXI-4132 using the form /Dev1/PXI\_Trig0, where Dev1 is a PXI-4132 and PXI\_Trig0 is the terminal.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_SOURCE\_TRIGGER\_TYPE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150030|ViInt32|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeSourceTriggerWithChannels](#chmtopic59)<br>[niDCPower_ConfigureSoftwareEdgeSourceTriggerWithChannels](#chmtopic61)<br>[niDCPower_DisableSourceTriggerWithChannels](#chmtopic63)|
## **Description**
Specifies the behavior of the Source trigger.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_NONE (1012)|No trigger is configured.|
| :- | :- |
|NIDCPOWER\_VAL\_DIGITAL\_EDGE (1014)|The data operation starts when a digital edge is detected.|
|NIDCPOWER\_VAL\_SOFTWARE\_EDGE (1015)|The data operation starts when a software trigger occurs.|
**Default Value:** NIDCPOWER\_VAL\_NONE
# **NIDCPOWER\_ATTR\_EXPORTED\_SOURCE\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150033|ViString|R/W|Channel|None|[niDCPower_ExportSignalWithChannels](#chmtopic84)|
## **Description**
Specifies the output terminal for exporting the Source trigger.

Refer to the **Device Routes** tab in MAX for a list of the terminals available on your device. For the PXIe-4147, PXIe-4162, and PXIe-4163, refer to the Signal Routing topic for the instrument to determine which routes are available (this information is not available on a Device Routes tab in MAX). 

Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_SOURCE\_TRIGGER\_EDGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150031|ViInt32|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeSourceTriggerWithChannels](#chmtopic59)|
## **Description**
Specifies whether to configure the Source trigger to assert on the rising or falling edge.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|
**Default Value:** NIDCPOWER\_VAL\_RISING
# **NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_SOURCE\_TRIGGER\_INPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150032|ViString|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeSourceTriggerWithChannels](#chmtopic59)|
## **Description**
Specifies the input terminal for the Source trigger. Use this attribute only when the [NIDCPOWER_ATTR_SOURCE_TRIGGER_TYPE](#chmtopic267) attribute is set to NIDCPOWER\_VAL\_DIGITAL\_EDGE.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
You can specify any valid input terminal for this attribute, and the driver will create a route between it and the Source trigger terminal at Commit. Valid terminals are listed in Measurement & Automation Explorer under the **Device Routes** tab. For the PXIe-4147, PXIe-4162, and PXIe-4163, refer to the Signal Routing topic for the instrument to determine which routes are available (this information is not available on a Device Routes tab in MAX).

Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal. The input terminal can also be a terminal from another instrument. For example, you can set the input terminal on Dev1 to be /Dev2/Engine0/SourceCompleteEvent, where Engine0 is channel 0.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  You must specify the input terminal for a PXI-4132 using the form /Dev1/PXI\_Trig0, where Dev1 is a PXI-4132 and PXI\_Trig0 is the terminal.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_MEASURE\_TRIGGER\_TYPE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150034|ViInt32|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeMeasureTriggerWithChannels](#chmtopic65)<br>[niDCPower_ConfigureSoftwareEdgeMeasureTriggerWithChannels](#chmtopic67)|
## **Description**
Specifies the behavior of the Measure trigger.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_DIGITAL\_EDGE (1014)|The data operation starts when a digital edge is detected.|
| :- | :- |
|NIDCPOWER\_VAL\_SOFTWARE\_EDGE (1015)|The data operation starts when a software trigger occurs.|
**Default Value:** NIDCPOWER\_VAL\_DIGITAL\_EDGE
# **NIDCPOWER\_ATTR\_EXPORTED\_MEASURE\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150037|ViString|R/W|Channel|None|[niDCPower_ExportSignalWithChannels](#chmtopic84)|
## **Description**
Specifies the output terminal for exporting the Measure trigger.

Refer to the **Device Routes** tab in Measurement & Automation Explorer for a list of the terminals available on your device. For the PXIe-4147, PXIe-4162, and PXIe-4163, refer to the Signal Routing topic for the instrument to determine which routes are available (this information is not available on a Device Routes tab in MAX).

Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_MEASURE\_TRIGGER\_EDGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150035|ViInt32|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeMeasureTriggerWithChannels](#chmtopic65)|
## **Description**
Specifies whether to configure the Measure trigger to assert on the rising or falling edge.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|
**Default Value:** NIDCPOWER\_VAL\_RISING
# **NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_MEASURE\_TRIGGER\_INPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150036|ViString|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeMeasureTriggerWithChannels](#chmtopic65)|
## **Description**


Specifies the input terminal for the Measure trigger. This attribute is used only when the [NIDCPOWER_ATTR_MEASURE_TRIGGER_TYPE](#chmtopic271) attribute is set to NIDCPOWER\_VAL\_DIGITAL\_EDGE.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
You can specify any valid input terminal for this attribute, and the driver will create a route between it and the Measure trigger terminal at Commit. Valid terminals are listed in Measurement & Automation Explorer under the **Device Routes** tab. For the PXIe-4147, PXIe-4162, and PXIe-4163, refer to the Signal Routing topic for the instrument to determine which routes are available (this information is not available on a Device Routes tab in MAX).

Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal. The input terminal can also be a terminal from another instrument. For example, you can set the input terminal on Dev1 to be /Dev2/Engine0/SourceCompleteEvent, where Engine0 is channel 0.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  You must specify the input terminal for a PXI-4132 using the form /Dev1/PXI\_Trig0, where Dev1 is a PXI-4132 and PXI\_Trig0 is the terminal.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_SEQUENCE\_ADVANCE\_TRIGGER\_TYPE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150026|ViInt32|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeSequenceAdvanceTriggerWithChannels](#chmtopic69)<br>[niDCPower_ConfigureSoftwareEdgeSequenceAdvanceTriggerWithChannels](#chmtopic71)<br>[niDCPower_DisableSequenceAdvanceTriggerWithChannels](#chmtopic73)|
## **Description**
Specifies the behavior of the Sequence Advance trigger.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_NONE (1012)|No trigger is configured.|
| :- | :- |
|NIDCPOWER\_VAL\_DIGITAL\_EDGE (1014)|The data operation starts when a digital edge is detected.|
|NIDCPOWER\_VAL\_SOFTWARE\_EDGE (1015)|The data operation starts when a software trigger occurs.|
**Default Value:** NIDCPOWER\_VAL\_NONE
# **NIDCPOWER\_ATTR\_EXPORTED\_SEQUENCE\_ADVANCE\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150029|ViString|R/W|Channel|None|[niDCPower_ExportSignalWithChannels](#chmtopic84)|
## **Description**
Specifies the output terminal for exporting the Sequence Advance trigger.

Refer to the **Device Routes** tab in Measurement & Automation Explorer for a list of the terminals available on your device. For the PXIe-4147, PXIe-4162, and PXIe-4163, refer to the Signal Routing topic for the instrument to determine which routes are available (this information is not available on a Device Routes tab in MAX).

Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_SEQUENCE\_ADVANCE\_TRIGGER\_EDGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150027|ViInt32|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeSequenceAdvanceTriggerWithChannels](#chmtopic69)|
## **Description**
Specifies whether to configure the Sequence Advance trigger to assert on the rising or falling edge.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|
**Default Value:** NIDCPOWER\_VAL\_RISING
# **NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_SEQUENCE\_ADVANCE\_TRIGGER\_INPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150028|ViString|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeSequenceAdvanceTriggerWithChannels](#chmtopic69)|
## **Description**
Specifies the input terminal for the Sequence Advance trigger. Use this attribute only when the [NIDCPOWER_ATTR_SEQUENCE_ADVANCE_TRIGGER_TYPE](#chmtopic275) attribute is set to NIDCPOWER\_VAL\_DIGITAL\_EDGE.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
You can specify any valid input terminal for this attribute, and the driver will create a route between it and the Sequence Advance trigger terminal at Commit. Valid terminals are listed in Measurement & Automation Explorer under the **Device Routes** tab. For the PXIe-4147, PXIe-4162, and PXIe-4163, refer to the Signal Routing topic for the instrument to determine which routes are available (this information is not available on a Device Routes tab in MAX).

Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal. The input terminal can also be a terminal from another instrument. For example, you can set the input terminal on Dev1 to be /Dev2/Engine0/SourceCompleteEvent, where Engine0 is channel 0.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  You must specify the input terminal for a PXI-4132 using the form /Dev1/PXI\_Trig0, where Dev1 is a PXI-4132 and PXI\_Trig0 is the terminal.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_PULSE\_TRIGGER\_TYPE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150095 |ViInt32|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgePulseTriggerWithChannels](#chmtopic75)<br>[niDCPower_ConfigureSoftwareEdgePulseTriggerWithChannels](#chmtopic77)<br>[niDCPower_DisablePulseTriggerWithChannels](#chmtopic79)|
## **Description**
Specifies the behavior of the Pulse trigger.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:** 

|NIDCPOWER\_VAL\_DIGITAL\_EDGE (1014)|The data operation starts when a digital edge is detected.|
| :- | :- |
|NIDCPOWER\_VAL\_SOFTWARE\_EDGE (1015)|The data operation starts when a software trigger occurs.|
|NIDCPOWER\_VAL\_NONE (1012)|No trigger is configured.|
**Default Value**: NIDCPOWER\_VAL\_NONE
# **NIDCPOWER\_ATTR\_EXPORTED\_PULSE\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150098 |ViString|R/W|Channel|None|[niDCPower_ExportSignalWithChannels](#chmtopic84)|
## **Description**
Specifies the output terminal for exporting the Pulse trigger.

Refer to the **Device Routes** tab in Measurement & Automation Explorer for a list of the terminals available on your device.

Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_PULSE\_TRIGGER\_EDGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150096 |ViInt32|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgePulseTriggerWithChannels](#chmtopic75)|
## **Description**
Specifies whether to configure the Pulse trigger to assert on the rising or falling edge.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:** 

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|
**Default Value**: NIDCPOWER\_VAL\_RISING
# **NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_PULSE\_TRIGGER\_INPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150097 |ViString|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgePulseTriggerWithChannels](#chmtopic75)|
## **Description**
Specifies the input terminal for the Pulse trigger. This attribute is used only when the [NIDCPOWER_ATTR_PULSE_TRIGGER_TYPE](#chmtopic263) attribute is set to digital edge.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal. The input terminal can also be a terminal from another instrument. For example, you can set the input terminal on Dev1 to be /Dev2/Engine0/SourceCompleteEvent, where Engine0 is channel 0.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  You must specify the input terminal for a PXI-4132 using the form /Dev1/PXI\_Trig0, where Dev1 is a PXI-4132 and PXI\_Trig0 is the terminal.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_SHUTDOWN\_TRIGGER\_TYPE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150275 |ViInt32|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeShutdownTriggerWithChannels](#chmtopic75)<br>[niDCPower_ConfigureSoftwareEdgeShutdownTriggerWithChannels](#chmtopic77)<br>[niDCPower_DisableShutdownTriggerWithChannels](#chmtopic79)|
## **Description**
Specifies the behavior of the Shutdown trigger.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:** 

|NIDCPOWER\_VAL\_DIGITAL\_EDGE (1014)|The data operation starts when a digital edge is detected.|
| :- | :- |
|NIDCPOWER\_VAL\_SOFTWARE\_EDGE (1015)|The data operation starts when a software trigger occurs.|
|NIDCPOWER\_VAL\_NONE (1012)|No trigger is configured.|
**Default Value**: NIDCPOWER\_VAL\_NONE
# **NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_SHUTDOWN\_TRIGGER\_EDGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150276 |ViInt32|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeShutdownTriggerWithChannels](#chmtopic81)|
## **Description**
Specifies whether to configure the Pulse trigger to assert on the rising or falling edge.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:** 

|NIDCPOWER\_VAL\_RISING (1016)|Asserts the trigger on the rising edge of the digital signal.|
| :- | :- |
|NIDCPOWER\_VAL\_FALLING (1017)|Asserts the trigger on the falling edge of the digital signal.|
**Default Value**: NIDCPOWER\_VAL\_RISING
# **NIDCPOWER\_ATTR\_DIGITAL\_EDGE\_SHUTDOWN\_TRIGGER\_INPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150277 |ViString|R/W|Channel|None|[niDCPower_ConfigureDigitalEdgeShutdownTriggerWithChannels](#chmtopic81)|
## **Description**
Specifies the input terminal for the Pulse trigger. This attribute is used only when the [NIDCPOWER_ATTR_SHUTDOWN_TRIGGER_TYPE](#chmtopic283) attribute is set to digital edge.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal. The input terminal can also be a terminal from another instrument. For example, you can set the input terminal on Dev1 to be /Dev2/Engine0/SourceCompleteEvent, where Engine0 is channel 0.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  You must specify the input terminal for a PXI-4138/4139 using the form /Dev1/PXI\_Trig0, where Dev1 is a PXI-4138/4139 and PXI\_Trig0 is the terminal.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

