# Measurement Functions
  - [**niDMM\_ConfigureCableCompType**](#niDMM_ConfigureCableCompType)
  - [**niDMM\_ConfigureOpenCableCompValues**](#niDMM_ConfigureOpenCableCompValues)
  - [**niDMM\_ConfigureShortCableCompValues**](#niDMM_ConfigureShortCableCompValues)
  - [**niDMM\_PerformOpenCableComp**](#niDMM_PerformOpenCableComp)
  - [**niDMM\_PerformShortCableComp**](#niDMM_PerformShortCableComp)
  - [**niDMM\_ConfigureTransducerType**](#niDMM_ConfigureTransducerType)
  - [**niDMM\_ConfigureThermocouple**](#niDMM_ConfigureThermocouple)
  - [**niDMM\_ConfigureFixedRefJunction**](#niDMM_ConfigureFixedRefJunction)
  - [**niDMM\_ConfigureRTDType**](#niDMM_ConfigureRTDType)
  - [**niDMM\_ConfigureRTDCustom**](#niDMM_ConfigureRTDCustom)
  - [**niDMM\_ConfigureThermistorType**](#niDMM_ConfigureThermistorType)
  - [**niDMM\_ConfigureThermistorCustom**](#niDMM_ConfigureThermistorCustom)
  - [**niDMM\_ConfigureAutoZeroMode**](#niDMM_ConfigureAutoZeroMode)
  - [**niDMM\_ConfigureADCCalibration**](#niDMM_ConfigureADCCalibration)
  - [**niDMM\_ConfigureOffsetCompOhms**](#niDMM_ConfigureOffsetCompOhms)
  - [**niDMM\_ConfigureACBandwidth**](#niDMM_ConfigureACBandwidth)
  - [**niDMM\_ConfigureFrequencyVoltageRange**](#niDMM_ConfigureFrequencyVoltageRange)
  - [**niDMM\_ConfigurePowerLineFrequency**](#niDMM_ConfigurePowerLineFrequency)
  - [**niDMM\_ConfigureCurrentSource**](#niDMM_ConfigureCurrentSource)
  - [**niDMM\_ConfigureWaveformCoupling**](#niDMM_ConfigureWaveformCoupling)
# **niDMM\_ConfigureCableCompType**
ViStatus = niDMM\_ConfigureCableCompType(ViSession Instrument\_Handle, ViInt32 Cable\_Comp\_Type)
## **Purpose**
For the NI 4082 and NI 4072 only, sets the [NIDMM_ATTR_CABLE_COMPENSATION_TYPE](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_CABLE_COMP_TYPE.html'\)) attribute for the current capacitance/inductance mode range.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Cable\_Comp\_Type|ViInt32|Specifies the type of cable compensation that is used for the current range. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureOpenCableCompValues**
ViStatus = niDMM\_ConfigureOpenCableCompValues(ViSession Instrument\_Handle, ViReal64 Conductance, ViReal64 Susceptance)
## **Purpose**
For the NI 4082 and NI 4072 only, configures the [NIDMM_ATTR_OPEN_CABLE_COMP_CONDUCTANCE](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_OPEN_CABLE_COMP_CONDUCTANCE.html'\)) and [NIDMM_ATTR_OPEN_CABLE_COMP_SUSCEPTANCE](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_OPEN_CABLE_COMP_SUSCEPTANCE.html'\)) attributes.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Conductance|ViReal64|Specifies the open cable compensation **Conductance**. |
|Susceptance|ViReal64|Specifies the open cable compensation **Susceptance**. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureShortCableCompValues**
ViStatus = niDMM\_ConfigureShortCableCompValues(ViSession Instrument\_Handle, ViReal64 Resistance, ViReal64 Reactance)
## **Purpose**
For the NI 4082 and NI 4072 only, configures the NIDMM_ATTR_SHORT_CABLE_COMP_RESISTANCE and NIDMM_ATTR_SHORT_CABLE_COMP_REACTANCE attributes.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Resistance|ViReal64|Specifies the short cable compensation **Resistance**. |
|Reactance|ViReal64|Specifies the short cable compensation **Reactance**. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_PerformOpenCableComp**
ViStatus = niDMM\_PerformOpenCableComp(ViSession Instrument\_Handle, ViReal64 \*Conductance, ViReal64 \*Susceptance)
## **Purpose**
For the NI 4082 and NI 4072 only, performs the open cable compensation measurements for the current capacitance/inductance range, and returns open cable compensation **Conductance** and **Susceptance** values. You can use the return values of this function as inputs to [niDMM_ConfigureOpenCableCompValues](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'cviniDMM_ConfigureOpenCableCompValues.html'\)).

This function returns an error if the value of the [NIDMM_ATTR_FUNCTION](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_FUNCTION.html'\)) attribute is not set to NIDMM\_VAL\_CAPACITANCE (1005) or NIDMM\_VAL\_INDUCTANCE (1006).
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Conductance|ViReal64\*|**Conductance** is the measured value of open cable compensation **Conductance**. |
|Susceptance|ViReal64\*|**Susceptance** is the measured value of open cable compensation **Susceptance**. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_PerformShortCableComp**
ViStatus = niDMM\_PerformShortCableComp(ViSession Instrument\_Handle, ViReal64 \*Resistance, ViReal64 \*Reactance)
## **Purpose**
Performs the short cable compensation measurements for the current capacitance/inductance range, and returns short cable compensation **Resistance** and **Reactance** values. You can use the return values of this function as inputs to [niDMM_ConfigureShortCableCompValues](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'cviniDMM_ConfigureShortCableCompValues.html'\)).

This function returns an error if the value of the [NIDMM_ATTR_FUNCTION](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_FUNCTION.html'\)) attribute is not set to NIDMM\_VAL\_CAPACITANCE (1005) or NIDMM\_VAL\_INDUCTANCE (1006).
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|*Output*|||
|Name|Type|Description|
|Resistance|ViReal64\*|**Resistance** is the measured value of short cable compensation **Resistance**. |
|Reactance|ViReal64\*|**Reactance** is the measured value of short cable compensation **Reactance**. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureTransducerType**
ViStatus = niDMM\_ConfigureTransducerType (ViSession Instrument\_Handle, ViInt32 Transducer\_Type)
## **Purpose**
Configures the transducer type.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Transducer\_Type|ViInt32|Specifies the type of device used to measure the temperature. NI-DMM uses this value to set the Transducer Type property. The default is NIDMM\_VAL\_THERMOCOUPLE.|

|NIDMM\_VAL\_2\_WIRE\_RTD|2-wire RTD|
| :- | :- |
|NIDMM\_VAL\_4\_WIRE\_RTD|4-wire RTD|
|NIDMM\_VAL\_THERMISTOR|Thermistor|
|NIDMM\_VAL\_THERMOCOUPLE|Thermocouple|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureThermocouple**
ViStatus = niDMM\_ConfigureThermocouple(ViSession Instrument\_Handle, ViInt32 Thermocouple\_Type, ViInt32 Reference\_Junction\_Type)
## **Purpose**
Configures the thermocouple type and reference junction type for a chosen thermocouple.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Thermocouple\_Type|ViInt32|Specifies the type of thermocouple used to measure the temperature. NI-DMM uses this value to set the Thermocouple Type property. The default is NIDMM\_VAL\_TEMP\_TC\_J. |

|NIDMM\_VAL\_TEMP\_TC\_B|Thermocouple type B|
| :- | :- |
|NIDMM\_VAL\_TEMP\_TC\_E|Thermocouple type E|
|NIDMM\_VAL\_TEMP\_TC\_J|Thermocouple type J|
|NIDMM\_VAL\_TEMP\_TC\_K|Thermocouple type K|
|NIDMM\_VAL\_TEMP\_TC\_N|Thermocouple type N|
|NIDMM\_VAL\_TEMP\_TC\_R|Thermocouple type R|
|NIDMM\_VAL\_TEMP\_TC\_S|Thermocouple type S|
|NIDMM\_VAL\_TEMP\_TC\_T|Thermocouple type T|

||||
| :- | :- | :- |
|Reference\_Junction\_Type|ViInt32|Specifies the type of reference junction to be used in the reference junction compensation of a thermocouple measurement. NI-DMM uses this value to set the Reference Junction Type property. The only supported value is NIDMM\_VAL\_TEMP\_REF\_JUNC\_FIXED. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureFixedRefJunction**
ViStatus = niDMM\_ConfigureFixedRefJunction(ViSession Instrument\_Handle, ViReal64 Fixed\_Reference\_Junction)
## **Purpose**
Configures the fixed reference junction temperature for a thermocouple with a fixed reference junction type.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Fixed\_Reference\_Junction|ViReal64|Specifies the reference junction temperature when a fixed reference junction is used to take a thermocouple measurement. The units are degrees Celsius. NI-DMM uses this value to set the Fixed Reference Junction property. The default is 25.00 (°C). |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureRTDType**
ViStatus = niDMM\_ConfigureRTDType(ViSession Instrument\_Handle, ViInt32 RTD\_Type, ViReal64 RTD\_Resistance)
## **Purpose**
Configures the RTD Type and RTD Resistance parameters for an RTD.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|RTD\_Type|ViInt32|Specifies the type of RTD used to measure the temperature resistance. NI-DMM uses this value to set the RTD Type property. The default is NIDMM\_VAL\_TEMP\_RTD\_PT3851. |

|**Enum**|**Standards**|**Material**|**TCR (α)**|**Typical R0 (Ω)** |Callendar-Van Dusen Coefficient|**Notes**|
| :- | :- | :- | :- | :- | :- | :- |
|NIDMM\_VAL\_TEMP\_RTD\_PT3851 |IEC-751<br>DIN 43760 <br>BS 1904 <br>ASTM-E1137 <br>EN-60751 |Platinum |.003851|100 Ω <br>1000 Ω|A = 3.9083 × 10–3 <br>B = –5.775×10–7 <br>C = –4.183×10–12|Most common RTDs|
|NIDMM\_VAL\_TEMP\_RTD\_PT3750 |Low-cost vendor compliant RTD\* |Platinum |.003750 |1000 Ω|A = 3.81 × 10–3 <br>B = –6.02×10–7 <br>C = –6.0×10–12|Low-cost RTD|
|NIDMM\_VAL\_TEMP\_RTD\_PT3916 |JISC 1604 |Platinum |.003916 |100 Ω|A = 3.9739 × 10–3 <br>B = –5.870×10–7 <br>C = –4.4 ×10–12|Used in primarily in Japan|
|NIDMM\_VAL\_TEMP\_RTD\_PT3920 |US Industrial Standard D-100 <br>American |Platinum |.003920|100 Ω|A = 3.9787 × 10–3 <br>B = –5.8686×10–7 <br>C = –4.167 ×10–12|Low-cost RTD|
|NIDMM\_VAL\_TEMP\_RTD\_PT3911 |US Industrial Standard <br>American |Platinum |.003911|100 Ω|A = 3.9692 × 10–3 <br>B = –5.8495×10–7 <br>C = –4.233 ×10–12|Low-cost RTD|
|NIDMM\_VAL\_TEMP\_RTD\_PT3928 |ITS-90 |Platinum |.003928|100 Ω|A = 3.9888 × 10–3 <br>B = –5.915×10–7 <br>C = –3.85 ×10–12|The definition of temperature|
|\*No standard. Check the TCR. |||||||

||||
| :- | :- | :- |
|RTD\_Resistance|ViReal64|Specifies the RTD resistance in ohms at 0 °C. NI-DMM uses this value to set the RTD Resistance property. The default is 100 (Ω). |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureRTDCustom**
ViStatus = niDMM\_ConfigureRTDCustom(ViSession Instrument\_Handle, ViReal64 RTD\_A, ViReal64 RTD\_B, ViReal64 RTD\_C)
## **Purpose**
Configures the A, B, and C parameters for a custom RTD.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|RTD\_A|ViReal64|Specifies the Callendar-Van Dusen A coefficient for RTD scaling when RTD Type parameter is set to Custom in the niDMM_ConfigureRTDType |
|RTD\_B|ViReal64|Specifies the Callendar-Van Dusen B coefficient for RTD scaling when RTD Type parameter is set to Custom in the niDMM_ConfigureRTDType. |
|RTD\_C|ViReal64|Specifies the Callendar-Van Dusen C coefficient for RTD scaling when RTD Type parameter is set to Custom in the niDMM_ConfigureRTDType. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureThermistorType**
ViStatus = niDMM\_ConfigureThermistorType(ViSession Instrument\_Handle, ViInt32 Thermistor\_Type)
## **Purpose**
Configures the thermistor type.
## **Parameters**

|*Input*||||
| :- | :- | :- | :- |
|Name|Type|Description||
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. ||
|**Defined Values**|**Thermistor Type**|**Value**|**25 °C Resistance**|
|NIDMM\_VAL\_TEMP\_THERMISTOR\_CUSTOM|Custom|0|— |
|NIDMM\_VAL\_TEMP\_THERMISTOR\_44004|44004|1|2.25 kΩ|
|NIDMM\_VAL\_TEMP\_THERMISTOR\_44006|44006|2|10 kΩ|
|NIDMM\_VAL\_TEMP\_THERMISTOR\_44007|44007|3|5 kΩ|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureThermistorCustom**
ViStatus = niDMM\_ConfigureThermistorCustom(ViSession Instrument\_Handle, ViReal64 Thermistor\_A, ViReal64 Thermistor\_B, ViReal64 Thermistor\_C)
## **Purpose**
Configures the A, B, and C parameters for a custom thermistor.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Thermistor\_A|ViReal64|Specifies the Steinhart-Hart A coefficient for thermistor scaling when Thermistor Type is set to Custom in the niDMM_ConfigureThermistorType. |
|Thermistor\_B|ViReal64|Specifies the Steinhart-Hart B coefficient for thermistor scaling when Thermistor Type is set to Custom in the niDMM_ConfigureThermistorType. |
|Thermistor\_C|ViReal64|Specifies the Steinhart-Hart C coefficient for thermistor scaling when Thermistor Type is set to Custom in the niDMM_ConfigureThermistorType. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureAutoZeroMode**
ViStatus = niDMM\_ConfigureAutoZeroMode(ViSession Instrument\_Handle, ViInt32 Auto\_Zero\_Mode)
## **Purpose**
Configures the DMM for **Auto\_Zero\_Mode**. When **Auto\_Zero\_Mode** is ON, the DMM internally disconnects the input signal and takes a zero reading. It then subtracts the zero reading from the measurement. This prevents offset voltages present on the input circuitry of the DMM from affecting measurement accuracy. When **Auto\_Zero\_Mode** is OFF, the DMM does not compensate for zero reading offset.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Auto\_Zero\_Mode|ViInt32|<p>Specifies the **Auto\_Zero\_Mode**. NI-DMM sets the NIDMM_ATTR_AUTO_ZERO attribute to this value. </p><p>ON enables **Auto\_Zero\_Mode** for each measurement. ONCE enables **Auto\_Zero\_Mode** before the next measurement. The **Auto\_Zero\_Mode** value is stored and used in subsequent measurements until the device is reconfigured.</p><p>OFF disables **Auto\_Zero\_Mode**. If you set this parameter to AUTO, NI-DMM determines whether to enable Auto Zero based on the measurement function that you configure. If you configure the NI 4080/4081/4082 or the NI 4070/4071/4072 for a 6½–digit and greater resolution DC measurement, NI-DMM sets **Auto\_Zero\_Mode** to ON.</p><p>For all other DC measurement configurations on the NI 4080/4081/4082 or the NI 4070/4071/4072, NI-DMM sets **Auto\_Zero\_Mode** to ONCE. For all AC measurements or waveform acquisitions on the NI 4080/4081/4082 or the NI 4070/4071/4072, NI-DMM sets **Auto\_Zero\_Mode** to OFF. For NI 4060, **Auto\_Zero\_Mode** is set to OFF when AUTO is selected.</p><p>For NI 4065 devices, **Auto\_Zero\_Mode** is always ON. **Auto\_Zero\_Mode** is an integral part of the signal measurement phase and adds no extra time to the overall measurement.</p>|

|NIDMM\_VAL\_AUTO\_ZERO\_AUTO (default)|-1|NI-DMM chooses the Auto Zero setting based on the configured function and resolution.|
| :- | :- | :- |
|NIDMM\_VAL\_AUTO\_ZERO\_OFF|` `0|Disables Auto Zero.|

**Note**  The NI 4065 does *not* support this setting.

||||
| :- | :- | :- |
|NIDMM\_VAL\_AUTO\_ZERO\_ON|` `1|The DMM internally disconnects the input signal following each measurement and takes a zero reading. It then subtracts the zero reading from the preceding reading. |

**Note**  For NI 4065 devices, **Auto\_Zero\_Mode** is always ON. **Auto\_Zero\_Mode** is an integral part of the signal measurement phase and adds no extra time to the overall measurement.

||||
| :- | :- | :- |
|NIDMM\_VAL\_AUTO\_ZERO\_ONCE|` `2|The DMM internally disconnects the input signal following the first measurement and takes a zero reading. It then subtracts the zero reading from the preceding reading and each measurement that follows. |

**Note**  The NI 4060/4065 does *not* support this setting.

||||
| :- | :- | :- |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureADCCalibration**
ViStatus = niDMM\_ConfigureADCCalibration(ViSession Instrument\_Handle, ViInt32 ADC\_Calibration)
## **Purpose**
For the NI 4080/4081/4082 and NI 4070/4071/4072, allows the DMM to compensate for gain drift since the last external calibration or self-calibration. When **ADC\_Calibration** is ON, the DMM measures an internal reference to calculate the correct gain for the measurement. When **ADC\_Calibration** is OFF, the DMM does not compensate for changes to the gain.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|ADC\_Calibration|ViInt32|Specifies the **ADC\_Calibration** setting. The driver sets NIDMM_ATTR_ADC_CALIBRATION to this value. <br><br>NIDMM\_VAL\_ADC\_CALIBRATION\_ON enables **ADC\_Calibration**. NIDMM\_VAL\_ADC\_CALIBRATION\_OFF disables **ADC\_Calibration**. If you set the value to NIDMM\_VAL\_ADC\_CALIBRATION\_AUTO, the driver determines whether to enable **ADC\_Calibration** based on the measurement function and resolution that you configure. If you configure the NI 4080/4081/4082 or NI 4070/4071/4072 for a 6½–digit and greater resolution DC measurement, the driver enables ADC Calibration. For all other measurement configurations, the driver disables **ADC\_Calibration**. |

|**Name**|**Value**|**Description**|
| :-: | :-: | :-: |
|NIDMM\_VAL\_ADC\_CALIBRATION\_AUTO (default)|-1.0|The DMM enables or disables **ADC\_Calibration** based on the configured function and resolution.|
|NIDMM\_VAL\_ADC\_CALIBRATION\_OFF|` `0|The DMM does not compensate for changes to the gain.|
|NIDMM\_VAL\_ADC\_CALIBRATION\_ON|` `1|The DMM measures an internal reference to calculate the correct gain for the measurement.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureOffsetCompOhms**
ViStatus = niDMM\_ConfigureOffsetCompOhms(ViSession Instrument\_Handle, ViInt32 Offset\_Comp\_Ohms)
## **Purpose**
For NI 4080/4081/4082 and NI 4070/4071/4072, allows the DMM to compensate for voltage offsets in resistance measurements. When **Offset\_Comp\_Ohms** is enabled, the DMM measures the resistance twice (once with the current source on and again with it turned off). Any voltage offset present in both measurements is cancelled out. **Offset\_Comp\_Ohms** is useful when measuring resistance values less than 10 KΩ.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Offset\_Comp\_Ohms|ViInt32|Enables or disables **Offset\_Comp\_Ohms**. The driver sets NIDMM_ATTR_OFFSET_COMP_OHMS to this value. |

|**Name**|**Value**|**Description**|
| :-: | :-: | :-: |
|NIDMM\_VAL\_OFFSET\_COMP\_OHMS\_OFF (default)|0|Off disables **Offset\_Comp\_Ohms**.|
|NIDMM\_VAL\_OFFSET\_COMP\_OHMS\_ON|1|On enables **Offset\_Comp\_Ohms**.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureACBandwidth**
ViStatus = niDMM\_ConfigureACBandwidth(ViSession Instrument\_Handle, ViReal64 AC\_Minimum\_Frequency\_Hz, ViReal64 AC\_Maximum\_Frequency\_Hz)
## **Purpose**
Configures the NIDMM_ATTR_AC_MIN_FREQ and [NIDMM_ATTR_AC_MAX_FREQ](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_AC_MAX_FREQ.html'\)) attributes, which the DMM uses for AC measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|AC\_Minimum\_Frequency\_Hz|ViReal64|Specifies the minimum expected frequency component of the input signal in hertz. This parameter affects the DMM only when you set the NIDMM_ATTR_FUNCTION attribute to AC measurements. NI-DMM uses this parameter to calculate the proper aperture for the measurement.<br><br>The driver sets the [NIDMM_ATTR_AC_MIN_FREQ](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_AC_MIN_FREQ.html'\)) attribute to this value. The valid range is 1 Hz–300 kHz for the NI 4080/4081/4082 and the NI 4070/4071/4072, 10 Hz–100 Hz for the NI 4065, and 20 Hz–25 kHz for the NI 4050 and NI 4060. |
|AC\_Maximum\_Frequency\_Hz|ViReal64|<p>Specifies the maximum expected frequency component of the input signal in hertz within the device limits. This parameter is used only for error checking and verifies that the value of this parameter is less than the maximum frequency of the device. </p><p>This parameter affects the DMM only when you set the [NIDMM_ATTR_FUNCTION](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_FUNCTION.html'\)) attribute to AC measurements. The driver sets the NIDMM_ATTR_AC_MAX_FREQ attribute to this value. The valid range is 1 Hz–300 kHz for the NI 4080/4081/4082 and the NI 4070/4071/4072, 10 Hz–100 Hz for the NI 4065, and 20 Hz–25 kHz for the NI 4050 and NI 4060. </p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureFrequencyVoltageRange**
ViStatus = niDMM\_ConfigureFrequencyVoltageRange(ViSession Instrument\_Handle, ViReal64 Voltage\_Range)
## **Purpose**
For the NI 4080/4081/4082 and the NI 4070/4071/4072 only, specifies the expected maximum amplitude of the input signal for frequency and period measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Voltage\_Range|ViReal64|Sets the expected maximum amplitude of the input signal. Refer to the NI 4080, NI 4081, NI 4072, NI 4070, NI 4071, and NI 4072 sections for a list of valid values. NI-DMM sets [NIDMM_ATTR_FREQ_VOLTAGE_RANGE](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_FREQ_VOLTAGE_RANGE.html'\)) to this value. The minimum peak-to-peak signal amplitude that can be detected is 10% of the specified **Voltage\_Range**. |

|**Name**|**Value**|**Description**|
| :-: | :-: | :-: |
|NIDMM\_VAL\_AUTO\_RANGE\_ON (default)|-1.0|Configures the DMM to take an Auto Range measurement to calculate the voltage range before each frequency or period measurement.|
|NIDMM\_VAL\_AUTO\_RANGE\_OFF|-2.0|Disables Auto Ranging. The driver sets the voltage range to the last calculated voltage range.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigurePowerLineFrequency**
ViStatus = niDMM\_ConfigurePowerLineFrequency(ViSession Instrument\_Handle, ViReal64 Power\_Line\_Frequency\_Hz)
## **Purpose**
Specifies the powerline frequency. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Power Line Frequency Hz|ViReal64\*|**Powerline Frequency** specifies the powerline frequency in hertz. NI-DMM sets the Powerline Frequency property to this value.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureCurrentSource**
ViStatus = niDMM\_ConfigureCurrentSource(ViSession Instrument\_Handle, ViReal64 Current\_Source)
## **Purpose**
The NI 4050 and NI 4060 are not supported. Configures the **Current\_Source** for diode measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Current\_Source|ViReal64|Specifies the **Current\_Source** provided during diode measurements. For valid ranges, refer to the device sections for your device. The driver sets [NIDMM_ATTR_CURRENT_SOURCE](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_CURRENT_SOURCE.html'\)) to this value. |

|NIDMM\_VAL\_1\_MICROAMP|1 µA|NI 4080/4081/4082 and NI 4070/4071/4072|
| :- | :- | :- |
|NIDMM\_VAL\_10\_MICROAMP|10 µA|NI 4080/4081/4082 and NI 4070/4071/4072 only|
|NIDMM\_VAL\_100\_MICROAMP|100 µA|NI 4080/4081/4082, NI 4070/4071/4072, and NI 4065|
|NIDMM\_VAL\_1\_MILLIAMP (default)|1 mA|NI 4080/4081/4082, NI 4070/4071/4072, and NI 4065|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

# **niDMM\_ConfigureWaveformCoupling**
ViStatus = niDMM\_ConfigureWaveformCoupling(ViSession Instrument\_Handle, ViInt32 Waveform\_Coupling)
## **Purpose**
For the NI 4080/4081/4082 and the NI 4070/4071/4072, configures instrument coupling for voltage waveforms.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|Instrument\_Handle|ViSession|Identifies a particular instrument session. You obtain the **Instrument\_Handle** parameter from niDMM_init or niDMM_InitWithOptions. The default is None. |
|Waveform\_Coupling|ViInt32|Selects DC or AC coupling. The driver sets [NIDMM_ATTR_WAVEFORM_COUPLING](javascript:LaunchMergedHelp\('dmm.chm', 'dmmcref.chm', 
'caNIDMM_ATTR_WAVEFORM_COUPLING.html'\)) to this value. |

|**Name**|**Value**|**Description**|
| :-: | :-: | :-: |
|NIDMM\_VAL\_WAVEFORM\_COUPLING\_AC|0|AC coupling|
|NIDMM\_VAL\_WAVEFORM\_COUPLING\_DC (default)|1|DC coupling|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the **Status** of this operation. To obtain a text description of the status code, call niDMM_GetErrorMessage. To obtain additional information concerning the error condition, use niDMM_GetError.|

