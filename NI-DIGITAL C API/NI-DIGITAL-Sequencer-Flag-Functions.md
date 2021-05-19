# Sequencer Flag Functions
  - [**niDigital\_WriteSequencerFlag**](#niDigital_WriteSequencerFlag)
  - [**niDigital\_WriteSequencerFlagSynchronized**](#niDigital_WriteSequencerFlagSynchronized)
  - [**niDigital\_ReadSequencerFlag**](#niDigital_ReadSequencerFlag)
# **niDigital\_WriteSequencerFlag**
Sequencer Flag Group 

Writes the state of a pattern sequencer flag. Use pattern sequencer flags to coordinate execution between the pattern sequencer and a runtime test program.

C Function Prototype: ViStatus niDigital\_WriteSequencerFlag (ViSession vi, ViConstString flag, ViBoolean value)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**flag**|<p>The pattern sequencer flag to write. </p><p>- NIDIGITAL\_VAL\_SEQUENCER\_FLAG0 ("seqflag0"): Writes pattern sequencer flag 0.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_FLAG1 ("seqflag1"): Writes pattern sequencer flag 1.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_FLAG2 ("seqflag2"): Writes pattern sequencer flag 2.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_FLAG3 ("seqflag3"): Writes pattern sequencer flag 3.</p>|

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

|||
|:-|:-|
|**value**|A Boolean that assigns a state to the pattern sequencer flag you specify.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_WriteSequencerFlagSynchronized**
Sequencer Flag Group 

Writes a Boolean value to the pattern **sequencer flag** for synchronized digital pattern instruments. Use pattern sequencer flags to coordinate execution between the pattern sequencer and a runtime program.

C Function Prototype: ViStatus niDigital\_WriteSequencerFlagSynchronized (ViUInt32 sessionCount, ViSession[] sessions, ViConstString flag, ViBoolean value)

|**Parameter** |**Description**|
| :- | :- |
|**sessionCount**|Number of sessions.|
|**sessions**|An array of niDigital sessions.|
|**flag**|<p>The pattern sequencer flag to write. </p><p>- NIDIGITAL\_VAL\_SEQUENCER\_FLAG0 ("seqflag0"): Writes pattern sequencer flag 0.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_FLAG1 ("seqflag1"): Writes pattern sequencer flag 1.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_FLAG2 ("seqflag2"): Writes pattern sequencer flag 2.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_FLAG3 ("seqflag3"): Writes pattern sequencer flag 3.</p>|

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

|||
|:-|:-|
|**value**|A Boolean that assigns a state to the pattern sequencer flag you specify.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_ReadSequencerFlag**
Sequencer Flag Group 

Reads the state of a pattern sequencer flag. Use pattern sequencer flags to coordinate execution between the pattern sequencer and a runtime test program. 

C Function Prototype: ViStatus niDigital\_ReadSequencerFlag (ViSession vi, ViConstString flag, ViBoolean\* value)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**flag**|<p>The pattern sequencer flag you want to read. </p><p>- NIDIGITAL\_VAL\_SEQUENCER\_FLAG0 ("seqflag0"): Writes pattern sequencer flag 0.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_FLAG1 ("seqflag1"): Writes pattern sequencer flag 1.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_FLAG2 ("seqflag2"): Writes pattern sequencer flag 2.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_FLAG3 ("seqflag3"): Writes pattern sequencer flag 3.</p>|

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

|||
|:-|:-|
|**value**|A Boolean that indicates the state of the pattern sequencer flag you specify.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
