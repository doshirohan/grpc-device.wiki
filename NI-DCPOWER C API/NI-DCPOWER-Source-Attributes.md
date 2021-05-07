# Source Attributes
  - [**NIDCPOWER\_ATTRIBUTE\_SOURCE\_MODE**](#NIDCPOWER_ATTRIBUTE_SOURCE_MODE)
  - [**NIDCPOWER\_ATTRIBUTE\_OUTPUT\_FUNCTION**](#NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION)
  - [**NIDCPOWER\_ATTRIBUTE\_OUTPUT\_ENABLED**](#NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED)
  - [**NIDCPOWER\_ATTRIBUTE\_OUTPUT\_CONNECTED**](#NIDCPOWER_ATTRIBUTE_OUTPUT_CONNECTED)
  - [**NIDCPOWER\_ATTRIBUTE\_OUTPUT\_RESISTANCE**](#NIDCPOWER_ATTRIBUTE_OUTPUT_RESISTANCE)
  - [**NIDCPOWER\_ATTRIBUTE\_TRANSIENT\_RESPONSE**](#NIDCPOWER_ATTRIBUTE_TRANSIENT_RESPONSE)
# **NIDCPOWER\_ATTRIBUTE\_SOURCE\_MODE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150054|ViInt32|R/W|Channel|None|niDCPower\_ConfigureSourceModeWithChannels|
## **Description**
Specifies whether to run a single output point or a sequence. Refer to the Single Point Source Mode and Sequence Source Mode topics in the *NI DC Power Supplies and SMUs Help* for more information about source modes.

|!Note|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_SINGLE\_POINT (1020)|The source unit applies a single source configuration.|
| :- | :- |
|NIDCPOWER\_VAL\_SEQUENCE (1021)|The source unit sequentially applies a list of voltage or current configurations.|
**Default Value:**

Refer to Supported Attributes by Device for the default value by device.

**Related Topics:**
# **NIDCPOWER\_ATTRIBUTE\_OUTPUT\_FUNCTION**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150008|ViInt32|R/W|Channel|None|niDCPower_ConfigureOutputFunction|
## **Description**
Configures the function to generate on the specified channel(s).

When NIDCPOWER\_VAL\_DC\_VOLTAGE is selected, the device generates the desired voltage level on the output as long as the output current is below the current limit. You can use the following attributes to configure the channel when NIDCPOWER\_VAL\_DC\_VOLTAGE is selected:

- NIDCPOWER_ATTRIBUTE_VOLTAGE_LEVEL
- NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT
- NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT_HIGH
- NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT_LOW
- NIDCPOWER_ATTRIBUTE_VOLTAGE_LEVEL_RANGE
- NIDCPOWER_ATTRIBUTE_CURRENT_LIMIT_RANGE
- NIDCPOWER_ATTRIBUTE_COMPLIANCE_LIMIT_SYMMETRY

When NIDCPOWER\_VAL\_DC\_CURRENT is selected, the device generates the desired current level on the output as long as the output voltage is below the voltage limit. You can use the following attributes to configure the channel when NIDCPOWER\_VAL\_DC\_CURRENT is selected:

- NIDCPOWER_ATTRIBUTE_CURRENT_LEVEL
- NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT
- NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT_HIGH
- NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT_LOW
- NIDCPOWER_ATTRIBUTE_CURRENT_LEVEL_RANGE
- NIDCPOWER_ATTRIBUTE_VOLTAGE_LIMIT_RANGE
- NIDCPOWER_ATTRIBUTE_COMPLIANCE_LIMIT_SYMMETRY

When NIDCPOWER\_VAL\_PULSE\_VOLTAGE is selected, the device generates pulses at the desired pulse voltage levels on the output as long as the output current is below the pulse current limit. The following attributes can be used to configure the channel when NIDCPOWER\_VAL\_PULSE\_VOLTAGE is selected:

- NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LEVEL
- NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LEVEL
- NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT
- NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_HIGH
- NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_LOW
- NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT
- NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT_HIGH
- NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LIMIT_LOW
- NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LEVEL_RANGE
- NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LIMIT_RANGE
- NIDCPOWER_ATTRIBUTE_COMPLIANCE_LIMIT_SYMMETRY

When NIDCPOWER\_VAL\_PULSE\_CURRENT is selected, the device generates pulses at the desired pulse current levels on the output as long as the output voltage is below the pulse voltage limit. The following attributes can be used to configure the channel when NIDCPOWER\_VAL\_PULSE\_CURRENT is selected:

- NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LEVEL
- NIDCPOWER_ATTRIBUTE_PULSE_BIAS_CURRENT_LEVEL
- NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LIMIT
- NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LIMIT_HIGH
- NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LIMIT_LOW
- NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LIMIT
- NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LIMIT_HIGH
- NIDCPOWER_ATTRIBUTE_PULSE_BIAS_VOLTAGE_LIMIT_LOW
- NIDCPOWER_ATTRIBUTE_PULSE_CURRENT_LEVEL_RANGE
- NIDCPOWER_ATTRIBUTE_PULSE_VOLTAGE_LIMIT_RANGE
- NIDCPOWER_ATTRIBUTE_COMPLIANCE_LIMIT_SYMMETRY

**Defined Values**:

|NIDCPOWER\_VAL\_DC\_VOLTAGE (1006)|Sets the output function to DC voltage.|
| :- | :- |
|NIDCPOWER\_VAL\_DC\_CURRENT (1007)|Sets the output function to DC current.|
|NIDCPOWER\_VAL\_PULSE\_VOLTAGE (1049)|Sets the output function to pulse voltage.|
|NIDCPOWER\_VAL\_PULSE\_CURRENT (1050)|Sets the output function to pulse current.|
**Default Value**:

Refer to Supported Attributes by Device for the default value by device.

**Related Topics:**

Constant Voltage Mode

Constant Current Mode
# **NIDCPOWER\_ATTRIBUTE\_OUTPUT\_ENABLED**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1250006|ViBoolean|R/W|Channel|None|niDCPower_ConfigureOutputEnabled|
## **Description**
Specifies whether the output is enabled (VI\_TRUE) or disabled (VI\_FALSE).

Depending on the value you specify for the NIDCPOWER_ATTRIBUTE_OUTPUT_FUNCTION attribute, you also must set the voltage level or current level in addition to enabling the output.

This attribute has no effect on the output disconnect relay. To toggle the relay, use the NIDCPOWER_ATTRIBUTE_OUTPUT_CONNECTED attribute. 

|!Note|**Note**  If channels are in the Committed or Uncommitted states, enabling the output does not take effect until you call the niDCPower_InitiateWithChannels function. Refer to the Programming States topic in the *NI DC Power Supplies and SMUs Help* for more information about NI-DCPower programming states.|
| :- | :- |
**Defined Values**:

|VI\_FALSE (0)|Disables generation on the specified channels.|
| :- | :- |
|VI\_TRUE (1)|Enables generation on the specified channels.|
**Default Value**: 

Refer to Supported Attributes by Device for the default value by device.

**Related Topics:**
# **NIDCPOWER\_ATTRIBUTE\_OUTPUT\_CONNECTED**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150060|ViBoolean|R/W|Channel|None|None|
## **Description**
Specifies whether the output relay is connected (closed) or disconnected (open). The NIDCPOWER_ATTRIBUTE_OUTPUT_ENABLED attribute does not change based on this attribute; they are independent of each other.

|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
Set this attribute to VI\_FALSE to disconnect the output terminal from the output.

|!Note|**Note**  Only disconnect the output when disconnecting is necessary for your application. For example, a battery connected to the output terminal might discharge unless the relay is disconnected. Excessive connecting and disconnecting of the output can cause premature wear on electromechanical relays, such as those used by the PXIe-4147, PXI-4132, or PXIe-4138/39.|
| :- | :- |
**Defined Values:**

|VI\_FALSE (0)|The output relay is disconnected (open).|
| :- | :- |
|VI\_TRUE (1)|The output relay is connected (closed).|
**Default Value:**

Refer to Supported Attributes by Device for the default value by device.

**Related Topics:**
# **NIDCPOWER\_ATTRIBUTE\_OUTPUT\_RESISTANCE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150061|ViReal64|R/W|Channel|None|niDCPower_ConfigureOutputResistance|
## **Description**
Specifies the output resistance that the device attempts to generate for the specified channel(s).

Depending on the instrument, output resistance is configurable only if you set the output function of the channel using the niDCPower_ConfigureOutputFunction function as follows:

- PXIe-4141, PXIe-4143, PXIe-4145: NIDCPOWER\_VAL\_DC\_VOLTAGE
- PXIe-4135, PXIe-4137, PXIe-4139, PXIe-4147: NIDCPOWER\_VAL\_DC\_CURRENT or NIDCPOWER\_VAL\_DC\_VOLTAGE

**Valid Values**: Vary by device. Refer to the device specifications or the Programmable Output Resistance topic for your device for more information about supported values.

|!Note|**Note**  Using the Merged Channels attribute to merge SMU outputs affects the valid output resistance range you can program. Refer to Effect of Merging Channels on Other Functions and Properties for details.|
| :- | :- |


|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Default Value**: 

Refer to Supported Attributes by Device for the default value by device.

**Related Topics:**

**Output Resistance -
# **NIDCPOWER\_ATTRIBUTE\_TRANSIENT\_RESPONSE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150062|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the transient response.

|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_SLOW (1041)|Slow transient response time. Refer to Configuring Transient Response for supported devices.|
| :- | :- |
|NIDCPOWER\_VAL\_NORMAL (1038)|Normal transient response time.|
|NIDCPOWER\_VAL\_FAST (1039)|Fast transient response time.|
|NIDCPOWER\_VAL\_CUSTOM (1042)|Custom transient response time. If you select this value, you can then specify values for the NIDCPOWER_ATTRIBUTE_VOLTAGE_GAIN_BANDWIDTH, NIDCPOWER_ATTRIBUTE_VOLTAGE_COMPENSATION_FREQUENCY, NIDCPOWER_ATTRIBUTE_VOLTAGE_POLE_ZERO_RATIO, NIDCPOWER_ATTRIBUTE_CURRENT_GAIN_BANDWIDTH, NIDCPOWER_ATTRIBUTE_CURRENT_COMPENSATION_FREQUENCY, and NIDCPOWER_ATTRIBUTE_CURRENT_POLE_ZERO_RATIO attributes. Refer to Configuring Transient Response for supported devices.|
**Default Value:**

Refer to Supported Attributes by Device for the default value by device.

**Related Topics:**

Transient Response
