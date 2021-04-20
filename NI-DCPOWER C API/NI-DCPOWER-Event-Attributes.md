# Event Attributes
  - [**NIDCPOWER\_ATTR\_SOURCE\_COMPLETE\_EVENT\_OUTPUT\_TERMINAL**](#NIDCPOWER_ATTR_SOURCE_COMPLETE_EVENT_OUTPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_SOURCE\_COMPLETE\_EVENT\_PULSE\_POLARITY**](#NIDCPOWER_ATTR_SOURCE_COMPLETE_EVENT_PULSE_POLARITY)
  - [**NIDCPOWER\_ATTR\_SOURCE\_COMPLETE\_EVENT\_PULSE\_WIDTH**](#NIDCPOWER_ATTR_SOURCE_COMPLETE_EVENT_PULSE_WIDTH)
  - [**NIDCPOWER\_ATTR\_MEASURE\_COMPLETE\_EVENT\_OUTPUT\_TERMINAL**](#NIDCPOWER_ATTR_MEASURE_COMPLETE_EVENT_OUTPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_MEASURE\_COMPLETE\_EVENT\_DELAY**](#NIDCPOWER_ATTR_MEASURE_COMPLETE_EVENT_DELAY)
  - [**NIDCPOWER\_ATTR\_MEASURE\_COMPLETE\_EVENT\_PULSE\_POLARITY**](#NIDCPOWER_ATTR_MEASURE_COMPLETE_EVENT_PULSE_POLARITY)
  - [**NIDCPOWER\_ATTR\_MEASURE\_COMPLETE\_EVENT\_PULSE\_WIDTH**](#NIDCPOWER_ATTR_MEASURE_COMPLETE_EVENT_PULSE_WIDTH)
  - [**NIDCPOWER\_ATTR\_SEQUENCE\_ITERATION\_COMPLETE\_EVENT\_OUTPUT\_TERMINAL**](#NIDCPOWER_ATTR_SEQUENCE_ITERATION_COMPLETE_EVENT_OUTPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_SEQUENCE\_ITERATION\_COMPLETE\_EVENT\_PULSE\_POLARITY**](#NIDCPOWER_ATTR_SEQUENCE_ITERATION_COMPLETE_EVENT_PULSE_POLARITY)
  - [**NIDCPOWER\_ATTR\_SEQUENCE\_ITERATION\_COMPLETE\_EVENT\_PULSE\_WIDTH**](#NIDCPOWER_ATTR_SEQUENCE_ITERATION_COMPLETE_EVENT_PULSE_WIDTH)
  - [**NIDCPOWER\_ATTR\_SEQUENCE\_ENGINE\_DONE\_EVENT\_OUTPUT\_TERMINAL**](#NIDCPOWER_ATTR_SEQUENCE_ENGINE_DONE_EVENT_OUTPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_SEQUENCE\_ENGINE\_DONE\_EVENT\_PULSE\_POLARITY**](#NIDCPOWER_ATTR_SEQUENCE_ENGINE_DONE_EVENT_PULSE_POLARITY)
  - [**NIDCPOWER\_ATTR\_SEQUENCE\_ENGINE\_DONE\_EVENT\_PULSE\_WIDTH**](#NIDCPOWER_ATTR_SEQUENCE_ENGINE_DONE_EVENT_PULSE_WIDTH)
  - [**NIDCPOWER\_ATTR\_PULSE\_COMPLETE\_EVENT\_OUTPUT\_TERMINAL**](#NIDCPOWER_ATTR_PULSE_COMPLETE_EVENT_OUTPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_PULSE\_COMPLETE\_EVENT\_PULSE\_POLARITY**](#NIDCPOWER_ATTR_PULSE_COMPLETE_EVENT_PULSE_POLARITY)
  - [**NIDCPOWER\_ATTR\_PULSE\_COMPLETE\_EVENT\_PULSE\_WIDTH**](#NIDCPOWER_ATTR_PULSE_COMPLETE_EVENT_PULSE_WIDTH)
  - [**NIDCPOWER\_ATTR\_READY\_FOR\_PULSE\_TRIGGER\_EVENT\_OUTPUT\_TERMINAL**](#NIDCPOWER_ATTR_READY_FOR_PULSE_TRIGGER_EVENT_OUTPUT_TERMINAL)
  - [**NIDCPOWER\_ATTR\_READY\_FOR\_PULSE\_TRIGGER\_EVENT\_PULSE\_POLARITY**](#NIDCPOWER_ATTR_READY_FOR_PULSE_TRIGGER_EVENT_PULSE_POLARITY)
  - [**NIDCPOWER\_ATTR\_READY\_FOR\_PULSE\_TRIGGER\_EVENT\_PULSE\_WIDTH**](#NIDCPOWER_ATTR_READY_FOR_PULSE_TRIGGER_EVENT_PULSE_WIDTH)
  - [**NIDCPOWER\_ATTR\_POWER\_SOURCE**](#NIDCPOWER_ATTR_POWER_SOURCE)
  - [**NIDCPOWER\_ATTR\_POWER\_SOURCE\_IN\_USE**](#NIDCPOWER_ATTR_POWER_SOURCE_IN_USE)
  - [**NIDCPOWER\_ATTR\_AUXILIARY\_POWER\_SOURCE\_AVAILABLE**](#NIDCPOWER_ATTR_AUXILIARY_POWER_SOURCE_AVAILABLE)
  - [**NIDCPOWER\_ATTR\_SELF\_CALIBRATION\_PERSISTENCE**](#NIDCPOWER_ATTR_SELF_CALIBRATION_PERSISTENCE)
  - [**NIDCPOWER\_ATTR\_INTERLOCK\_INPUT\_OPEN**](#NIDCPOWER_ATTR_INTERLOCK_INPUT_OPEN)
# **NIDCPOWER\_ATTR\_SOURCE\_COMPLETE\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150043|ViString|R/W|Channel|None|[niDCPower_ExportSignalWithChannels](#chmtopic84)|
## **Description**
Specifies the output terminal for exporting the Source Complete event.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_SOURCE\_COMPLETE\_EVENT\_PULSE\_POLARITY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150041|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the behavior of the Source Complete event.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_ACTIVE\_HIGH (1018)|A high pulse occurs when the event is generated. The exported signal is low level both before and after the event is generated.|
| :- | :- |
|NIDCPOWER\_VAL\_ACTIVE\_LOW (1019)|A low pulse occurs when the event is generated. The exported signal is high level both before and after the event is generated.|
**Default Value:** NIDCPOWER\_VAL\_ACTIVE\_HIGH
# **NIDCPOWER\_ATTR\_SOURCE\_COMPLETE\_EVENT\_PULSE\_WIDTH**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150042|ViReal64|R/W|Channel|Yes|None|
## **Description**
Specifies the width of the Source Complete event, in seconds.

The minimum event pulse width value for PXI devices is 150 ns, and the minimum event pulse width value for PXI Express devices is 250 ns.

The maximum event pulse width value for all devices is 1.6 microseconds.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Valid Values:** 1.5e-7 to 1.6e-6 seconds

**Default Value**: The default value for PXI Express devices is 250 ns.
# **NIDCPOWER\_ATTR\_MEASURE\_COMPLETE\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150047|ViString|R/W|Channel|None|None|
## **Description**
Specifies the output terminal for exporting the Measure Complete event.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_MEASURE\_COMPLETE\_EVENT\_DELAY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150046|ViReal64|R/W|Channel|Yes|None|
## **Description**
Specifies the amount of time to delay the generation of the Measure Complete event, in seconds.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** 1.5e-7 to 1.6e-6 seconds

**Default Value:**The PXI-4132, PXIe-4135/4136/4137/4138/4139, and PXIe-4140/4141/4142/4143/4144/4145/4154 support values from 0 seconds to 167 seconds. The PXIe-4147 supports values from 0 seconds to 26.5 seconds. The PXIe-4162/4163 support values from 0 seconds to 23 seconds.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_MEASURE\_COMPLETE\_EVENT\_PULSE\_POLARITY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150044|ViInt32|R/W|Channel|None|N/A|
## **Description**
Specifies the behavior of the Measure Complete event.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_ACTIVE\_HIGH (1018)|A high pulse occurs when the event is generated. The exported signal is low level both before and after the event is generated.|
| :- | :- |
|NIDCPOWER\_VAL\_ACTIVE\_LOW (1019)|A low pulse occurs when the event is generated. The exported signal is high level both before and after the event is generated.|
**Default Value:** NIDCPOWER\_VAL\_ACTIVE\_HIGH
# **NIDCPOWER\_ATTR\_MEASURE\_COMPLETE\_EVENT\_PULSE\_WIDTH**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150045|ViReal64|R/W|Channel|Yes|N/A|
## **Description**
Specifies the width of the Measure Complete event, in seconds.

The minimum event pulse width value for PXI devices is 150 ns, and the minimum event pulse width value for PXI Express devices is 250 ns.

The maximum event pulse width value for all devices is 1.6 microseconds.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Valid Values:** 1.5e-7 to 1.6e-6

**Default Value:** The default value for PXI Express devices is 250 ns.
# **NIDCPOWER\_ATTR\_SEQUENCE\_ITERATION\_COMPLETE\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150040|ViString|R/W|Channel|None|[niDCPower_ExportSignalWithChannels](#chmtopic84)|
## **Description**
Specifies the output terminal for exporting the Sequence Iteration Complete event.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_SEQUENCE\_ITERATION\_COMPLETE\_EVENT\_PULSE\_POLARITY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150038|ViInt32|R/W|Channel|None|N/A|
## **Description**
Specifies the behavior of the Sequence Iteration Complete event.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_ACTIVE\_HIGH (1018)|A high pulse occurs when the event is generated. The exported signal is low level both before and after the event is generated.|
| :- | :- |
|NIDCPOWER\_VAL\_ACTIVE\_LOW (1019)|A low pulse occurs when the event is generated. The exported signal is high level both before and after the event is generated.|
**Default Value:** NIDCPOWER\_VAL\_ACTIVE\_HIGH
# **NIDCPOWER\_ATTR\_SEQUENCE\_ITERATION\_COMPLETE\_EVENT\_PULSE\_WIDTH**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150039|ViReal64|R/W|Channel|Yes|N/A|
## **Description**
Specifies the width of the Sequence Iteration Complete event, in seconds.

The minimum event pulse width value for PXI devices is 150 ns, and the minimum event pulse width value for PXI Express devices is 250 ns.

The maximum event pulse width value for all devices is 1.6 microseconds.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Valid Values:** 1.5e-7 to 1.6e-6 seconds

**Default Value:** The default value for PXI Express devices is 250 ns.
# **NIDCPOWER\_ATTR\_SEQUENCE\_ENGINE\_DONE\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150050|ViString|R/W|Channel|None|[niDCPower_ExportSignalWithChannels](#chmtopic84)|
## **Description**
Specifies the output terminal for exporting the Sequence Engine Done Complete event.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_SEQUENCE\_ENGINE\_DONE\_EVENT\_PULSE\_POLARITY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150048|ViInt32|R/W|Channel|None|N/A |
## **Description**
Specifies the behavior of the Sequence Engine Done event.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_ACTIVE\_HIGH (1018)|A high pulse occurs when the event is generated. The exported signal is low level both before and after the event is generated.|
| :- | :- |
|NIDCPOWER\_VAL\_ACTIVE\_LOW (1019)|A low pulse occurs when the event is generated. The exported signal is high level both before and after the event is generated.|
**Default Value:** NIDCPOWER\_VAL\_ACTIVE\_HIGH
# **NIDCPOWER\_ATTR\_SEQUENCE\_ENGINE\_DONE\_EVENT\_PULSE\_WIDTH**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150049|ViReal64|R/W|Channel|Yes|N/A|
## **Description**
Specifies the width of the Sequence Engine Done event, in seconds.

The minimum event pulse width value for PXI devices is 150 ns, and the minimum event pulse width value for PXI Express devices is 250 ns.

The maximum event pulse width value for all devices is 1.6 microseconds.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note** This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Valid Values:** 1.5e-7 to 1.5e-6 seconds

**Default Value:** The default value for PXI Express devices is 250 ns.
# **NIDCPOWER\_ATTR\_PULSE\_COMPLETE\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150099 |ViString|R/W|Channel|None|[niDCPower_ExportSignal](#chmtopic85)|
## **Description**
Specifies the output terminal for exporting the Pulse Complete event.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_PULSE\_COMPLETE\_EVENT\_PULSE\_POLARITY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150100 |ViInt32|R/W|Channel|None|N/A |
## **Description**
Specifies the behavior of the Pulse Complete event.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:** 

|NIDCPOWER\_VAL\_ACTIVE\_HIGH (1018)|A high pulse occurs when the event is generated. The exported signal is low level both before and after the event is generated.|
| :- | :- |
|NIDCPOWER\_VAL\_ACTIVE\_LOW (1019)|A low pulse occurs when the event is generated. The exported signal is high level both before and after the event is generated.|
**Default Value:** NIDCPOWER\_VAL\_ACTIVE\_HIGH
# **NIDCPOWER\_ATTR\_PULSE\_COMPLETE\_EVENT\_PULSE\_WIDTH**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150101 |ViReal64|R/W|Channel|None|N/A|
## **Description**
Specifies the width of the Pulse Complete event, in seconds.

The minimum event pulse width value for PXI Express devices is 250 ns.

The maximum event pulse width value for PXI Express devices is 1.6 microseconds.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_READY\_FOR\_PULSE\_TRIGGER\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150102 |ViString|R/W|Channel|None|[niDCPower_ExportSignalWithChannels](#chmtopic84)|
## **Description**
Specifies the output terminal for exporting the Ready For Pulse Trigger event.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Specify the output terminal using the form /Dev1/PXI\_Trig0, where Dev1 is the instrument and PXI\_Trig0 is the terminal.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_READY\_FOR\_PULSE\_TRIGGER\_EVENT\_PULSE\_POLARITY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150103 |ViInt32|R/W|Channel|None|N/A|
## **Description**
Specifies the behavior of the Ready For Pulse Trigger event.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:** 

|NIDCPOWER\_VAL\_ACTIVE\_HIGH (1018)|A high pulse occurs when the event is generated. The exported signal is low level both before and after the event is generated.|
| :- | :- |
|NIDCPOWER\_VAL\_ACTIVE\_LOW (1019)|A low pulse occurs when the event is generated. The exported signal is high level both before and after the event is generated.|
**Default Value:** NIDCPOWER\_VAL\_ACTIVE\_HIGH
# **NIDCPOWER\_ATTR\_READY\_FOR\_PULSE\_TRIGGER\_EVENT\_PULSE\_WIDTH**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|11501004 |ViReal64|R/W|Channel|None|N/A|
## **Description**
Specifies the width of the Ready For Pulse Trigger event, in seconds.

The minimum event pulse width value for PXI Express devices is 250 ns.

The maximum event pulse width value for all devices is 1.6 microseconds.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Default Value**: The default value for PXI Express devices is 250 ns.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |

# **NIDCPOWER\_ATTR\_POWER\_SOURCE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150000|ViInt32|R/W|Session|None|None|
## **Description**
For sessions initialized with deprecated initialize functions, this attribute specifies the power source to use. NI-DCPower switches the power source used by the device to the specified value.

This attribute is not supported in sessions initialized with the niDCPower\_InitializeWithIndependentChannels function.

**Defined Values**:

|NIDCPOWER\_VAL\_INTERNAL (1003)|Uses the PXI chassis power source.|
| :- | :- |
|NIDCPOWER\_VAL\_AUXILIARY (1004)|Uses the auxiliary power source connected to the device. Only the NI 4110 and NI 4130 support this value.|
|NIDCPOWER\_VAL\_AUTOMATIC (1005)|Uses the auxiliary power source if it is available; otherwise uses the PXI chassis power source.|
**Default Value:** NIDCPOWER\_VAL\_AUTOMATIC

|![Note Image](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Automatic selection is not persistent and occurs only at the time this attribute is set to NIDCPOWER\_VAL\_AUTOMATIC. However, if the session is in the [Committed](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\)) or [Uncommitted](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/programmingStates.html'\)) state when you set this attribute, the power source selection only occurs after you call the [niDCPower_InitiateWithChannels](#chmtopic49) function for all channels in the session.|
| :- | :- |
**Related Topics:**

[NI PXI-4110 Internal and Auxiliary Power](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4110_Internal_Auxiliary_Power.html'\))

[NI PXI-4130 Internal and Auxiliary Power](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4130_Internal_Auxiliary_Power.html'\)) 
# **NIDCPOWER\_ATTR\_POWER\_SOURCE\_IN\_USE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150001|ViInt32|RO|Session|None|None|
## **Description**
Indicates whether the device is using the internal or auxiliary power source to generate power.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported in sessions initialized with independent channels.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_INTERNAL (1003)|Uses the PXI chassis power source.|
| :- | :- |
|NIDCPOWER\_VAL\_AUXILIARY (1004)|Uses the auxiliary power source connected to the device. Only the NI PXI-4110, NI PXIe-4112, NI PXIe-4113, and NI PXI-4130 support this value. This is the only supported value for the NI PXIe-4112 and NI PXIe-4113.|
**Related Topics:**

[NI PXI-4110 Internal and Auxiliary Power](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4110_Internal_Auxiliary_Power.html'\))

[NI PXI-4130 Internal and Auxiliary Power](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4130_Internal_Auxiliary_Power.html'\)) 
# **NIDCPOWER\_ATTR\_AUXILIARY\_POWER\_SOURCE\_AVAILABLE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150002|ViBoolean|RO|Session|None|None|
## **Description**
Indicates whether an auxiliary power source is connected to the device.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported in sessions initialized with independent channels.|
| :- | :- |
A value of VI\_FALSE may indicate that the auxiliary input fuse has blown. Refer to the [Detecting Internal/Auxiliary Power](NI_DC_Power_Supplies_Help.chm::/Detecting_Internal_Auxiliary_Power.html) topic in the *NI DC Power Supplies and SMUs Help* for more information about internal and auxiliary power.

|![](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute does not necessarily indicate if the device is using the auxiliary power source to generate power. Use the [NIDCPOWER_ATTR_POWER_SOURCE_IN_USE](#chmtopic306) attribute to retrieve this information.|
| :- | :- |
**Related Topics:**

[NI PXI-4110 Internal and Auxiliary Power](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4110_Internal_Auxiliary_Power.html'\))

[NI PXI-4130 Internal and Auxiliary Power](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4130_Internal_Auxiliary_Power.html'\)) 
# **NIDCPOWER\_ATTR\_SELF\_CALIBRATION\_PERSISTENCE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150073|ViInt32|R/W|Instrument|None|N/A|
## **Description**
Specifies whether the values calculated during self-calibration should be written to hardware to be used until the next self-calibration or only used until the [niDCPower_ResetDevice](#chmtopic130) function is called or the machine is powered down.

This attribute affects the behavior of the [niDCPower_CalSelfCalibrate](#chmtopic105) function. When set to NIDCPOWER\_VAL\_KEEP\_IN\_MEMORY, the values calculated by the niDCPower\_CalSelfCalibrate function are used in the existing session, as well as in all further sessions until you call the niDCPower\_ResetDevice function or restart the machine. When you set this property to NIDCPOWER\_VAL\_WRITE\_TO\_EEPROM, the values calculated by the niDCPower\_CalSelfCalibrate function are written to hardware and used in the existing session and in all subsequent sessions until another call to the niDCPower\_CalSelfCalibrate function is made.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify an instrument name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_KEEP\_IN\_MEMORY (1045)|Keep new self-calibration values in memory only.|
| :- | :- |
|NIDCPOWER\_VAL\_WRITE\_TO\_EEPROM (1046)|Write new self-calibration values to hardware. Refer to your device documentation for more information about the implications of frequent writes to the EEPROM.|
**Default Value**: NIDCPOWER\_VAL\_KEEP\_IN\_MEMORY
# **NIDCPOWER\_ATTR\_INTERLOCK\_INPUT\_OPEN**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150105|ViBoolean|RO|Instrument|None|N/A|
## **Description**
Indicates whether the safety interlock input is open.

**Defined Values:** 

|VI\_FALSE (0)|Safety interlock input is closed.|
| :- | :- |
|VI\_TRUE (1)|Safety interlock input is open.|


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify an instrument name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Related Topics:**

[Safety Interlock](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Interlock.html'\))

[Connecting the Safety Interlock](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4136_4137_ConnectingSafetyInterlock.html'\))
