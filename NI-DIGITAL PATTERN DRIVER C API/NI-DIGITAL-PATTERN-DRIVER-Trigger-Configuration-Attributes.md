# Trigger Configuration Attributes
  - [**NIDIGITAL\_ATTRIBUTE\_START\_TRIGGER\_TYPE**](#NIDIGITAL_ATTRIBUTE_START_TRIGGER_TYPE)
  - [**NIDIGITAL\_ATTRIBUTE\_DIGITAL\_EDGE\_START\_TRIGGER\_SOURCE**](#NIDIGITAL_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_SOURCE)
  - [**NIDIGITAL\_ATTRIBUTE\_DIGITAL\_EDGE\_START\_TRIGGER\_EDGE**](#NIDIGITAL_ATTRIBUTE_DIGITAL_EDGE_START_TRIGGER_EDGE)
  - [**NIDIGITAL\_ATTRIBUTE\_EXPORTED\_START\_TRIGGER\_OUTPUT\_TERMINAL**](#NIDIGITAL_ATTRIBUTE_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL)
  - [**NIDIGITAL\_ATTRIBUTE\_CONDITIONAL\_JUMP\_TRIGGER\_TYPE**](#NIDIGITAL_ATTRIBUTE_CONDITIONAL_JUMP_TRIGGER_TYPE)
  - [**NIDIGITAL\_ATTRIBUTE\_DIGITAL\_EDGE\_CONDITIONAL\_JUMP\_TRIGGER\_SOURCE**](#NIDIGITAL_ATTRIBUTE_DIGITAL_EDGE_CONDITIONAL_JUMP_TRIGGER_SOURCE)
  - [**NIDIGITAL\_ATTRIBUTE\_DIGITAL\_EDGE\_CONDITIONAL\_JUMP\_TRIGGER\_EDGE**](#NIDIGITAL_ATTRIBUTE_DIGITAL_EDGE_CONDITIONAL_JUMP_TRIGGER_EDGE)
  - [**NIDIGITAL\_ATTRIBUTE\_EXPORTED\_CONDITIONAL\_JUMP\_TRIGGER\_OUTPUT\_TERMINAL**](#NIDIGITAL_ATTRIBUTE_EXPORTED_CONDITIONAL_JUMP_TRIGGER_OUTPUT_TERMINAL)
  - [**NIDIGITAL\_ATTRIBUTE\_CONDITIONAL\_JUMP\_TRIGGER\_TERMINAL\_NAME**](#NIDIGITAL_ATTRIBUTE_CONDITIONAL_JUMP_TRIGGER_TERMINAL_NAME)
# **NIDIGITAL\_ATTRIBUTE\_START\_TRIGGER\_TYPE**
## **Specific Attribute:**

|**Numeric Value**|1150029|
| :- | :- |
|**Datatype**|ViInt32|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|<p>[niDigital_ConfigureDigitalEdgeStartTrigger](NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions#niDigital_ConfigureDigitalEdgeStartTrigger) </p><p>[niDigital_ConfigureSoftwareEdgeStartTrigger](NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions#niDigital_ConfigureSoftwareEdgeStartTrigger)</p><p>[niDigital_DisableStartTrigger](NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions#niDigital_DisableStartTrigger)</p>|
## **Description:**
Specifies the Start trigger type.

The digital pattern instrument waits for this trigger after you call the niDigital\_init function or the niDigital\_BurstPattern function, and does not burst a pattern until this trigger is received.

|**Defined Values:**||
| :- | :- |
|NIDIGITAL\_VAL\_NONE (1700)|Disables the Start trigger. Pattern bursting starts immediately after you call the niDigital\_init function or the niDigital\_BurstPattern function.|
|NIDIGITAL\_VAL\_DIGITAL\_EDGE (1701)|Pattern bursting does not start until the digital pattern instrument detects a digital edge.|
|NIDIGITAL\_VAL\_SOFTWARE (1702)|Pattern bursting does not start until the digital pattern instrument receives a software Start trigger. Create a software Start trigger by calling the niDigital\_SendSoftwareEdgeTrigger function and selecting start trigger in the **trigger** parameter.Related information: SendSoftwareEdgeTrigger function.|

# **NIDIGITAL\_ATTRIBUTE\_DIGITAL\_EDGE\_START\_TRIGGER\_SOURCE**
## **Specific Attribute:**

|**Numeric Value**|1150030|
| :- | :- |
|**Datatype**|ViString|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|[niDigital_ConfigureDigitalEdgeStartTrigger](NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions#niDigital_ConfigureDigitalEdgeStartTrigger)|
## **Description:**
Specifies the source terminal for the Start trigger. This property is used when the NIDIGITAL\_ATTRIBUTE\_START\_TRIGGER\_TYPE attribute is set to Digital Edge. 

You can specify source terminals in one of two ways. If the digital pattern instrument is named Dev1 and your terminal is PXI\_Trig0, you can specify the terminal with the fully qualified terminal name, /Dev1/PXI\_Trig0, or with the shortened terminal name, PXI\_Trig0. The source terminal can also be a terminal from another device, in which case the NI-Digital Pattern Driver automatically finds a route (if one is available) from that terminal to the input terminal (going through a physical PXI backplane trigger line). For example, you can set the source terminal on Dev1 to be /Dev2/StartTrigger.

|**Defined Values:**||
| :- | :- |
|PXI\_Trig0|PXI trigger line 0|
|PXI\_Trig1|PXI trigger line 1|
|PXI\_Trig2|PXI trigger line 2|
|PXI\_Trig3|PXI trigger line 3|
|PXI\_Trig4|PXI trigger line 4|
|PXI\_Trig5|PXI trigger line 5|
|PXI\_Trig6|PXI trigger line 6|
|PXI\_Trig7|PXI trigger line 7|

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

# **NIDIGITAL\_ATTRIBUTE\_DIGITAL\_EDGE\_START\_TRIGGER\_EDGE**
## **Specific Attribute:**

|**Numeric Value**|1150031|
| :- | :- |
|**Datatype**|ViInt32|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|[niDigital_ConfigureDigitalEdgeStartTrigger](NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions#niDigital_ConfigureDigitalEdgeStartTrigger)|
## **Description:**
Specifies the active edge for the Start trigger. This property is used when the NIDIGITAL\_ATTRIBUTE\_START\_TRIGGER\_TYPE attribute is set to Digital Edge.

|**Defined Values:**||
| :- | :- |
|NIDIGITAL\_VAL\_RISING\_EDGE (1800)|Asserts the trigger when the signal transitions from low level to high level.|
|NIDIGITAL\_VAL\_FALLING\_EDGE (1801)|Asserts the trigger when the signal transitions from high level to low level.|
# **NIDIGITAL\_ATTRIBUTE\_EXPORTED\_START\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute:**

|**Numeric Value**|1150032|
| :- | :- |
|**Datatype**|ViString|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|[niDigital_ExportSignal](NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions#niDigital_ExportSignal)|
## **Description:**
Specifies the destination terminal for exporting the Start trigger.

Terminals can be specified in one of two ways. If the digital pattern instrument is named Dev1 and your terminal is PXI\_Trig0, you can specify the terminal with the fully qualified terminal name, /Dev1/PXI\_Trig0, or with the shortened terminal name, PXI\_Trig0. 

|**Defined Values:**||
| :- | :- |
|Do not export signal|The signal is not exported.|
|PXI\_Trig0|PXI trigger line 0|
|PXI\_Trig1|PXI trigger line 1|
|PXI\_Trig2|PXI trigger line 2|
|PXI\_Trig3|PXI trigger line 3|
|PXI\_Trig4|PXI trigger line 4|
|PXI\_Trig5|PXI trigger line 5|
|PXI\_Trig6|PXI trigger line 6|
|PXI\_Trig7|PXI trigger line 7|

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

# **NIDIGITAL\_ATTRIBUTE\_CONDITIONAL\_JUMP\_TRIGGER\_TYPE**
## **Specific Attribute:**

|**Numeric Value**|1150033|
| :- | :- |
|**Datatype**|ViInt32|
|**Access**|R/W|
|**Applies to**|Conditional Jump Trigger instance|
|**Coercion**|No|
|**High-level Functions**|<p>[niDigital_ConfigureDigitalEdgeConditionalJumpTrigger](NI-DIGITAL-PATTERN-DRIVER-Conditional-Jump-Trigger-Functions#niDigital_ConfigureDigitalEdgeConditionalJumpTrigger)</p><p>[niDigital_ConfigureSoftwareEdgeConditionalJumpTrigger](NI-DIGITAL-PATTERN-DRIVER-Conditional-Jump-Trigger-Functions#niDigital_ConfigureDigitalEdgeConditionalJumpTrigger)</p><p>[niDigital_DisableConditionalJumpTrigger](NI-DIGITAL-PATTERN-DRIVER-Conditional-Jump-Trigger-Functions#niDigital_DisableConditionalJumpTrigger)</p>|
## **Description:**
Disables the conditional jump trigger or configures it for either hardware triggering or software triggering.

|**Valid Values:**||
| :- | :- |
|NIDIGITAL\_VAL\_NONE (1700)|Disables the conditional jump trigger.|
|NIDIGITAL\_VAL\_DIGITAL\_EDGE (1701)|Configures the conditional jump trigger for hardware triggering.|
|NIDIGITAL\_VAL\_SOFTWARE (1702)|Configures the conditional jump trigger for software triggering.|


|**Default Value:** |
| :- |
|NIDIGITAL\_VAL\_NONE (1700)|

# **NIDIGITAL\_ATTRIBUTE\_DIGITAL\_EDGE\_CONDITIONAL\_JUMP\_TRIGGER\_SOURCE**
## **Specific Attribute:**

|**Numeric Value**|1150034|
| :- | :- |
|**Datatype**|ViString|
|**Access**|R/W|
|**Applies to**|Conditional Jump Trigger instance|
|**Coercion**|No|
|**High-level Functions**|[niDigital_ConfigureDigitalEdgeConditionalJumpTrigger](NI-DIGITAL-PATTERN-DRIVER-Conditional-Jump-Trigger-Functions#niDigital_ConfigureDigitalEdgeConditionalJumpTrigger)|
## **Description:**
Configures the digital trigger source terminal for a conditional jump trigger instance. The PXIe-6570/6571 supports triggering through the PXI trigger bus.

You can specify source terminals in one of two ways. If the digital pattern instrument is named Dev1 and your terminal is PXI\_Trig0, you can specify the terminal with the fully qualified terminal name, /Dev1/PXI\_Trig0, or with the shortened terminal name, PXI\_Trig0. The source terminal can also be a terminal from another device, in which case the NI-Digital Pattern Driver automatically finds a route (if one is available) from that terminal to the input terminal (going through a physical PXI backplane trigger line). For example, you can set the source terminal on Dev1 to be /Dev2/ConditionalJumpTrigger0.

|**Valid Values:**|
| :- |
|String identifier to any valid terminal name|


|**Default Value:** ||
| :- | :- |
|VI\_NULL ("")|Returns an empty string.|

# **NIDIGITAL\_ATTRIBUTE\_DIGITAL\_EDGE\_CONDITIONAL\_JUMP\_TRIGGER\_EDGE**
## **Specific Attribute:**

|**Numeric Value**|1150035|
| :- | :- |
|**Datatype**|ViInt32|
|**Access**|R/W|
|**Applies to**|Conditional Jump Trigger instance|
|**Coercion**|No|
|**High-level Functions**|[niDigital_ConfigureDigitalEdgeConditionalJumpTrigger](NI-DIGITAL-PATTERN-DRIVER-Conditional-Jump-Trigger-Functions#niDigital_ConfigureDigitalEdgeConditionalJumpTrigger)|
## **Description:**
Configures the active edge of the incoming trigger signal for the conditional jump trigger instance.

|**Valid Values:** ||
| :- | :- |
|NIDIGITAL\_VAL\_RISING\_EDGE (1800)|Specifies the signal transition from low level to high level.|
|NIDIGITAL\_VAL\_FALLING\_EDGE (1801)|Specifies the signal transition from high level to low level.|


|**Default Value:** |
| :- |
|NIDIGITAL\_VAL\_RISING\_EDGE (1800)|

# **NIDIGITAL\_ATTRIBUTE\_EXPORTED\_CONDITIONAL\_JUMP\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute:**

|**Numeric Value**|1150036|
| :- | :- |
|**Datatype**|ViString|
|**Access**|R/W|
|**Applies to**|Conditional Jump Trigger instance|
|**Coercion**|No|
|**High-level Functions**|[niDigital_ExportSignal](NI-DIGITAL-PATTERN-DRIVER-Triggers-And-Events-Functions#niDigital_ExportSignal)|
## **Description:**
Specifies the terminal to output the exported signal of the specified instance of the conditional jump trigger.

|**Valid Values:**||
| :- | :- |
|VI\_NULL ("")|Returns an empty string|
|PXI\_Trig0|PXI trigger line 0|
|PXI\_Trig1|PXI trigger line 1|
|PXI\_Trig2|PXI trigger line 2|
|PXI\_Trig3|PXI trigger line 3|
|PXI\_Trig4|PXI trigger line 4|
|PXI\_Trig5|PXI trigger line 5|
|PXI\_Trig6|PXI trigger line 6|
|PXI\_Trig7|PXI trigger line 7|

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.
|**Default Value:** |
| :- |
|VI\_NULL ("")|

# **NIDIGITAL\_ATTRIBUTE\_CONDITIONAL\_JUMP\_TRIGGER\_TERMINAL\_NAME**
## **Specific Attribute:**

|**Numeric Value**|1150040|
| :- | :- |
|**Datatype**|ViString|
|**Access**|R|
|**Applies to**|Conditional Jump Trigger instance|
|**Coercion**|No|
|**High-level Functions**|N/A|
## **Description:**
Specifies the terminal name from which the exported conditional jump trigger signal may be routed to other instruments through the PXI trigger bus. You can use this signal to trigger other instruments when the conditional jump trigger instance asserts on the digital pattern instrument.
