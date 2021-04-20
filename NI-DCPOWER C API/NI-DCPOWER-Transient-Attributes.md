# Transient Attributes
  - [**NIDCPOWER\_ATTR\_VOLTAGE\_GAIN\_BANDWIDTH**](#NIDCPOWER_ATTR_VOLTAGE_GAIN_BANDWIDTH)
  - [**NIDCPOWER\_ATTR\_VOLTAGE\_COMPENSATION\_FREQUENCY**](#NIDCPOWER_ATTR_VOLTAGE_COMPENSATION_FREQUENCY)
  - [**NIDCPOWER\_ATTR\_VOLTAGE\_POLE\_ZERO\_RATIO**](#NIDCPOWER_ATTR_VOLTAGE_POLE_ZERO_RATIO)
  - [**NIDCPOWER\_ATTR\_CURRENT\_GAIN\_BANDWIDTH**](#NIDCPOWER_ATTR_CURRENT_GAIN_BANDWIDTH)
  - [**NIDCPOWER\_ATTR\_CURRENT\_COMPENSATION\_FREQUENCY**](#NIDCPOWER_ATTR_CURRENT_COMPENSATION_FREQUENCY)
  - [**NIDCPOWER\_ATTR\_CURRENT\_POLE\_ZERO\_RATIO**](#NIDCPOWER_ATTR_CURRENT_POLE_ZERO_RATIO)
# **NIDCPOWER\_ATTR\_VOLTAGE\_GAIN\_BANDWIDTH**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150067|ViReal64|R/W|Channel|Yes|None|
## **Description**
The frequency at which the unloaded loop gain extrapolates to 0 dB in the absence of additional poles and zeroes. This attribute takes effect when the channel is in [Constant Voltage](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Voltage.html'\)) mode.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Default Value:** Determined by the value of the NIDCPOWER\_VAL\_NORMAL setting of the [NIDCPOWER_ATTR_TRANSIENT_RESPONSE](#chmtopic169) attribute.
# **NIDCPOWER\_ATTR\_VOLTAGE\_COMPENSATION\_FREQUENCY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150068|ViReal64|R/W|Channel|Yes|None|
## **Description**
The frequency at which a pole-zero pair is added to the system when the channel is in [Constant Voltage](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Voltage.html'\)) mode.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Default Value:** Determined by the value of the NIDCPOWER\_VAL\_NORMAL setting of the [NIDCPOWER_ATTR_TRANSIENT_RESPONSE](#chmtopic169) attribute.
# **NIDCPOWER\_ATTR\_VOLTAGE\_POLE\_ZERO\_RATIO**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150069|ViReal64|R/W|Channel|Yes|None|
## **Description**
The ratio of the pole frequency to the zero frequency when the channel is in [Constant Voltage](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Voltage.html'\)) mode.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Default Value:** Determined by the value of the NIDCPOWER\_VAL\_NORMAL setting of the [NIDCPOWER_ATTR_TRANSIENT_RESPONSE](#chmtopic169) attribute.
# **NIDCPOWER\_ATTR\_CURRENT\_GAIN\_BANDWIDTH**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150070|ViReal64|R/W|Channel|Yes|None|
## **Description**
The frequency at which the unloaded loop gain extrapolates to 0 dB in the absence of additional poles and zeroes. This attribute takes effect when the channel is in [Constant Current](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Current.html'\)) mode.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Default Value:** Determined by the value of the NIDCPOWER\_VAL\_NORMAL setting of the [NIDCPOWER_ATTR_TRANSIENT_RESPONSE](#chmtopic169) attribute.
# **NIDCPOWER\_ATTR\_CURRENT\_COMPENSATION\_FREQUENCY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150071|ViReal64|R/W|Channel|Yes|None|
## **Description**
The frequency at which a pole-zero pair is added to the system when the channel is in [Constant Current](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Current.html'\)) mode.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Default Value:** Determined by the value of the NIDCPOWER\_VAL\_NORMAL setting of the [NIDCPOWER_ATTR_TRANSIENT_RESPONSE](#chmtopic169) attribute.
# **NIDCPOWER\_ATTR\_CURRENT\_POLE\_ZERO\_RATIO**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150072|ViReal64|R/W|Channel|Yes|None|
## **Description**
The ratio of the pole frequency to the zero frequency when the channel is in [Constant Current](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Constant_Current.html'\)) mode.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Default Value:** Determined by the value of the NIDCPOWER\_VAL\_NORMAL setting of the [NIDCPOWER_ATTR_TRANSIENT_RESPONSE](#chmtopic169) attribute.
