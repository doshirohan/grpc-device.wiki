# Device Attributes
  - [**NISCOPE\_ATTRIBUTE\_DEVICE\_TEMPERATURE**](#NISCOPE_ATTRIBUTE_DEVICE_TEMPERATURE)
  - [**NISCOPE\_ATTRIBUTE\_SERIAL\_NUMBER**](#NISCOPE_ATTRIBUTE_SERIAL_NUMBER)
  - [**NISCOPE\_ATTRIBUTE\_SIGNAL\_COND\_GAIN**](#NISCOPE_ATTRIBUTE_SIGNAL_COND_GAIN)
  - [**NISCOPE\_ATTRIBUTE\_SIGNAL\_COND\_OFFSET**](#NISCOPE_ATTRIBUTE_SIGNAL_COND_OFFSET)
  - [**NISCOPE\_ATTRIBUTE\_CABLE\_SENSE\_MODE**](#NISCOPE_ATTRIBUTE_CABLE_SENSE_MODE)
  - [**NISCOPE\_ATTRIBUTE\_CABLE\_SENSE\_VOLTAGE**](#NISCOPE_ATTRIBUTE_CABLE_SENSE_VOLTAGE)
# **NISCOPE\_ATTRIBUTE\_DEVICE\_TEMPERATURE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|RO|N/A|None|None|
## **Description**
Returns the temperature of the device in degrees Celsius from the onboard sensor.
## **Related topics:**
- Calibration
- Thermal Shutdown
- PXI/PXIe Chassis Cooling
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_SERIAL\_NUMBER**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViString|RO|N/A|None|None|
## **Description**
Returns the serial number of the device.
<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_SIGNAL\_COND\_GAIN**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|RO|Channel|Yes|None|
## **Description**
Returns the calibration gain for the current device configuration. 

|!Note|**Note**  This attribute is supported only by the NI PXI-5900 differential amplifier.|
| :- | :- |

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_SIGNAL\_COND\_OFFSET**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|RO|Channel|Yes|None|
## **Description**
Returns the calibration offset for the current device configuration. 

|!Note|**Note**  This attribute is supported only by the NI PXI-5900 differential amplifier.|
| :- | :- |

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_CABLE\_SENSE\_MODE**
## **Specific Attribute**

|**Data type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViInt32|R|N/A|None|None|
## **Description**
Specifies whether and how the oscilloscope is configured to generate a CableSense signal on the specified channels when the niScope_CableSenseSignalStart function is called.

|!Note|**Note**  The input impedance of the channel(s) to convey the CableSense signal must be set to 50 Ω.|
| :- | :- |
## **Device-Specific Behavior**

|PXIe5160<br>PXIe5162|<p>- The value of this attribute must be identical across all channels whose input impedance is set to 50 Ω.</p><p>- If this attribute is set to a value other than NISCOPE\_VAL\_CABLE\_SENSE\_DISABLED for any channel(s), the input impedance of all channels for which this attribute is set to NISCOPE\_VAL\_CABLE\_SENSE\_DISABLED must be set to 1 MΩ.</p>|
| :- | :- |
## **Supported Devices**
- PXIe-5110
- PXIe-5111
- PXIe-5113
- PXIe-5160
- PXIe-5162
### **Defined Values**

|NISCOPE\_VAL\_CABLE\_SENSE\_MODE\_DISABLED|(0)|The oscilloscope is not configured to emit a CableSense signal.|
| :- | :- | :- |
|NISCOPE\_VAL\_CABLE\_SENSE\_MODE\_ON\_DEMAND|(1)|The oscilloscope is configured to emit a single CableSense pulse.|

<br/>
<br/>

# **NISCOPE\_ATTRIBUTE\_CABLE\_SENSE\_VOLTAGE**
## **Specific Attribute**

|**Data type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|ViReal64|R|N/A|None|None|
## **Description**
Returns the voltage of the CableSense signal that is written to the EEPROM of the oscilloscope during factory calibration.
## **Supported Devices**
- PXIe-5110
- PXIe-5111
- PXIe-5113
- PXIe-5160
- PXIe-5162
<br/>
<br/>

