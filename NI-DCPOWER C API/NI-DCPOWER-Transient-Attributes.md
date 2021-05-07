# Transient Attributes
  - [**NIDCPOWER\_ATTRIBUTE\_VOLTAGE\_GAIN\_BANDWIDTH**](#NIDCPOWER_ATTRIBUTE_VOLTAGE_GAIN_BANDWIDTH)
  - [**NIDCPOWER\_ATTRIBUTE\_VOLTAGE\_COMPENSATION\_FREQUENCY**](#NIDCPOWER_ATTRIBUTE_VOLTAGE_COMPENSATION_FREQUENCY)
  - [**NIDCPOWER\_ATTRIBUTE\_VOLTAGE\_POLE\_ZERO\_RATIO**](#NIDCPOWER_ATTRIBUTE_VOLTAGE_POLE_ZERO_RATIO)
  - [**NIDCPOWER\_ATTRIBUTE\_CURRENT\_GAIN\_BANDWIDTH**](#NIDCPOWER_ATTRIBUTE_CURRENT_GAIN_BANDWIDTH)
  - [**NIDCPOWER\_ATTRIBUTE\_CURRENT\_COMPENSATION\_FREQUENCY**](#NIDCPOWER_ATTRIBUTE_CURRENT_COMPENSATION_FREQUENCY)
  - [**NIDCPOWER\_ATTRIBUTE\_CURRENT\_POLE\_ZERO\_RATIO**](#NIDCPOWER_ATTRIBUTE_CURRENT_POLE_ZERO_RATIO)
# **NIDCPOWER\_ATTRIBUTE\_VOLTAGE\_GAIN\_BANDWIDTH**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150067|ViReal64|R/W|Channel|Yes|None|
## **Description**
The frequency at which the unloaded loop gain extrapolates to 0 dB in the absence of additional poles and zeroes. This attribute takes effect when the channel is in Constant Voltage mode.

|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Default Value:** Determined by the value of the NIDCPOWER\_VAL\_NORMAL setting of the NIDCPOWER_ATTRIBUTE_TRANSIENT_RESPONSE attribute.
# **NIDCPOWER\_ATTRIBUTE\_VOLTAGE\_COMPENSATION\_FREQUENCY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150068|ViReal64|R/W|Channel|Yes|None|
## **Description**
The frequency at which a pole-zero pair is added to the system when the channel is in Constant Voltage mode.

|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Default Value:** Determined by the value of the NIDCPOWER\_VAL\_NORMAL setting of the NIDCPOWER_ATTRIBUTE_TRANSIENT_RESPONSE attribute.
# **NIDCPOWER\_ATTRIBUTE\_VOLTAGE\_POLE\_ZERO\_RATIO**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150069|ViReal64|R/W|Channel|Yes|None|
## **Description**
The ratio of the pole frequency to the zero frequency when the channel is in Constant Voltage mode.

|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Default Value:** Determined by the value of the NIDCPOWER\_VAL\_NORMAL setting of the NIDCPOWER_ATTRIBUTE_TRANSIENT_RESPONSE attribute.
# **NIDCPOWER\_ATTRIBUTE\_CURRENT\_GAIN\_BANDWIDTH**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150070|ViReal64|R/W|Channel|Yes|None|
## **Description**
The frequency at which the unloaded loop gain extrapolates to 0 dB in the absence of additional poles and zeroes. This attribute takes effect when the channel is in Constant Current mode.

|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Default Value:** Determined by the value of the NIDCPOWER\_VAL\_NORMAL setting of the NIDCPOWER_ATTRIBUTE_TRANSIENT_RESPONSE attribute.
# **NIDCPOWER\_ATTRIBUTE\_CURRENT\_COMPENSATION\_FREQUENCY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150071|ViReal64|R/W|Channel|Yes|None|
## **Description**
The frequency at which a pole-zero pair is added to the system when the channel is in Constant Current mode.

|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Default Value:** Determined by the value of the NIDCPOWER\_VAL\_NORMAL setting of the NIDCPOWER_ATTRIBUTE_TRANSIENT_RESPONSE attribute.
# **NIDCPOWER\_ATTRIBUTE\_CURRENT\_POLE\_ZERO\_RATIO**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150072|ViReal64|R/W|Channel|Yes|None|
## **Description**
The ratio of the pole frequency to the zero frequency when the channel is in Constant Current mode.

|!Note|**Note**  This attribute is not supported by all devices. Refer to Supported Attributes by Device for information about supported devices.|
| :- | :- |
**Default Value:** Determined by the value of the NIDCPOWER\_VAL\_NORMAL setting of the NIDCPOWER_ATTRIBUTE_TRANSIENT_RESPONSE attribute.
