# Instrument Specific Attributes
  - [**NIFGEN\_ATTRIBUTE\_BUS\_TYPE**](#NIFGEN_ATTRIBUTE_BUS_TYPE)
  - [**NIFGEN\_ATTRIBUTE\_MEMORY\_SIZE**](#NIFGEN_ATTRIBUTE_MEMORY_SIZE)
  - [**NIFGEN\_ATTRIBUTE\_SERIAL\_NUMBER**](#NIFGEN_ATTRIBUTE_SERIAL_NUMBER)
  - [**NIFGEN\_ATTRIBUTE\_MARKER\_EVENTS\_COUNT**](#NIFGEN_ATTRIBUTE_MARKER_EVENTS_COUNT)
  - [**NIFGEN\_ATTRIBUTE\_DATA\_MARKER\_EVENTS\_COUNT**](#NIFGEN_ATTRIBUTE_DATA_MARKER_EVENTS_COUNT)
  - [**NNIFGEN\_ATTRIBUTE\_SCRIPT\_TRIGGERS\_COUNT**](#NNIFGEN_ATTRIBUTE_SCRIPT_TRIGGERS_COUNT)
  - [**NIFGEN\_ATTRIBUTE\_FPGA\_BITFILE\_PATH**](#NIFGEN_ATTRIBUTE_FPGA_BITFILE_PATH)
# **NIFGEN\_ATTRIBUTE\_BUS\_TYPE**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150215|ViInt32|RO|N/A|None|None|
## **Description**
Returns the bus type of the signal generator.

**Defined Values**

|NIFGEN\_VAL\_BUS\_INVALID|Indicates an invalid bus type.|
| :- | :- |
|NIFGEN\_VAL\_BUS\_AT|Indicates the signal generator is the AT bus type.|
|NIFGEN\_VAL\_BUS\_PCI|Indicates the signal generator is the PCI bus type.|
|NIFGEN\_VAL\_BUS\_PXI|Indicates the signal generator is the PXI bus type.|
|NIFGEN\_VAL\_BUS\_VXI|Indicates the signal generator is the VXI bus type.|
|NIFGEN\_VAL\_BUS\_PCMCIA|Indicates the signal generator is the PCMCIA bus type.|
|NIFGEN\_VAL\_BUS\_PXIE|Indicates the signal generator is the PXI Express bus type.|

# **NIFGEN\_ATTRIBUTE\_MEMORY\_SIZE**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150242|ViInt32|RO|N/A|None|None|
## **Description**
Returns the total amount of memory, in bytes, on the signal generator.
# **NIFGEN\_ATTRIBUTE\_SERIAL\_NUMBER**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150243|ViString|RO|N/A|None|None|
## **Description**
Returns the serial number of the signal generator.
# **NIFGEN\_ATTRIBUTE\_MARKER\_EVENTS\_COUNT**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150271|ViInt32|RO|N/A|None|None|
## **Description**
Returns the number of markers supported by the device. Use this attribute when the NIFGEN_ATTRIBUTE_OUTPUT_MODE attribute is set to NIFGEN\_VAL\_OUTPUT\_SCRIPT.
# **NIFGEN\_ATTRIBUTE\_DATA\_MARKER\_EVENTS\_COUNT**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150273|ViInt32|RO|N/A|None|None|
## **Description**
Returns the number of Data Marker events supported by the device.
# **NNIFGEN\_ATTRIBUTE\_SCRIPT\_TRIGGERS\_COUNT**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150272|ViInt32|RO|N/A|None|None|
## **Description**
Specifies the number of Script triggers supported by the device. Use this attribute when the NIFGEN_ATTRIBUTE_OUTPUT_MODE attribute is set to NIFGEN\_VAL\_OUTPUT\_SCRIPT.
# **NIFGEN\_ATTRIBUTE\_FPGA\_BITFILE\_PATH**
## **Specific Attribute** 

|**Numeric Value**|**Data Type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150412|ViString|R|Channel|None|None|
## **Description**
Gets the absolute file path to the bitfile loaded on the FPGA.
