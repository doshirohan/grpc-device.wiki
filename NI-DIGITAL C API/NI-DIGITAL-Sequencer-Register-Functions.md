# Sequencer Register Functions
  - [**niDigital\_WriteSequencerRegister**](#niDigital_WriteSequencerRegister)
  - [**niDigital\_ReadSequencerRegister**](#niDigital_ReadSequencerRegister)
# **niDigital\_WriteSequencerRegister**
Sequencer Register Group 

Writes a value to a pattern sequencer register. Use pattern sequencer registers to pass numeric values between the pattern sequencer and a runtime test program. 

C Function Prototype: ViStatus niDigital\_WriteSequencerRegister (ViSession vi, ViConstString reg, ViInt32 value)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**reg**|<p>The sequencer register you want to write to. </p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER0 ("reg0"): Writes sequencer register 0.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER1 ("reg1"): Writes sequencer register 1.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER2 ("reg2"): Writes sequencer register 2.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER3 ("reg3"): Writes sequencer register 3.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER4 ("reg4"): Writes sequencer register 4.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER5 ("reg5"): Writes sequencer register 5.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER6 ("reg6"): Writes sequencer register 6.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER7 ("reg7"): Writes sequencer register 7.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER8 ("reg8"): Writes sequencer register 8.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER9 ("reg9"): Writes sequencer register 9.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER10 ("reg10"): Writes sequencer register 10.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER11 ("reg11"): Writes sequencer register 11.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER12 ("reg12"): Writes sequencer register 12.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER13 ("reg13"): Writes sequencer register 13.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER14 ("reg14"): Writes sequencer register 14.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER15 ("reg15"): Writes sequencer register 15.</p>|

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

|||
|:-|:-|
|**value**|The value you want to write to the register.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_ReadSequencerRegister**
Sequencer Register Group 

Reads the value of a pattern sequencer register. Use pattern sequencer registers to pass numeric values between the pattern sequencer and a runtime test program. For example, you can use this function to read a register modified by the write\_reg opcode during a pattern burst. 

C Function Prototype: ViStatus niDigital\_ReadSequencerRegister (ViSession vi, ViConstString reg, ViInt32\* value)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**reg**|<p>The sequencer register to read from. </p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER0 ("reg0"): Reads sequencer register 0.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER1 ("reg1"): Reads sequencer register 1.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER2 ("reg2"): Reads sequencer register 2.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER3 ("reg3"): Reads sequencer register 3.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER4 ("reg4"): Reads sequencer register 4.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER5 ("reg5"): Reads sequencer register 5.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER6 ("reg6"): Reads sequencer register 6.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER7 ("reg7"): Reads sequencer register 7.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER8 ("reg8"): Reads sequencer register 8.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER9 ("reg9"): Reads sequencer register 9.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER10 ("reg10"): Reads sequencer register 10.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER11 ("reg11"): Reads sequencer register 11.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER12 ("reg12"): Reads sequencer register 12.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER13 ("reg13"): Reads sequencer register 13.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER14 ("reg14"): Reads sequencer register 14.</p><p>- NIDIGITAL\_VAL\_SEQUENCER\_REGISTER15 ("reg15"): Reads sequencer register 15.</p>|

**Note** These defined values are currently not supported for gRPC, instead pass the raw values specified alongside, directly.

|||
|:-|:-|
|**value**|Value read from the sequencer register.|
|||

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
