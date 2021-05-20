# Conditional Jump Trigger Functions
  - [**niDigital\_ConfigureDigitalEdgeConditionalJumpTrigger**](#niDigital_ConfigureDigitalEdgeConditionalJumpTrigger)
  - [**niDigital\_ConfigureSoftwareEdgeConditionalJumpTrigger**](#niDigital_ConfigureSoftwareEdgeConditionalJumpTrigger)
  - [**niDigital\_DisableConditionalJumpTrigger**](#niDigital_DisableConditionalJumpTrigger)
# **niDigital\_ConfigureDigitalEdgeConditionalJumpTrigger**
Triggers and Events Group 

Configures the conditional jump trigger instance to trigger on an incoming digital edge and routes the specified signal source to the instrument.

C Function Prototype: ViStatus niDigital\_ConfigureDigitalEdgeConditionalJumpTrigger (ViSession vi, ViConstString triggerIdentifier, ViConstString source, ViInt32 edge)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**triggerIdentifier**|<p>Specifies which instance of the conditional jump trigger you want to override. </p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER0 ("conditionalJumpTrigger0")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER1 ("conditionalJumpTrigger1")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER2 ("conditionalJumpTrigger2")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER3 ("conditionalJumpTrigger3")</p>|
|**source**|The string identifier for a supported trigger source terminal to route into the instrument for the conditional jump trigger instance. The PXIe-6570/6571 supports triggering through the PXI trigger bus.|
|**edge**|<p>Specifies the polarity of the incoming trigger signal that will assert this conditional jump trigger instance. </p><p>- NIDIGITAL\_VAL\_RISING\_EDGE (1800): Specifies the signal transition from low level to high level. </p><p>- NIDIGITAL\_VAL\_FALLING\_EDGE (1801): Specifies the signal transition from high level to low level. </p>|

**Note** These defined values for **triggerIdentifier** are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_ConfigureSoftwareEdgeConditionalJumpTrigger**
Triggers and Events Group 

Configures the conditional jump trigger instance to trigger on a software function call. To assert the trigger, use the niDigital\_SendSoftwareEdgeTrigger function.

C Function Prototype: ViStatus niDigital\_ConfigureSoftwareEdgeConditionalJumpTrigger (ViSession vi, ViConstString triggerIdentifier)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**triggerIdentifier**|<p>Specifies which instance of the conditional jump trigger you want to override. </p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER0 ("conditionalJumpTrigger0")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER1 ("conditionalJumpTrigger1")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER2 ("conditionalJumpTrigger2")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER3 ("conditionalJumpTrigger3")</p>|

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_DisableConditionalJumpTrigger**
Triggers and Events Group 

Disables the conditional jump trigger instance and releases the existing route for the trigger.

C Function Prototype: ViStatus niDigital\_DisableConditionalJumpTrigger (ViSession vi, ViConstString triggerIdentifier)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**triggerIdentifier**|<p>Specifies which instance of the conditional jump trigger you want to override. </p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER0 ("conditionalJumpTrigger0")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER1 ("conditionalJumpTrigger1")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER2 ("conditionalJumpTrigger2")</p><p>- NIDIGITAL\_VAL\_CONDITIONAL\_JUMP\_TRIGGER3 ("conditionalJumpTrigger3")</p>|

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
