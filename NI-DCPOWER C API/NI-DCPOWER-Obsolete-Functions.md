# Obsolete Functions
  - [**niDCPower\_init(Obsolete)**](#niDCPower_init(Obsolete))
  - [**niDCPower\_InitWithOptions(Obsolete)**](#niDCPower_InitWithOptions(Obsolete))
  - [**niDCPower\_ConfigureOutputRange(Obsolete)**](#niDCPower_ConfigureOutputRange(Obsolete))
# **niDCPower\_init (Obsolete)**
ViStatus niDCPower\_init(ViRsrc resourceName, ViBoolean IDQuery, ViBoolean resetDevice, ViSession \*vi);
## **Purpose**
This function is deprecated. Use niDCPower\_InitializeWithIndependentChannels instead.

Creates a new IVI instrument driver session to the device specified in **resourceName** and returns a session handle you use to identify the device in all subsequent NI-DCPower function calls. This function also sends initialization commands to set the device to the state necessary for the operation of NI-DCPower. 

To place the device in a known start-up state when creating a new session, set **resetDevice** to VI\_TRUE. This action is equivalent to using the [niDCPower_reset](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_reset.html'\)) function.

To open a session and leave the device in its existing configuration without passing through a transitional output state, set **resetDevice** to VI\_FALSE, and immediately call the [niDCPower_Abort](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_Abort.html'\)) function. Then configure the device as in the previous session, changing only the desired settings, and then call the [niDCPower_Initiate](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_Initiate.html'\)) function. Refer to the [deprecated programming state model](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/initializeDeprecatedModel.html'\)) for information about the specific software states.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|ViRsrc|Specifies the **resourceName** assigned by Measurement & Automation Explorer (MAX), for example "PXI1Slot3" where "PXI1Slot3" is an instrument's **resourceName**. **resourceName** can also be a logical IVI name.|
|IDQuery|ViBoolean|Specifies whether the device is queried to determine if the device is a valid instrument for NI-DCPower.<br><br>**Defined Values**: |

|VI\_TRUE (1)|Perform ID query.|
| :- | :- |
|VI\_FALSE (0)|Do not perform ID query.|

||||
| :- | :- | :- |
|resetDevice|ViBoolean|Specifies whether to reset the device during the initialization procedure.<br><br>**Defined Values**: |

|VI\_TRUE (1)|Reset the device.|
| :- | :- |
|VI\_FALSE (0)|Do not reset the device.|

||||
| :- | :- | :- |
|*Output*|||
|Name|Type|Description|
|vi|ViSession\*|Returns a session handle that you use to identify the session in all subsequent NI-DCPower function calls.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_InitWithOptions (Obsolete)**
ViStatus niDCPower\_InitWithOptions(ViRsrc resourceName, ViBoolean IDQuery, ViBoolean resetDevice, ViString optionString, ViSession \*vi);
## **Purpose**
This function is deprecated. Use niDCPower\_InitializeWithIndependentChannels instead.

Creates a new IVI instrument driver session to the device specified in **resourceName** and returns a session handle you use to identify the device in all subsequent NI-DCPower function calls. With this function, you can optionally set the initial state of the following session attributes: 

- [NIDCPOWER_ATTR_SIMULATE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_SIMULATE.html'\))
- [NIDCPOWER_ATTR_DRIVER_SETUP](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_DRIVER_SETUP.html'\))
- [NIDCPOWER_ATTR_RANGE_CHECK](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_RANGE_CHECK.html'\))
- [NIDCPOWER_ATTR_QUERY_INSTRUMENT_STATUS](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_QUERY_INSTRUMENT_STATUS.html'\))
- [NIDCPOWER_ATTR_CACHE](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_CACHE.html'\))
- [NIDCPOWER_ATTR_RECORD_COERCIONS](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'NIDCPOWER_ATTR_RECORD_COERCIONS.html'\))

This function also sends initialization commands to set the device to the state necessary for NI-DCPower to operate.

To place the device in a known start-up state when creating a new session, set **resetDevice** to VI\_TRUE. This action is equivalent to using the [niDCPower_reset](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_reset.html'\)) function.

To open a session and leave the device in its existing configuration without passing through a transitional output state, set **resetDevice** to VI\_FALSE, and immediately call the [niDCPower_Abort](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_Abort.html'\)) function. Then configure the device as in the previous session changing only the desired settings, and then call the [niDCPower_Initiate](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_Initiate.html'\)) function. 

Refer to the [deprecated programming state model](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/initializeDeprecatedModel.html'\)) for information about the specific software states.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|ViRsrc|Specifies the **resourceName** assigned by Measurement & Automation Explorer (MAX), for example "PXI1Slot3" where "PXI1Slot3" is an instrument's **resourceName**. **resourceName** can also be a logical IVI name.|
|IDQuery|ViBoolean|Specifies whether the device is queried to determine if the device is a valid instrument for NI-DCPower. |
|resetDevice|ViBoolean|Specifies whether to reset the device during the initialization procedure.|
|optionString|ViString|<p>Specifies the initial value of certain attributes for the session. The syntax for **optionString** is a list of attributes with an assigned value where 1 is VI\_TRUE and 0 is VI\_FALSE. Each attribute/value combination is delimited with a comma, as shown in the following example:</p><p>"Simulate=0,RangeCheck=1,QueryInstrStatus=0,Cache=1"</p><p>If you do not wire this input or pass an empty string, the session assigns the default values, shown in the example, for these attributes. You do not have to specify a value for all the attributes. If you do not specify a value for an attribute, the default value is used. </p><p>For more information about simulating a device, refer to [Simulating a Power Supply or SMU](javascript:LaunchHelp\('NI_DC_Power_Supplies_Help.chm::/simulate.html'\)). </p>|
|*Output*|||
|Name|Type|Description|
|vi|ViSession\*|Returns a handle that you use to identify the device in all subsequent NI-DCPower function calls.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

# **niDCPower\_ConfigureOutputRange (Obsolete)**
ViStatus niDCPower\_ConfigureOutputRange(ViSession vi, ViConstString channelName, ViInt32 rangeType, ViReal64 range);
## **Purpose**
Configures either the voltage level range or the current limit range. If **range type** is Voltage, the voltage level range is configured. If **range type** is Current, the current limit range is configured. 

This function does not configure any of the DC Current output function settings. Refer to the [niDCPower_ConfigureOutputFunction](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureOutputFunction.html'\)) function for more information.

This is a deprecated function. You must use the following functions instead of theniDCPower\_ConfigureOutputRange function:

- [niDCPower_ConfigureVoltageLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureVoltageLevel.html'\))
- [niDCPower_ConfigureVoltageLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureVoltageLimit.html'\))
- [niDCPower_ConfigureCurrentLevel](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureCurrentLevel.html'\))
- [niDCPower_ConfigureCurrentLimit](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_ConfigureCurrentLimit.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies a particular instrument session. **vi** is obtained from the [niDCPower_InitializeWithIndependentChannels](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_InitializeWithIndependentChannels.html'\)) function.|
|channelName|ViConstString|<p>Specifies the channel(s) to use. Specify the channel(s) using the form PXI1Slot3/0,PXI1Slot3/2-3,PXI1Slot4/2-3 or PXI1Slot3/0,PXI1Slot3/2:3,PXI1Slot4/2:3, where PXI1Slot3 and PXI1Slot4 are instrument resource names and 0, 2, and 3 are channels. </p><p>If you pass "" for this control, all channels in the session are used.</p>|
|rangeType|ViInt32|Specifies the type of the range: voltage or current.<br><br>**Defined Values**: |

|NIDCPOWER\_VAL\_RANGE\_CURRENT (0)|NI-DCPower configures the current range.|
| :- | :- |
|NIDCPOWER\_VAL\_RANGE\_VOLTAGE (1)|NI-DCPower configures the voltage range.|

||||
| :- | :- | :- |
|range|ViReal64|Specifies the range to calibrate with these settings. Only one channel at a time may be calibrated.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call the [niDCPower_error_message](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_error_message.html'\)) function. To obtain additional information concerning the error condition, call the [niDCPower_GetError](javascript:LaunchMergedHelp\('NI_DC_Power_Supplies_Help.chm', 'NIDCPowerCRef.chm', 'cviniDCPower_GetError.html'\)) function. |

