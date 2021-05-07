# Synchronization Attributes
  - [**NISCOPE\_ATTRIBUTE\_5V\_OUT\_OUTPUT\_TERMINAL**](#NISCOPE_ATTRIBUTE_5V_OUT_OUTPUT_TERMINAL)
  - [**NISCOPE\_ATTRIBUTE\_MASTER\_ENABLE**](#NISCOPE_ATTRIBUTE_MASTER_ENABLE)
  - [**NISCOPE\_ATTRIBUTE\_ACQ\_ARM\_SOURCE**](#NISCOPE_ATTRIBUTE_ACQ_ARM_SOURCE)
  - [**NISCOPE\_ATTRIBUTE\_END\_OF\_ACQUISITION\_EVENT\_OUTPUT\_TERMINAL**](#NISCOPE_ATTRIBUTE_END_OF_ACQUISITION_EVENT_OUTPUT_TERMINAL)
  - [**NISCOPE\_ATTRIBUTE\_END\_OF\_ACQUISITION\_EVENT\_TERMINAL\_NAME**](#NISCOPE_ATTRIBUTE_END_OF_ACQUISITION_EVENT_TERMINAL_NAME)
  - [**NISCOPE\_ATTRIBUTE\_EXPORTED\_START\_TRIGGER\_OUTPUT\_TERMINAL**](#NISCOPE_ATTRIBUTE_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL)
  - [**NISCOPE\_ATTRIBUTE\_ARM\_REF\_TRIG\_SRC**](#NISCOPE_ATTRIBUTE_ARM_REF_TRIG_SRC)
  - [**NISCOPE\_ATTRIBUTE\_EXPORTED\_ADVANCE\_TRIGGER\_OUTPUT\_TERMINAL**](#NISCOPE_ATTRIBUTE_EXPORTED_ADVANCE_TRIGGER_OUTPUT_TERMINAL)
  - [**NISCOPE\_ATTRIBUTE\_ADV\_TRIG\_SRC**](#NISCOPE_ATTRIBUTE_ADV_TRIG_SRC)
  - [**NISCOPE\_ATTRIBUTE\_ADVANCE\_TRIGGER\_TERMINAL\_NAME**](#NISCOPE_ATTRIBUTE_ADVANCE_TRIGGER_TERMINAL_NAME)
  - [**NISCOPE\_ATTRIBUTE\_END\_OF\_RECORD\_EVENT\_OUTPUT\_TERMINAL**](#NISCOPE_ATTRIBUTE_END_OF_RECORD_EVENT_OUTPUT_TERMINAL)
  - [**NISCOPE\_ATTRIBUTE\_END\_OF\_RECORD\_EVENT\_TERMINAL\_NAME**](#NISCOPE_ATTRIBUTE_END_OF_RECORD_EVENT_TERMINAL_NAME)
  - [**NISCOPE\_ATTRIBUTE\_READY\_FOR\_ADVANCE\_EVENT\_OUTPUT\_TERMINAL**](#NISCOPE_ATTRIBUTE_READY_FOR_ADVANCE_EVENT_OUTPUT_TERMINAL)
  - [**NISCOPE\_ATTRIBUTE\_READY\_FOR\_ADVANCE\_EVENT\_TERMINAL\_NAME**](#NISCOPE_ATTRIBUTE_READY_FOR_ADVANCE_EVENT_TERMINAL_NAME)
  - [**NISCOPE\_ATTRIBUTE\_READY\_FOR\_START\_EVENT\_OUTPUT\_TERMINAL**](#NISCOPE_ATTRIBUTE_READY_FOR_START_EVENT_OUTPUT_TERMINAL)
  - [**NISCOPE\_ATTRIBUTE\_READY\_FOR\_START\_EVENT\_TERMINAL\_NAME**](#NISCOPE_ATTRIBUTE_READY_FOR_START_EVENT_TERMINAL_NAME)
  - [**NISCOPE\_ATTRIBUTE\_READY\_FOR\_REF\_EVENT\_OUTPUT\_TERMINAL**](#NISCOPE_ATTRIBUTE_READY_FOR_REF_EVENT_OUTPUT_TERMINAL)
  - [**NISCOPE\_ATTRIBUTE\_READY\_FOR\_REF\_EVENT\_TERMINAL\_NAME**](#NISCOPE_ATTRIBUTE_READY_FOR_REF_EVENT_TERMINAL_NAME)
  - [**NISCOPE\_ATTRIBUTE\_START\_TRIGGER\_TERMINAL\_NAME**](#NISCOPE_ATTRIBUTE_START_TRIGGER_TERMINAL_NAME)
# **NISCOPE\_ATTRIBUTE\_5V\_OUT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Data type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|None|
## **Description**
Specifies the destination for the 5 Volt signal. Refer to the device specifications document for a list of valid destinations. 

|!Note|**Note**  This attribute is supported only for NI 5152/5153/5154 devices.|
| :- | :- |
### **Defined Values**

|NISCOPE\_VAL\_RTSI\_0|("VAL\_RTSI\_0") |
| :- | :- |
|NISCOPE\_VAL\_RTSI\_1|("VAL\_RTSI\_1")|
|NISCOPE\_VAL\_RTSI\_2|("VAL\_RTSI\_2")|
|NISCOPE\_VAL\_RTSI\_3|("VAL\_RTSI\_3")|
|NISCOPE\_VAL\_RTSI\_4|("VAL\_RTSI\_4")|
|NISCOPE\_VAL\_RTSI\_5 |("VAL\_RTSI\_5")|
|NISCOPE\_VAL\_RTSI\_6|("VAL\_RTSI\_6")|
|NISCOPE\_VAL\_PFI\_0|("VAL\_PFI\_0")|
|NISCOPE\_VAL\_PFI\_1 |("VAL\_PFI\_1")|
|NISCOPE\_VAL\_PFI\_2 |("VAL\_PFI\_2")|
|NISCOPE\_VAL\_PXI\_STAR|("VAL\_PXI\_STAR")|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_MASTER\_ENABLE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViBoolean|R/W|N/A|None|niScope_ConfigureClock|
## **Description**
Specifies whether the device is a master or a slave. The master typically originates the trigger signal and clock sync pulse. For a standalone device, set this attribute to VI\_FALSE.
### **Defined Values**
VI\_TRUE

VI\_FALSE
## **Related topics:**
- SMC-Based Digitizers Acquisition Engine State Diagram
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_ACQ\_ARM\_SOURCE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|None|
## **Description**
Specifies the source the digitizer monitors for an acquisition arm (Start) trigger. When the acquisition arm trigger is received, the digitizer begins acquiring pretrigger samples.
### **Defined Values**
NISCOPE\_VAL\_IMMEDIATE

NISCOPE\_VAL\_RTSI\_0

NISCOPE\_VAL\_RTSI\_1

NISCOPE\_VAL\_RTSI\_2

NISCOPE\_VAL\_RTSI\_3

NISCOPE\_VAL\_RTSI\_4

NISCOPE\_VAL\_RTSI\_5

NISCOPE\_VAL\_RTSI\_6

NISCOPE\_VAL\_PFI\_0

NISCOPE\_VAL\_PFI\_1

NISCOPE\_VAL\_PFI\_2

NISCOPE\_VAL\_PFI\_3

NISCOPE\_VAL\_PFI\_4

NISCOPE\_VAL\_PFI\_5

NISCOPE\_VAL\_PFI\_6

NISCOPE\_VAL\_PFI\_7

NISCOPE\_VAL\_PXI\_STAR

NISCOPE\_VAL\_SW\_TRIG\_FUNC 
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_END\_OF\_ACQUISITION\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Data type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|None|
## **Description**
Specifies the destination for the End of Acquisition Event. When this event is asserted, the digitizer has completed sampling for all records. Refer to the device specifications document for a list of valid destinations.
### **Defined Values**

|NISCOPE\_VAL\_RTSI\_0|("VAL\_RTSI\_0") |
| :- | :- |
|NISCOPE\_VAL\_RTSI\_1|("VAL\_RTSI\_1")|
|NISCOPE\_VAL\_RTSI\_2|("VAL\_RTSI\_2")|
|NISCOPE\_VAL\_RTSI\_3|("VAL\_RTSI\_3")|
|NISCOPE\_VAL\_RTSI\_4|("VAL\_RTSI\_4")|
|NISCOPE\_VAL\_RTSI\_5 |("VAL\_RTSI\_5")|
|NISCOPE\_VAL\_RTSI\_6|("VAL\_RTSI\_6")|
|NISCOPE\_VAL\_PFI\_0|("VAL\_PFI\_0")|
|NISCOPE\_VAL\_PFI\_1 |("VAL\_PFI\_1")|
|NISCOPE\_VAL\_PFI\_2 |("VAL\_PFI\_2")|
|NISCOPE\_VAL\_PFI\_3 |("VAL\_PFI\_3")|
|NISCOPE\_VAL\_PFI\_4 |("VAL\_PFI\_4")|
|NISCOPE\_VAL\_PFI\_5 |("VAL\_PFI\_5")|
|NISCOPE\_VAL\_PFI\_6 |("VAL\_PFI\_6")|
|NISCOPE\_VAL\_PFI\_7 |("VAL\_PFI\_7")|
|NISCOPE\_VAL\_PXI\_STAR|("VAL\_PXI\_STAR")|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_END\_OF\_ACQUISITION\_EVENT\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R|N/A|None|N/A|
## **Description**
Returns the fully qualified name for the End of Acquisition Event terminal.

You can use this terminal as the source for a trigger.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_EXPORTED\_START\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Data type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|None|
## **Description**
Specifies the destination to export the Start trigger. When the Start trigger is received, the digitizer begins acquiring data. Refer to the device specifications document for a list of valid destinations. 
### **Defined Values**

|NISCOPE\_VAL\_RTSI\_0|("VAL\_RTSI\_0") |
| :- | :- |
|NISCOPE\_VAL\_RTSI\_1|("VAL\_RTSI\_1")|
|NISCOPE\_VAL\_RTSI\_2|("VAL\_RTSI\_2")|
|NISCOPE\_VAL\_RTSI\_3|("VAL\_RTSI\_3")|
|NISCOPE\_VAL\_RTSI\_4|("VAL\_RTSI\_4")|
|NISCOPE\_VAL\_RTSI\_5 |("VAL\_RTSI\_5")|
|NISCOPE\_VAL\_RTSI\_6|("VAL\_RTSI\_6")|
|NISCOPE\_VAL\_PFI\_0|("VAL\_PFI\_0")|
|NISCOPE\_VAL\_PFI\_1 |("VAL\_PFI\_1")|
|NISCOPE\_VAL\_PFI\_2 |("VAL\_PFI\_2")|
|NISCOPE\_VAL\_PXI\_STAR|("VAL\_PXI\_STAR")|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_ARM\_REF\_TRIG\_SRC**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|None|
## **Description**
Specifies the source the digitizer monitors for an arm reference trigger. When the arm reference trigger is received, the digitizer begins looking for a Reference (Stop) trigger from the user-configured trigger source.
### **Defined Values**
NISCOPE\_VAL\_IMMEDIATE 

NISCOPE\_VAL\_PXI\_STAR

NISCOPE\_VAL\_SW\_TRIG\_FUNC

NISCOPE\_VAL\_RTSI\_0

NISCOPE\_VAL\_RTSI\_1

NISCOPE\_VAL\_RTSI\_2

NISCOPE\_VAL\_RTSI\_3

NISCOPE\_VAL\_RTSI\_4

NISCOPE\_VAL\_RTSI\_5

NISCOPE\_VAL\_RTSI\_6

NISCOPE\_VAL\_PFI\_0

NISCOPE\_VAL\_PFI\_1

NISCOPE\_VAL\_PFI\_2

NISCOPE\_VAL\_PFI\_3

NISCOPE\_VAL\_PFI\_4

NISCOPE\_VAL\_PFI\_5

NISCOPE\_VAL\_PFI\_6

NISCOPE\_VAL\_PFI\_7
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_EXPORTED\_ADVANCE\_TRIGGER\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Data type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|None|
## **Description**
Specifies the destination for the advance trigger. When the advance trigger is received, the digitizer begins acquiring pretrigger samples. 

Refer to the *NI High-Speed Digitizers Help* for a specific list of valid destinations for your device. 
### **Defined Values**

|NISCOPE\_VAL\_RTSI\_0|("VAL\_RTSI\_0") |
| :- | :- |
|NISCOPE\_VAL\_RTSI\_1|("VAL\_RTSI\_1")|
|NISCOPE\_VAL\_RTSI\_2|("VAL\_RTSI\_2")|
|NISCOPE\_VAL\_RTSI\_3|("VAL\_RTSI\_3")|
|NISCOPE\_VAL\_RTSI\_4|("VAL\_RTSI\_4")|
|NISCOPE\_VAL\_RTSI\_5 |("VAL\_RTSI\_5")|
|NISCOPE\_VAL\_RTSI\_6|("VAL\_RTSI\_6")|
|NISCOPE\_VAL\_PFI\_0|("VAL\_PFI\_0")|
|NISCOPE\_VAL\_PFI\_1 |("VAL\_PFI\_1")|
|NISCOPE\_VAL\_PFI\_2 |("VAL\_PFI\_2")|
|NISCOPE\_VAL\_PFI\_3 |("VAL\_PFI\_3")|
|NISCOPE\_VAL\_PFI\_4 |("VAL\_PFI\_4")|
|NISCOPE\_VAL\_PFI\_5 |("VAL\_PFI\_5")|
|NISCOPE\_VAL\_PFI\_6 |("VAL\_PFI\_6")|
|NISCOPE\_VAL\_PFI\_7 |("VAL\_PFI\_7")|
|NISCOPE\_VAL\_PXI\_STAR|("VAL\_PXI\_STAR")|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_ADV\_TRIG\_SRC**
## **Specific Attribute** 

|**Datatype**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|None|
## **Description**
Specifies the source the digitizer monitors for an advance trigger. When the advance trigger is received, the digitizer begins acquiring pretrigger samples.
### **Defined Values**
NISCOPE\_VAL\_IMMEDIATE

NISCOPE\_VAL\_PXI\_STAR

NISCOPE\_VAL\_SW\_TRIG\_FUNC

NISCOPE\_VAL\_RTSI\_0

NISCOPE\_VAL\_RTSI\_1

NISCOPE\_VAL\_RTSI\_2

NISCOPE\_VAL\_RTSI\_3

NISCOPE\_VAL\_RTSI\_4

NISCOPE\_VAL\_RTSI\_5

NISCOPE\_VAL\_RTSI\_6

NISCOPE\_VAL\_PFI\_0

NISCOPE\_VAL\_PFI\_1

NISCOPE\_VAL\_PFI\_2

NISCOPE\_VAL\_PFI\_3

NISCOPE\_VAL\_PFI\_4

NISCOPE\_VAL\_PFI\_5

NISCOPE\_VAL\_PFI\_6

NISCOPE\_VAL\_PFI\_7
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_ADVANCE\_TRIGGER\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R|N/A|None|N/A|
## **Description**
Returns the fully qualified name for the Advance Trigger terminal.

You can use this terminal as the source for a trigger.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_END\_OF\_RECORD\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Data type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|None|
## **Description**
Specifies the destination for the End of Record Event. When this event is asserted, the digitizer has completed sampling for the current record. Refer to the device specifications document for a list of valid destinations. 
### **Defined Values**

|NISCOPE\_VAL\_RTSI\_0|("VAL\_RTSI\_0") |
| :- | :- |
|NISCOPE\_VAL\_RTSI\_1|("VAL\_RTSI\_1")|
|NISCOPE\_VAL\_RTSI\_2|("VAL\_RTSI\_2")|
|NISCOPE\_VAL\_RTSI\_3|("VAL\_RTSI\_3")|
|NISCOPE\_VAL\_RTSI\_4|("VAL\_RTSI\_4")|
|NISCOPE\_VAL\_RTSI\_5 |("VAL\_RTSI\_5")|
|NISCOPE\_VAL\_RTSI\_6|("VAL\_RTSI\_6")|
|NISCOPE\_VAL\_PFI\_0|("VAL\_PFI\_0")|
|NISCOPE\_VAL\_PFI\_1 |("VAL\_PFI\_1")|
|NISCOPE\_VAL\_PFI\_2 |("VAL\_PFI\_2")|
|NISCOPE\_VAL\_PFI\_3 |("VAL\_PFI\_3")|
|NISCOPE\_VAL\_PFI\_4 |("VAL\_PFI\_4")|
|NISCOPE\_VAL\_PFI\_5 |("VAL\_PFI\_5")|
|NISCOPE\_VAL\_PFI\_6 |("VAL\_PFI\_6")|
|NISCOPE\_VAL\_PFI\_7 |("VAL\_PFI\_7")|
|NISCOPE\_VAL\_PXI\_STAR|("VAL\_PXI\_STAR")|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_END\_OF\_RECORD\_EVENT\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R|N/A|None|N/A|
## **Description**
Returns the fully qualified name for the End of Record Event terminal.

You can use this terminal as the source for a trigger.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_READY\_FOR\_ADVANCE\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|niScope_ExportSignal|
## **Description**
Specifies the destination for the Ready for Advance Event. When this event is asserted, the digitizer is ready to receive an advance trigger. 

Refer to the device-specific documentation in the *NI High-Speed Digitizers Help* for a list of valid destinations for your device.
### **Defined Values**

|NISCOPE\_VAL\_RTSI\_0|("VAL\_RTSI\_0") |
| :- | :- |
|NISCOPE\_VAL\_RTSI\_1|("VAL\_RTSI\_1")|
|NISCOPE\_VAL\_RTSI\_2|("VAL\_RTSI\_2")|
|NISCOPE\_VAL\_RTSI\_3|("VAL\_RTSI\_3")|
|NISCOPE\_VAL\_RTSI\_4|("VAL\_RTSI\_4")|
|NISCOPE\_VAL\_RTSI\_5 |("VAL\_RTSI\_5")|
|NISCOPE\_VAL\_RTSI\_6 |("VAL\_RTSI\_6")|
|NISCOPE\_VAL\_PFI\_0 |("VAL\_PFI\_0")|
|NISCOPE\_VAL\_PFI\_1 |("VAL\_PFI\_1")|
|NISCOPE\_VAL\_PFI\_2 |("VAL\_PFI\_2")|
|NISCOPE\_VAL\_PXI\_STAR |("VAL\_PXI\_STAR")|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_READY\_FOR\_ADVANCE\_EVENT\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R|N/A|None|N/A|
## **Description**
Returns the fully qualified name for the Ready for Advance Event terminal.

You can use this terminal as the source for a trigger.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_READY\_FOR\_START\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|niScope_ExportSignal|
## **Description**
Specifies the destination for the Ready for Start Event. When this event is asserted, the digitizer is ready to receive a start trigger.

Refer to the *NI High-Speed Digitizers Help* for a specific list of valid destinations for your device.
### **Defined Values**

|NISCOPE\_VAL\_RTSI\_0|("VAL\_RTSI\_0") |
| :- | :- |
|NISCOPE\_VAL\_RTSI\_1|("VAL\_RTSI\_1")|
|NISCOPE\_VAL\_RTSI\_2|("VAL\_RTSI\_2")|
|NISCOPE\_VAL\_RTSI\_3|("VAL\_RTSI\_3")|
|NISCOPE\_VAL\_RTSI\_4|("VAL\_RTSI\_4")|
|NISCOPE\_VAL\_RTSI\_5 |("VAL\_RTSI\_5")|
|NISCOPE\_VAL\_RTSI\_6 |("VAL\_RTSI\_6")|
|NISCOPE\_VAL\_PFI\_0 |("VAL\_PFI\_0")|
|NISCOPE\_VAL\_PFI\_1 |("VAL\_PFI\_1")|
|NISCOPE\_VAL\_PFI\_2 |("VAL\_PFI\_2")|
|NISCOPE\_VAL\_PFI\_3 |("VAL\_PFI\_3")|
|NISCOPE\_VAL\_PFI\_4 |("VAL\_PFI\_4")|
|NISCOPE\_VAL\_PFI\_5 |("VAL\_PFI\_5")|
|NISCOPE\_VAL\_PFI\_6 |("VAL\_PFI\_6")|
|NISCOPE\_VAL\_PFI\_7 |("VAL\_PFI\_7")|
|NISCOPE\_VAL\_PXI\_STAR |("VAL\_PXI\_STAR")|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_READY\_FOR\_START\_EVENT\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R|N/A|None|N/A|
## **Description**
Returns the fully qualified name for the Ready for Start Event terminal.

You can use this terminal as the source for a trigger.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_READY\_FOR\_REF\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R/W|N/A|None|niScope_ExportSignal|
## **Description**
Specifies the destination for the Ready for Reference Event. When this event is asserted, the digitizer is ready to receive a reference trigger. 
### **Defined Values**

|NISCOPE\_VAL\_RTSI\_0|("VAL\_RTSI\_0") |
| :- | :- |
|NISCOPE\_VAL\_RTSI\_1|("VAL\_RTSI\_1")|
|NISCOPE\_VAL\_RTSI\_2|("VAL\_RTSI\_2")|
|NISCOPE\_VAL\_RTSI\_3|("VAL\_RTSI\_3")|
|NISCOPE\_VAL\_RTSI\_4|("VAL\_RTSI\_4")|
|NISCOPE\_VAL\_RTSI\_5 |("VAL\_RTSI\_5")|
|NISCOPE\_VAL\_RTSI\_6 |("VAL\_RTSI\_6")|
|NISCOPE\_VAL\_PFI\_0 |("VAL\_PFI\_0")|
|NISCOPE\_VAL\_PFI\_1 |("VAL\_PFI\_1")|
|NISCOPE\_VAL\_PFI\_2 |("VAL\_PFI\_2")|
|NISCOPE\_VAL\_PXI\_STAR |("VAL\_PXI\_STAR")|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_READY\_FOR\_REF\_EVENT\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R|N/A|None|N/A|
## **Description**
Returns the fully qualified name for the Ready for Reference Event terminal.

You can use this terminal as the source for a trigger.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_START\_TRIGGER\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|R|N/A|None|N/A|
## **Description**
Returns the fully qualified name for the Start Trigger terminal.

You can use this terminal as the source for a trigger.
<br/>
<br/>

