# Attribute Functions
  - [**niSwitch\_SetAttributeViBoolean**](#niSwitch_SetAttributeViBoolean)
  - [**niSwitch\_SetAttributeViInt32**](#niSwitch_SetAttributeViInt32)
  - [**niSwitch\_GetAttributeViBoolean**](#niSwitch_GetAttributeViBoolean)
  - [**niSwitch\_GetAttributeViReal64**](#niSwitch_GetAttributeViReal64)
  - [**niSwitch\_CheckAttributeViString**](#niSwitch_CheckAttributeViString)
  - [**niSwitch\_SetAttributeViReal64**](#niSwitch_SetAttributeViReal64)
  - [**niSwitch\_GetAttributeViInt32**](#niSwitch_GetAttributeViInt32)
  - [**niSwitch\_CheckAttributeViReal64**](#niSwitch_CheckAttributeViReal64)
  - [**niSwitch\_CheckAttributeViSession**](#niSwitch_CheckAttributeViSession)
  - [**niSwitch\_CheckAttributeViBoolean**](#niSwitch_CheckAttributeViBoolean)
  - [**niSwitch\_CheckAttributeViInt32**](#niSwitch_CheckAttributeViInt32)
  - [**niSwitch\_SetAttributeViString**](#niSwitch_SetAttributeViString)
  - [**niSwitch\_SetAttributeViSession**](#niSwitch_SetAttributeViSession)
  - [**niSwitch\_GetAttributeViString**](#niSwitch_GetAttributeViString)
  - [**niSwitch\_GetAttributeViSession**](#niSwitch_GetAttributeViSession)
# **niSwitch\_SetAttributeViInt32**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_SetAttributeViInt32 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViInt32 attributeValue);
## **Purpose**
This function sets the value of a ViInt32 attribute. This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 
\- State caching is disabled for the entire session or for the
particular attribute. 
\- State caching is enabled and the currently cached value is
invalid or is different than the value you specify. 

This instrument driver contains high-level functions that set most of the instrument attributes. It is best to use the high-level driver functions as much as possible. They handle order dependencies and multithread locking for you. In addition, they perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|<p>Pass the ID of an attribute. </p><p>From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. Read-only attributes appear dim in the list box. If you select a read-only attribute, an error message appears. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViInt32 type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.</p>|
|**attributeValue**|ViInt32|Pass the value to which you want to set the attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>. |

|![](clipboard.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

||||
| :- | :- | :- |
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_SetAttributeViReal64**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_SetAttributeViReal64 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViReal64 attributeValue);
## **Purpose**
This function sets the value of a ViReal64 attribute. This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled and the currently cached value is invalid or is different than the value you specify.

This instrument driver contains high-level functions that set most of the instrument attributes. It is best to use the high-level driver functions as much as possible. They handle order dependencies and multithread locking for you. In addition, they perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|<p>Pass the ID of an attribute. </p><p>From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. Read-only attributes appear dim in the list box. If you select a read-only attribute, an error message appears. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViInt32 type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.</p>|
|**attributeValue**|ViReal64|Pass the value to which you want to set the attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>. |

|![](clipboard.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

||||
| :- | :- | :- |
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_SetAttributeViString**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_SetAttributeViString (ViSession vi, ViConstString channelName, ViAttr attributeID, ViConstString attributeValue);
## **Purpose**
Sets the value of a ViString attribute. You can use this low-level function to set the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled and the currently cached value is invalid or is different than the value you specify.

NI-SWITCH contains high-level functions that set most of the instrument attributes. It is best to use the high-level driver functions as much as possible. They handle order dependencies and multithread locking for you. In addition, they perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|<p>Pass the ID of an attribute. </p><p>From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. Read-only attributes appear dim in the list box. If you select a read-only attribute, an error message appears. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViInt32 type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.</p>|
|**attributeValue**|ViConstString|Pass the value to which you want to set the attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>. |

|![](clipboard.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

||||
| :- | :- | :- |
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_SetAttributeViBoolean**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_SetAttributeViBoolean (ViSession vi, ViConstString channelName, ViAttr attributeID, ViBoolean attributeValue);
## **Purpose**
Sets the value of a ViBoolean attribute. You can use this low-level function to set the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled and the currently cached value is
  invalid or is different than the value you specify.

NI-SWITCH contains high-level functions that set most of the instrument attributes. It is best to use the high-level driver functions as much as possible. They handle order dependencies and multithread locking for you. In addition, they perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|<p>Pass the ID of an attribute. </p><p>From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. Read-only attributes appear dim in the list box. If you select a read-only attribute, an error message appears. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViInt32 type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.</p>|
|**attributeValue**|ViBoolean|Pass the value to which you want to set the attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>. |

|![](clipboard.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

||||
| :- | :- | :- |
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_SetAttributeViSession**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_SetAttributeViSession (ViSession vi, ViConstString channelName, ViAttr attributeID, ViSession attributeValue);
## **Purpose**
Sets the value of a ViSession attribute. You can use this is a low-level function to set the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled and the currently cached value is invalid or is different than the value you specify.

NI-SWITCH contains high-level functions that set most of the instrument attributes. It is best to use the high-level driver functions as much as possible. They handle order dependencies and multithread locking for you. In addition, they perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|<p>Pass the ID of an attribute. </p><p>From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. Read-only attributes appear dim in the list box. If you select a read-only attribute, an error message appears. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViInt32 type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.</p>|
|**attributeValue**|ViSession|Pass the value to which you want to set the attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>. |

|![](clipboard.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

||||
| :- | :- | :- |
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_GetAttributeViInt32**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_GetAttributeViInt32 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViInt32\* attributeValue);
## **Purpose**
Queries the value of a ViInt32 attribute. You can use this function to get the values of instrument specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled and the currently cached value is invalid.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|Pass the ID of an attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViInt32 type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.|
|**attributeValue**|ViInt32|Returns the current value of the attribute. Pass the address of a ViInt32 variable. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>.|
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_GetAttributeViReal64**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_GetAttributeViReal64 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViReal64\* attributeValue);
## **Purpose**
Queries the value of a ViReal64 attribute. You can use this function to get the values of instrument specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled and the currently cached value is invalid.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|Pass the ID of an attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViInt32 type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.|
|**attributeValue**|ViReal64|Returns the current value of the attribute. Pass the address of a ViReal64 variable. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>.|
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_GetAttributeViString**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_GetAttributeViString (ViSession vi, ViConstString channelName, ViAttr attributeID, ViInt32 arraySize, ViChar[] attributeValue);
## **Purpose**
Queries the value of a ViString attribute. You can use this function to get the values of instrument specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled and the currently cached value is invalid.

You must provide a ViChar array to serve as a buffer for the value. Pass the number of bytes in the buffer as **arraySize**. If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in **arraySize**, the function copies **arraySize**-1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the array size you must pass to get the entire value. For example, if the value is "123456" and **arraySize** is 4, the function places "123" into the buffer and returns 7. If you want to call this function just to get the required array size, you can pass 0 for **arraySize** and VI\_NULL for the **attributeValue** buffer. If you want the function to fill in the buffer regardless of the number of bytes in the value, pass a negative number for **arraySize**.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|Pass the ID of an attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViInt32 type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.|
|**arraySize**|ViInt32|Pass the number of bytes in the ViChar array you specify for the Attribute Value parameter. If the current value of the attribute, including the terminating NUL byte, contains more bytes that you indicate in this parameter, the function copies Array Size-1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the array size you must pass to get the entire value. <br>For example, if the value is "123456" and the Array Size is 4, the function places 123 into the buffer and returns 7. If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value. If you pass 0, you can pass VI\_NULL for the Attribute Value buffer parameter. The default value is 512.|
|**attributeValue**|ViChar[]|Buffer in which the function returns the current value of the attribute. The buffer must be of type ViChar and have at least as many bytes as indicated in the **arraySize** parameter. If the current value of the attribute, including the terminating NULL byte, contains more bytes that you indicate in this parameter, the function copies **arraySize**-1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the array size you must pass to get the entire value.|
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_GetAttributeViBoolean**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_GetAttributeViBoolean (ViSession vi, ViConstString channelName, ViAttr attributeID, ViBoolean\* attributeValue);
## **Purpose**
Queries the value of a ViBoolean attribute. You can use this function to get the values of instrument specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled and the currently cached value is invalid.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|Pass the ID of an attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViInt32 type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.|
|**attributeValue**|ViBoolean|Returns the current value of the attribute. Pass the address of a ViBoolean variable. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>.|
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_GetAttributeViSession**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_GetAttributeViSession (ViSession vi, ViConstString channelName, ViAttr attributeID, ViSession\* attributeValue);
## **Purpose**
Queries the value of a ViSession attribute. You can use this function to get the values of instrument specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled and the currently cached value is invalid.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|Pass the ID of an attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViInt32 type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.|
|**attributeValue**|ViSession|Returns the current value of the attribute. Pass the address of a ViSession variable. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>.|
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_CheckAttributeViInt32**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_CheckAttributeViInt32 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViInt32 attributeValue);
## **Purpose**
Checks the validity of a value you specify for a ViInt32 attribute.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|<p>Pass the ID of an attribute. </p><p>From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. Read-only attributes appear dim in the list box. If you select a read-only attribute, an error message appears. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViInt32 type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.</p>|
|**attributeValue**|ViInt32|Pass the value which you want to verify as a valid value for the attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>. |

|![](clipboard.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

||||
| :- | :- | :- |
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_CheckAttributeViReal64**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_CheckAttributeViReal64 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViReal64 attributeValue);
## **Purpose**
Checks the validity of a value you specify for a ViReal64 attribute.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|Pass the ID of an attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. Read-only attributes appear dim in the list box. If you select a read-only attribute, an error message appears. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViReal64 type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.|
|**attributeValue**|ViReal64|Pass the value which you want to verify as a valid value for the attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>. |

|![](clipboard.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

||||
| :- | :- | :- |
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_CheckAttributeViString**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_CheckAttributeViString (ViSession vi, ViConstString channelName, ViAttr attributeID, ViConstString attributeValue);
## **Purpose**
Checks the validity of a value you specify for a ViString attribute.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|Pass the ID of an attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. Read-only attributes appear dim in the list box. If you select a read-only attribute, an error message appears. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViString type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.|
|**attributeValue**|ViConstString|Pass the value which you want to verify as a valid value for the attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>. |

|![](clipboard.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

||||
| :- | :- | :- |
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_CheckAttributeViBoolean**
## **Specific Function**
## **C Function Prototype**
ViStatus niSwitch\_CheckAttributeViBoolean (ViSession vi, ViConstString channelName, ViAttr attributeID, ViBoolean attributeValue);
## **Purpose**
Checks the validity of a value you specify for a ViBoolean attribute.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|Pass the ID of an attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. Read-only attributes appear dim in the list box. If you select a read-only attribute, an error message appears. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViBoolean type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.|
|**attributeValue**|ViBoolean|Pass the value which you want to verify as a valid value for the attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>. |

|![](clipboard.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

||||
| :- | :- | :- |
## **Related Information**
- Setting and Checking Properties and Attributes
# **niSwitch\_CheckAttributeViSession**
## **Specific Function** 
## **C Function Prototype**
ViStatus niSwitch\_CheckAttributeViSession (ViSession vi, ViConstString channelName, ViAttr attributeID, ViSession attributeValue);
## **Purpose**
Checks the validity of a value you specify for a ViSession attribute.
## **Parameters**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**vi**|ViSession|A particular NI-SWITCH session established with niSwitch_InitWithTopology, niSwitch_InitWithOptions, or niSwitch_init and used for all subsequent NI-SWITCH calls.|
|**channelName**|ViConstString|Some attributes are unique for each channel. For these, pass the name of the channel. Other attributes are unique for each switch. Pass VI\_NULL or an empty string for this parameter. The default value is an empty string.|
|**attributeID**|ViAttr|Pass the ID of an attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. Click on the control or press <ENTER>, <spacebar>, or <ctrl-down arrow>, to display a dialog box containing a hierarchical list of the available attributes. Attributes whose value cannot be set are dim. Help text is shown for each attribute. Select an attribute by double-clicking on it or by selecting it and then pressing <ENTER>. Read-only attributes appear dim in the list box. If you select a read-only attribute, an error message appears. A ring control at the top of the dialog box allows you to see all IVI attributes or only the attributes of the ViSession type. If you choose to see all IVI attributes, the data types appear to the right of the attribute names in the list box. The data types that are not consistent with this function are dim. If you select an attribute data type that is dim, LabWindows/CVI transfers you to the function panel for the corresponding function that is consistent with the data type. If you want to enter a variable name, press <CTRL-T> to change this ring control to a manual input box. If the attribute in this ring control has constants as valid values, you can view the constants by moving to the Attribute Value control and pressing <ENTER>.|
|**attributeValue**|ViSession|Pass the value which you want to verify as a valid value for the attribute. From the function panel window in LabWindows/CVI, you can use this control as follows. If the attribute currently showing in the Attribute ID ring control has constants as valid values, you can view a list of the constants by pressing <ENTER> on this control. Select a value by double-clicking on it or by selecting it and then pressing <ENTER>. |

|![](clipboard.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

||||
| :- | :- | :- |
## **Related Information**
- Setting and Checking Properties and Attributes
