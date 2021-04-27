# Calibration Functions
  - [**niDMM\_SelfCal**](#niDMM_SelfCal)
  - [**niDMM\_InitExtCal**](#niDMM_InitExtCal)
  - [**niDMM\_CalAdjustLinearization**](#niDMM_CalAdjustLinearization)
  - [**niDMM\_CalAdjustGain**](#niDMM_CalAdjustGain)
  - [**niDMM\_CalAdjustOffset**](#niDMM_CalAdjustOffset)
  - [**niDMM\_CalAdjustMisc**](#niDMM_CalAdjustMisc)
  - [**niDMM\_CalAdjustLC**](#niDMM_CalAdjustLC)
  - [**niDMM\_CalAdjustACFilter**](#niDMM_CalAdjustACFilter)
  - [**niDMM\_CloseExtCal**](#niDMM_CloseExtCal)
  - [**niDMM\_GetCalCount**](#niDMM_GetCalCount)
  - [**niDMM\_GetCalDateAndTime**](#niDMM_GetCalDateAndTime)
  - [**niDMM\_GetDevTemp**](#niDMM_GetDevTemp)
  - [**niDMM\_GetLastCalTemp**](#niDMM_GetLastCalTemp)
  - [**niDMM\_GetCalUserDefinedInfoMaxSize**](#niDMM_GetCalUserDefinedInfoMaxSize)
  - [**niDMM\_GetCalUserDefinedInfo**](#niDMM_GetCalUserDefinedInfo)
  - [**niDMM\_SetCalUserDefinedInfo**](#niDMM_SetCalUserDefinedInfo)
  - [**niDMM\_GetExtCalRecommendedInterval**](#niDMM_GetExtCalRecommendedInterval)
  - [**niDMM\_GetSelfCalSupported**](#niDMM_GetSelfCalSupported)
  - [**niDMM\_RestoreLastExtCalConstants**](#niDMM_RestoreLastExtCalConstants)
  - [**niDMM\_SetCalPassword**](#niDMM_SetCalPassword)
# **niDMM\_SelfCal**
ViStatus = niDMM\_SelfCal(ViSession Instrument\_Handle)
## **Purpose**
For the NI 4080/4081/4082 and the NI 4070/4071/4072, executes the self-calibration routine to maintain measurement accuracy.

**Note**  This function calls niDMM_reset, and any configurations previous to the call will be lost. All attributes will be set to their default values after the call returns.

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_InitExtCal**
ViStatus = niDMM\_InitExtCal(ViString Resource\_Name, ViChar Calibration\_Password[], ViSession \*Instrument\_Handle)
## **Purpose**
The following operations are performed if the **Calibration\_Password** is valid:

- Creates a new session for external calibration to the device you specify for the **Resource\_Name** parameter. 
- Resets the device and prepares the EEPROM for new calibration coefficients.
- Returns a ViSession handle that you use to identify the instrument in all calibration adjustments and post-adjustment verification steps.

**Notes** The NI 4050 and NI 4060 are not supported.<br><br>Refer to the *NI 4065 6½ Digit DMM Calibration Procedure*, the *NI 4070/4072 6½ Digit FlexDMM Calibration Procedure*, or the *NI 4071 7½–Digit FlexDMM Calibration Procedure* before using this function.<br><br>This function creates a new session the first time you invoke it for a device. If you call this function on the same resource, an error is returned. You should use niDMM_CloseExtCal to close a session obtained using this function.

After opening a calibration session, the device cannot take valid measurements using this session until the device has been properly adjusted. Once the adjustment phase is complete, you can use this session to verify the new calibration constants. After verification, you have the option of saving the new calibration constants or reverting to the previous calibration constants by specifying the **Action** parameter in niDMM_CloseExtCal.

If you encounter a fatal error such as a power failure or system crash while performing an external calibration, you can call niDMM_RestoreLastExtCalConstants to return the device to a usable state.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Resource\_Name|ViString|<p>Contains the **Resource\_Name** of the device to initialize. The **Resource\_Name** is assigned in Measurement & Automation Explorer (MAX). Refer to Related Documentation for the *NI Digital Multimeters Getting Started Guide* for more information about configuring and testing the DMM in MAX.<br><br>Valid Syntax:</p><p>- NI-DAQmx name</p><p>- DAQ::NI-DAQmx name[::INSTR]</p><p>- DAQ::Traditional NI-DAQ device number[::INSTR]</p><p>- IVI logical name</p>|

**Caution**  All IVI names for the **Resource\_Name**, such as logical names or virtual names, are case-sensitive. If you use logical names, driver session names, or virtual names in your program, you must make sure that the name you use matches the name in the IVI Configuration Store file exactly, without any variations in the case of the characters in the name.


|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Calibration\_Password|ViChar[]|<p>Specifies the password required to enable external calibration functionality. </p><p>The maximum password string length is eight characters, excluding the termination character. "NI" is the factory-default password.</p>|
|*Output*|||
|Name|Type|Description|
|Instrument\_Handle|ViSession|The session handle that you obtain from niDMM\_InitExtCal. The handle identifies a particular instrument calibration session. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_CalAdjustLinearization**
ViStatus = niDMM\_CalAdjustLinearization(ViSession Instrument\_Handle, ViInt32 Mode, ViReal64 Range, ViReal64 Input\_Resistance, ViReal64 Expected\_Value)
## **Purpose**
For the NI 4065 only, compensates for any non-linearities.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|The session handle that you obtain from niDMM_InitExtCal. The handle identifies a particular instrument calibration session. |
|Function|ViInt32|<p>Specifies the calibration **Function** used to acquire the measurement.</p><p>For valid modes, refer to the *NI 4065 6½ Digit DMM Calibration Procedure*.</p>|
|Range|ViReal64|<p>Specifies the **Range** to calibrate. **Range** values are coerced up to the closest **Range**.</p><p>For valid ranges, refer to the *NI 4065 6½ Digit DMM Calibration Procedure*. Auto-ranging is not supported for calibration operations.</p>|
|Input\_Resistance|ViReal64|Specifies the **Input\_Resistance** that the device should use. **Input\_Resistance** values are coerced up to the closest **Input\_Resistance**. |
|Expected\_Value|ViReal64|Specifies the **Expected\_Value** of the measurement. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_CalAdjustGain**
ViStatus = niDMM\_CalAdjustGain(ViSession Instrument\_Handle, ViInt32 Mode, ViReal64 Range, ViReal64 Input\_Resistance, ViReal64 Expected\_Value)
## **Purpose**
Calibrates the gain coefficient for the supplied **Mode**, **Range**, and **Input\_Resistance**.

**Notes**  The NI 4050 and NI 4060 are not supported.<br><br>Refer to the calibration procedure for your device before using this function

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|The session handle that you obtain from niDMM_InitExtCal. The handle identifies a particular instrument calibration session. |
|Mode|ViInt32|<p>Specifies the calibration **Mode** used to acquire the measurement. </p><p>For valid modes, refer to the calibration procedure for your device.</p>|
|Range|ViReal64|<p>Specifies the **Range** to calibrate. </p><p>For valid ranges, refer to the calibration procedure for your device. Auto-ranging is not supported for calibration operations.</p>|
|Input\_Resistance|ViReal64|Specifies the **Input\_Resistance** that the device should use. **Input\_Resistance** values are coerced up to the closest **Input\_Resistance**. |
|Expected\_Value|ViReal64|Specifies the **Expected\_Value** of the measurement. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_CalAdjustOffset**
ViStatus = niDMM\_CalAdjustOffset(ViSession Instrument\_Handle, ViInt32 Mode, ViReal64 Range, ViReal64 Input\_Resistance)
## **Purpose**
Calibrates the offset and Auto Zero offset for the supplied **Mode**, **Range**, and **Input\_Resistance**.

**Note**  The NI 4050 and NI 4060 are not supported.<br><br>Refer to the calibration procedure for your device before using this function

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|The session handle that you obtain from niDMM_InitExtCal. The handle identifies a particular instrument calibration session. |
|Mode|ViInt32|<p>Specifies the calibration **Mode** used to acquire the measurement. </p><p>For valid modes, refer to the calibration procedure for your device.</p>|
|Range|ViReal64|<p>Specifies the **Range** to calibrate. </p><p>For valid ranges, refer to the calibration procedure for your device. Auto-ranging is not supported for calibration operations.</p>|
|Input\_Resistance|ViReal64|Specifies the **Input\_Resistance** that the device should use. **Input\_Resistance** values are coerced up to the closest **Input\_Resistance**. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_CalAdjustMisc**
ViStatus = niDMM\_CalAdjustMisc(ViSession Instrument\_Handle, ViInt32 Type)
## **Purpose**
Performs a specialized calibration step depending on the specified **Type**.

**Note**  The NI 4050 and NI 4060 are not supported.<br><br>Refer to the calibration procedure for your device before using this function

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|The session handle that you obtain from niDMM_InitExtCal. The handle identifies a particular instrument calibration session. |
|Type|ViInt32|Specifies which of the miscellaneous calibration steps to perform. See table below.|

| Calibration | Steps to perform |
| :- | :- |
|NIDMM\_EXTCAL\_MISCCAL\_VREF (default)|Calibrate the Voltage Reference.|
|NIDMM\_EXTCAL\_MISCCAL\_RREF|Calibrate the Resistance Reference.|
|NIDMM\_EXTCAL\_MISCCAL\_ZINT|Calibrate the Internal Impedance.|
|NIDMM\_EXTCAL\_MISCCAL\_2WIRELEAKAGE|Calibrate the 2-wire Leakage resistance.|
|NIDMM\_EXTCAL\_MISCCAL\_4WIRELEAKAGE|Calibrate the 4-wire Leakage resistance.|
|NIDMM\_EXTCAL\_MISCCAL\_SECTION|Update calibration information and verify calibration completeness.|


## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_CalAdjustLC**
ViStatus = niDMM\_CalAdjustLC(ViSession Instrument\_Handle, ViInt32 Type)
## **Purpose**
For the NI 4082 and NI 4072 only, performs a specialized LC calibration step depending on the specified **Type**.

**Note**  Refer to the calibration procedure for your device before using this function

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|The session handle that you obtain from niDMM_InitExtCal. The handle identifies a particular instrument calibration session. |
|Type|ViInt32|Specifies which of the LC calibration steps to perform. See table below.|

| LC Calibration | Steps to perform |
| :- | :- |
|L & C Open (default)|Calibrates the open compensation.|
|L & C Short|Calibrates the short compensation.|
|L & C 25 Ω|Calibrates the 25 Ω resistance.|
|L & C 1 kΩ|Calibrates the 1 kΩ resistance.|
|L & C 5 kΩ|Calibrates the 5 kΩ resistance.|
|L & C 100 kΩ|Calibrates the 100 kΩ resistance.|


## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_CalAdjustACFilter**
ViStatus = niDMM\_CalAdjustACFilter(ViSession Instrument\_Handle, ViInt32 Mode, ViReal64 Range, ViReal64 Frequency, ViReal64 Expected\_Value)
## **Purpose**
For the NI 4080/4081/4082 and the NI 4070/4071/4072, calibrates the filter coefficients used for AC measurements of the supplied **Mode** and **Range**.

**Note**  Refer to the calibration procedure for your device before using this function

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|The session handle that you obtain from niDMM_InitExtCal. The handle identifies a particular instrument calibration session. |
|Mode|ViInt32|<p>Specifies the calibration **Mode** used to acquire the measurement. </p><p>For valid modes, refer to the calibration procedure for your device.</p>|
|Range|ViReal64|<p>Specifies the **Range** to calibrate. </p><p>For valid ranges, refer to the calibration procedure for your device. Auto-ranging is not supported for calibration operations.</p>|
|Frequency|ViReal64|Specifies the **Frequency** of the input signal. |
|Expected\_Value|ViReal64|Specifies the **Expected\_Value** of the measurement. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_CloseExtCal**
ViStatus = niDMM\_CloseExtCal(ViSession Instrument\_Handle, ViInt32 Action)
## **Purpose**
Performs the specified **Action**, closes the specified external calibration session obtained from niDMM_InitExtCal, and deallocates resources that it reserved.

**Note**  The NI 4050 and NI 4060 are not supported.<br><br>Refer to the calibration procedure for your device before using this function

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|The session handle that you obtain from niDMM_InitExtCal. The handle identifies a particular instrument calibration session. |
|Action|ViInt32|Specifies whether the driver saves the updated calibration constants. See table below.|

| Action Taken | Update done |
| :- | :- |
|NIDMM\_EXTCAL\_ACTION\_ABORT (default)|Restores the calibration constants to what they were before starting the external calibration procedure.|
|NIDMM\_EXTCAL\_ACTION\_SAVE|Saves the new calibration constants to the device.|


## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetCalCount**
ViStatus = niDMM\_GetCalCount(ViSession Instrument\_Handle, ViInt32 Cal\_Type, ViInt32 \*Count)
## **Purpose**
Returns the calibration **Count** for the specified type of calibration.

**Note**  The NI 4050, NI 4060, and NI 4080/4081/4082 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Cal\_Type|ViInt32|Specifies the type of calibration performed (external or self-calibration). See table below.|

| Action taken | Calibration performed |
| :- | :- |
|NIDMM\_VAL\_INTERNAL\_AREA (default) **Note**  The NI 4065 does not support self-calibration|0|Self-Calibration|
|NIDMM\_VAL\_EXTERNAL\_AREA|1|External Calibration|


|*Output*|||
| :- | :- | :- |
|Name|Type|Description|
|Count|ViInt32\*|The number of times calibration has been performed. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetCalDateAndTime**
ViStatus = niDMM\_GetCalDateAndTime(ViSession Instrument\_Handle, ViInt32 Cal\_Type, ViInt32 \*Month, ViInt32 \*Day, ViInt32 \*Year, ViInt32 \*Hour, ViInt32 \*Minute)
## **Purpose**
Returns the date and time of the last calibration performed.

**Note**  The NI 4050 and NI 4060 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Cal\_Type|ViInt32|Specifies the type of calibration performed (external or self-calibration). See table below.|

| Action taken | Calibration performed |
| :- | :- |
|NIDMM\_VAL\_INTERNAL\_AREA (default) **Note**  The NI 4065 does not support self-calibration|0|Self-Calibration|
|NIDMM\_VAL\_EXTERNAL\_AREA|1|External Calibration|


|*Output*|||
| :- | :- | :- |
|Name|Type|Description|
|Month|ViInt32\*|Indicates the **Month** of the last calibration. |
|Day|ViInt32\*|Indicates the **Day** of the last calibration. |
|Year|ViInt32\*|Indicates the **Year** of the last calibration. |
|Hour|ViInt32\*|Indicates the **Hour** of the last calibration. |
|Minute|ViInt32\*|Indicates the **Minute** of the last calibration. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetDevTemp**
ViStatus = niDMM\_GetDevTemp(ViSession Instrument\_Handle, ViString Options, ViReal64 \*Temperature)
## **Purpose**
Returns the current **Temperature** of the device.

**Note**  The NI 4050 and NI 4060 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Options|ViString|Reserved. |
|*Output*|||
|Name|Type|Description|
|Temperature|ViReal64\*|Returns the current **Temperature** of the device. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetLastCalTemp**
ViStatus = niDMM\_GetLastCalTemp(ViSession Instrument\_Handle, ViInt32 Cal\_Type, ViReal64 \*Temperature)
## **Purpose**
Returns the **Temperature** during the last calibration procedure.

**Note**  The NI 4050 and NI 4060 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Cal\_Type|ViInt32|Specifies the type of calibration performed (external or self-calibration). See table below. |

| Action taken | Calibration type |
| :- | :- |
|NIDMM\_VAL\_INTERNAL\_AREA (default) **Note**  The NI 4065 does not support self-calibration|0|Self-Calibration|
|NIDMM\_VAL\_EXTERNAL\_AREA|1|External Calibration|


|*Output*|||
| :- | :- | :- |
|Name|Type|Description|
|Temperature|ViReal64\*|Returns the **Temperature** during the last calibration. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetCalUserDefinedInfoMaxSize**
ViStatus = niDMM\_GetCalUserDefinedInfoMaxSize(ViSession Instrument\_Handle, ViInt32 \*Info\_Size)
## **Purpose**
Returns the maximum string length that can be stored in the EEPROM. Use niDMM_SetCalUserDefinedInfo to store user-defined information.

**Note**  The NI 4050 and NI 4060 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Info\_Size|ViInt32\*|Returns the value of maximum string length that can be stored in the EEPROM using niDMM_SetCalUserDefinedInfo. The **Info\_Size** value is given in characters, but it does not include the termination character. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetCalUserDefinedInfo**
ViStatus = niDMM\_GetCalUserDefinedInfo(ViSession Instrument\_Handle, ViInt32 Buffer\_Size, ViChar Info[])
## **Purpose**
Returns the user-defined calibration information stored in the EEPROM.

**Note**  The NI 4050 and NI 4060 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Buffer\_Size|ViInt32|<p>Passes the number of bytes in the ViString you specify for the **Info** parameter.</p><p>If zero is passed for this parameter, the **Buffer\_Size** needed to store the information is returned. If the Info parameter, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **Buffer\_Size** - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the **Buffer\_Size** you must pass to get the entire value.</p><p>For example, if the value is "123456" and the **Buffer\_Size** is 4, the function places "123" into the buffer and returns 7. If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value.</p>|
|*Output*|||
|Name|Type|Description|
|Info|ViChar[]|Returns the user-defined calibration information stored in the EEPROM. If this is NULL, the **Buffer\_Size** needed to store the information is returned. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_SetCalUserDefinedInfo**
ViStatus = niDMM\_SetCalUserDefinedInfo(ViSession Instrument\_Handle, ViChar Info[])
## **Purpose**
Stores the user-defined information in the EEPROM. Use niDMM_GetCalUserDefinedInfoMaxSize to learn the maximum string size that is allowed. If the **Info** string size is larger than the maximum string size, NI-DMM stores as much of the information as possible, truncates the remainder, and returns a warning.

**Note**  The NI 4050 and NI 4060 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Info|ViChar]|Specifies the user-defined information to be stored in the EEPROM such as the operator who performed the calibration operation or system information. Use [niDMM_GetCalUserDefinedInfoMaxSize to learn the maximum string size that is allowed. If the **Info** string size is larger than the maximum string size, NI-DMM stores as much of the information as possible, truncates the remainder, and return a warning. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetExtCalRecommendedInterval**
ViStatus = niDMM\_GetExtCalRecommendedInterval(ViSession Instrument\_Handle, ViInt32 \*Months)
## **Purpose**
Returns the recommended interval between external recalibration in **Months**.

**Note**  The NI 4050 and NI 4060 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Months|ViInt32\*|Returns the recommended number of **Months** between external calibrations. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_GetSelfCalSupported**
ViStatus = niDMM\_GetSelfCalSupported(ViSession Instrument\_Handle, ViBoolean \*Self\_Cal\_Supported)
## **Purpose**
Returns a Boolean value that expresses whether or not the DMM that you are using can perform self-calibration.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Self\_Cal\_Supported|ViBoolean\*|Returns whether Self Cal is supported for the device specified by the given session.|

|VI\_TRUE |1|The DMM that you are using can perform self-calibration.|
| :- | :- | :- |
|VI\_FALSE|0|The DMM that you are using cannot perform self-calibration.|


## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_RestoreLastExtCalConstants**
ViStatus = niDMM\_RestoreLastExtCalConstants(ViSession Instrument\_Handle)
## **Purpose**
Reverts the device to the calibration constants from the last complete external calibration. This function recovers the hardware if a fatal system error should occur during an external or self-calibration procedure.

After calling this function, you should call niDMM_SelfCal before taking measurements with the device to adjust the device for any temperature drifts since the last external calibration.

**Note**  The NI 4050, NI 4060, and NI 4080/4081/4082 are not supported

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_SetCalPassword**
ViStatus = niDMM\_SetCalPassword(ViSession Instrument\_Handle, ViChar Old\_Password[], ViChar New\_Password[])
## **Purpose**
Changes the password required to enable external calibration functionality for the specified instrument. The maximum password string length is eight characters, excluding the termination character. "NI" is the default password.

**Notes** The NI 4050 and NI 4060 are not supported.<br><br>A password is required for external calibration. Be sure to record the password in a secure location

## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Old\_Password|ViChar[]|Specifies the current password required to enable external calibration functionality. The maximum password string length is eight characters, excluding the termination character. |
|New\_Password|ViChar[]|Specifies the **New\_Password** required to enable external calibration functionality. The maximum password string length is eight characters, excluding the termination character. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

