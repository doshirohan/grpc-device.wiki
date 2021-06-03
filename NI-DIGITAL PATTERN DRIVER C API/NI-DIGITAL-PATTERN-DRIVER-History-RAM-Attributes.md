# History RAM Attributes
  - [**NIDIGITAL\_ATTRIBUTE\_HISTORY\_RAM\_TRIGGER\_TYPE**](#NIDIGITAL_ATTRIBUTE_HISTORY_RAM_TRIGGER_TYPE)
  - [**NIDIGITAL\_ATTRIBUTE\_CYCLE\_NUMBER\_HISTORY\_RAM\_TRIGGER\_CYCLE\_NUMBER**](#NIDIGITAL_ATTRIBUTE_CYCLE_NUMBER_HISTORY_RAM_TRIGGER_CYCLE_NUMBER)
  - [**NIDIGITAL\_ATTRIBUTE\_PATTERN\_LABEL\_HISTORY\_RAM\_TRIGGER\_VECTOR\_OFFSET**](#NIDIGITAL_ATTRIBUTE_PATTERN_LABEL_HISTORY_RAM_TRIGGER_VECTOR_OFFSET)
  - [**NIDIGITAL\_ATTRIBUTE\_PATTERN\_LABEL\_HISTORY\_RAM\_TRIGGER\_CYCLE\_OFFSET**](#NIDIGITAL_ATTRIBUTE_PATTERN_LABEL_HISTORY_RAM_TRIGGER_CYCLE_OFFSET)
  - [**NIDIGITAL\_ATTRIBUTE\_PATTERN\_LABEL\_HISTORY\_RAM\_TRIGGER\_LABEL**](#NIDIGITAL_ATTRIBUTE_PATTERN_LABEL_HISTORY_RAM_TRIGGER_LABEL)
  - [**NIDIGITAL\_ATTRIBUTE\_HISTORY\_RAM\_CYCLES\_TO\_ACQUIRE**](#NIDIGITAL_ATTRIBUTE_HISTORY_RAM_CYCLES_TO_ACQUIRE)
  - [**NIDIGITAL\_ATTRIBUTE\_HISTORY\_RAM\_PRETRIGGER\_SAMPLES**](#NIDIGITAL_ATTRIBUTE_HISTORY_RAM_PRETRIGGER_SAMPLES)
  - [**NIDIGITAL\_ATTRIBUTE\_HISTORY\_RAM\_MAX\_SAMPLES\_TO\_ACQUIRE\_PER\_SITE**](#NIDIGITAL_ATTRIBUTE_HISTORY_RAM_MAX_SAMPLES_TO_ACQUIRE_PER_SITE)
  - [**NIDIGITAL\_ATTRIBUTE\_HISTORY\_RAM\_NUMBER\_OF\_SAMPLES\_IS\_FINITE**](#NIDIGITAL_ATTRIBUTE_HISTORY_RAM_NUMBER_OF_SAMPLES_IS_FINITE)
  - [**NIDIGITAL\_ATTRIBUTE\_HISTORY\_RAM\_BUFFER\_SIZE\_PER\_SITE**](#NIDIGITAL_ATTRIBUTE_HISTORY_RAM_BUFFER_SIZE_PER_SITE)
# **NIDIGITAL\_ATTRIBUTE\_HISTORY\_RAM\_TRIGGER\_TYPE**
## **Specific Attribute:**

|**Numeric Value**|1150043|
| :- | :- |
|**Datatype**|ViInt32|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|<p>[niDigital_ConfigurePatternLabelHistoryRAMTrigger](NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigurePatternLabelHistoryRAMTrigger) </p><p>[niDigital_ConfigureCycleNumberHistoryRAMTrigger](NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigureCycleNumberHistoryRAMTrigger)</p><p>[niDigital_ConfigureFirstFailureHistoryRAMTrigger](NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigureFirstFailureHistoryRAMTrigger)</p>|
## **Description:**
Specifies the type of trigger condition on which History RAM starts acquiring pattern information. 

|**Defined Values:**||
| :- | :- |
|NIDIGITAL\_VAL\_FIRST\_FAILURE (2200)|Starts acquiring pattern information in History RAM on the first failed cycle in a pattern burst.|
|NIDIGITAL\_VAL\_CYCLE\_NUMBER (2201)|Starts acquiring pattern information in History RAM starting from a specified cycle number.|
|NIDIGITAL\_VAL\_PATTERN\_LABEL (2202)|Starts acquiring pattern information in History RAM starting from a specified pattern label, augmented by vector and cycle offsets. |

# **NIDIGITAL\_ATTRIBUTE\_CYCLE\_NUMBER\_HISTORY\_RAM\_TRIGGER\_CYCLE\_NUMBER**
## **Specific Attribute:**

|**Numeric Value**|1150044|
| :- | :- |
|**Datatype**|ViInt64|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|[niDigital_ConfigureCycleNumberHistoryRAMTrigger](NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigureCycleNumberHistoryRAMTrigger)|
## **Description:**
Specifies the cycle number on which History RAM starts acquiring pattern information when configured for a cycle number trigger. 

# **NIDIGITAL\_ATTRIBUTE\_PATTERN\_LABEL\_HISTORY\_RAM\_TRIGGER\_VECTOR\_OFFSET**
## **Specific Attribute:**

|**Numeric Value**|1150052|
| :- | :- |
|**Datatype**|ViInt64|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|[niDigital_ConfigurePatternLabelHistoryRAMTrigger](NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigurePatternLabelHistoryRAMTrigger)|
## **Description:**
Specifies the number of vectors that follow the specified pattern label, after which History RAM will start acquiring pattern information when configured for a pattern label trigger.

# **NIDIGITAL\_ATTRIBUTE\_PATTERN\_LABEL\_HISTORY\_RAM\_TRIGGER\_CYCLE\_OFFSET**
## **Specific Attribute:**

|**Numeric Value**|1150045|
| :- | :- |
|**Datatype**|ViInt64|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|[niDigital_ConfigurePatternLabelHistoryRAMTrigger](NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigurePatternLabelHistoryRAMTrigger)|
## **Description:**
Specifies the number of cycles that follow the specified pattern label and vector offset, after which History RAM will start acquiring pattern information when configured for a pattern label trigger.

# **NIDIGITAL\_ATTRIBUTE\_PATTERN\_LABEL\_HISTORY\_RAM\_TRIGGER\_LABEL**
## **Specific Attribute:**

|**Numeric Value**|1150046|
| :- | :- |
|**Datatype**|ViString|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|[niDigital_ConfigurePatternLabelHistoryRAMTrigger](NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigurePatternLabelHistoryRAMTrigger)|
## **Description:**
Specifies the pattern label, augmented by the vector and cycle offset, to determine the point where History RAM will start acquiring pattern information when configured for a pattern label trigger. 

# **NIDIGITAL\_ATTRIBUTE\_HISTORY\_RAM\_CYCLES\_TO\_ACQUIRE**
## **Specific Attribute:**

|**Numeric Value**|1150047|
| :- | :- |
|**Datatype**|ViInt32|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|[niDigital_ConfigureHistoryRAMCyclesToAcquire](NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigureHistoryRAMCyclesToAcquire)|
## **Description:**
Configures which cycles History RAM acquires after the trigger conditions are met. If you configure History RAM to only acquire failed cycles, you must set the pretrigger samples for History RAM to 0. 

|**Defined Values:**||
| :- | :- |
|NIDIGITAL\_VAL\_FAILED\_CYCLES (2303)|Only acquires cycles that fail a compare after the triggering conditions are met.|
|NIDIGITAL\_VAL\_ALL\_CYCLES (2304)|Acquires all cycles after the triggering conditions are met.|
# **NIDIGITAL\_ATTRIBUTE\_HISTORY\_RAM\_PRETRIGGER\_SAMPLES**
## **Specific Attribute:**

|**Numeric Value**|1150048|
| :- | :- |
|**Datatype**|ViInt32|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|<p>[niDigital_ConfigurePatternLabelHistoryRAMTrigger](NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigurePatternLabelHistoryRAMTrigger) </p><p>[niDigital_ConfigureCycleNumberHistoryRAMTrigger](NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigureCycleNumberHistoryRAMTrigger)</p><p>[niDigital_ConfigureFirstFailureHistoryRAMTrigger](NI-DIGITAL-PATTERN-DRIVER-History-Ram-Functions#niDigital_ConfigureFirstFailureHistoryRAMTrigger)</p>|
## **Description:**
Specifies the number of samples to acquire before the trigger conditions are met. If you configure History RAM to only acquire failed cycles, you must set the pretrigger samples for History RAM to 0. 

# **NIDIGITAL\_ATTRIBUTE\_HISTORY\_RAM\_MAX\_SAMPLES\_TO\_ACQUIRE\_PER\_SITE**
## **Specific Attribute:**

|**Numeric Value**|1150077|
| :- | :- |
|**Datatype**|ViInt32|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|Yes|
|**High-level Functions**|N/A|
## **Description:**
Specifies the maximum number of History RAM samples to acquire per site. If the property is set to -1, it will acquire until the History RAM buffer is full.

# **NIDIGITAL\_ATTRIBUTE\_HISTORY\_RAM\_NUMBER\_OF\_SAMPLES\_IS\_FINITE**
## **Specific Attribute:**

|**Numeric Value**|1150078|
| :- | :- |
|**Datatype**|ViBoolean|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|N/A|
## **Description:**
Specifies whether the instrument acquires a finite number of History RAM samples or acquires continuously.

The maximum number of samples that will be acquired when this property is set to VI\_TRUE is determined by the instrument History RAM depth specification and the History RAM Max Samples to Acquire Per Site property.

|**Valid Values:**||
| :- | :- |
|VI\_TRUE|Specifies that History RAM results will not stream into the host buffer until a History RAM fetch API is called.|
|VI\_FALSE|Specifies that History RAM results will automatically start streaming into a host buffer after a pattern is burst and the History RAM has triggered.|


|**Default Value:** |
| :- |
|VI\_TRUE|

# **NIDIGITAL\_ATTRIBUTE\_HISTORY\_RAM\_BUFFER\_SIZE\_PER\_SITE**
## **Specific Attribute:**

|**Numeric Value**|1150079|
| :- | :- |
|**Datatype**|ViInt64|
|**Access**|R/W|
|**Applies to**|N/A|
|**Coercion**|None|
|**High-level Functions**|N/A|
## **Description:**
Specifies the size, in samples, of the host memory buffer.

|**Valid Values:**|
| :- |
|0-INT64\_MAX |

|**Default Value:** |
| :- |
|32,000 |
