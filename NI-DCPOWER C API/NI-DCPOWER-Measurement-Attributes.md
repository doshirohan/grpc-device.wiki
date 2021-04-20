# Measurement Attributes
  - [**NIDCPOWER\_ATTR\_SENSE**](#NIDCPOWER_ATTR_SENSE)
  - [**NIDCPOWER\_ATTR\_AUTO\_ZERO**](#NIDCPOWER_ATTR_AUTO_ZERO)
  - [**NIDCPOWER\_ATTR\_APERTURE\_TIME\_UNITS**](#NIDCPOWER_ATTR_APERTURE_TIME_UNITS)
  - [**NIDCPOWER\_ATTR\_APERTURE\_TIME**](#NIDCPOWER_ATTR_APERTURE_TIME)
  - [**NIDCPOWER\_ATTR\_POWER\_LINE\_FREQUENCY**](#NIDCPOWER_ATTR_POWER_LINE_FREQUENCY)
  - [**NIDCPOWER\_ATTR\_SAMPLES\_TO\_AVERAGE**](#NIDCPOWER_ATTR_SAMPLES_TO_AVERAGE)
  - [**NIDCPOWER\_ATTR\_MEASURE\_RECORD\_LENGTH**](#NIDCPOWER_ATTR_MEASURE_RECORD_LENGTH)
  - [**NIDCPOWER\_ATTR\_MEASURE\_RECORD\_LENGTH\_IS\_FINITE**](#NIDCPOWER_ATTR_MEASURE_RECORD_LENGTH_IS_FINITE)
  - [**NIDCPOWER\_ATTR\_MEASURE\_RECORD\_DELTA\_TIME**](#NIDCPOWER_ATTR_MEASURE_RECORD_DELTA_TIME)
  - [**NIDCPOWER\_ATTR\_FETCH\_BACKLOG**](#NIDCPOWER_ATTR_FETCH_BACKLOG)
  - [**NIDCPOWER\_ATTR\_AUTORANGE\_MINIMUM\_CURRENT\_RANGE**](#NIDCPOWER_ATTR_AUTORANGE_MINIMUM_CURRENT_RANGE)
  - [**NIDCPOWER\_ATTR\_AUTORANGE\_MINIMUM\_VOLTAGE\_RANGE**](#NIDCPOWER_ATTR_AUTORANGE_MINIMUM_VOLTAGE_RANGE)
  - [**NIDCPOWER\_ATTR\_AUTORANGE\_THRESHOLD\_MODE**](#NIDCPOWER_ATTR_AUTORANGE_THRESHOLD_MODE)
  - [**NIDCPOWER\_ATTR\_MEASURE\_AUTORANGE**](#NIDCPOWER_ATTR_MEASURE_AUTORANGE)
  - [**NIDCPOWER\_ATTR\_MEASURE\_AUTORANGE\_APERTURE\_TIME\_MODE**](#NIDCPOWER_ATTR_MEASURE_AUTORANGE_APERTURE_TIME_MODE)
  - [**NIDCPOWER\_ATTR\_MEASURE\_AUTORANGE\_BEHAVIOR**](#NIDCPOWER_ATTR_MEASURE_AUTORANGE_BEHAVIOR)
  - [**NIDCPOWER\_ATTR\_MEASURE\_AUTORANGE\_MINIMUM\_APERTURE\_TIME**](#NIDCPOWER_ATTR_MEASURE_AUTORANGE_MINIMUM_APERTURE_TIME)
  - [**NIDCPOWER\_ATTR\_MEASURE\_AUTORANGE\_MINIMUM\_APERTURE\_TIME\_UNITS**](#NIDCPOWER_ATTR_MEASURE_AUTORANGE_MINIMUM_APERTURE_TIME_UNITS)
  - [**NIDCPOWER\_ATTR\_MEASURE\_WHEN**](#NIDCPOWER_ATTR_MEASURE_WHEN)
  - [**NIDCPOWER\_ATTR\_RESET\_AVERAGE\_BEFORE\_MEASUREMENT**](#NIDCPOWER_ATTR_RESET_AVERAGE_BEFORE_MEASUREMENT)
  - [**NIDCPOWER\_ATTR\_DC\_NOISE\_REJECTION**](#NIDCPOWER_ATTR_DC_NOISE_REJECTION)
  - [**NIDCPOWER\_ATTR\_MEASURE\_BUFFER\_SIZE**](#NIDCPOWER_ATTR_MEASURE_BUFFER_SIZE)
# **NIDCPOWER\_ATTR\_SENSE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150013|ViInt32|R/W|Channel|None|[niDCPower_ConfigureSense](#chmtopic41)|
## **Description**
Selects either local or remote sensing of the output voltage for the specified channel(s).

Refer to the [Local and Remote Sense](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm',%20'local_and_remote_sense.html'\)) topic in the *NI DC Power Supplies and SMUs* Help for more information about sensing voltage on supported channels and about devices that support local and/or remote sensing.

**Defined Values:**

|NIDCPOWER\_VAL\_LOCAL (1008)|Local sensing is selected.|
| :- | :- |
|NIDCPOWER\_VAL\_REMOTE (1009)|Remote sensing is selected.|
**Default Value:** The default value is NIDCPOWER\_VAL\_LOCAL if the device supports local sense. Otherwise, the default and only supported value is NIDCPOWER\_VAL\_REMOTE.

**Related Topics:**

[Local and Remote Sense](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/local_and_remote_sense.html'\))
# **NIDCPOWER\_ATTR\_AUTO\_ZERO**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150055|ViInt32|R/W|Channel|None|[niDCPower_ConfigureAutoZero](#chmtopic39)|
## **Description**
Specifies the auto-zero method to use on the device.

Refer to the [NI PXI-4132 Measurement Configuration and Timing](NI_DC_Power_Supplies_Help.chm::/4132_MeasureConfigTiming.html) and [Auto Zero](NI_DC_Power_Supplies_Help.chm::/AutoZero.html) topics for more information about how to configure your measurements.

**Defined Values:**

|NIDCPOWER\_VAL\_OFF (0)|Disables auto zero.|
| :- | :- |
|NIDCPOWER\_VAL\_ONCE (1024)|Makes zero conversions following the first measurement after initiating the device. The device uses these zero conversions for the preceding measurement and future measurements until the device is reinitiated.|
|NIDCPOWER\_VAL\_ON (1)|Makes zero conversions for every measurement.|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Auto Zero](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/AutoZero.html'\))
# **NIDCPOWER\_ATTR\_APERTURE\_TIME\_UNITS**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150059|ViInt32|R/W|Channel|None|[niDCPower_ConfigureApertureTime](#chmtopic38)|
## **Description**
Specifies the units of the [NIDCPOWER_ATTR_APERTURE_TIME](#chmtopic244) attribute for the channel configuration.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Refer to the [Aperture Time](NI_DC_Power_Supplies_Help.chm::/Aperture.html) topic in the *NI DC Power Supplies and SMUs Help* for more information about how to configure your measurements and for information about valid values.

**Defined Values:**

|NIDCPOWER\_VAL\_SECONDS (1028)|Specifies aperture time in seconds.|
| :- | :- |
|NIDCPOWER\_VAL\_POWER\_LINE\_CYCLES (1029)|Specifies aperture time in power line cycles (PLCs).|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Aperture Time](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Aperture.html'\))
# **NIDCPOWER\_ATTR\_APERTURE\_TIME**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150058|ViReal64|R/W|Channel|Yes|[niDCPower_ConfigureApertureTime](#chmtopic38)|
## **Description**
Specifies the measurement aperture time for the channel configuration. Aperture time is specified in the units set by the [NIDCPOWER_ATTR_APERTURE_TIME_UNITS](#chmtopic243) attribute.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Refer to the [Aperture Time](NI_DC_Power_Supplies_Help.chm::/Aperture.html) topic in the *NI DC Power Supplies and SMUs Help* for more information about how to configure your measurements and for information about valid values.

**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Aperture Time](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Aperture.html'\))
# **NIDCPOWER\_ATTR\_POWER\_LINE\_FREQUENCY**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150020|ViReal64|R/W|Channel|None|[niDCPower_ConfigurePowerLineFrequency](#chmtopic40)|
## **Description**
Specifies the power line frequency for specified channel(s). NI-DCPower uses this value to select a timebase for setting the [NIDCPOWER_ATTR_APERTURE_TIME](#chmtopic244) attribute in power line cycles (PLCs).

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Refer to the measurement configuration and timing topics and DC noise rejection topics of supported devices for more information about how to configure your measurements.

Refer to the following topics for more information about how to configure your measurements: 

- [NI PXIe-4112 Measurement Configuration and Timing](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4112_MeasureConfigTiming.html'\))
- [NI PXIe-4113 Measurement Configuration and Timing](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4113_MeasureConfigTiming.html'\))
- [NI PXI-4132 Measurement Configuration and Timing](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4132_MeasureConfigTiming.html'\))
- [PXIe-4135 DC Noise Rejection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4135_DCNoiseReject.html'\))
- [NI PXIe-4136/4137 DC Noise Rejection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4136_4137_DCNoiseReject.html'\))
- [NI PXIe-4138/4139 DC Noise Rejection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4138_4139_DCNoiseReject.html'\))
- [NI PXIe-4140/4141 DC Noise Rejection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4140_4141_DCNoiseReject.html'\))
- [NI PXIe-4142/4143 DC Noise Rejection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4142_4143_DCNoiseReject.html'\))
- [NI PXIe-4144/4145 DC Noise Rejection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/4144_4145_DCNoiseReject.html'\))

**Defined Values:**

|NIDCPOWER\_VAL\_50\_HERTZ (50.0)|Specifies a power line frequency of 50 Hz.|
| :- | :- |
|NIDCPOWER\_VAL\_60\_HERTZ (60.0)|Specifies a power line frequency of 60 Hz.|
**Default Value:** NIDCPOWER\_VAL\_60\_HERTZ

**Related Topics:**

[Measurement Noise Rejection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/NoiseRejectMeasure.html'\))
# **NIDCPOWER\_ATTR\_SAMPLES\_TO\_AVERAGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150003|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the number of samples to average when you take a measurement.

Increasing the number of samples to average decreases measurement noise but increases the time required to take a measurement.

Refer to the [NI PXI-4110](NI_DC_Power_Supplies_Help.chm::/4110_Measure_Avg.html), [NI PXI-4130](NI_DC_Power_Supplies_Help.chm::/4130_Measure_Avg.html), [NI PXI-4132](NI_DC_Power_Supplies_Help.chm::/4132_Measure_Avg.html), or [NI PXIe-4154](NI_DC_Power_Supplies_Help.chm::/4154_Measure_Avg.html) averaging topic for optional property settings to improve immunity to certain noise types. 

For information about improving noise immunity for NI-DCPower devices that support DC noise rejection, refer to [Measurement Noise Rejection](NI_DC_Power_Supplies_Help.chm::/noiseRejectMeasure.html).

|**Device**|**Range of Samples to Average**|
| :-: | :-: |
|NI PXI-4110 and NI PXI-4130|1 to 511 samples|
|NI PXI-4132|1 to 127 samples|
|NI PXIe-4154|1 to 65,535 samples|
|All other supported instruments|1|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Measurement Noise Rejection](NI_DC_Power_Supplies_Help.chm::/NoiseRejectMeasure.html)
# **NIDCPOWER\_ATTR\_MEASURE\_RECORD\_LENGTH**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150063|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies how many measurements compose a measure record. When this attribute is set to a value greater than 1, the [NIDCPOWER_ATTR_MEASURE_WHEN](#chmtopic259) attribute must be set to NIDCPOWER\_VAL\_AUTOMATICALLY\_AFTER\_SOURCE\_COMPLETE or NIDCPOWER\_VAL\_ON\_MEASURE\_TRIGGER.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Values:** 1 to 16,777,216





**Default Value:** 1

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Related Topics:**
# **NIDCPOWER\_ATTR\_MEASURE\_RECORD\_LENGTH\_IS\_FINITE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150064|ViBoolean|R/W|Channel|None|None|
## **Description**
Specifies whether to take continuous measurements. Call the [niDCPower_AbortWithChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm','NIDCPowerCRef.chm','cviniDCPower_AbortWithChannels.html'\)) function to stop continuous measurements. When this attribute is set to VI\_FALSE and the [NIDCPOWER_ATTR_SOURCE_MODE](#chmtopic164) attribute is set to NIDCPOWER\_VAL\_SINGLE\_POINT, the [NIDCPOWER_ATTR_MEASURE_WHEN](#chmtopic259) attribute must be set to NIDCPOWER\_VAL\_AUTOMATICALLY\_AFTER\_SOURCE\_COMPLETE or NIDCPOWER\_VAL\_ON\_MEASURE\_TRIGGER. When this attribute is set to VI\_FALSE and the NIDCPOWER\_ATTR\_SOURCE\_MODE attribute is set to NIDCPOWER\_VAL\_SEQUENCE, the NIDCPOWER\_ATTR\_MEASURE\_WHEN attribute must be set to NIDCPOWER\_VAL\_ON\_MEASURE\_TRIGGER.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|VI\_FALSE (0)|Allows continuous measurement.|
| :- | :- |
|VI\_TRUE (1)|Does not allow continuous measurement.|

**Default Value:** VI\_TRUE

**Related Topics:**
# **NIDCPOWER\_ATTR\_MEASURE\_RECORD\_DELTA\_TIME**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150065|ViReal64|RO|Channel|None|None|
## **Description**
Queries the amount of time, in seconds, between the start of two consecutive measurements in a measure record. Only query this attribute after the desired measurement settings are committed.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not available when Auto Zero is configured to Once because the amount of time between the first two measurements and the rest would differ.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Related Topics:**
# **NIDCPOWER\_ATTR\_FETCH\_BACKLOG**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150056|ViInt32|RO|Channel|None|None|
## **Description**
Returns the number of measurements acquired that have not been fetched yet.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Related Topics:**
# **NIDCPOWER\_ATTR\_AUTORANGE\_MINIMUM\_CURRENT\_RANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150255|ViReal64|R/W|Channel|None|None|
## **Description**
Limiting the lowest range used during autoranging can improve the speed of the autoranging algorithm and minimize frequent and unpredictable range changes for noisy signals. The maximum range used is the range that includes the value specified in the compliance limit attribute, [NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE attribute or ](#chmtopic190)[NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE attribute, depending on the selected ](#chmtopic182)[NIDCPOWER_ATTR_OUTPUT_FUNCTION.](#chmtopic165)

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|[Supported Attributes by Device](#chmtopic332) for information about devices that support this attribute.|
| :- | :- |
**Default Value:[Supported Attributes by Device](#chmtopic332)**

[Refer to ](#chmtopic165)[Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
# **NIDCPOWER\_ATTR\_AUTORANGE\_MINIMUM\_VOLTAGE\_RANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150256|ViReal64|R/W|Channel|None|None|
## **Description**
Limiting the lowest range used during autoranging can improve the speed of the autoranging algorithm and minimize frequent and unpredictable range changes for noisy signals. The maximum range used is the range that includes the value specified in the compliance limit attribute, [NIDCPOWER_ATTR_VOLTAGE_LIMIT_RANGE attribute or ](#chmtopic190)[NIDCPOWER_ATTR_CURRENT_LIMIT_RANGE attribute, depending on the selected ](#chmtopic182)[NIDCPOWER_ATTR_OUTPUT_FUNCTION.](#chmtopic165)

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|[Supported Attributes by Device](#chmtopic332) for information about devices that support this attribute.|
| :- | :- |
**Default Value:[Supported Attributes by Device](#chmtopic332)**

[Refer to ](#chmtopic165)[Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
# **NIDCPOWER\_ATTR\_AUTORANGE\_THRESHOLD\_MODE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150257|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies thresholds used during autoranging to determine when range changing occurs.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to the [Supported Attributes by Device](#chmtopic332) for information about devices that support this attribute.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_THRESHOLD\_MODE\_NORMAL (1112)|Thresholds are selected based on a balance between accuracy and hysteresis.|
| :- | :- |
|NIDCPOWER\_VAL\_THRESHOLD\_MODE\_FAST\_STEP (1113)|Optimized for faster changes in the measured signal. Thresholds are configured to be a smaller percentage of the range.|
|NIDCPOWER\_VAL\_THRESHOLD\_MODE\_HIGH\_HYSTERESIS (1114)|Optimized for noisy signals to minimize frequent and unpredictable range changes. Thresholds are configured to be a larger percentage of the range.|
|NIDCPOWER\_VAL\_THRESHOLD\_MODE\_MEDIUM\_HYSTERESIS (1115)|Optimized for faster changes in the measured signal. Thresholds are configured to be a smaller percentage of the range.|
|NIDCPOWER\_VAL\_THRESHOLD\_MODE\_HOLD (1116)|Attempt to maintain the active range. Thresholds will favor the active range.|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
# **NIDCPOWER\_ATTR\_MEASURE\_AUTORANGE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150244|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies whether the hardware automatically selects the best range to measure the signal. Note the highest range the algorithm uses is dependent on the corresponding limit range property. The algorithm the hardware uses can be controlled using the [NIDCPOWER_ATTR_MEASURE_AUTORANGE_APERTURE_TIME_MODE](#chmtopic255) attribute.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This property is not supported by all devices. Refer to the [Supported Attributes by Device](#chmtopic332) for information about devices that support this attribute.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  Autoranging begins at instrument startup and remains active until the instrument is reconfigured or reset.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_OFF (0)|The hardware does not select the range.|
| :- | :- |
|NIDCPOWER\_VAL\_ON (1)|The hardware selects the range based on the compliance range and autorange attributes.|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
# **NIDCPOWER\_ATTR\_MEASURE\_AUTORANGE\_APERTURE\_TIME\_MODE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150246|ViInt32|R/W|Channel|Yes|None|
## **Description**
Specifies whether the aperture time used for the measurement autorange algorithm is determined automatically or customized using the [NIDCPOWER_ATTR_MEASURE_AUTORANGE_MINIMUM_APERTURE_TIME](#chmtopic257) attribute.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_APERTURE\_TIME\_AUTO (0)|NI-DCPower optimizes the aperture time for the autorange algorithm based on the module range.|
| :- | :- |
|NIDCPOWER\_VAL\_APERTURE\_TIME\_CUSTOM (1)|The user specifies a minimum aperture time for the algorithm using the [NIDCPOWER_ATTR_MEASURE_AUTORANGE_MINIMUM_APERTURE_TIME](#chmtopic257) attribute and the corresponding [NIDCPOWER_ATTR_MEASURE_AUTORANGE_MINIMUM_APERTURE_TIME_UNITS](#chmtopic258) attribute.|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Aperture Time](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Aperture.html'\))
# **NIDCPOWER\_ATTR\_MEASURE\_AUTORANGE\_BEHAVIOR**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150245|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the algorithm the hardware uses for measurement autoranging.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_RANGE\_UP\_TO\_LIMIT\_THEN\_DOWN (0)|Range up to maximum, then down—Go to limit range then range down as needed until measured value is within thresholds.|
| :- | :- |
|NIDCPOWER\_VAL\_RANGE\_UP (1)|Range up—Go up one range when the upper threshold is reached.|
|NIDCPOWER\_VAL\_RANGE\_UP\_AND\_DOWN (1)|Range up and down—Go up or down one range when the upper/lower threshold is reached.|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Ranges](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ranges.html'\))
# **NIDCPOWER\_ATTR\_MEASURE\_AUTORANGE\_MINIMUM\_APERTURE\_TIME**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150246|ViReal64|R/W|Channel|Yes|None|
## **Description**
Specifies the measurement autorange aperture time used for the measurement autorange algorithm. The aperture time is specified in the units set by the [NIDCPOWER_ATTR_MEASURE_AUTORANGE_MINIMUM_APERTURE_TIME_UNITS](#chmtopic258) attribute. This value will typically be smaller than the aperture time used for measurements.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |


|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Aperture Time](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Aperture.html'\))
# **NIDCPOWER\_ATTR\_MEASURE\_AUTORANGE\_MINIMUM\_APERTURE\_TIME\_UNITS**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150247|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the units of the [NIDCPOWER_ATTR_MEASURE_AUTORANGE_MINIMUM_APERTURE_TIME](#chmtopic257) attribute.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_SECONDS (1028)|Specifies aperture time in seconds.|
| :- | :- |
|NIDCPOWER\_VAL\_POWER\_LINE\_CYCLES (1029)|Specifies aperture time in power line cycles (PLCs).|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**

[Aperture Time](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/Aperture.html'\))
# **NIDCPOWER\_ATTR\_MEASURE\_WHEN**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150057|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies when the measure unit should acquire measurements. Unless this attribute is configured to NIDCPOWER\_VAL\_ON\_MEASURE\_TRIGGER, the [NIDCPOWER_ATTR_MEASURE_TRIGGER_TYPE](#chmtopic271) attribute is ignored.

Refer to the [Acquiring Measurements](NI_DC_Power_Supplies_Help.chm::/AcquiringMeasurements.html) topic in the *NI DC Power Supplies and SMUs Help* topic for more information about how to configure your measurements.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Defined Values:**

|NIDCPOWER\_VAL\_AUTOMATICALLY\_AFTER\_SOURCE\_COMPLETE (1025)|Acquires a measurement after each Source Complete event.|
| :- | :- |
|NIDCPOWER\_VAL\_ON\_DEMAND (1026)|Acquires a measurement when the [niDCPower_Measure](#chmtopic42) function or [niDCPower_MeasureMultiple](#chmtopic43) function is called.|
|NIDCPOWER\_VAL\_ON\_MEASURE\_TRIGGER (1027)|Acquires a measurement when a Measure trigger is received.|
**Default Value:** If the [NIDCPOWER_ATTR_SOURCE_MODE](#chmtopic164) attribute is set to NIDCPOWER\_VAL\_SINGLE\_POINT, the default value is NIDCPOWER\_VAL\_ON\_DEMAND. This value supports only the [niDCPower_Measure](#chmtopic42) function and [niDCPower_MeasureMultiple](#chmtopic43) function. If the NIDCPOWER\_ATTR\_SOURCE\_MODE attribute is set to NIDCPOWER\_VAL\_SEQUENCE, the default value is NIDCPOWER\_VAL\_AUTOMATICALLY\_AFTER\_SOURCE\_COMPLETE. This value supports only the [niDCPower_FetchMultiple](#chmtopic44) function.

**Related Topics:**
# **NIDCPOWER\_ATTR\_RESET\_AVERAGE\_BEFORE\_MEASUREMENT**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150006|ViBoolean|R/W|Channel|None|None|
## **Description**
Specifies whether the measurement returned from any measurement call starts with a new measurement call (VI\_TRUE) or returns a measurement that has already begun or completed(VI\_FALSE).

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
When you set the [NIDCPOWER_ATTR_SAMPLES_TO_AVERAGE](#chmtopic246) attribute in the [Running state](NI_DC_Power_Supplies_Help.chm::/programmingStates.html), the output channel measurements might move out of synchronization. While NI-DCPower automatically synchronizes measurements upon the initialization of a session, you can force a synchronization in the running state before you run the [niDCPower_MeasureMultiple](#chmtopic43) function. To force a synchronization in the running state, set this attribute to VI\_TRUE, and then run the niDCPower\_MeasureMultiple function, specifying all channels in the channel name parameter. You can set the NIDCPOWER\_ATTR\_RESET\_AVERAGE\_BEFORE\_MEASUREMENT attribute to VI\_FALSE after the niDCPower\_MeasureMultiple function completes.

**Defined Values:**

|VI\_FALSE (0)|Do not reset the average before measurement.|
| :- | :- |
|VI\_TRUE (1)|Reset the average before measurement.|
**Default Value:**

Refer to [Supported Attributes by Device](#chmtopic332) for the default value by device.

**Related Topics:**
# **NIDCPOWER\_ATTR\_DC\_NOISE\_REJECTION**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150066|ViInt32|R/W|Channel|None|None|
## **Description**
Determines the relative weighting of samples in a measurement.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
Refer the DC noise rejection topics of supported devices for more information about noise rejection.

|NIDCPOWER\_VAL\_NORMAL (1044)|Normal DC noise rejection.|
| :- | :- |
|NIDCPOWER\_VAL\_SECOND\_ORDER (1043)|Second-order DC noise rejection. Refer to [Configuring the Measure Unit](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/ConfiguringTheMeasureUnit.html'\)) for supported devices.|
**Default Value**: NIDCPOWER\_VAL\_NORMAL

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Related Topics:**

[Measurement Noise Rejection](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/NoiseRejectMeasure.html'\))
# **NIDCPOWER\_ATTR\_MEASURE\_BUFFER\_SIZE**
## **Specific Attribute**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High-Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150077|ViInt32|R/W|Channel|None|None|
## **Description**
Specifies the number of samples that the active channel measurement buffer can hold.

The default value is the maximum number of samples that a device is capable of recording in one second.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  This attribute is not supported by all devices. Refer to [Supported Attributes by Device](#chmtopic332) for information about supported devices.|
| :- | :- |
**Valid Range**: For the PXIe-4147, 256 to 18000128. For the PXIe-4162/4163, 256 to 1000192. For all other supported instruments, 1000 to 2147483647.

**Default Value**: Varies by device. Refer to the [Supported Attributes by Device](#chmtopic332) topic in the *NI DC Power Supplies and SMUs Help* for more information about default values.

|![Note](Aspose.Words.41885b0c-31fa-440b-9ab8-b894c1d71458.001.png)|**Note**  To specify a channel name when accessing this attribute, you must first initialize the session using the niDCPower\_InitializeWithIndependentChannels function.|
| :- | :- |
**Related Topics:**
