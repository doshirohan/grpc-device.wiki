# Pattern Opcode Event Attributes
  - [**NIDIGITAL\_ATTRIBUTE\_EXPORTED\_PATTERN\_OPCODE\_EVENT\_OUTPUT\_TERMINAL**](#NIDIGITAL_ATTRIBUTE_EXPORTED_PATTERN_OPCODE_EVENT_OUTPUT_TERMINAL)
# **NIDIGITAL\_ATTRIBUTE\_EXPORTED\_PATTERN\_OPCODE\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute:**

|**Numeric Value**|1150041|
| :- | :- |
|**Datatype**|ViString|
|**Access**|R/W|
|**Applies to**|Pattern Opcode Event instance|
|**Coercion**|None|
|**High-level Functions**|N/A|
## **Description:**
Specifies the destination terminal for exporting the Pattern Opcode Event.

Terminals can be specified in one of two ways. If the digital pattern instrument is named Dev1 and your terminal is PXI\_Trig0, you can specify the terminal with the fully qualified terminal name, /Dev1/PXI\_Trig0, or with the shortened terminal name, PXI\_Trig0.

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

**Parent topic:** NI-Digital Pattern Driver C Function Reference
