# Triggers And Events Functions
  - [**niDigital\_ExportSignal**](#niDigital_ExportSignal)
  - [**niDigital\_ConfigureDigitalEdgeStartTrigger**](#niDigital_ConfigureDigitalEdgeStartTrigger)
  - [**niDigital\_ConfigureSoftwareEdgeStartTrigger**](#niDigital_ConfigureSoftwareEdgeStartTrigger)
  - [**niDigital\_DisableStartTrigger**](#niDigital_DisableStartTrigger)
  - [**niDigital\_SendSoftwareEdgeTrigger**](#niDigital_SendSoftwareEdgeTrigger)
# **niDigital\_ExportSignal**
Triggers and Events Group 

Routes trigger and event signals to the **outputTerminal** you specify.

C Function Prototype: ViStatus niDigital\_ExportSignal (ViSession vi, ViInt32 signal, ViConstString signalIdentifier, ViConstString outputTerminal)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**signal**|<p>The type of signal to export from a digital pattern instrument. </p><p>- NIDIGITAL\_VAL\_START\_TRIGGER (2000): Specifies to route the Start trigger. You must specify an empty string in the **signalIdentifier** parameter.</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER (2001): Specifies to route a conditional jump trigger. You must specify a conditional jump trigger instance in the **signalIdentifier** parameter.</p><p>- NIDIGITAL\_VAL\_PATTERN\_OPCODE\_EVENT (2002): Specifies to route a pattern opcode event. You must specify a pattern opcode event instance in the **signalIdentifier** parameter.</p>|
|**signalIdentifier**|<p>Instance of the selected signals to export. </p><p>- VI\_NULL ("")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER0 ("conditionalJumpTrigger0")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER1 ("conditionalJumpTrigger1")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER2 ("conditionalJumpTrigger2")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER3 ("conditionalJumpTrigger3")</p><p>- NIDIGITAL\_VAL\_PATTERN\_OPCODE\_EVENT0 ("patternOpcodeEvent0")</p><p>- NIDIGITAL\_VAL\_PATTERN\_OPCODE\_EVENT1 ("patternOpcodeEvent1")</p><p>- NIDIGITAL\_VAL\_PATTERN\_OPCODE\_EVENT2 ("patternOpcodeEvent2")</p><p>- NIDIGITAL\_VAL\_PATTERN\_OPCODE\_EVENT3 ("patternOpcodeEvent3")</p>|

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

|||
| :- | :- |
|**outputTerminal**|<p>Parameter that configures properties depending on the type of signal you select in the **signalIdentifier** parameter. </p><p>- NIDIGITAL\_VAL\_DO\_NOT\_EXPORT\_STR (""): Signal will not be exported.</p><p>- NIDIGITAL\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0"): Specifies PXI trigger line 0.</p><p>- NIDIGITAL\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1"): Specifies PXI trigger line 1.</p><p>- NIDIGITAL\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2"): Specifies PXI trigger line 2.</p><p>- NIDIGITAL\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3"): Specifies PXI trigger line 3.</p><p>- NIDIGITAL\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4"): Specifies PXI trigger line 4.</p><p>- NIDIGITAL\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5"): Specifies PXI trigger line 5.</p><p>- NIDIGITAL\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6"): Specifies PXI trigger line 6.</p><p>- NIDIGITAL\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7"): Specifies PXI trigger line 7.</p>|

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_ConfigureDigitalEdgeStartTrigger**
Triggers and Events Group 

Configures the Start trigger for digital edge triggering. The digital pattern instrument responds to the trigger on a physical PXI chassis backplane trigger line and waits for this trigger after you call the niDigital\_Initiate function or the niDigital\_BurstPattern function. The pattern does not burst until it receives this trigger. 

C Function Prototype: ViStatus niDigital\_ConfigureDigitalEdgeStartTrigger (ViSession vi, ViConstString source, ViInt32 edge)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**source**|The string identifier for a supported trigger source terminal to route into the instrument for the conditional jump trigger instance. The PXIe-6570/6571 supports triggering through the PXI trigger bus.|
|**edge**|Specifies the polarity of the incoming trigger signal that will assert the Start trigger.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_ConfigureSoftwareEdgeStartTrigger**
Triggers and Events Group 

Configures the Start trigger for software triggering. The digital pattern instrument waits for this trigger after you call niDigital\_Initiate function or niDigital\_BurstPattern function and does not burst a pattern until it receives this trigger. Use the niDigital\_SendSoftwareEdgeTrigger function to send the software trigger to the digital pattern instrument.

C Function Prototype: ViStatus niDigital\_ConfigureSoftwareEdgeStartTrigger (ViSession vi)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_DisableStartTrigger**
Triggers and Events Group 

Disables a previously configured Start trigger. The digital pattern instrument does not wait for a Start trigger after you call the niDigital\_Initiate function or the niDigital\_BurstPattern function before bursting a pattern.

C Function Prototype: ViStatus niDigital\_DisableStartTrigger (ViSession vi)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_SendSoftwareEdgeTrigger**
Triggers and Events Group 

Forces a particular edge-based trigger to occur regardless of how the specified trigger is configured. You can use this function as a software override. 

C Function Prototype: ViStatus niDigital\_SendSoftwareEdgeTrigger (ViSession vi, ViInt32 trigger, ViConstString triggerIdentifier)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**trigger**|<p>The trigger you want to override. </p><p>- NIDIGITAL\_VAL\_START\_TRIGGER (2000): Overrides the Start trigger. You must specify an empty string in the **triggerIdentifier** parameter.</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER (2001): Overrides the conditional jump trigger. You must specify a conditional jump trigger instance in the **triggerIdentifier** parameter.</p>|
|**triggerIdentifier**|<p>Specifies which instance of the conditional jump trigger you want to override. </p><p>- VI\_NULL ("")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER0 ("conditionalJumpTrigger0")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER1 ("conditionalJumpTrigger1")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER2 ("conditionalJumpTrigger2")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER3 ("conditionalJumpTrigger3")</p>|
|||

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference

**Related reference**

NIDIGITAL_ATTRIBUTE_START_TRIGGER_TYPE
