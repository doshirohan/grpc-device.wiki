# Match Fail Combination Functions
  - [**niDigital\_EnableMatchFailCombination**](#niDigital_EnableMatchFailCombination)
# **niDigital\_EnableMatchFailCombination**
Match Fail Combination Group 

Configures digital pattern instruments and the PXIe-6674T timing and synchronization instrument to combine pattern comparison results and control subsequent pattern execution across digital pattern instruments based on those results. 

You must initialize the PXIe-6674T using NI-Sync and use the niTClk Synchronize function to synchronize instruments before calling the niDigital\_EnableMatchFailCombination function. 

C Function Prototype: ViStatus niDigital\_EnableMatchFailCombination (ViUInt32 sessionCount, ViSession[] sessions, ViSession syncSession)

|**Parameter** |**Description**|
| :- | :- |
|**sessionCount**|Number of sessions.|
|**sessions**|The specified array of sessions synchronized using NI-TClk. |
|**syncSession**|The specified NI-Sync session. |

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
