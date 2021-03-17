# **NI-SCOPE Function Reference Help**
May 2020

This help file provides C/C++/VB programming support for NI-SCOPE, the National Instruments driver that communicates with your high-speed digitizer. This help file describes the NI-SCOPE functions and attributes you can use to configure and operate NI high-speed digitizers. 

© 2001–2020 National Instruments Corporation. All rights reserved.

- [**Functions**](#Functions)
  - [**niScope\_init**](#niscope_init)
  - [**niScope\_InitWithOptions**](#niscope_initwithoptions)
  - [**niScope\_close**](#niscope_close)
  - [**niScope\_AutoSetup**](#niscope_autosetup)
  - [**niScope\_ConfigureAcquisition**](#niscope_configureacquisition)
  - [**niScope\_ConfigureHorizontalTiming**](#niscope_configurehorizontaltiming)
  - [**niScope\_ConfigureChanCharacteristics**](#niscope_configurechancharacteristics)
  - [**niScope\_ConfigureVertical**](#niscope_configurevertical)
  - [**niScope\_ActualMeasWfmSize**](#niscope_actualmeaswfmsize)
  - [**niScope\_ActualNumWfms**](#niscope_actualnumwfms)
  - [**niScope\_ActualRecordLength**](#niscope_actualrecordlength)
  - [**niScope\_SampleMode**](#niscope_samplemode)
  - [**niScope\_SampleRate**](#niscope_samplerate)
  - [**niScope\_ConfigureTriggerDigital**](#niscope_configuretriggerdigital)
  - [**niScope\_ConfigureTriggerEdge**](#niscope_configuretriggeredge)
  - [**niScope\_ConfigureTriggerGlitch**](#niscope_configuretriggerglitch)
  - [**niScope\_ConfigureTriggerHysteresis**](#niscope_configuretriggerhysteresis)
  - [**niScope\_ConfigureTriggerImmediate**](#niscope_configuretriggerimmediate)
  - [**niScope\_ConfigureTriggerRunt**](#niscope_configuretriggerrunt)
  - [**niScope\_ConfigureTriggerSoftware**](#niscope_configuretriggersoftware)
  - [**niScope\_ConfigureTriggerVideo**](#niscope_configuretriggervideo)
  - [**niScope\_ConfigureTriggerWidth**](#niscope_configuretriggerwidth)
  - [**niScope\_ConfigureTriggerWindow**](#niscope_configuretriggerwindow)
  - [**niScope\_SendSoftwareTriggerEdge**](#niscope_sendsoftwaretriggeredge)
  - [**niScope\_AdjustSampleClockRelativeDelay**](#niscope_adjustsampleclockrelativedelay)
  - [**niScope\_ConfigureClock**](#niscope_configureclock)
  - [**niScope\_ExportSignal**](#niscope_exportsignal)
  - [**niScope\_GetEqualizationFilterCoefficients**](#niscope_getequalizationfiltercoefficients)
  - [**niScope\_GetFrequencyResponse**](#niscope_getfrequencyresponse)
  - [**niScope\_ConfigureEqualizationFilterCoefficients**](#niscope_configureequalizationfiltercoefficients)
  - [**niScope\_ImportAttributeConfigurationFile**](#niscope_importattributeconfigurationfile)
  - [**niScope\_ExportAttributeConfigurationFile**](#niscope_exportattributeconfigurationfile)
  - [**niScope\_ImportAttributeConfigurationBuffer**](#niscope_importattributeconfigurationbuffer)
  - [**niScope\_ExportAttributeConfigurationBuffer**](#niscope_exportattributeconfigurationbuffer)
  - [**niScope\_SetAttributeViInt32**](#niscope_setattributeviint32)
  - [**niScope\_SetAttributeViInt64**](#niscope_setattributeviint64)
  - [**niScope\_SetAttributeViReal64**](#niscope_setattributevireal64)
  - [**niScope\_SetAttributeViString**](#niscope_setattributevistring)
  - [**niScope\_SetAttributeViBoolean**](#niscope_setattributeviboolean)
  - [**niScope\_SetAttributeViSession**](#niscope_setattributevisession)
  - [**niScope\_GetAttributeViInt32**](#niscope_getattributeviint32)
  - [**niScope\_GetAttributeViInt64**](#niscope_getattributeviint64)
  - [**niScope\_GetAttributeViReal64**](#niscope_getattributevireal64)
  - [**niScope\_GetAttributeViString**](#niscope_getattributevistring)
  - [**niScope\_GetAttributeViBoolean**](#niscope_getattributeviboolean)
  - [**niScope\_GetAttributeViSession**](#niscope_getattributevisession)
  - [**niScope\_CheckAttributeViInt32**](#niscope_checkattributeviint32)
  - [**niScope\_CheckAttributeViInt64**](#niscope_checkattributeviint64)
  - [**niScope\_CheckAttributeViReal64**](#niscope_checkattributevireal64)
  - [**niScope\_CheckAttributeViString**](#niscope_checkattributevistring)
  - [**niScope\_CheckAttributeViBoolean**](#niscope_checkattributeviboolean)
  - [**niScope\_CheckAttributeViSession**](#niscope_checkattributevisession)
  - [**niScope\_Abort**](#niscope_abort)
  - [**niScope\_AcquisitionStatus**](#niscope_acquisitionstatus)
  - [**niScope\_Commit**](#niscope_commit)
  - [**niScope\_Fetch**](#niscope_fetch)
  - [**niScope\_FetchComplex**](#niscope_fetchcomplex)
  - [**niScope\_FetchComplexBinary16**](#niscope_fetchcomplexbinary16)
  - [**niScope\_FetchBinary8**](#niscope_fetchbinary8)
  - [**niScope\_FetchBinary16**](#niscope_fetchbinary16)
  - [**niScope\_FetchBinary32**](#niscope_fetchbinary32)
  - [**niScope\_GetNormalizationCoefficients**](#niscope_getnormalizationcoefficients)
  - [**niScope\_GetScalingCoefficients**](#niscope_getscalingcoefficients)
  - [**niScope\_InitiateAcquisition**](#niscope_initiateacquisition)
  - [**niScope\_Read**](#niscope_read)
  - [**niScope\_AddWaveformProcessing**](#niscope_addwaveformprocessing)
  - [**niScope\_ClearWaveformMeasurementStats**](#niscope_clearwaveformmeasurementstats)
  - [**niScope\_ClearWaveformProcessing**](#niscope_clearwaveformprocessing)
  - [**niScope\_FetchArrayMeasurement**](#niscope_fetcharraymeasurement)
  - [**niScope\_FetchMeasurement**](#niscope_fetchmeasurement)
  - [**niScope\_FetchMeasurementStats**](#niscope_fetchmeasurementstats)
  - [**niScope\_ReadMeasurement**](#niscope_readmeasurement)
  - [**niScope\_CalSelfCalibrate**](#niscope_calselfcalibrate)
  - [**niScope\_CalAdjustAccessoryGainAndOffset**](#niscope_caladjustaccessorygainandoffset)
  - [**niScope\_CalAdjustCompensationAttenuator**](#niscope_caladjustcompensationattenuator)
  - [**niScope\_CalAdjustDCM**](#niscope_caladjustdcm)
  - [**niScope\_CalAdjustFrequencyResponse**](#niscope_caladjustfrequencyresponse)
  - [**niScope\_CalAdjustOffsetRange**](#niscope_caladjustoffsetrange)
  - [**niScope\_CalAdjustRange**](#niscope_caladjustrange)
  - [**niScope\_CalAdjustVCXO**](#niscope_caladjustvcxo)
  - [**niScope\_CalChangePassword**](#niscope_calchangepassword)
  - [**niScope\_CalEnd**](#niscope_calend)
  - [**niScope\_CalFetchCount**](#niscope_calfetchcount)
  - [**niScope\_CalFetchDate**](#niscope_calfetchdate)
  - [**niScope\_CalFetchMiscInfo**](#niscope_calfetchmiscinfo)
  - [**niScope\_CalFetchTemperature**](#niscope_calfetchtemperature)
  - [**niScope\_CalMeasureRISDistribution**](#niscope_calmeasurerisdistribution)
  - [**niScope\_CalSetAccessorySource**](#niscope_calsetaccessorysource)
  - [**niScope\_CalStart**](#niscope_calstart)
  - [**niScope\_CalStoreMiscInfo**](#niscope_calstoremiscinfo)
  - [**niScope\_ResetDevice**](#niscope_resetdevice)
  - [**niScope\_Disable**](#niscope_disable)
  - [**niScope\_ProbeCompensationSignalStart**](#niscope_probecompensationsignalstart)
  - [**niScope\_ProbeCompensationSignalStop**](#niscope_probecompensationsignalstop)
  - [**niScope\_IsDeviceReady**](#niscope_isdeviceready)
  - [**niScope\_reset**](#niscope_reset)
  - [**niScope\_ResetWithDefaults**](#niscope_resetwithdefaults)
  - [**niScope\_revision\_query**](#niscope_revision_query)
  - [**niScope\_self\_test**](#niscope_self_test)
  - [**niScope\_GetStreamEndpointHandle**](#niscope_getstreamendpointhandle)
  - [**niScope\_CableSenseSignalStart**](#niscope_cablesensesignalstart)
  - [**niScope\_CableSenseSignalStop**](#niscope_cablesensesignalstop)
  - [**niScope\_errorHandler**](#niscope_errorhandler)
  - [**niScope\_GetError**](#niscope_geterror)
  - [**niScope\_GetErrorMessage**](#niscope_geterrormessage)
  - [**niScope\_LockSession**](#niscope_locksession)
  - [**niScope\_UnlockSession**](#niscope_unlocksession)
- [**IVI Compliance and Obsolete Functions**](#ivi-compliance-and-obsolete-functions)
  - [**niScope\_ClearError**](#niscope_clearerror)
  - [**niScope\_ClearInterchangeWarnings**](#niscope_clearinterchangewarnings)
  - [**niScope\_ConfigureAcquisitionRecord**](#niscope_configureacquisitionrecord)
  - [**niScope\_ConfigureChannel**](#niscope_configurechannel)
  - [**niScope\_ConfigureEdgeTriggerSource**](#niscope_configureedgetriggersource)
  - [**niScope\_ConfigureRefLevels**](#niscope_configurereflevels)
  - [**niScope\_ConfigureTrigger**](#niscope_configuretrigger)
  - [**niScope\_ConfigureTriggerCoupling**](#niscope_configuretriggercoupling)
  - [**niScope\_ConfigureTriggerOutput**](#niscope_configuretriggeroutput)
  - [**niScope\_ConfigureTVTriggerLineNumber**](#niscope_configuretvtriggerlinenumber)
  - [**niScope\_ConfigureTVTriggerSource**](#niscope_configuretvtriggersource)
  - [**niScope\_error\_message**](#niscope_error_message)
  - [**niScope\_error\_query**](#niscope_error_query)
  - [**niScope\_FetchWaveform**](#niscope_fetchwaveform)
  - [**niScope\_FetchWaveformMeasurement**](#niscope_fetchwaveformmeasurement)
  - [**niScope\_GetChannelName**](#niscope_getchannelname)
  - [**niScope\_GetNextCoercionRecord**](#niscope_getnextcoercionrecord)
  - [**niScope\_GetNextInterchangeWarning**](#niscope_getnextinterchangewarning)
  - [**niScope\_IsInvalidWfmElement**](#niscope_isinvalidwfmelement)
  - [**niScope\_ReadWaveform**](#niscope_readwaveform)
  - [**niScope\_ReadWaveformMeasurement**](#niscope_readwaveformmeasurement)
  - [**niScope\_ResetInterchangeCheck**](#niscope_resetinterchangecheck)
  - [**niScope\_SendSWTrigger**](#niscope_sendswtrigger)

# **Functions**

# **niScope\_init**
## **C Function Prototype**
ViStatus niScope\_init (ViRsrc resourceName, ViBoolean IDQuery, ViBoolean resetDevice, ViSession\* vi);
## **Purpose**
Performs the following initialization actions:

- Creates a new IVI instrument driver session
- Opens a session to the specific driver using the interface and address (devices) you specify in the **resourceName**
- Queries each instrument ID and checks that it is valid for NI-SCOPE
- Resets the digitizer(s) to a known state, if **resetDevice** is set to VI\_TRUE
- Sends initialization commands to set the instrument(s) to the state necessary for the operation of the instrument driver
- Returns an instrument handle that you use to identify the instrument(s) in all subsequent instrument driver function calls
## **Related topics:**
- NI-SCOPE Programming Flow
- NI-SCOPE Tutorial
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|ViRsrc|Specifies the device name assigned by Measurement & Automation Explorer (MAX) to an NI-SCOPE instrument, for example, *PXI1Slot3*, where PXI1Slot3 is an instrument resource name.<br><br>This parameter accepts a comma-delimited list of strings in the form *PXI1Slot3,PXI1Slot4*, where PXI1Slot3 is one instrument resource name and PXI1Slot4 is another. |

|!|**Note**  You can only specify multiple instruments of identical model numbers, bus types, channel counts, and onboard memory sizes. The instruments must be in the same chassis.|
| :- | :- |

|||<h3>**resourceName Examples**</h3>|
| :- | :- | :- |

|**Example #**|**Device Type**|**Syntax**|**Variable**|
| :-: | :-: | :-: | :-: |
|1|NI-DAQmx device|*myDAQmxDevice*|(*myDAQmxDevice* = device name)|
|2|NI-DAQmx device|DAQ::*myDAQmxDevice*|(*myDAQmxDevice* = device name)|
|3|NI-DAQmx device|DAQ::*2*|(*2* = device name)|
|4|IVI logical name or IVI virtual name|*myLogicalName*|(*myLogicalName* = name)|

|||<p>For NI-DAQmx devices, the syntax is just the device name specified in MAX, as shown in Example 1. Typical default names for NI-DAQmx devices in MAX are Dev1 or PXI1Slot1. You can rename an NI-DAQmx device by right-clicking on the name in MAX and entering a new name.</p><p>An alternate syntax for NI-DAQmx devices consists of DAQ::*NI-DAQmx device name*, as shown in Example 2. This naming convention allows for the use of an NI-DAQmx device in an application that was originally designed for a Traditional NI-DAQ device. For example, if the application expects DAQ::1, you can rename the NI-DAQmx device to 1 in MAX and pass in DAQ::1 for the resource name, as shown in Example 3.</p><p>You can also pass in the name of an IVI logical name or an IVI virtual name configured with the IVI Configuration utility, as shown in Example 4. A logical name identifies a particular virtual instrument. A virtual name identifies a specific device and specifies the initial settings for the session.</p>|
| :- | :- | :- |

|![](notes.png)|**Note**  NI-DAQmx device names are not case-sensitive. However, all IVI names, such as logical names, are case-sensitive. If you use logical names, driver session names, or virtual names in your program, you must make sure that the name you use matches the name in the IVI Configuration Store file exactly, without any variations in the case of the characters.|
| :- | :- |

||||
| :- | :- | :- |
|idQuery|ViBoolean|<p>Specify whether to perform an ID query. </p><p>When you set this parameter to VI\_TRUE, NI-SCOPE verifies that the device you initialize is a type that it supports.</p><p>When you set this parameter to VI\_FALSE, the function initializes the device without performing an ID query.</p><p>**Defined Values**</p><p>VI\_TRUE—Perform ID query<br>VI\_FALSE—Skip ID query</p><p>**Default Value**: VI\_TRUE</p>|
|resetDevice|ViBoolean|<p>Specify whether to reset the device during the initialization process. </p><p>**Defined Values**</p><p>VI\_TRUE—Reset device<br>VI\_FALSE—Do not reset device</p><p>**Default Value**: VI\_TRUE</p>|
|*Output*|||
|Name|Type|Description|
|vi|ViSession\*|Returns a session handle that you can use to identify the device in all subsequent NI-SCOPE function calls.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_InitWithOptions** 
## **C Function Prototype**
ViStatus niScope\_InitWithOptions (ViRsrc resourceName, ViBoolean IDQuery, ViBoolean resetDevice, ViString optionString, ViSession\* newVi);
## **Purpose**
Performs the following initialization actions:

- Creates a new IVI instrument driver session and optionally sets the initial state of the following session properties: Range Check, Cache, Simulate, Record Value Coercions 
- Opens a session to the device(s) specified using the interface and address you use for the **resourceName**
- Queries each instrument ID and verifies that it is valid for this instrument driver
- Resets the digitizer(s) to a known state if **resetDevice** is set to VI\_TRUE
- Returns an instrument handle that you use to identify the instrument(s) in all subsequent instrument driver function calls 
## **Related topics:**
- NI-SCOPE Programming Flow
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|ViRsrc|Specifies the device name assigned by Measurement & Automation Explorer (MAX) to an NI-SCOPE instrument, for example, *PXI1Slot3*, where PXI1Slot3 is an instrument resource name.<br><br>This parameter accepts a comma-delimited list of strings in the form *PXI1Slot3,PXI1Slot4*, where PXI1Slot3 is one instrument resource name and PXI1Slot4 is another. |

|![](notes.png)|**Note**  You can only specify multiple instruments of identical model numbers, bus types, channel counts, and onboard memory sizes. The instruments must be in the same chassis.|
| :- | :- |

|||<h3>**resourceName Examples**</h3>|
| :- | :- | :- |

|**Example #**|**Device Type**|**Syntax**|**Variable**|
| :-: | :-: | :-: | :-: |
|1|NI-DAQmx device|*myDAQmxDevice*|(*myDAQmxDevice* = device name)|
|2|NI-DAQmx device|DAQ::*myDAQmxDevice*|(*myDAQmxDevice* = device name)|
|3|NI-DAQmx device|DAQ::*2*|(*2* = device name)|
|4|IVI logical name or IVI virtual name|*myLogicalName*|(*myLogicalName* = name)|

|||<p>For NI-DAQmx devices, the syntax is just the device name specified in MAX, as shown in Example 1. Typical default names for NI-DAQmx devices in MAX are Dev1 or PXI1Slot1. You can rename an NI-DAQmx device by right-clicking on the name in MAX and entering a new name.</p><p>An alternate syntax for NI-DAQmx devices consists of DAQ::*NI-DAQmx device name*, as shown in Example 2. This naming convention allows for the use of an NI-DAQmx device in an application that was originally designed for a Traditional NI-DAQ device. For example, if the application expects DAQ::1, you can rename the NI-DAQmx device to 1 in MAX and pass in DAQ::1 for the resource name, as shown in Example 3.</p><p>You can also pass in the name of an IVI logical name or an IVI virtual name configured with the IVI Configuration utility, as shown in Example 4. A logical name identifies a particular virtual instrument. A virtual name identifies a specific device and specifies the initial settings for the session.</p>|
| :- | :- | :- |

|![](notes.png)|**Note**  NI-DAQmx device names are not case-sensitive. However, all IVI names, such as logical names, are case-sensitive. If you use logical names, driver session names, or virtual names in your program, you must make sure that the name you use matches the name in the IVI Configuration Store file exactly, without any variations in the case of the characters.|
| :- | :- |

||||
| :- | :- | :- |
|idQuery|ViBoolean|<p>Specify whether to perform an ID query. </p><p>When you set this parameter to VI\_TRUE, NI-SCOPE verifies that the device you initialize is a type that it supports.</p><p>When you set this parameter to VI\_FALSE, the function initializes the device without performing an ID query.</p><p>**Defined Values**</p><p>VI\_TRUE—Perform ID query<br>VI\_FALSE—Skip ID query</p><p>**Default Value**: VI\_TRUE</p>|
|resetDevice|ViBoolean|<p>Specify whether to reset the device during the initialization process. </p><p>Default Value: VI\_TRUE</p><p>**Defined Values**</p><p>VI\_TRUE (1)—Reset device</p><p>VI\_FALSE (0)—Do not reset device</p>|
|optionString||Specifies initialization commands. The following table lists the attributes and the name you use in the **optionString** to identify the attribute.|

|**Attribute Name**|**Attribute Values**|
| :-: | :-: |
|RangeCheck - NISCOPE\_ATTR\_RANGE\_CHECK|VI\_TRUE, VI\_FALSE|
|QueryInstrStatus - NISCOPE\_QUERY\_INSTRUMENT\_STATUS|VI\_TRUE, VI\_FALSE|
|Cache - NISCOPE\_ATTR\_CACHE|VI\_TRUE, VI\_FALSE|
|Simulate - NISCOPE\_ATTR\_SIMULATE|VI\_TRUE, VI\_FALSE|

|||<p>Default Values: "Simulate=0,RangeCheck=1,QueryInstrStatus=1,Cache=1"</p><p>You can use the option string to simulate a device. The DriverSetup flag specifies the model that is to be simulated and the type of the model. One example to simulate a PXI-5105 would be as follows:</p><p>Option String: Simulate = 1, DriverSetup = Model:5105; BoardType:PXI</p><p>Refer to the example niScope EX Simulated Acquisition for more information on simulation.</p><p>You can also use the option string to attach an accessory such as the PXI-5900 to your digitizer session to allow the seamless use of the accessory: </p><p>Option String: DriverSetup = Accessory:Dev1</p><p>Refer to the example niScope EX External Amplifier for more information. </p>|
| :- | :- | :- |
|*Output*|||
|Name|Type|Description|
|vi|ViSession\*|Returns a session handle that you can use to identify the device in all subsequent NI-SCOPE function calls.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_close**
## **C Function Prototype**
ViStatus niScope\_close (ViSession vi);
## **Purpose**
When you are finished using an instrument driver session, you must call this function to perform the following actions: 

- Closes the instrument I/O session. 
- Destroys the IVI session and all of its attributes. 
- Deallocates any memory resources used by the IVI session. 
## **Related topics:**
- NI-SCOPE Programming Flow
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>  
<br/> 

<br/>
<br/>

# **niScope\_AutoSetup**
## **C Function Prototype**
ViStatus niScope\_AutoSetup (ViSession vi);
## **Purpose**
Automatically configures the instrument. When you call this function, the digitizer senses the input signal and automatically configures many of the instrument settings. If a signal is detected on a channel, the driver chooses the smallest available vertical range that is larger than the signal range. For example, if the signal is a 1.2 Vpk-pk sine wave, and the device supports 1 V and 2 V vertical ranges, the driver will choose the 2 V vertical range for that channel.

If no signal is found on any analog input channel, a warning is returned, and all channels are enabled. A channel is considered to have a signal present if the signal is at least 10% of the smallest vertical range available for that channel. 

The following settings are changed: 

|**General**||
| :- | :- |
|Acquisition mode|Normal|
|Reference clock|Internal|
|**Vertical**||
|Vertical coupling|AC (when AC is supported; otherwise DC)|
|Vertical bandwidth   |Full|
|Vertical range|Changed by auto setup|
|Vertical offset|0 V|
|Probe attenuation|Unchanged by auto setup|
|Input impedance|Unchanged by auto setup|
|**Horizontal**||
|Sample rate|Changed by auto setup|
|Min record length|Changed by auto setup|
|Enforce realtime|True|
|Number of Records|Changed to 1|
|**Triggering**||
|Trigger type|Edge if signal present, otherwise immediate|
|Trigger channel|Lowest numbered channel with a signal present|
|Trigger slope|Positive|
|Trigger coupling|DC|
|Reference position|50%|
|Trigger level|50% of signal on trigger channel|
|Trigger delay|0|
|Trigger holdoff|0|
|Trigger output|None|
## **Related topics:**
- Configuring an Acquisition Using Auto_Setup
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureAcquisition** 
## **C Function Prototype**
ViStatus niScope\_ConfigureAcquisition(ViSession vi, ViInt32 acquisitionType);
## **Purpose**
Configures how the oscilloscope acquires data and fills the waveform record.
## **Related topics:**
- Acquisition Functions
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|acquisitionType|ViInt32|<p>Specifies the manner in which the digitizer acquires data and fills the waveform record; NI-SCOPE sets NISCOPE_ATTR_ACQUISITION_TYPE to this value. </p><p>**Defined Values**</p>|

|NISCOPE\_VAL\_NORMAL (0)|Sets the oscilloscope to normal resolution mode. The oscilloscope can use real-time sampling or equivalent-time sampling.|
| :- | :- |
|NISCOPE\_VAL\_FLEXRES (1001)|Sets legacy oscilloscopes to flexible resolution mode, if supported.|
|NISCOPE\_VAL\_DDC (1002)|Sets legacy oscilloscopes to DDC mode, if supported. To use DDC mode for the PXI/PCI-5142 or PXIe-5622, set this control to NISCOPE\_VAL\_NORMAL and set the NISCOPE_ATTR_DDC_ENABLED attribute to VI\_TRUE.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureHorizontalTiming**
## **C Function Prototype**
ViStatus niScope\_ConfigureHorizontalTiming (ViSession vi, ViReal64 minSampleRate, ViInt32 minNumPts, ViReal64 refPosition, ViInt32 numRecords, ViBoolean enforceRealtime);
## **Purpose**
Configures the common properties of the horizontal subsystem for a multirecord acquisition in terms of minimum sample rate. 
## **Related topics:**
- Configuring the Horizontal Settings
- NI-TClk Overview
- Coercions of Horizontal Parameters
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|minSampleRate|ViReal64|The sampling rate for the acquisition. Refer to NISCOPE_ATTR_MIN_SAMPLE_RATE for more information.|
|minNumPts|ViInt32|<p>The minimum number of points you need in the record for each channel; call niScope_ActualRecordLength to obtain the actual record length used. </p><p>Valid Values: Greater than 1; limited by available memory</p>|
|refPosition|ViReal64|The position of the Reference Event in the waveform record specified as a percentage.|
|numRecords|ViInt32|The number of records to acquire|
|enforceRealtime|ViBoolean|<p>Indicates whether the digitizer enforces real-time measurements or allows equivalent-time (RIS) measurements; not all digitizers support RIS—refer to Features Supported by Device) for more information. </p><p>Default value: VI\_TRUE</p><p>**Defined Values**</p><p>VI\_TRUE—Allow real-time acquisitions only </p><p>VI\_FALSE—Allow real-time and equivalent-time acquisitions</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureChanCharacteristics** 
## **C Function Prototype**
ViStatus niScope\_ConfigureChanCharacteristics (ViSession vi, ViConstString channelList, ViReal64 inputImpedance, ViReal64 maxInputFrequency);
## **Purpose**
Configures the attributes that control the electrical characteristics of the channel—the input impedance and the bandwidth.
## **Related topics:**
- Using Configure Chan Characteristics 
- Impedance and Impedance Matching
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|inputImpedance|ViReal64|The input impedance for the channel; NI-SCOPE sets NISCOPE_ATTR_INPUT_IMPEDANCE to this value.|
|maxInputFrequency|ViReal64|The bandwidth for the channel; NI-SCOPE sets NISCOPE_ATTR_MAX_INPUT_FREQUENCY to this value. Pass 0 for this value to use the hardware default bandwidth. Pass –1 for this value to achieve full bandwidth.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureVertical**
## **C Function Prototype**
ViStatus niScope\_ConfigureVertical (ViSession vi, ViConstString channelList, ViReal64 range, ViReal64 offset, ViInt32 coupling, ViReal64 probeAttenuation, ViBoolean enabled);
## **Purpose**
Configures the most commonly configured attributes of the digitizer vertical subsystem, such as the range, offset, coupling, probe attenuation, and the channel.
## **Related topics:**
- Configuring the Vertical Settings
- NI-SCOPE Programming Flow
- Coercions of Vertical Parameters
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|range|ViReal64|Specifies the vertical range Refer to NISCOPE_ATTR_VERTICAL_RANGE for more information.|
|offset|ViReal64|Specifies the vertical offset. Refer to NISCOPE_ATTR_VERTICAL_OFFSET for more information.|
|coupling|ViInt32|Specifies how to couple the input signal. Refer to NISCOPE_ATTR_VERTICAL_COUPLING for more information.|
|probeAttenuation|ViReal64|Specifies the probe attenuation. Refer to NISCOPE_ATTR_PROBE_ATTENUATION for valid values.|
|enabled|ViBoolean|Specifies whether the channel is enabled for acquisition. Refer to NISCOPE_ATTR_CHANNEL_ENABLED for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ActualMeasWfmSize** 
## **C Function Prototype**
ViStatus niScope\_ActualMeasWfmSize(ViSession vi, ViInt32 arrayMeasFunction, ViInt32\* measWfmSize);
## **Purpose**
Returns the total available size of an array measurement acquisition. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|arrayMeasFunction|ViInt32|The array measurement to perform.|
|*Output*|||
|Name|Type|Description|
|measWfmSize|ViInt32\*|Returns the size (in number of samples) of the resulting analysis waveform.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ActualNumWfms**
## **C Function Prototype**
ViStatus niScope\_ActualNumWfms (ViSession vi, ViConstString channelList, ViInt32\* numWfms);
## **Purpose**
Helps you to declare appropriately sized waveforms. NI-SCOPE handles the channel list parsing for you. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|*Output*|||
|Name|Type|Description|
|numWfms|ViInt32\*|Returns the number of records times the number of channels; if the niScope_ConfigureAcquisition **acquisitionType** is set to NISCOPE\_VAL\_DDC, this value is multiplied by two.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ActualRecordLength** 
## **C Function Prototype**
ViStatus niScope\_ActualRecordLength (ViSession vi, ViInt32\* recordLength);
## **Purpose**
Returns the actual number of points the digitizer acquires for each channel. After configuring the digitizer for an acquisition, call this function to determine the size of the waveforms that the digitizer acquires. The value is equal to or greater than the minimum number of points specified in any of the Configure Horizontal functions.
## **Related topics:**
- Sample Rate
- Coercions of Horizontal Parameters
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|recordLength|ViInt32\*|Returns the actual number of points the digitizer acquires for each channel; NI-SCOPE returns the value held in the NISCOPE_ATTR_HORZ_RECORD_LENGTH attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_SampleMode** 
## **C Function Prototype**
ViStatus niScope\_SampleMode (ViSession vi, ViInt32\* sampleMode);
## **Purpose**
Returns the sample mode the digitizer is currently using. 
## **Related topics:**
- Sampling Methods
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|sampleMode|ViInt32\*|Returns the sample mode the digitizer is currently using; NI-SCOPE returns the value of the NISCOPE_ATTR_SAMPLE_MODE attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_SampleRate**
## **C Function Prototype**
ViStatus niScope\_SampleRate (ViSession vi, ViReal64\* actualSampleRate);
## **Purpose**
Returns the effective sample rate, in samples per second, of the acquired waveform using the current configuration. Refer to Coercions of Horizontal Parameters for more information about sample rate coercion.
## **Related topics:**
- Sample Rate
- Coercions of Horizontal Parameters
- Sample Clock
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|actualSampleRate|ViReal64\*|Returns the effective sample rate of the acquired waveform the digitizer acquires for each channel; the driver returns the value held in the NISCOPE_ATTR_HORZ_SAMPLE_RATE attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerDigital**
## **C Function Prototype**
ViStatus niScope\_ConfigureTriggerDigital (ViSession vi, ViConstString triggerSource, ViInt32 slope, ViReal64 holdoff, ViReal64 delay);
## **Purpose**
Configures the common properties of a digital trigger. 

When you initiate an acquisition, the digitizer waits for the start trigger, which is configured through the NISCOPE_ATTR_ACQ_ARM_SOURCE (Start Trigger Source) attribute. The default is immediate. Upon receiving the start trigger the digitizer begins sampling pretrigger points. After the digitizer finishes sampling pretrigger points, the digitizer waits for a reference (stop) trigger that you specify with a function such as this one. Upon receiving the reference trigger the digitizer finishes the acquisition after completing posttrigger sampling. With each Configure Trigger function, you specify configuration parameters such as the trigger source and the amount of trigger delay. 

|![](notes.png)|<p>**Notes**  For multirecord acquisitions, all records after the first record are started by using the Advance Trigger Source. The default is immediate. </p><p>You can adjust the amount of pre-trigger and post-trigger samples using the reference position parameter on the niScope_ConfigureHorizontalTiming function. The default is half of the record length.</p><p>Some features are not supported by all digitizers. Refer to Features Supported by Device for more information.</p><p>Digital triggering is not supported in RIS mode.</p>|
| :- | :- |
## **Related topics:**
- Digital Triggers
- Equivalent-Time Sampling and Random Interleaved Sampling
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|triggerSource|ViConstString|Specifies the trigger source. Refer to NISCOPE_ATTR_TRIGGER_SOURCE for defined values.|
|slope|ViInt32|Specifies whether you want a rising edge or a falling edge to trigger the digitizer. Refer to NISCOPE_ATTR_TRIGGER_SLOPE for more information.|
|holdoff |ViReal64|The length of time the digitizer waits after detecting a trigger before enabling NI-SCOPE to detect another trigger. Refer to NISCOPE_ATTR_TRIGGER_HOLDOFF for more information.|
|delay |ViReal64|How long the digitizer waits after receiving the trigger to start acquiring data. Refer to NISCOPE_ATTR_TRIGGER_DELAY_TIME for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerEdge** 
## **C Function Prototype**
ViStatus niScope\_ConfigureTriggerEdge (ViSession vi, ViConstString triggerSource, ViReal64 level, ViInt32 slope, ViInt32 triggerCoupling, ViReal64 holdoff, ViReal64 delay);
## **Purpose**
Configures common properties for analog edge triggering. 

When you initiate an acquisition, the digitizer waits for the start trigger, which is configured through the NISCOPE_ATTR_ACQ_ARM_SOURCE (Start Trigger Source) attribute. The default is immediate. Upon receiving the start trigger the digitizer begins sampling pretrigger points. After the digitizer finishes sampling pretrigger points, the digitizer waits for a reference (stop) trigger that you specify with a function such as this one. Upon receiving the reference trigger the digitizer finishes the acquisition after completing posttrigger sampling. With each Configure Trigger function, you specify configuration parameters such as the trigger source and the amount of trigger delay. 

|![](notes.png)|**Note**  Some features are not supported by all digitizers. Refer to Features Supported by Device) for more information. |
| :- | :- |
## **Related topics:**
- Edge Triggers
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|triggerSource|ViConstString|Specifies the trigger source. Refer to NISCOPE_ATTR_TRIGGER_SOURCE for defined values.|
|level|ViReal64|The voltage threshold for the trigger. Refer to NISCOPE_ATTR_TRIGGER_LEVEL for more information.|
|slope|ViInt32|Specifies whether you want a rising edge or a falling edge to trigger the digitizer. Refer to NISCOPE_ATTR_TRIGGER_SLOPE for more information.|
|triggerCoupling|ViInt32|Applies coupling and filtering options to the trigger signal. Refer to NISCOPE_ATTR_TRIGGER_COUPLING for more information.|
|holdoff |ViReal64|The length of time the digitizer waits after detecting a trigger before enabling NI-SCOPE to detect another trigger. Refer to NISCOPE_ATTR_TRIGGER_HOLDOFF for more information.|
|delay |ViReal64|How long the digitizer waits after receiving the trigger to start acquiring data. Refer to NISCOPE_ATTR_TRIGGER_DELAY_TIME for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerGlitch**
ViStatus niScope\_ConfigureTriggerGlitch (ViSession Instrument\_Handle, ViChar \_VI\_FAR Trigger\_Source[], ViReal64 Level, ViReal64 Width, ViInt32 Polarity, ViInt32 Condition, ViInt32 Trigger\_Coupling, ViReal64 Holdoff, ViReal64 Delay);
## **Purpose**
Configures common properties for glitch triggering.

A glitch trigger occurs when a pulse that crosses a vertical threshold you specify and with a polarity you specify also has a width that is either greater than or less than a duration you specify.
### **Trigger System Operation**
When you initiate an acquisition, the trigger system operates in the following manner.

- The digitizer waits for the start trigger, which is configured through the NISCOPE_ATTR_ACQ_ARM_SOURCE attribute. The default is NISCOPE\_VAL\_IMMEDIATE.
- Upon receiving the start trigger, the digitizer begins sampling pretrigger points.
- After the digitizer finishes sampling pretrigger points, the digitizer waits for a reference (stop) trigger that you specify with a trigger function such as this one.
- Upon receiving the reference trigger, the digitizer finishes the acquisition after completing posttrigger sampling.

With each Configure Trigger function, you specify configuration parameters such as the trigger source and the amount of trigger delay. Additionally, you can adjust the amount of pretrigger and posttrigger samples using the **refPosition** input of the niScope_ConfigureHorizontalTiming function. The default is half the record length.

For multirecord acquisitions, all records after the first record are started based on the setting of the NISCOPE_ATTR_ADV_TRIG_SRC attribute. The default value is NISCOPE\_VAL\_IMMEDIATE.

|![](notes.png)|**Note**  Some features are not supported by all digitizers. Refer to Features Supported by Device) for more information.|
| :- | :- |
## **Related topics:**
- Glitch Triggers
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|triggerSource|ViConstString|Specifies the trigger source. Refer to NISCOPE_ATTR_TRIGGER_SOURCE for defined values.|
|level|ViReal64|The voltage threshold for the trigger. Refer to NISCOPE_ATTR_TRIGGER_LEVEL for more information.|
|Width|ViReal64|<p>Specifies, in seconds, the glitch duration to be used in combination with the glitch condition that triggers the oscilloscope.</p><p>The oscilloscope triggers when it detects a pulse of duration either less than or greater than this value depending on the value of the NISCOPE_ATTR_GLITCH_CONDITION attribute. Refer to the NISCOPE_ATTR_GLITCH_WIDTH attribute for more information. </p>|
|Polarity|ViInt32|Specifies the polarity of the pulses that trigger the oscilloscope for glitch triggering. Refer to the NISCOPE_ATTR_GLITCH_POLARITY attribute for defined values. |
|Glitch Condition|ViInt32|Specifies whether the oscilloscope triggers on pulses of duration less than or greater than the specified NISCOPE_ATTR_GLITCH_WIDTH. Refer to the NISCOPE_ATTR_GLITCH_CONDITION attribute for defined values. |
|triggerCoupling|ViInt32|Applies coupling and filtering options to the trigger signal. Refer to NISCOPE_ATTR_TRIGGER_COUPLING for more information.|
|holdoff |ViReal64|The length of time the digitizer waits after detecting a trigger before enabling NI-SCOPE to detect another trigger. Refer to NISCOPE_ATTR_TRIGGER_HOLDOFF for more information.|
|delay |ViReal64|How long the digitizer waits after receiving the trigger to start acquiring data. Refer to NISCOPE_ATTR_TRIGGER_DELAY_TIME for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerHysteresis**
## **C Function Prototype**
ViStatus niScope\_ConfigureTriggerHysteresis (ViSession vi, ViConstString triggerSource, ViReal64 level, ViReal64 hysteresis, ViInt32 slope, ViInt32 triggerCoupling, ViReal64 holdoff, ViReal64 delay);
## **Purpose**
Configures common properties for analog hysteresis triggering. This kind of trigger specifies an additional value, specified in the **hysteresis** parameter, that a signal must pass through before a trigger can occur. This additional value acts as a kind of buffer zone that keeps noise from triggering an acquisition. 

When you initiate an acquisition, the digitizer waits for the start trigger, which is configured through the NISCOPE_ATTR_ACQ_ARM_SOURCE (Start Trigger Source)). The default is immediate. Upon receiving the start trigger the digitizer begins sampling pretrigger points. After the digitizer finishes sampling pretrigger points, the digitizer waits for a reference (stop) trigger that you specify with a function such as this one. Upon receiving the reference trigger the digitizer finishes the acquisition after completing posttrigger sampling. With each Configure Trigger function, you specify configuration parameters such as the trigger source and the amount of trigger delay. 

|![](notes.png)|**Note**  Some features are not supported by all digitizers. Refer to Features Supported by Device) for more information. |
| :- | :- |
## **Related topics:**
- Hysteresis Triggers
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|triggerSource|ViConstString|Specifies the trigger source. Refer to NISCOPE_ATTR_TRIGGER_SOURCE for defined values.|
|level|ViReal64|The voltage threshold for the trigger. Refer to NISCOPE_ATTR_TRIGGER_LEVEL for more information.|
|hysteresis|ViReal64|The size of the hysteresis window on either side of the **level** in volts; the digitizer triggers when the trigger signal passes through the hysteresis value you specify with this parameter, has the slope you specify with **slope**, and passes through the **level**. Refer to NISCOPE_ATTR_TRIGGER_HYSTERESIS for defined values.|
|slope|ViInt32|Specifies whether you want a rising edge or a falling edge to trigger the digitizer. Refer to NISCOPE_ATTR_TRIGGER_SLOPE for more information.|
|triggerCoupling|ViInt32|Applies coupling and filtering options to the trigger signal. Refer to NISCOPE_ATTR_TRIGGER_COUPLING for more information.|
|holdoff |ViReal64|The length of time the digitizer waits after detecting a trigger before enabling NI-SCOPE to detect another trigger. Refer to NISCOPE_ATTR_TRIGGER_HOLDOFF for more information.|
|delay |ViReal64|How long the digitizer waits after receiving the trigger to start acquiring data. Refer to NISCOPE_ATTR_TRIGGER_DELAY_TIME for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerImmediate** 
## **C Function Prototype**
ViStatus niScope\_ConfigureTriggerImmediate (ViSession vi);
## **Purpose**
Configures common properties for immediate triggering. Immediate triggering means the digitizer triggers itself. 

When you initiate an acquisition, the digitizer waits for a trigger. You specify the type of trigger that the digitizer waits for with a Configure Trigger function, such as niScope\_ConfigureTriggerImmediate. 
## **Related topics:**
- Immediate Triggers
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerRunt**
ViStatus niScope\_ConfigureTriggerRunt (ViSession Instrument\_Handle, ViChar \_VI\_FAR Trigger\_Source[], ViReal64 Low\_Threshold, ViReal64 High\_Threshold, ViInt32 Polarity, ViInt32 Trigger\_Coupling, ViReal64 Holdoff, ViReal64 Delay);
## **Purpose**
Configures common properties for runt triggering.

A runt trigger occurs when both the leading edge and trailing edge of a pulse cross only one of two trigger thresholds you specify and with a polarity you specify, where the polarity is relative to the threshold crossed.
### **Trigger System Operation**
When you initiate an acquisition, the trigger system operates in the following manner.

- The digitizer waits for the start trigger, which is configured through the NISCOPE_ATTR_ACQ_ARM_SOURCE attribute. The default is NISCOPE\_VAL\_IMMEDIATE.
- Upon receiving the start trigger, the digitizer begins sampling pretrigger points.
- After the digitizer finishes sampling pretrigger points, the digitizer waits for a reference (stop) trigger that you specify with a trigger function such as this one.
- Upon receiving the reference trigger, the digitizer finishes the acquisition after completing posttrigger sampling.

With each Configure Trigger function, you specify configuration parameters such as the trigger source and the amount of trigger delay. Additionally, you can adjust the amount of pretrigger and posttrigger samples using the **refPosition** input of the niScope_ConfigureHorizontalTiming function. The default is half the record length.

For multirecord acquisitions, all records after the first record are started based on the setting of the NISCOPE_ATTR_ADV_TRIG_SRC attribute. The default value is NISCOPE\_VAL\_IMMEDIATE.

|![](notes.png)|**Note**  Some features are not supported by all digitizers. Refer to Features Supported by Device) for more information.|
| :- | :- |
## **Related topics:**
- Runt Triggers
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|triggerSource|ViConstString|Specifies the trigger source. Refer to NISCOPE_ATTR_TRIGGER_SOURCE for defined values.|
|Low Threshold|ViReal64|Specifies, in volts, the lower of two thresholds that bound the vertical range to examine for runt pulses. Refer to the NISCOPE_ATTR_RUNT_LOW_THRESHOLD attribute for more information. |
|High Threshold|ViReal64|Specifies, in volts, the higher of two thresholds that bound the vertical range to examine for runt pulses. Refer to the NISCOPE_ATTR_RUNT_HIGH_THRESHOLD attribute for more information. |
|Polarity|ViInt32|Specifies the polarity of the runt pulses, relative to the runt threshold the pulses cross, that trigger the oscilloscope for runt triggering. Refer to the NISCOPE_ATTR_RUNT_POLARITY attribute for defined values. |
|triggerCoupling|ViInt32|Applies coupling and filtering options to the trigger signal. Refer to NISCOPE_ATTR_TRIGGER_COUPLING for more information.|
|holdoff |ViReal64|The length of time the digitizer waits after detecting a trigger before enabling NI-SCOPE to detect another trigger. Refer to NISCOPE_ATTR_TRIGGER_HOLDOFF for more information.|
|delay |ViReal64|How long the digitizer waits after receiving the trigger to start acquiring data. Refer to NISCOPE_ATTR_TRIGGER_DELAY_TIME for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerSoftware** 
## **C Function Prototype**
ViStatus niScope\_ConfigureTriggerSoftware (ViSession vi, ViReal64 holdoff, ViReal64 delay);
## **Purpose**
Configures common properties for software triggering. 

When you initiate an acquisition, the digitizer waits for the start trigger, which is configured through the NISCOPE_ATTR_ACQ_ARM_SOURCE (Start Trigger Source) attribute. The default is immediate. Upon receiving the start trigger the digitizer begins sampling pretrigger points. After the digitizer finishes sampling pretrigger points, the digitizer waits for a reference (stop) trigger that you specify with a function such as this one. Upon receiving the reference trigger the digitizer finishes the acquisition after completing posttrigger sampling. With each Configure Trigger function, you specify configuration parameters such as the trigger source and the amount of trigger delay. 

To trigger the acquisition, use niScope_SendSoftwareTriggerEdge. 

|![](notes.png)|**Note**   Some features are not supported by all digitizers. Refer to Features Supported by Device) for more information. |
| :- | :- |
## **Related topics:**
- Software Triggers
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|holdoff |ViReal64|The length of time the digitizer waits after detecting a trigger before enabling NI-SCOPE to detect another trigger. Refer to NISCOPE_ATTR_TRIGGER_HOLDOFF for more information.|
|delay |ViReal64|How long the digitizer waits after receiving the trigger to start acquiring data. Refer to NISCOPE_ATTR_TRIGGER_DELAY_TIME for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerVideo**
## **C Function Prototype**
ViStatus niScope\_ConfigureTriggerVideo (ViSession vi, ViConstString triggerSource, ViBoolean enableDCRestore, ViInt32 signalFormat, ViInt32 event, ViInt32 lineNumber, ViInt32 polarity, ViInt32 triggerCoupling, ViReal64 holdoff, ViReal64 delay); 
## **Purpose**
Configures the common properties for video triggering, including the signal format, TV event, line number, polarity, and enable DC restore. A video trigger occurs when the digitizer finds a valid video signal sync. 

When you initiate an acquisition, the digitizer waits for the start trigger, which is configured through the NISCOPE_ATTR_ACQ_ARM_SOURCE (Start Trigger Source) attribute. The default is immediate. Upon receiving the start trigger the digitizer begins sampling pretrigger points. After the digitizer finishes sampling pretrigger points, the digitizer waits for a reference (stop) trigger that you specify with a function such as this one. Upon receiving the reference trigger the digitizer finishes the acquisition after completing posttrigger sampling. With each Configure Trigger function, you specify configuration parameters such as the trigger source and the amount of trigger delay. 

|![](notes.png)|**Note**  Some features are not supported by all digitizers. Refer to Features Supported by Device) for more information. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|triggerSource|ViConstString|Specifies the trigger source. Refer to NISCOPE_ATTR_TRIGGER_SOURCE for defined values.|
|enableDCRestore|ViBoolean|Offsets each video line so the clamping level (the portion of the video line between the end of the color burst and the beginning of the active image) is moved to zero volt. Refer to NISCOPE_ATTR_ENABLE_DC_RESTORE for defined values.|
|signalFormat |ViInt32|Specifies the type of video signal sync the digitizer should look for. Refer to NISCOPE_ATTR_TV_TRIGGER_SIGNAL_FORMAT for more information.|
|event |ViInt32|Specifies the TV event you want to trigger on. You can trigger on a specific or on the next coming line or field of the signal.|
|lineNumber |ViInt32|<p>Selects the line number to trigger on. The line number range covers an entire frame and is referenced as shown on Vertical Blanking and Synchronization Signal. Refer to NISCOPE_ATTR_TV_TRIGGER_LINE_NUMBER for more information. </p><p>Default value: 1</p>|
|polarity|ViInt32|Specifies the polarity of the video signal sync.|
|triggerCoupling|ViInt32|Applies coupling and filtering options to the trigger signal. Refer to NISCOPE_ATTR_TRIGGER_COUPLING for more information.|
|holdoff |ViReal64|The length of time the digitizer waits after detecting a trigger before enabling NI-SCOPE to detect another trigger. Refer to NISCOPE_ATTR_TRIGGER_HOLDOFF for more information.|
|delay |ViReal64|How long the digitizer waits after receiving the trigger to start acquiring data. Refer to NISCOPE_ATTR_TRIGGER_DELAY_TIME for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerWidth**
ViStatus niScope\_ConfigureTriggerWidth (ViSession Instrument\_Handle, ViChar \_VI\_FAR Trigger\_Source[], ViReal64 Level, ViReal64 Low\_Threshold, ViReal64 High\_Threshold, ViInt32 Polarity, ViInt32 Condition, ViInt32 Trigger\_Coupling, ViReal64 Holdoff, ViReal64 Delay);
## **Purpose**
Configures common properties for width triggering.

A width trigger occurs when a pulse that crosses a vertical threshold you specify and with a polarity you specify also has a duration that is either within or outside a duration range you specify.
### **Trigger System Operation**
When you initiate an acquisition, the trigger system operates in the following manner.

- The digitizer waits for the start trigger, which is configured through the NISCOPE_ATTR_ACQ_ARM_SOURCE attribute. The default is NISCOPE\_VAL\_IMMEDIATE.
- Upon receiving the start trigger, the digitizer begins sampling pretrigger points.
- After the digitizer finishes sampling pretrigger points, the digitizer waits for a reference (stop) trigger that you specify with a trigger function such as this one.
- Upon receiving the reference trigger, the digitizer finishes the acquisition after completing posttrigger sampling.

With each Configure Trigger function, you specify configuration parameters such as the trigger source and the amount of trigger delay. Additionally, you can adjust the amount of pretrigger and posttrigger samples using the **refPosition** input of the niScope_ConfigureHorizontalTiming function. The default is half the record length.

For multirecord acquisitions, all records after the first record are started based on the setting of the NISCOPE_ATTR_ADV_TRIG_SRC attribute. The default value is NISCOPE\_VAL\_IMMEDIATE.

|![](notes.png)|**Note**  Some features are not supported by all digitizers. Refer to Features Supported by Device) for more information.|
| :- | :- |
## **Related topics:**
- Width Triggers
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|triggerSource|ViConstString|Specifies the trigger source. Refer to NISCOPE_ATTR_TRIGGER_SOURCE for defined values.|
|level|ViReal64|The voltage threshold for the trigger. Refer to NISCOPE_ATTR_TRIGGER_LEVEL for more information.|
|Low Threshold|ViReal64|Specifies, in seconds, the lower bound on the range of pulse durations that triggers the oscilloscope. Refer to the NISCOPE_ATTR_WIDTH_LOW_THRESHOLD attribute for defined values. |
|High Threshold|ViReal64|Specifies, in seconds, the upper bound on the range of pulse durations that triggers the oscilloscope. Refer to the NISCOPE_ATTR_WIDTH_HIGH_THRESHOLD attribute for defined values. |
|Polarity|ViInt32|Specifies the polarity of the pulses that trigger the oscilloscope for width triggering. Refer to the NISCOPE_ATTR_WIDTH_POLARITY attribute for defined values. |
|Condition|ViInt32|Specifies whether the oscilloscope triggers on pulses of duration within or outside the range of pulse durations bounded by **Low Threshold** and **High Threshold**. Refer to the NISCOPE_ATTR_WIDTH_CONDITION attribute for defined values.|
|triggerCoupling|ViInt32|Applies coupling and filtering options to the trigger signal. Refer to NISCOPE_ATTR_TRIGGER_COUPLING for more information.|
|holdoff |ViReal64|The length of time the digitizer waits after detecting a trigger before enabling NI-SCOPE to detect another trigger. Refer to NISCOPE_ATTR_TRIGGER_HOLDOFF for more information.|
|delay |ViReal64|How long the digitizer waits after receiving the trigger to start acquiring data. Refer to NISCOPE_ATTR_TRIGGER_DELAY_TIME for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerWindow**
## **C Function Prototype**
ViStatus niScope\_ConfigureTriggerWindow (ViSession vi, ViConstString triggerSource, ViReal64 lowLevel, ViReal64 highLevel, ViInt32 windowMode, ViInt32 triggerCoupling, ViReal64 holdoff, ViReal64 delay);
## **Purpose**
Configures common properties for analog window triggering. A window trigger occurs when a signal enters or leaves a window you specify with the **high level** or **low level** parameters. 

When you initiate an acquisition, the digitizer waits for the start trigger, which is configured through the NISCOPE_ATTR_ACQ_ARM_SOURCE (Start Trigger Source) attribute. The default is immediate. Upon receiving the start trigger the digitizer begins sampling pretrigger points. After the digitizer finishes sampling pretrigger points, the digitizer waits for a reference (stop) trigger that you specify with a function such as this one. Upon receiving the reference trigger the digitizer finishes the acquisition after completing posttrigger sampling. With each Configure Trigger function, you specify configuration parameters such as the trigger source and the amount of trigger delay. 

To trigger the acquisition, use niScope_SendSoftwareTriggerEdge. 

|![](notes.png)|**Note**   Some features are not supported by all digitizers. Refer to Features Supported by Device) for more information. |
| :- | :- |
## **Related topics:**
- Window Triggers
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|triggerSource|ViConstString|Specifies the trigger source. Refer to NISCOPE_ATTR_TRIGGER_SOURCE for defined values.|
|lowLevel|ViReal64|Passes the voltage threshold you want the digitizer to use for low triggering.|
|highLevel|ViReal64|Passes the voltage threshold you want the digitizer to use for high triggering.|
|windowMode |ViInt32|Specifies whether you want the trigger to occur when the signal enters or leaves a window.|
|triggerCoupling|ViInt32|Applies coupling and filtering options to the trigger signal. Refer to NISCOPE_ATTR_TRIGGER_COUPLING for more information.|
|holdoff |ViReal64|The length of time the digitizer waits after detecting a trigger before enabling NI-SCOPE to detect another trigger. Refer to NISCOPE_ATTR_TRIGGER_HOLDOFF for more information.|
|delay |ViReal64|How long the digitizer waits after receiving the trigger to start acquiring data. Refer to NISCOPE_ATTR_TRIGGER_DELAY_TIME for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_SendSoftwareTriggerEdge**
## **C Function Prototype**
ViStatus niScope\_SendSoftwareTriggerEdge (ViSession vi, ViInt32 whichTrigger);
## **Purpose**
Sends the selected trigger to the digitizer. Call this function if you called niScope_ConfigureTriggerSoftware when you want the Reference trigger to occur. You can also call this function to override a misused edge, digital, or hysteresis trigger. If you have configured NISCOPE_ATTR_ACQ_ARM_SOURCE, NISCOPE_ATTR_ARM_REF_TRIG_SRC, or NISCOPE_ATTR_ADV_TRIG_SRC, call this function when you want to send the corresponding trigger to the digitizer. 
## **Related topics:**
- Software Triggers
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|whichTrigger|ViInt32|<p>Specifies the type of trigger to send to the digitizer. </p><p>**Defined Values**</p><p>NISCOPE\_VAL\_SOFTWARE\_TRIGGER\_START (0L) <br>NISCOPE\_VAL\_SOFTWARE\_TRIGGER\_ARM\_REFERENCE (1L)<br>NISCOPE\_VAL\_SOFTWARE\_TRIGGER\_REFERENCE (2L)<br>NISCOPE\_VAL\_SOFTWARE\_TRIGGER\_ADVANCE (3L) </p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_AdjustSampleClockRelativeDelay**
## **C Function Prototype**
ViStatus niScope\_AdjustSampleClockRelativeDelay(ViSession vi, ViReal64 delay);
## **Purpose**
Applies offset, in seconds, to the sample clock relative to the reference clock when using the onboard clock.

Each time this function is called, the sample clock is offset from the reference clock by the specified amount of time.

Adjustment range: ±1 *Sample Clock Period*

**Programming Patterns**

Use this function when performing manual adjustment to correct for skew and jitter between oscilloscopes synchronized with NI-TClk.

1. Apply time offset with this function to reduce skew and/or jitter.
1. Use the NISCOPE_ATTR_OSCILLATOR_PHASE_DAC_VALUE attribute to convert this time offset into a value that can apply the manual adjustment across sessions and improve synchronization repeatability.

For details on performing manual adjustment, refer to Improving NI-TClk Synchronization of Oscilloscopes with Manual Adjustment.
## **Related topics:**
- Improving NI-TClk Synchronization of Oscilloscopes with Manual Adjustment
- Sample Clock
- Reference Clock/Phase-Lock Loop
- NI-TClk Overview
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|delay |ViReal64|How long the digitizer waits after receiving the trigger to start acquiring data. Refer to NISCOPE_ATTR_TRIGGER_DELAY_TIME for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureClock**
## **C Function Prototype**
ViStatus niScope\_ConfigureClock (ViSession vi, ViConstString inputClockSource, ViConstString outputClockSource, ViConstString clockSyncPulseSource, ViBoolean masterEnabled);
## **Purpose**
Configures the attributes for synchronizing the digitizer to a reference or sending the digitizer's reference clock output to be used as a synchronizing clock for other digitizers.

|![](notes.png)|**Note**  Some features are not supported by all digitizers. Refer to Features Supported by Device) for more information.|
| :- | :- |
## **Related topics:**
- Sample Clock
- Sample Rate
- Coercions of Horizontal Parameters
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|inputClockSource|ViConstString|Specifies the input source for the PLL reference clock (such as the 1-20 MHz clock on SMC-based devices) to which the digitizer is phase-locked for all digitizers. Refer to NISCOPE_ATTR_INPUT_CLOCK_SOURCE for more information.|
|outputClockSource|ViConstString|Specifies the output source for the reference clock to which the sample clock of another oscilloscope can be phase-locked. Refer to NISCOPE_ATTR_OUTPUT_CLOCK_SOURCE for more information|
|clockSyncPulseSource|ViConstString|Specifies the line on which the sample clock or the one-time sync pulse is sent or received. This line should be the same for all devices to be synchronized. Refer to NISCOPE_ATTR_CLOCK_SYNC_PULSE_SOURCE for more information.|
|masterEnabled|ViBoolean|Specifies whether the device is a master or a slave. The master device is typically the originator of the trigger signal and the clock sync pulse. For a standalone device, set this control to VI\_FALSE. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ExportSignal**
## **C Function Prototype**
ViStatus niScope\_ExportSignal (ViSession vi, ViInt32 signal, ViConstString signalIdentifier, ViConstString outputTerminal);
## **Purpose**

|![](notes.png)|**Note**  This function replaces niScope_ConfigureTriggerOutput. |
| :- | :- |
Configures the digitizer to generate a signal that other devices can detect when configured for digital triggering or sharing clocks. The **signal** parameter specifies what condition causes the digitizer to generate the signal. The **outputTerminal** parameter specifies where to send the signal on the hardware (such as a PFI connector or RTSI line).

In cases where multiple instances of a particular signal exist, use the **signalIdentifier** input to specify which instance to control. For normal signals, only one instance exists and you should leave this parameter set to the empty string. You can call this function multiple times and set each available line to a different signal.

To unprogram a specific line on device, call this function with the signal you no longer want to export and set **outputTerminal** to NISCOPE\_VAL\_NONE.
## **Related topics:**
- Triggering
- SMC-Based Digitizers Acquisition Engine State Diagram
- PXI Trigger Lines
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|signal|ViInt32|<p>Signal (clock, trigger, or event) to export. </p><p>**Defined Values**</p>|

|NISCOPE\_VAL\_REF\_TRIGGER|(1)|Generate a pulse when detecting the Stop/Reference trigger. |
| :- | :- | :- |
|NISCOPE\_VAL\_START\_TRIGGER|(2)|Generate a pulse when detecting a Start trigger.|
|NISCOPE\_VAL\_END\_OF\_ACQUISITION\_EVENT|(3)|Generate a pulse when the acquisition finishes.|
|NISCOPE\_VAL\_END\_OF\_RECORD\_EVENT|(4)|Generate a pulse at the end of the record.|
|NISCOPE\_VAL\_ADVANCE\_TRIGGER|(5)|Generate a pulse when detecting an Advance trigger.|
|NISCOPE\_VAL\_READY\_FOR\_ADVANCE\_EVENT|(6)|Asserts when the digitizer is ready to advance to the next record.|
|NISCOPE\_VAL\_READY\_FOR\_START\_EVENT|(7)|Asserts when the digitizer is initiated and ready to accept a Start trigger and begin sampling.|
|NISCOPE\_VAL\_READY\_FOR\_REF\_EVENT|(10)|Asserts when the digitizer is ready to accept a Reference trigger.|
|NISCOPE\_VAL\_REF\_CLOCK|(100)|Export the Reference clock for the digitizer to the specified terminal.|
|NISCOPE\_VAL\_SAMPLE\_CLOCK|(101)|Export the Sample clock for the digitizer to the specified terminal.|
|NISCOPE\_VAL\_5V\_OUT|(13)|Exports a 5 V power supply.|

||||
| :- | :- | :- |
|signalIdentifier|ViConstString|Describes the signal being exported. |
|outputTerminal|ViConstString|<p>Identifies the hardware signal line on which the digital pulse is generated. </p><p>**Defined Values**</p>|

|NISCOPE\_VAL\_RTSI\_0|("VAL\_RTSI\_0")|
| :- | :- |
|NISCOPE\_VAL\_RTSI\_1|("VAL\_RTSI\_1")|
|NISCOPE\_VAL\_RTSI\_2|("VAL\_RTSI\_2")|
|NISCOPE\_VAL\_RTSI\_3|("VAL\_RTSI\_3")|
|NISCOPE\_VAL\_RTSI\_4|("VAL\_RTSI\_4")|
|NISCOPE\_VAL\_RTSI\_5|("VAL\_RTSI\_5")|
|NISCOPE\_VAL\_RTSI\_6|("VAL\_RTSI\_6")|
|NISCOPE\_VAL\_RTSI\_7|("VAL\_RTSI\_7")|
|NISCOPE\_VAL\_PXI\_STAR|("VAL\_PXI\_STAR")|
|NISCOPE\_VAL\_PFI\_0|("VAL\_PFI\_0")|
|NISCOPE\_VAL\_PFI\_1|("VAL\_PFI\_1")|
|NISCOPE\_VAL\_PFI\_2|("VAL\_PFI\_2")|
|NISCOPE\_VAL\_CLK\_OUT|("VAL\_CLK\_OUT")|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetEqualizationFilterCoefficients** 
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_GetEqualizationFilterCoefficients (ViSession vi, ViConstString channel, ViInt32 numberOfCoefficients, ViReal64\* coefficients); 
## **Purpose**
Retrieves the custom coefficients for the equalization FIR filter on the device. This filter is designed to compensate the input signal for artifacts introduced to the signal outside of the digitizer. Because this filter is a generic FIR filter, any coefficients are valid. Coefficient values should be between +1 and –1.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|numberOfCoefficients|ViInt32|The number of coefficients being passed in the **coefficients** array. |
|*Output*|||
|Name|Type|Description|
|coefficients |ViReal64\*|The custom coefficients for the equalization FIR filter on the device. These coefficients should be between +1 and –1. You can obtain the number of coefficients from the NISCOPE_ATTR_EQUALIZATION_NUM_COEFFICIENTS attribute. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetFrequencyResponse**
ViStatus \_VI\_FUNC niScope\_GetFrequencyResponse (ViSession vi, ViConstString channelName, ViInt32 bufferSize, ViReal64 frequencies[], ViReal64 amplitudes[], ViReal64 phases[], ViInt32\* numberOfFrequencies);
## **Purpose**
Gets the frequency response of the digitizer for the current configurations of the channel attributes. Not all digitizers support this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|bufferSize|ViInt32|<p>The array size for the frequencies, amplitudes, and phases arrays that you pass in to the other parameters. </p><p>To determine the sizes of the buffers to allocate for the frequencies, amplitudes, and phases arrays, pass a value of 0 to the **bufferSize** parameter and a value of NULL to the **frequencies** parameter. In this case, the value returned by the **numberOfFrequencies** parameter is the size of the arrays necessary to hold the frequencies, amplitudes, and phases. Allocate three arrays of this size, then call this function again (with correct **bufferSize** parameter) to retrieve the actual values.</p>|
|*Output*|||
|Name|Type|Description|
|frequencies|ViReal64|The array of frequencies that corresponds with the amplitude and phase response of the device. |
|amplitudes|ViReal64|The array of amplitudes that correspond with the magnitude response of the device. |
|phases|ViReal64|The array of phases that correspond with the phase response of the device. |
|numberOfFrequencies|ViInt32|Returns the number of frequencies in the returned spectrum. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureEqualizationFilterCoefficients** 
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_ConfigureEqualizationFilterCoefficients (ViSession vi, ViConstString channel, ViInt32 numberOfCoefficients, ViReal64\* coefficients); 
## **Purpose**
Configures the custom coefficients for the equalization FIR filter on the device. This filter is designed to compensate the input signal for artifacts introduced to the signal outside of the digitizer. Because this filter is a generic FIR filter, any coefficients are valid. Coefficient values should be between +1 and –1.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|numberOfCoefficients|ViInt32|The number of coefficients being passed in the **coefficients** array. |
|coefficients |ViReal64\*|The custom coefficients for the equalization FIR filter on the device. These coefficients should be between +1 and –1. You can obtain the number of coefficients from the NISCOPE_ATTR_EQUALIZATION_NUM_COEFFICIENTS attribute. The NISCOPE_ATTR_EQUALIZATION_FILTER_ENABLED attribute must be set to TRUE to enable the filter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ImportAttributeConfigurationFile**
ViStatus niScope\_ImportAttributeConfigurationFile (ViSession vi, ViConstString filePath);
## **Purpose**
Imports an attribute configuration to the session from the specified file.

You can export and import session attribute configurations only between NISCOPE devices with identical bus types, model numbers, channel counts, and onboard memory sizes and between NI-SCOPE sessions with the same number of initialized channels..

|!Note|**Note**  You cannot call this function while the session is in a running state, such as while acquiring a signal.|
| :- | :- |
**Device Mapping Behavior**

When exporting and importing configurations between NISCOPE sessions that were both initialized with multiple instruments, the configurations of the exporting instruments are mapped to the importing instruments in the order you specify in the **resourceName** input to the niScope_InitWithOptions or niScope_init functions.

For example, if your entry for **resourceName** is PXI1Slot1,PXI1Slot2 for the exporting session and PXI2Slot2,PXI2Slot3 for the importing session:

- The configuration exported from PXI1Slot1 is imported into PXI2Slot2.
- The configuration exported from PXI1Slot2 is imported into PXI2Slot3.

|!Note|**Note**  NI-SCOPE will return an error if the total number of channels initialized for the exporting session is not equal to the total number of channels initialized for the importing session.|
| :- | :- |
**Related Topics:**

Attributes and Attribute Functions

Setting Attributes Before Reading Attributes
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|filePath|ViConstString|The absolute path to the file that contains the attribute configuration to import. If you specify an empty or relative path, this function returns an error.<br><br>**Default File Extension:** .niscopeconfig|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ExportAttributeConfigurationFile**
ViStatus niScope\_ExportAttributeConfigurationFile (ViSession vi, ViConstString filePath);
## **Purpose**
Exports the attribute configuration of the session to the specified file.

You can export and import session attribute configurations only between NISCOPE devices with identical bus types, model numbers, channel counts, and onboard memory sizes and between NI-SCOPE sessions with the same number of initialized channels.

This function verifies that the attributes you have configured for the session are valid. If the configuration is invalid, NI-SCOPE returns an error.

**Device Mapping Behavior**

When exporting and importing configurations between NISCOPE sessions that were both initialized with multiple instruments, the configurations of the exporting instruments are mapped to the importing instruments in the order you specify in the **resourceName** input to the niScope_InitWithOptions or niScope_init functions.

For example, if your entry for **resourceName** is PXI1Slot1,PXI1Slot2 for the exporting session and PXI2Slot2,PXI2Slot3 for the importing session:

- The configuration exported from PXI1Slot1 is imported into PXI2Slot2.
- The configuration exported from PXI1Slot2 is imported into PXI2Slot3.

|!Note|**Note**  NI-SCOPE will return an error if the total number of channels initialized for the exporting session is not equal to the total number of channels initialized for the importing session.|
| :- | :- |
**Related Topics:**

Attributes and Attribute Functions

Setting Attributes Before Reading Attributes
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|filePath|ViConstString|The absolute path to a placeholder file you must create to contain the attribute configuration you want to export. If you specify an empty or relative path, this function returns an error.<br><br>**Default file extension:** .niscopeconfig|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ImportAttributeConfigurationBuffer**
ViStatus niScope\_ImportAttributeConfigurationBuffer (ViSession vi, ViInt32 size, ViAddr configuration);
## **Purpose**
Imports an attribute configuration to the session from the specified buffer.

You can export and import session attribute configurations only between NISCOPE devices with identical bus types, model numbers, channel counts, and onboard memory sizes and between NI-SCOPE sessions with the same number of initialized channels.

|!Note|**Note**  You cannot call this function while the session is in a running state, such as while acquiring a signal.|
| :- | :- |
**Device Mapping Behavior**

When exporting and importing configurations between NISCOPE sessions that were both initialized with multiple instruments, the configurations of the exporting instruments are mapped to the importing instruments in the order you specify in the **resourceName** input to the niScope_InitWithOptions or niScope_init functions.

For example, if your entry for **resourceName** is PXI1Slot1,PXI1Slot2 for the exporting session and PXI2Slot2,PXI2Slot3 for the importing session:

- The configuration exported from PXI1Slot1 is imported into PXI2Slot2.
- The configuration exported from PXI1Slot2 is imported into PXI2Slot3.

|!Note|**Note**  NI-SCOPE will return an error if the total number of channels initialized for the exporting session is not equal to the total number of channels initialized for the importing session.|
| :- | :- |
**Related Topics:**

Attributes and Attribute Functions

Setting Attributes Before Reading Attributes
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|size|ViInt32|Specifies the size, in bytes, of the byte array to import. If you enter 0, this function returns the needed size.|
|configuration|ViAddr|Specifies the byte array that contains the attribute configuration to import.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ExportAttributeConfigurationBuffer**
ViStatus niScope\_ExportAttributeConfigurationBuffer (ViSession vi, ViInt32 size, ViAddr configuration);
## **Purpose**
Exports the attribute configuration of the session to a buffer.

You can export and import session attribute configurations only between NISCOPE devices with identical bus types, model numbers, channel counts, and onboard memory sizes and between NI-SCOPE sessions with the same number of initialized channels.

This function verifies that the attributes you have configured for the session are valid. If the configuration is invalid, NI-SCOPE returns an error.

**Device Mapping Behavior**

When exporting and importing configurations between NISCOPE sessions that were both initialized with multiple instruments, the configurations of the exporting instruments are mapped to the importing instruments in the order you specify in the **resourceName** input to the niScope_InitWithOptions or niScope_init functions.

For example, if your entry for **resourceName** is PXI1Slot1,PXI1Slot2 for the exporting session and PXI2Slot2,PXI2Slot3 for the importing session:

- The configuration exported from PXI1Slot1 is imported into PXI2Slot2.
- The configuration exported from PXI1Slot2 is imported into PXI2Slot3.

|!Note|**Note**  NI-SCOPE will return an error if the total number of channels initialized for the exporting session is not equal to the total number of channels initialized for the importing session.|
| :- | :- |
**Related Topics:**

Attributes and Attribute Functions

Setting Attributes Before Reading Attributes
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|size|ViInt32|Specifies the size, in bytes, of the byte array to export. If you enter 0, this function returns the needed size.|
|configuration|ViAddr|Specifies the byte array that contains the exported configuration.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_SetAttributeViInt32** 
## **C Function Prototype**
ViStatus niScope\_SetAttributeViInt32 (ViSession vi, ViConstString channelList, ViAttr attributeID, ViInt32 value);
## **Purpose**
Sets the value of a ViInt32 attribute. This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled and the currently cached value is invalid or is different than the value you specify. 

|![](notes.png)|**Note**  NI-SCOPE contains high-level functions that set most of the instrument attributes. Use the high-level functions as much as possible because they handle order dependencies and multithread locking for you. In addition, high-level functions perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the Set Attribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|value|ViInt32|The value that you want to set the attribute. Some values might not be valid depending on the current settings of the instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_SetAttributeViInt64** 
## **C Function Prototype**
ViStatus niScope\_SetAttributeViInt64 (ViSession vi, ViConstString channelList, ViAttr attributeID, ViInt64 value);
## **Purpose**
Sets the value of a ViInt64 attribute. This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled and the currently cached value is invalid or is different than the value you specify. 

|![](notes.png)|**Note**  NI-SCOPE contains high-level functions that set most of the instrument attributes. Use the high-level functions as much as possible because they handle order dependencies and multithread locking for you. In addition, high-level functions perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the Set Attribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|value|ViInt64|The value that you want to set the attribute. Some values might not be valid depending on the current settings of the instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_SetAttributeViReal64** 
## **C Function Prototype**
ViStatus niScope\_SetAttributeViReal64 (ViSession vi, ViConstString channelList, ViAttr attributeID, ViReal64 value);
## **Purpose**
Sets the value of a ViReal64 attribute. This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled and the currently cached value is invalid or is different than the value you specify. 

|![](notes.png)|**Note**  NI-SCOPE contains high-level functions that set most of the instrument attributes. Use the high-level driver functions as much as possible because they handle order dependencies and multithread locking for you. In addition, the high-level functions perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the Set Attribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|value|ViReal64|The value that you want to set the attribute to. Some values might not be valid depending on the current settings of the instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_SetAttributeViString** 
## **C Function Prototype**
ViStatus niScope\_SetAttributeViString (ViSession vi, ViConstString channelList, ViAttr attributeID, ViConstString value);
## **Purpose**
Sets the value of a ViString attribute. 

This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled and the currently cached value is invalid or is different than the value you specify. 

|![](notes.png)|**Note**   NI-SCOPE contains high-level functions that set most of the instrument attributes. Use the high-level driver functions as much as possible because they handle order dependencies and multithread locking for you. In addition, the high-level functions perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute. |
|value|ViConstString|The value that you want to set the attribute to. Some values might not be valid depending on the current settings of the instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_SetAttributeViBoolean** 
## **C Function Prototype**
ViStatus niScope\_SetAttributeViBoolean (ViSession vi, ViConstString channelList, ViAttr attributeID, ViBoolean value);
## **Purpose**
Sets the value of a ViBoolean attribute. This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled and the currently cached value is invalid or is different than the value you specify. 

|![](notes.png)|**Note**  NI-SCOPE contains high-level functions that set most of the instrument attributes. Use the high-level driver functions as much as possible because they handle order dependencies and multithread locking for you. In addition, the high-level functions perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|value|ViBoolean|The value that you want to set the attribute to. Some values might not be valid depending on the current settings of the instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_SetAttributeViSession**
## **C Function Prototype**
ViStatus niScope\_SetAttributeViSession (ViSession vi, ViConstString channelList, ViAttr attributeID, ViSession value);
## **Purpose**
Sets the value of a ViSession attribute. This is a low-level function that you can use to set the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled and the currently cached value is invalid or is different than the value you specify. 

|![](notes.png)|**Note**  NI-SCOPE contains high-level functions that set most of the instrument attributes. Use the high-level driver functions as much as possible because they handle order dependencies and multithread locking for you. In addition, the high-level functions perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the Set Attribute functions, the functions check the instrument status after each call. Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|value|ViSession|The value that you want to set the attribute to. Some values might not be valid depending on the current settings of the instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetAttributeViInt32**
## **C Function Prototype**
ViStatus niScope\_GetAttributeViInt32 (ViSession vi, ViConstString channelList, ViAttr attributeID, ViInt32\* value);
## **Purpose**
Queries the value of a ViInt32 attribute. You can use this function to get the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled and the currently cached value is invalid. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|value|ViInt32\*|Returns the current value of the attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetAttributeViInt64**
## **C Function Prototype**
ViStatus niScope\_GetAttributeViInt64 (ViSession vi, ViConstString channelList, ViAttr attributeID, ViInt64\* value);
## **Purpose**
Queries the value of a ViInt64 attribute. You can use this function to get the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled and the currently cached value is invalid. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|value|ViInt64\*|Returns the current value of the attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetAttributeViReal64** 
## **C Function Prototype**
ViStatus niScope\_GetAttributeViReal64 (ViSession vi, ViConstString channelList, ViAttr attributeID, ViReal64\* value);
## **Purpose**
Queries the value of a ViReal64 attribute. You can use this function to get the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled and the currently cached value is invalid. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|value|ViReal64\*|Returns the current value of the attribute; pass the address of a ViReal64 variable.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetAttributeViString**
## **C Function Prototype**
ViStatus niScope\_GetAttributeViString (ViSession vi, ViConstString channelList, ViAttr attributeID, ViInt32 bufSize, ViChar value[]);
## **Purpose**
Queries the value of a ViString attribute. You can use this function to get the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled and the currently cached value is invalid. 

You must provide a ViChar array to serve as a buffer for the value. You pass the number of bytes in the buffer as the **bufSize**. If the current value of the attribute, including the terminating NUL byte, is larger than the size you indicate in the **bufSize**, the function copies (**bufSize** – 1) bytes into the buffer, places an ASCII NUL byte at the end of the buffer, and returns the **bufSize** you must pass to get the entire value. For example, if the value is 123456 and the **bufSize** is 4, the function places 123 into the buffer and returns 7. If you want to call this function just to get the required buffer size, you can pass 0 for the **bufSize** and VI\_NULL for the **value**. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|bufSize|ViInt32|The number of bytes in the ViChar array you specify for **value**.|
|*Output*|||
|Name|Type|Description|
|value[]|ViChar|The buffer in which the function returns the current value of the attribute; the buffer must be of type ViChar and have at least as many bytes as indicated in the **bufSize**.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetAttributeViBoolean** 
## **C Function Prototype**
ViStatus niScope\_GetAttributeViBoolean (ViSession vi, ViConstString channelList, ViAttr attributeID, ViBoolean\* value);
## **Purpose**
Queries the value of a ViBoolean attribute. You can use this function to get the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled and the currently cached value is invalid. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|value|ViBoolean\*|Returns the current value of the attribute; pass the address of a ViBoolean variable. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetAttributeViSession**
## **C Function Prototype**
ViStatus niScope\_GetAttributeViSession (ViSession vi, ViConstString channelList, ViAttr attributeID, ViSession\* value);
## **Purpose**
Queries the value of a ViSession attribute. You can use this function to get the values of instrument-specific attributes and inherent IVI attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases: 

- State caching is disabled for the entire session or for the particular attribute. 
- State caching is enabled and the currently cached value is invalid. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|value|ViSession\*|Returns the current value of the attribute; pass the address of a ViSession variable.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CheckAttributeViInt32** 
## **C Function Prototype**
ViStatus niScope\_CheckAttributeViInt32 (ViSession vi, ViConstString channelList, ViAttr attributeID, ViInt32 value);
## **Purpose**
Verifies the validity of a value you specify for a ViInt32 attribute. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|value|ViInt32|The value that you want to verify for the attribute. Some values might not be valid depending on the current settings of the instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CheckAttributeViInt64** 
## **C Function Prototype**
ViStatus niScope\_CheckAttributeViInt64 (ViSession vi, ViConstString channelList, ViAttr attributeID, ViInt64 value);
## **Purpose**
Verifies the validity of a value you specify for a ViInt64 attribute. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|value|ViInt64|The value that you want to verify for the attribute. Some values might not be valid depending on the current settings of the instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CheckAttributeViReal64**
## **C Function Prototype**
ViStatus niScope\_CheckAttributeViReal64 (ViSession vi, ViConstString channelList, ViAttr attributeID, ViReal64 value);
## **Purpose**
Verifies the validity of a value you specify for a ViReal64 attribute. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|value|ViReal64|The value that you want to verify for the attribute. Some values might not be valid depending on the current settings of the instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CheckAttributeViString** 
## **C Function Prototype**
ViStatus niScope\_CheckAttributeViString (ViSession vi, ViConstString channelList, ViAttr attributeID, ViConstString value);
## **Purpose**
Verifies the validity of a value you specify for a ViString attribute. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|value|ViConstString|The value that you want to verify for the attribute. Some values might not be valid depending on the current settings of the instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CheckAttributeViBoolean** 
## **C Function Prototype**
ViStatus niScope\_CheckAttributeViBoolean (ViSession vi, ViConstString channelList, ViAttr attributeID, ViBoolean value);
## **Purpose**
Verifies the validity of a value you specify for a ViBoolean attribute. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute |
|value|ViBoolean|The value that you want to verify for the attribute. Some values might not be valid depending on the current settings of the instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CheckAttributeViSession**
## **C Function Prototype**
ViStatus niScope\_CheckAttributeViSession (ViSession vi, ViConstString channelList, ViAttr attributeID, ViSession value);
## **Purpose**
Verifies the validity of a value you specify for a ViSession attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|attributeID|ViAttr|The ID of an attribute.|
|value|ViSession|The value that you want to verify for the attribute. Some values might not be valid depending on the current settings of the instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_Abort**
## **C Function Prototype**
ViStatus niScope\_Abort (ViSession vi);
## **Purpose**
Aborts an acquisition and returns the digitizer to the Idle state. Call this function if the digitizer times out waiting for a trigger. 
## **Related topics:**
- NI-SCOPE Programming Flow
- Acquisition Functions
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_AcquisitionStatus** 
## **C Function Prototype**
ViStatus niScope\_AcquisitionStatus (ViSession vi, ViInt32\* status);
## **Purpose**
Returns status information about the acquisition to the **status** output parameter. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|status|ViInt32\*|<p>Returns whether the acquisition is complete, in progress, or unknown. </p><p>**Defined Values**</p><p>NISCOPE\_VAL\_ACQ\_COMPLETE</p><p>NISCOPE\_VAL\_ACQ\_IN\_PROGRESS</p><p>NISCOPE\_VAL\_ACQ\_STATUS\_UNKNOWN</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_Commit**
## **C Function Prototype**
ViStatus niScope\_Commit (ViSession vi); 
## **Purpose**
Commits to hardware all the parameter settings associated with the task. Use this function if you want a parameter change to be immediately reflected in the hardware.
## **Related topics:**
- SMC-Based Digitizers Acquisition Engine State Diagram
- NI-SCOPE Programming Flow
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_Fetch**
## **C Function Prototype**
ViStatus niScope\_Fetch (ViSession vi, ViConstString channelList, ViReal64 timeout, ViInt32 numSamples, ViReal64\* wfm, struct niScope\_wfmInfo\* wfmInfo;
## **Purpose**
Returns the waveform from a previously initiated acquisition that the digitizer acquires for the specified channel. This function returns scaled voltage waveforms. 

This function may return multiple waveforms depending on the number of channels, the acquisition type, and the number of records you specify. 

|![](notes.png)|<p>**Notes**  You can use niScope_Read instead of this function. niScope\_Read starts an acquisition on all enabled channels, waits for the acquisition to complete, and returns the waveform for the specified channel. </p><p>Some functionality, such as time stamping, is not supported in all digitizers. Refer to Features Supported by Device for more information.</p>|
| :- | :- |
## **Related topics:**
- Fetching Data
- Acquiring Data Continuously
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|timeout|ViReal64|The time to wait in seconds for data to be acquired; using 0 for this parameter tells NI-SCOPE to fetch whatever is currently available. Using -1 for this parameter implies infinite timeout.|
|numSamples|ViInt32|The maximum number of samples to fetch for each waveform. If the acquisition finishes with fewer points than requested, some devices return partial data if the acquisition finished, was aborted, or a timeout of 0 was used. If it fails to complete within the timeout period, the function returns an error.|
|*Output*|||
|Name|Type|Description|
|wfm |ViReal64\*|<p>Returns an array whose length is the **numSamples** times number of waveforms. Call niScope_ActualNumWfms to determine the number of waveforms. </p><p>NI-SCOPE returns this data sequentially, so all record 0 waveforms are first. For example, with a channel list of 0,1, you would have the following index values: </p><p>index 0 = record 0, channel 0 </p><p>index *x* = record 0, channel 1 </p><p>index 2*x* = record 1, channel 0 </p><p>index 3*x* = record 1, channel 1 </p><p>Where *x* = the record length</p>|
|wfmInfo|struct niScope\_ wfmInfo\*|<p>Returns an array of structures with the following timing and scaling information about each waveform: </p><p>- **relativeInitialX**—the time (in seconds) from the trigger to the first sample in the fetched waveform</p><p>- **absoluteInitialX**—timestamp (in seconds) of the first fetched sample. This timestamp is comparable between records and acquisitions; devices that do not support this parameter use 0 for this output.</p><p>- **xIncrement**—the time between points in the acquired waveform in seconds</p><p>- **actualSamples**—the actual number of samples fetched and placed in the waveform array</p><p>- **gain**—the gain factor of the given channel; useful for scaling binary data with the following formula:</p><p>voltage = binary data × gain factor + offset</p><p>- **offset**—the offset factor of the given channel; useful for scaling binary data with the following formula: </p><p>voltage = binary data × gain factor + offset </p><p>Call niScope_ActualNumWfms to determine the size of this array.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_FetchComplex**
## **C Function Prototype**
niScope\_FetchComplex ( ViSession vi, ViConstString channelList, ViReal64 timeout, ViInt32 numSamples, NIComplexNumber\* wfm, struct niScope\_wfmInfo\* wfmInfo;
## **Purpose**
Retrieves data that the digitizer has acquired from a previously initiated acquisition and returns a one-dimensional array of complex, scaled waveforms. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|timeout|ViReal64|The time to wait in seconds for data to be acquired; using 0 for this parameter tells NI-SCOPE to fetch whatever is currently available. Using -1 for this parameter implies infinite timeout.|
|numSamples|ViInt32|The maximum number of samples to fetch for each waveform. If the acquisition finishes with fewer points than requested, some devices return partial data if the acquisition finished, was aborted, or a timeout of 0 was used. If it fails to complete within the timeout period, the function returns an error.|
|*Output*|||
|Name|Type|Description|
|wfm|NIComplexNumber\*|Returns an array whose length is the **numSamples** times number of waveforms. Call niScope_ActualNumWfms to determine the number of waveforms. |
|wfmInfo|struct niScope\_ wfmInfo\*|<p>Returns an array of structures with the following timing and scaling information about each waveform: </p><p>- **relativeInitialX**—the time (in seconds) from the trigger to the first sample in the fetched waveform</p><p>- **absoluteInitialX**—timestamp (in seconds) of the first fetched sample. This timestamp is comparable between records and acquisitions; devices that do not support this parameter use 0 for this output.</p><p>- **xIncrement**—the time between points in the acquired waveform in seconds</p><p>- **actualSamples**—the actual number of samples fetched and placed in the waveform array</p><p>- **gain**—the gain factor of the given channel; useful for scaling binary data with the following formula:</p><p>voltage = binary data × gain factor + offset</p><p>- **offset**—the offset factor of the given channel; useful for scaling binary data with the following formula: </p><p>voltage = binary data × gain factor + offset </p><p>Call niScope_ActualNumWfms to determine the size of this array.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_FetchComplexBinary16**
## **C Function Prototype**
niScope\_FetchComplexBinary16 ( ViSession vi, ViConstString channelList, ViReal64 timeout, ViInt32 numSamples, NIComplexI16\* wfm, Struct niScope\_wfmInfo\* wfmInfo;
## **Purpose**
Retrieves data from single channels and records. Returns a one-dimensional array of complex binary 16-bit waveforms. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|timeout|ViReal64|The time to wait in seconds for data to be acquired; using 0 for this parameter tells NI-SCOPE to fetch whatever is currently available. Using -1 for this parameter implies infinite timeout.|
|numSamples|ViInt32|The maximum number of samples to fetch for each waveform. If the acquisition finishes with fewer points than requested, some devices return partial data if the acquisition finished, was aborted, or a timeout of 0 was used. If it fails to complete within the timeout period, the function returns an error.|
|*Output*|||
|Name|Type|Description|
|wfm|NIComplexI16\*|Returns an array whose length is the **numSamples** times number of waveforms. Call niScope_ActualNumWfms to determine the number of waveforms. |
|wfmInfo|struct niScope\_ wfmInfo\*|<p>Returns an array of structures with the following timing and scaling information about each waveform: </p><p>- **relativeInitialX**—the time (in seconds) from the trigger to the first sample in the fetched waveform</p><p>- **absoluteInitialX**—timestamp (in seconds) of the first fetched sample. This timestamp is comparable between records and acquisitions; devices that do not support this parameter use 0 for this output.</p><p>- **xIncrement**—the time between points in the acquired waveform in seconds</p><p>- **actualSamples**—the actual number of samples fetched and placed in the waveform array</p><p>- **gain**—the gain factor of the given channel; useful for scaling binary data with the following formula:</p><p>voltage = binary data × gain factor + offset</p><p>- **offset**—the offset factor of the given channel; useful for scaling binary data with the following formula: </p><p>voltage = binary data × gain factor + offset </p><p>Call niScope_ActualNumWfms to determine the size of this array.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_FetchBinary8**
## **C Function Prototype**
ViStatus niScope\_FetchBinary8 (ViSession vi, ViConstString channelList, ViReal64 timeout, ViInt32 numSamples, ViInt8\* wfm, struct niScope\_wfmInfo\* wfmInfo;
## **Purpose**
Retrieves data from a previously initiated acquisition and returns binary 8-bit waveforms. This function may return multiple waveforms depending on the number of channels, the acquisition type, and the number of records you specify. 

Refer to Using Fetch Functions for more information on using this function. 

|![](notes.png)|**Note**  Some functionality, such as time stamping, is not supported in all digitizers. Refer to Features Supported by Device) for more information. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|timeout|ViReal64|The time to wait in seconds for data to be acquired; using 0 for this parameter tells NI-SCOPE to fetch whatever is currently available. Using -1 for this parameter implies infinite timeout.|
|numSamples|ViInt32|The maximum number of samples to fetch for each waveform. If the acquisition finishes with fewer points than requested, some devices return partial data if the acquisition finished, was aborted, or a timeout of 0 was used. If it fails to complete within the timeout period, the function returns an error.|
|*Output*|||
|Name|Type|Description|
|wfm |ViInt8\*|<p>Returns an array whose length is the **numSamples** times number of waveforms. Call niScope_ActualNumWfms to determine the number of waveforms. </p><p>NI-SCOPE returns this data sequentially, so all record 0 waveforms are first. For example, with a channel list of 0,1, you would have the following index values: </p><p>index 0 = record 0, channel 0 </p><p>index *x* = record 0, channel 1 </p><p>index 2*x* = record 1, channel 0 </p><p>index 3*x* = record 1, channel 1 </p><p>Where *x* = the record length</p>|
|wfmInfo|struct niScope\_ wfmInfo\*|<p>Returns an array of structures with the following timing and scaling information about each waveform: </p><p>- **relativeInitialX**—the time (in seconds) from the trigger to the first sample in the fetched waveform</p><p>- **absoluteInitialX**—timestamp (in seconds) of the first fetched sample. This timestamp is comparable between records and acquisitions; devices that do not support this parameter use 0 for this output.</p><p>- **xIncrement**—the time between points in the acquired waveform in seconds</p><p>- **actualSamples**—the actual number of samples fetched and placed in the waveform array</p><p>- **gain**—the gain factor of the given channel; useful for scaling binary data with the following formula:</p><p>voltage = binary data × gain factor + offset</p><p>- **offset**—the offset factor of the given channel; useful for scaling binary data with the following formula: </p><p>voltage = binary data × gain factor + offset </p><p>Call niScope_ActualNumWfms to determine the size of this array.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_FetchBinary16**
## **C Function Prototype**
ViStatus niScope\_FetchBinary16 (ViSession vi, ViConstString channelList, ViReal64 timeout, ViInt32 numSamples, ViInt16\* wfm, struct niScope\_wfmInfo\* wfmInfo;
## **Purpose**
Retrieves data from a previously initiated acquisition and returns binary 16-bit waveforms. This function may return multiple waveforms depending on the number of channels, the acquisition type, and the number of records you specify. 

Refer to Using Fetch Functions for more information on using this function. 

|![](notes.png)|**Note**  Some functionality, such as time stamping, is not supported in all digitizers. Refer to Features Supported by Device) for more information. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|timeout|ViReal64|The time to wait in seconds for data to be acquired; using 0 for this parameter tells NI-SCOPE to fetch whatever is currently available. Using -1 for this parameter implies infinite timeout.|
|numSamples|ViInt32|The maximum number of samples to fetch for each waveform. If the acquisition finishes with fewer points than requested, some devices return partial data if the acquisition finished, was aborted, or a timeout of 0 was used. If it fails to complete within the timeout period, the function returns an error.|
|*Output*|||
|Name|Type|Description|
|wfm |ViInt16\*|<p>Returns an array whose length is the **numSamples** times number of waveforms. Call niScope_ActualNumWfms to determine the number of waveforms. </p><p>NI-SCOPE returns this data sequentially, so all record 0 waveforms are first. For example, with a channel list of 0,1, you would have the following index values: </p><p>index 0 = record 0, channel 0 </p><p>index *x* = record 0, channel 1 </p><p>index 2*x* = record 1, channel 0 </p><p>index 3*x* = record 1, channel 1 </p><p>Where *x* = the record length</p>|
|wfmInfo|struct niScope\_ wfmInfo\*|<p>Returns an array of structures with the following timing and scaling information about each waveform: </p><p>- **relativeInitialX**—the time (in seconds) from the trigger to the first sample in the fetched waveform</p><p>- **absoluteInitialX**—timestamp (in seconds) of the first fetched sample. This timestamp is comparable between records and acquisitions; devices that do not support this parameter use 0 for this output.</p><p>- **xIncrement**—the time between points in the acquired waveform in seconds</p><p>- **actualSamples**—the actual number of samples fetched and placed in the waveform array</p><p>- **gain**—the gain factor of the given channel; useful for scaling binary data with the following formula:</p><p>voltage = binary data × gain factor + offset</p><p>- **offset**—the offset factor of the given channel; useful for scaling binary data with the following formula: </p><p>voltage = binary data × gain factor + offset </p><p>Call niScope_ActualNumWfms to determine the size of this array.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_FetchBinary32** 
## **C Function Prototype**
ViStatus niScope\_FetchBinary32 (ViSession vi, ViConstString channelList, ViReal64 timeout, ViInt32 numSamples, ViInt32\* wfm, struct niScope\_wfmInfo\* wfmInfo;
## **Purpose**
Retrieves data from a previously initiated acquisition and returns binary 32-bit waveforms. This function may return multiple waveforms depending on the number of channels, the acquisition type, and the number of records you specify. 

Refer to Using Fetch Functions for more information on using this function. 

|![](notes.png)|**Note**  Some functionality, such as time stamping, is not supported in all digitizers. Refer to Features Supported by Device) for more information. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|timeout|ViReal64|The time to wait in seconds for data to be acquired; using 0 for this parameter tells NI-SCOPE to fetch whatever is currently available. Using -1 for this parameter implies infinite timeout.|
|numSamples|ViInt32|The maximum number of samples to fetch for each waveform. If the acquisition finishes with fewer points than requested, some devices return partial data if the acquisition finished, was aborted, or a timeout of 0 was used. If it fails to complete within the timeout period, the function returns an error.|
|*Output*|||
|Name|Type|Description|
|wfm |ViInt32\*|<p>Returns an array whose length is the **numSamples** times number of waveforms. Call niScope_ActualNumWfms to determine the number of waveforms. </p><p>NI-SCOPE returns this data sequentially, so all record 0 waveforms are first. For example, with a channel list of 0,1, you would have the following index values: </p><p>index 0 = record 0, channel 0 </p><p>index *x* = record 0, channel 1 </p><p>index 2*x* = record 1, channel 0 </p><p>index 3*x* = record 1, channel 1 </p><p>Where *x* = the record length</p>|
|wfmInfo|struct niScope\_ wfmInfo\*|<p>Returns an array of structures with the following timing and scaling information about each waveform: </p><p>- **relativeInitialX**—the time (in seconds) from the trigger to the first sample in the fetched waveform</p><p>- **absoluteInitialX**—timestamp (in seconds) of the first fetched sample. This timestamp is comparable between records and acquisitions; devices that do not support this parameter use 0 for this output.</p><p>- **xIncrement**—the time between points in the acquired waveform in seconds</p><p>- **actualSamples**—the actual number of samples fetched and placed in the waveform array</p><p>- **gain**—the gain factor of the given channel; useful for scaling binary data with the following formula:</p><p>voltage = binary data × gain factor + offset</p><p>- **offset**—the offset factor of the given channel; useful for scaling binary data with the following formula: </p><p>voltage = binary data × gain factor + offset </p><p>Call niScope_ActualNumWfms to determine the size of this array.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetNormalizationCoefficients**
ViStatus \_VI\_FUNC niScope\_GetNormalizationCoefficients (ViSession vi, ViConstString channelList, ViInt32 bufferSize, struct niScope\_coefficientInfo coefficientInfo[], ViInt32\* numberOfCoefficientSets; 
## **Purpose**
Returns coefficients that can be used to convert binary data to normalized and calibrated data. 

Refer to Scaling and Normalization of Binary Data for more information about how to use this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel List|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|bufferSize|ViInt32|<p>The array size for the **coefficentInfo** parameter. </p><p>To determine the size of the buffer to allocate for **coefficientInfo**, pass a value of 0 to the **buffersize** parameter and a value of NULL to the **coefficientInfo** parameter. In this case, the return value of the **numberOfCoefficientSets** parameter is the size of the array necessary to hold the coefficient structures. Allocate an array of niScope\_coefficientInfo structures of this size, then call this function again (with the correct **bufferSize** parameter) to retrieve the actual values.</p>|
|coefficientInfo|struct niScope\_coefficientInfo|An array of structures containing gain and offset coefficients for a given channel. |
|*Output*|||
|Name|Type|Description|
|numberOfCoefficientSets|ViInt32\*|Returns the number of coefficient sets returned in the **coefficientInfo** array. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetScalingCoefficients**
ViStatus \_VI\_FUNC niScope\_GetScalingCoefficients (ViSession vi, ViConstString channelList, ViInt32 bufferSize, struct niScope\_coefficientInfo coefficientInfo[], ViInt32\* numberOfCoefficientSets;
## **Purpose**
Returns coefficients that can be used to scale binary data to volts.

Refer to Scaling and Normalization of Binary Data for more information about how to use this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|bufferSize|ViInt32|<p>The array size for the **coefficentInfo** parameter. </p><p>To determine the size of the buffer to allocate for **coefficientInfo**, pass a value of 0 to the **buffersize** parameter and a value of NULL to the **coefficientInfo** parameter. In this case, the return value of the **numberOfCoefficientSets** parameter is the size of the array necessary to hold the coefficient structures. Allocate an array of niScope\_coefficientInfo structures of this size, then call this function again (with the correct **bufferSize** parameter) to retrieve the actual values.</p>|
|coefficientInfo|struct niScope\_coefficientInfo|An array of structures containing gain and offset coefficients for a given channel. |
|*Output*|||
|Name|Type|Description|
|numberOfCoefficientSets|ViInt32|Returns the number of coefficient sets returned in the **coefficientInfo** array. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_InitiateAcquisition**
## **C Function Prototype**
ViStatus niScope\_InitiateAcquisition (ViSession vi);
## **Purpose**
Initiates a waveform acquisition. 

After calling this function, the digitizer leaves the Idle state and waits for a trigger. The digitizer acquires a waveform for each channel you enable with niScope_ConfigureVertical. 
## **Related topics:**
- SMC-Based Digitizers Acquisition Engine State Diagram
- NI-SCOPE Programming Flow
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_Read**
## **C Function Prototype**
ViStatus niScope\_Read (ViSession vi, ViConstString channelList, ViReal64 timeout, ViInt32 numSamples, ViReal64\* wfm, struct niScope\_wfmInfo\* wfmInfo;
## **Purpose**
Initiates an acquisition, waits for it to complete, and retrieves the data. The process is similar to calling niScope_InitiateAcquisition, niScope_AcquisitionStatus, and niScope_Fetch. The only difference is that with niScope\_Read, you enable all channels specified with **channelList** before the acquisition; in the other method, you enable the channels with niScope_ConfigureVertical. 

This function may return multiple waveforms depending on the number of channels, the acquisition type, and the number of records you specify. 

|![](notes.png)|**Note**  Some functionality is not supported in all digitizers. Refer to Features Supported by Device) for more information. |
| :- | :- |
## **Related topics:**
- Acquisition Functions
- NI-SCOPE Programming Flow
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|timeout|ViReal64|The time to wait in seconds for data to be acquired; using 0 for this parameter tells NI-SCOPE to fetch whatever is currently available. Using -1 for this parameter implies infinite timeout.|
|numSamples|ViInt32|The maximum number of samples to fetch for each waveform. If the acquisition finishes with fewer points than requested, some devices return partial data if the acquisition finished, was aborted, or a timeout of 0 was used. If it fails to complete within the timeout period, the function returns an error.|
|*Output*|||
|Name|Type|Description|
|wfm|ViReal64\*|<p>Returns an array whose length is the **numSamples** times number of waveforms. Call niScope_ActualNumWfms to determine the number of waveforms. </p><p>NI-SCOPE returns this data sequentially, so all record 0 waveforms are first. For example, with a channel list of 0,1, you would have the following index values: </p><p>index 0 = record 0, channel 0 </p><p>index *x* = record 0, channel 1 </p><p>index 2*x* = record 1, channel 0 </p><p>index 3*x* = record 1, channel 1 </p><p>Where *x* = the record length</p>|
|wfmInfo|struct niScope\_ wfmInfo\*|<p>Returns an array of structures with the following timing and scaling information about each waveform: </p><p>- **relativeInitialX**—the time (in seconds) from the trigger to the first sample in the fetched waveform</p><p>- **absoluteInitialX**—timestamp (in seconds) of the first fetched sample. This timestamp is comparable between records and acquisitions; devices that do not support this parameter use 0 for this output.</p><p>- **xIncrement**—the time between points in the acquired waveform in seconds</p><p>- **actualSamples**—the actual number of samples fetched and placed in the waveform array</p><p>- **gain**—the gain factor of the given channel; useful for scaling binary data with the following formula:</p><p>voltage = binary data × gain factor + offset</p><p>- **offset**—the offset factor of the given channel; useful for scaling binary data with the following formula: </p><p>voltage = binary data × gain factor + offset </p><p>Call niScope_ActualNumWfms to determine the size of this array.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_AddWaveformProcessing**
## **C Function Prototype**
ViStatus niScope\_AddWaveformProcessing (ViSession vi, ViConstString channelList, ViInt32 measFunction);
## **Purpose**
Adds one measurement to the list of processing steps that are completed before the measurement. The processing is added on a per channel basis, and the processing measurements are completed in the same order they are registered. All measurement library parameters—the attributes starting with NISCOPE\_ATTR\_MEAS—are cached at the time of registering the processing, and this set of parameters is used during the processing step. The processing measurements are streamed, so the result of the first processing step is used as the input for the next step. The processing is done before any other measurements. 
## **Related topics:**
- Array Measurements in NI-SCOPE
- Scalar Measurements in NI-SCOPE
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|measFunction|ViInt32|The array measurement to add.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ClearWaveformMeasurementStats** 
## **C Function Prototype**
ViStatus niScope\_ClearWaveformMeasurementStats (ViSession vi, ViConstString channelList, ViInt32 clearableMeasurementFunction);
## **Purpose**
Clears the waveform stats on the channel and measurement you specify. If you want to clear all of the measurements, use NISCOPE\_VAL\_ALL\_MEASUREMENTS in the **clearableMeasurementFunction** parameter. 

Every time a measurement is called, the statistics information is updated, including the min, max, mean, standard deviation, and number of updates. This information is fetched with niScope_FetchMeasurementStats. The multi-acquisition array measurements are also cleared with this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|clearableMeasurementFunction|ViInt32|The scalar measurement or array measurement to clear the stats for.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ClearWaveformProcessing**
## **C Function Prototype**
ViStatus niScope\_ClearWaveformProcessing (ViSession vi, ViConstString channelList);
## **Purpose**
Clears the list of processing steps assigned to the given channel. The processing is added using the niScope_AddWaveformProcessing function, where the processing steps are completed in the same order in which they are registered. The processing measurements are streamed, so the result of the first processing step is used as the input for the next step. The processing is also done before any other measurements. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_FetchArrayMeasurement**
## **C Function Prototype**
ViStatus niScope\_FetchArrayMeasurement (ViSession vi, ViConstString channelList, ViReal64 timeout, ViInt32 arrayMeasFunction, ViInt32 measWfmSize, ViReal64\* measWfm, struct niScope\_wfmInfo\* wfmInfo;
## **Purpose**
Obtains a waveform from the digitizer and returns the specified measurement array. This function may return multiple waveforms depending on the number of channels, the acquisition type, and the number of records you specify. 

|![](notes.png)|**Note**  Some functionality, such as time stamping, is not supported in all digitizers. Refer to Features Supported by Device) for more information. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|timeout|ViReal64|The time to wait in seconds for data to be acquired; using 0 for this parameter tells NI-SCOPE to fetch whatever is currently available. Using -1 for this parameter implies infinite timeout.|
|arrayMeasFunction|ViInt32|The array measurement to perform.|
|measWfmSize|ViInt32|The maximum number of samples returned in the measurement waveform array for each waveform measurement. Use niScope_ActualMeasWfmSize to determine the number of available samples. |

|!Note|**Note**  Use the attribute NISCOPE_ATTR_FETCH_MEAS_NUM_SAMPLES to set the number of samples to fetch when performing a measurement. For more information about when to use this attribute, refer to the NI KnowledgeBase.|
| :- | :- |

||||
| :- | :- | :- |
|*Output*|||
|Name|Type|Description|
|measWfm|ViReal64\*|<p>Returns an array whose length is the number of waveforms times **measWfmSize**; call niScope_ActualNumWfms to determine the number of waveforms; call niScope_ActualMeasWfmSize to determine the size of each waveform. </p><p>NI-SCOPE returns this data sequentially, so all record 0 waveforms are first. For example, with channel list of 0, 1, you would have the following index values:</p><p>index 0 = record 0, channel 0</p><p>index *x* = record 0, channel 1</p><p>index 2*x* = record 1, channel 0</p><p>index 3*x* = record 1, channel 1</p><p>Where *x* = the record length</p>|
|wfmInfo|struct niScope\_ wfmInfo\*|<p>Returns an array of structures with the following timing and scaling information about each waveform: </p><p>- **relativeInitialX**—the time (in seconds) from the trigger to the first sample in the fetched waveform</p><p>- **absoluteInitialX**—timestamp (in seconds) of the first fetched sample. This timestamp is comparable between records and acquisitions; devices that do not support this parameter use 0 for this output.</p><p>- **xIncrement**—the time between points in the acquired waveform in seconds</p><p>- **actualSamples**—the actual number of samples fetched and placed in the waveform array</p><p>- **gain**—the gain factor of the given channel; useful for scaling binary data with the following formula:</p><p>voltage = binary data × gain factor + offset</p><p>- **offset**—the offset factor of the given channel; useful for scaling binary data with the following formula: </p><p>voltage = binary data × gain factor + offset </p><p>Call niScope_ActualNumWfms to determine the size of this array.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_FetchMeasurement**
## **C Function Prototype**
ViStatus niScope\_FetchMeasurement (ViSession vi, ViConstString channelList, ViReal64 timeout, ViInt32 scalarMeasFunction, ViReal64\* result);
## **Purpose**
Fetches a waveform from the digitizer and performs the specified waveform measurement. Refer to Using Fetch Functions for more information. 

Many of the measurements use the low, mid, and high reference levels. You configure the low, mid, and high references by using NISCOPE_ATTR_MEAS_CHAN_LOW_REF_LEVEL, NISCOPE_ATTR_MEAS_CHAN_MID_REF_LEVEL, and NISCOPE_ATTR_MEAS_CHAN_HIGH_REF_LEVEL to set each channel differently. 
## **Related topics:**
- Making Waveform Measurements
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|timeout|ViReal64|The time to wait in seconds for data to be acquired; using 0 for this parameter tells NI-SCOPE to fetch whatever is currently available. Using -1 for this parameter implies infinite timeout.|
|scalarMeasFunction|ViInt32|The scalar measurement to be performed.|
|*Output*|||
|Name|Type|Description|
|result|ViReal64\*|Contains an array of all measurements acquired; call niScope_ActualNumWfms to determine the array length.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_FetchMeasurementStats**
## **C Function Prototype**
ViStatus niScope\_FetchMeasurementStats (ViSession vi, ViConstString channelList, ViReal64 timeout, ViInt32 scalarMeasFunction, ViReal64\* result, ViReal64\* mean, ViReal64\* stdev, ViReal64\* min, ViReal64\* max, ViInt32\*numInStats);
## **Purpose**
Obtains a waveform measurement and returns the measurement value. This function may return multiple statistical results depending on the number of channels, the acquisition type, and the number of records you specify. 

You specify a particular measurement type, such as rise time, frequency, or voltage peak-to-peak. The waveform on which the digitizer calculates the waveform measurement is from an acquisition that you previously initiated. The statistics for the specified measurement function are returned, where the statistics are updated once every acquisition when the specified measurement is fetched by any of the Fetch Measurement functions. If a Fetch Measurement function has not been called, this function fetches the data on which to perform the measurement. The statistics are cleared by calling niScope_ClearWaveformMeasurementStats. Refer to Using Fetch Functions for more information on incorporating fetch functions in your application. 

Many of the measurements use the low, mid, and high reference levels. You configure the low, mid, and high references with NISCOPE_ATTR_MEAS_CHAN_LOW_REF_LEVEL, NISCOPE_ATTR_MEAS_CHAN_MID_REF_LEVEL, and NISCOPE_ATTR_MEAS_CHAN_HIGH_REF_LEVEL to set each channel differently. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|timeout|ViReal64|The time to wait in seconds for data to be acquired; using 0 for this parameter tells NI-SCOPE to fetch whatever is currently available. Using -1 for this parameter implies infinite timeout.|
|scalarMeasFunction|ViInt32|The scalar measurement to be performed on each fetched waveform.|
|*Output*|||
|Name|Type|Description|
|result|ViReal64\*|Returns the resulting measurement|
|mean|ViReal64\*|Returns the mean scalar value, which is obtained by averaging each niScope\_FetchMeasurementStats call.|
|stdev|ViReal64\*|Returns the standard deviation of the most recent **numInStats** measurements.|
|min|ViReal64\*|Returns the smallest scalar value acquired (the minimum of the **numInStats** measurements).|
|max|ViReal64\*|Returns the largest scalar value acquired (the maximum of the **numInStats** measurements).|
|numInStats|ViInt32\*|Returns the number of times niScope\_FetchMeasurementStats has been called.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ReadMeasurement**
## **C Function Prototype**
ViStatus\_VI\_FUNC niScope\_ReadMeasurement (ViSession vi, ViConstString channelList, ViReal64 timeout, ViInt32 scalarMeasFunction, ViReal64\* result); 
## **Purpose**
Initiates an acquisition, waits for it to complete, and performs the specified waveform measurement for a single channel and record or for multiple channels and records.

Refer to Using Fetch Functions for more information. 

Many of the measurements use the low, mid, and high reference levels. You configure the low, mid, and high references by using NISCOPE_ATTR_MEAS_CHAN_LOW_REF_LEVEL, NISCOPE_ATTR_MEAS_CHAN_MID_REF_LEVEL, and NISCOPE_ATTR_MEAS_CHAN_HIGH_REF_LEVEL to set each channel differently.
## **Related topics:**
- Making Waveform Measurements
- Acquisition Functions
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|timeout|ViReal64|The time to wait in seconds for data to be acquired; using 0 for this parameter tells NI-SCOPE to fetch whatever is currently available. Using -1 for this parameter implies infinite timeout.|
|scalarMeasFunction|ViInt32|The scalar measurement to be performed|
|*Output*|||
|Name|Type|Description|
|result|ViReal64\*|Contains an array of all measurements acquired. Call niScope_ActualNumWfms to determine the array length.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalSelfCalibrate**
## **C Function Prototype**
ViStatus niScope\_CalSelfCalibrate (ViSession sessionHandle, ViConstString channelList, ViInt32 option);
## **Purpose**
Self-calibrates most NI digitizers, including all SMC-based devices. To verify that your digitizer supports self-calibration, refer to Features Supported by Device. 

For SMC-based digitizers, if the self-calibration is performed successfully in a regular session, the calibration constants are immediately stored in the self-calibration area of the EEPROM. If the self-calibration is performed in an external calibration session, the calibration constants take effect immediately for the duration of the session. However, they are not stored in the EEPROM until niScope_CalEnd is called with **action** set to NISCOPE\_VAL\_ACTION\_STORE and no errors occur.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channelList|ViConstString|The channel to configure. For more information, refer to Channel String Syntax.|
|option|ViInt32|The calibration option. Use VI\_NULL for a normal self-calibration operation or NISCOPE\_VAL\_CAL\_RESTORE\_EXTERNAL\_CALIBRATION to restore the previous calibration.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalAdjustAccessoryGainAndOffset**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalAdjustAccessoryGainAndOffset ( ViSession sessionHandle, ViConstString channelName, ViReal64 positiveFS, ViReal64 ground, ViReal64 negativeFS ); 
## **Purpose**
For the NI 5900, this function externally calibrates the gain and offset. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle returned by niScope_CalStart.|
|channelName|ViConstString|The string name of the channel to calibrate. For more information, refer to Channel String Syntax.|
|positiveFS|ViReal64|This value is calculated during the external calibration procedure.|
|ground|ViReal64|This value is calculated during the external calibration procedure. |
|negativeFS|ViReal64|This value is calculated during the external calibration procedure.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalAdjustCompensationAttenuator**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalAdjustCompensationAttenuator (ViSession sessionHandle, ViConstString channelName, ViReal64 range); 
## **Purpose**
For the NI 5132/5133, this function externally calibrates the compensation attenuator. Refer to the *NI 5132/5133 Calibration Procedure* for more information. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle you obtain from niScope_CalStart.|
|channelName|ViConstString|The string name of the channel to calibrate. For more information, refer to Channel String Syntax.|
|range|ViReal64|The voltage range to calibrate.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalAdjustDCM**
## **C Function Prototype**
ViStatus niScope\_CalAdjustDCM (ViSession sessionHandle, ViConstString channelName, ViReal64 stimulusFreq); 
## **Purpose**
For the NI 5104/5105 digitizer, calibrates the external clock digital clock managers (DCMs). DCM calibration ensures that data can be sampled at the correct time in the clock period. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle you obtain from niScope_CalStart.|
|channelName|ViConstString|This parameter is ignored.|
|stimulusFreq|ViReal64|<p>The external stimulus applied to the digitizer. </p><p>Default value: 0</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalAdjustFrequencyResponse**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalAdjustFrequencyResponse ( ViSession sessionHandle, ViConstString channelName, ViReal64 range, ViReal64 stimulusFreq, ViReal64 stimulusAmp ); 
## **Purpose**
For the NI 5622, calibrates the frequency response of the device. The function is called multiple times, one for each frequency point in the sweep. The user must supply the stimulus frequency (in hertz) and stimulus amplitude (in volts) of the input signal. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle returned by niScope_CalStart.|
|channelName|ViConstString|The string name of the channel to calibrate. For more information, refer to Channel String Syntax.|
|range|ViReal64|The voltage range to calibrate.|
|stimulusFreq|ViReal64|The frequency of the external stimulus applied to the digitizer.|
|stimulus|ViReal64|The peak voltage of the signal applied to the digitizer.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalAdjustOffsetRange**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalAdjustOffsetRange ( ViSession sessionHandle, ViConstString channelName, ViReal64 range, ViReal64 stimulus ); 
## **Purpose**
For the NI 5132/5133, this function externally calibrates the vertical offset. Refer to the *NI 5132/5133 Calibration Procedure* for the appropriate stimulus voltages. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle you obtain from niScope_CalStart.|
|channelName|ViConstString|The string name of the channel to calibrate. For more information, refer to Channel String Syntax.|
|range|ViReal64|The voltage range to calibrate.|
|stimulus|ViReal64|The peak voltage of the applied signal.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalAdjustRange**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalAdjustRange (ViSession sessionHandle, ViConstString channelName, ViReal64 range, ViReal64 stimulus); 
## **Purpose**

|![](notes.png)|**Note**   Use this function only when following the device calibration procedure.|
| :- | :- |
Before calling this function, connect an accurate DC reference voltage to one of the digitizer's channels. Use the function parameters to indicate the voltage and channel.

- SMC-Based Digitizers 

For SMC-based digitizers, this function calibrates the range (that is, gain) accuracy of the entire device using the specified channel. The function must be called twice in the same session with two different **stimulus** values. The stimulus values should be several volts apart, but within ±4 V; the recommended values are +4.0 V and 0.0 V. The two calls should use the same channel—it is not necessary to repeat the procedure on the remaining channel. This function adjusts the gain and range calibration constants so that the digitizer reads exactly the correct difference between the two stimulus voltages. This calibrates the onboard voltage reference against the external voltage reference. Calibrating with a voltage difference instead of a single reading eliminates any error due to offset.

The new calibration constants for the digitizer take effect immediately for the duration of the external calibration session. The constants are written to the EEPROM if you call niScope_CalEnd with no errors and with **action** set to NISCOPE\_VAL\_ACTION\_STORE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle you obtain from niScope_CalStart.|
|channelName|ViConstString|The string name of the channel to calibrate. For more information, refer to Channel String Syntax|
|range|ViReal64|The voltage range to calibrate.|
|stimulus|ViReal64|The peak voltage of the applied signal.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalAdjustVCXO**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalAdjustVCXO (ViSession sessionHandle, ViReal64 stimulusFreq); 
## **Purpose**

|![](notes.png)|**Note**   Use this function only when following the device calibration procedure.|
| :- | :- |
For SMC-based digitizers, this function calibrates the sample rate of the digitizer. The function adjusts the frequency of the oscillator (VCXO) that serves as the digitizer's onboard sample rate timebase. Check the calibration procedure specific to your device and set the value of the **stimulusFreq** parameter. Before calling this function, connect an accurate, stable reference signal to channel 0. (The channel used is not configurable.) The function adjusts frequency calibration constants until the digitizer exactly measures the frequency of the reference signal. The new calibration constants take effect immediately for the duration of the external calibration session. The constants are written to the EEPROM if you call niScope CalEnd with no errors and with **action** set to NISCOPE\_VAL\_CAL\_ACTION\_STORE. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle you obtain from niScope_CalStart.|
|stimulusFreq|ViReal64|The frequency of the reference clock present on channel 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalChangePassword**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalChangePassword (ViSession sessionHandle, ViConstString oldPassword, ViConstString newPassword); 
## **Purpose**
Verifies the **old password** against the one stored in the EEPROM. If the two match, the function stores the **new password** in the EEPROM. The password is stored as four characters, but shorter strings are acceptable. For most digitizers, the default password is the empty string (" "). For SMC-based digitizers, the default password is "NI". If you forget your password, call National Instruments for assistance. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle you obtain from niScope_CalStart.|
|oldPassword|ViConstString |The previous password is verified against what is stored in the EEPROM.|
|newPassword|ViConstString |The new password that is written to the EEPROM.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalEnd**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalEnd ( ViSession sessionHandle, ViInt32 action ); 
## **Purpose**
Closes an external calibration session. If **action** is set to NISCOPE\_VAL\_ACTION\_ABORT, the session is closed and the new calibration constants are lost. Some devices may write to the EEPROM during calibration, in which case the Abort Calibration action restores the EEPROM to its original state. It is, therefore, very important to call niScope\_CalEnd each time niScope_CalStart is called, even if an error occurs during calibration.

If **action** is set to NISCOPE\_VAL\_ACTION\_STORE, the new calibration constants are stored in the EEPROM. For most digitizers, the current system date and the incremented calibration count are also stored; for SMC-based digitizers, the current system date and onboard temperature are stored.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle returned by niScope_CalStart.|
|action|ViInt32|NISCOPE\_VAL\_CAL\_ACTION\_STORE or<br>NISCOPE\_VAL\_CAL\_ACTION\_ABORT|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalFetchCount**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalFetchCount ( ViSession sessionHandle, ViInt32 whichOne, ViInt32\* calibrationCount );
## **Purpose**
Returns the calibration count, which is the number of times the device has been calibrated.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle you obtain from niScope_CalStart or niScope_init.|
|whichOne|ViInt32|Which type of calibration count to store: self-calibration or external calibration count.|
|*Output*|||
|Name|Type|Description|
|calibrationCount|ViInt32\*|The number of calibrations performed on this device.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalFetchDate**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalFetchDate (ViSession sessionHandle, ViInt32 whichOne, ViInt32\* year, ViInt32\* month, ViInt32\* day); 
## **Purpose**
Returns the last self-calibration, external calibration, or manufacture date. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle you obtain from niScope_CalStart or niScope_init.|
|whichOne|ViInt32|The type of calibration for which the information is stored: self-calibration, external calibration, or manufacture date.|
|*Output*|||
|Name|Type|Description|
|year|ViInt32\*|The year of the last calibration, such as 2003.|
|month|ViInt32\*|The month of the last calibration (1–12).|
|day|ViInt32\*|The day of the last calibration (1–31).|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalFetchMiscInfo**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalFetchMiscInfo ( ViSession sessionHandle, ViChar\* miscInfo );
## **Purpose**
Returns the miscellaneous information stored in the EEPROM using niScope_CalStoreMiscInfo. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle you obtain from niScope_CalStart or niScope_init.|
|*Output*|||
|Name|Type|Description|
|miscInfo|ViChar\*|4 characters stored in the EEPROM.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalFetchTemperature**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalFetchTemperature (ViSession sessionHandle, ViInt32 whichOne, ViReal64\* temperature); 
## **Purpose**
For SMC-based digitizers, returns the onboard temperature of the digitizer at the time of the last self-calibration or external calibration, in degrees Celsius. The temperature returned by this function is an onboard temperature read from a sensor on the surface of the digitizer. This temperature should not be confused with the environmental temperature of the digitizer's surroundings. During operation, the onboard temperature is normally higher than the environmental temperature. 

Temperature-sensitive parameters are calibrated during self-calibration. Therefore, the self-calibration temperature is usually the more important one to read. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle you obtain from niScope_CalStart.|
|whichOne|ViInt32|<p>Defined Values </p><p>NISCOPE\_VAL\_CAL\_SELF</p><p>NISCOPE\_VAL\_CAL\_EXTERNAL</p>|
|*Output*|||
|Name|Type|Description|
|temperature|ViReal64\*|The returned temperature of last calibration, in °C.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalMeasureRISDistribution**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalMeasureRISDistribution (ViSession sessionHandle, ViConstString channelName, ViInt32 maxTime, ViReal64\* minBinPercent, ViInt32 distributionSize, ViInt32\* distribution); 
## **Purpose**
Calls niScope_Read 2,000 times to take an acquisition from the specified channel and retrieve the initial X value, which includes the time-to-digital (TDC) conversion. The TDC should be a uniform distribution between two sample points because triggers should occur randomly. To test this distribution, the distribution of initial X values is created. The percentage of triggers in the smallest bin of this distribution is returned for comparison to a specification to determine if RIS is operating correctly. The **distribution** parameter must be declared as an array of **distributionSize** to return the distribution. Optionally, setting **distribution** to VI\_NULL specifies that the distribution is not returned.
## **Related topics:**
- Equivalent-Time Sampling and Random Interleaved Sampling
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle you obtain from niScope_CalStart or niScope_init.|
|channelName|ViConstString|The name of the channel to calibrate. For more information, refer to Channel String Syntax.|
|maxTime|ViInt32|The maximum time in ms for each acquisition. |
|minBinPercent|ViReal64\*|The percentage (0–1) of triggers in the least full bin.|
|*Output*|||
|Name|Type|Description|
|distributionSize|ViInt32|The number of bins for distribution.|
|distribution|ViInt32\*|The array for distribution; use VI\_NULL for do not return.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalSetAccessorySource**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalSetAccessorySource ( ViSession sessionHandle, ViConstString channelName, ViInt32 calSource ); 
## **Purpose**
For the NI 5900, this function sets the calibration source for the device. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle returned by niScope_CalStart.|
|channelName|ViConstString|The string name of the channel to calibrate. For more information, refer to Channel String Syntax.|
|calSource|ViInt32|The calibration signal souce. |

|**Defined Values**|
| :- |
|NISCOPE\_VAL\_CAL\_SOURCE\_GROUND|
|NISCOPE\_VAL\_CAL\_SOURCE\_POSITIVEFS|
|NISCOPE\_VAL\_CAL\_SOURCE\_NEGATIVEFS|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalStart**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalStart(ViRsrc resourceName, ViConstString password, ViSession\* sessionHandle);
## **Purpose**
Opens an external calibration session and produces a calibration session handle that is required by the external calibration functions. All other calibration functions, such as verification and fetch VIs, work with both a calibration session and a session handle obtained from niScope_init. Acceptable session handles are documented for each function in the calibration procedure documents.

By default, the calibration password for the SMC-based digitizers is "NI". The password is stored in the EEPROM as an array of four characters. Nonprintable characters are allowed, but the array is padded with NULLs after the first NULL is found. This padding allows strings of less than four characters to be valid passwords. The password is verified against the password stored in the EEPROM. You can change the password from the default by calling niScope_CalChangePassword. 

Only one session handle can be obtained at a time, and every session started with niScope\_CalStart must be closed by calling niScope_CalEnd. If you fail to close the session, you must unload the niScope\_32.dll by closing your application or application development environment (ADE) before you can open another session. 

If an error occurs during calibration, call niScope_errorHandler to get the error message text. You can call niScope_CalEnd with **action** set to NISCOPE\_VAL\_CAL\_ACTION\_ABORT to end the session without updating the EEPROM. For SMC-based digitizers, the EEPROM is also not updated if an error occurs.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|ViRsrc|The device number assigned by Measurement & Automation Explorer (MAX).|
|password|ViConstString|The password you use, which is verified against the password stored in the EEPROM.|
|*Output*|||
|Name|Type|Description|
|sessionHandle|ViSession\*|The returned session handle.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CalStoreMiscInfo**
## **C Function Prototype**
ViStatus \_VI\_FUNC niScope\_CalStoreMiscInfo (ViSession sessionHandle, ViConstString miscInfo); 
## **Purpose**
Stores miscellaneous information in the EEPROM. For example, you can store an operator ID for the person or company performing a calibration. 

Four characters are stored in the EEPROM, and nonprintable characters are valid. However, NULL is treated as an end-of-string marker, and all characters following the first NULL are also set to NULL. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|sessionHandle|ViSession|The session handle you obtain from niScope_CalStart or niScope_init.|
|miscInfo|ViConstString|Pointer to 4 characters stored in the EEPROM; can be less than four if NULL terminated.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ResetDevice**
## **C Function Prototype**
ViStatus niScope\_ResetDevice (ViSession vi);
## **Purpose**
Performs a hard reset of the device. Acquisition stops, all routes are released, RTSI and PFI lines are tristated, hardware is configured to its default state, and all session attributes are reset to their default state.
## **Related topics:**
- Thermal Shutdown
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_Disable**
## **C Function Prototype**
ViStatus niScope\_Disable (ViSession vi);
## **Purpose**
Aborts any current operation, opens data channel relays, and releases RTSI and PFI lines. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ProbeCompensationSignalStart**
## **C Function Prototype**
ViStatus niScope\_ProbeCompensationSignalStart (ViSession vi);
## **Purpose**
Generates a 1 kHz square wave signal for probe compensation.

Most oscilloscopes output the probe compensation signal on PFI 1.

The following oscilloscopes output the probe compensation signal in unique locations.

|**Device**|**Output Location**|**Notes**|
| :-: | :-: | :-: |
|PXIe5110<br>PXIe5111<br>PXIe5113|Probe compensation terminal|The signal at this terminal is enabled by default.|
|PXIe5163<br>PXIe5164|SMB PFI 0|Though the PFI 0 line is also available from the AUX 0 MHDMR connector of these oscilloscopes, the probe compesation signal is available only from SMB PFI 0.|


|![](notes.png)|**Note**  Some features are not supported by all digitizers. Refer to Features Supported by Device) for more information.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ProbeCompensationSignalStop**
## **C Function Prototype**
ViStatus niScope\_ProbeCompensationSignalStop (ViSession vi);
## **Purpose**
Disables the 1 kHz square wave signal for probe compensation.

|![](notes.png)|**Note**  Some features are not supported by all digitizers. Refer to Features Supported by Device) for more information.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_IsDeviceReady**
## **C Function Prototype**
ViStatus niScope\_IsDeviceReady (ViRsrc resourceName, ViConstString channelList, ViBoolean\* deviceReady);
## **Purpose**
Call this function to determine whether the device is ready for use or the device is still undergoing initialization. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|ViRsrc|<p>**resourceName** specifies the resource name of the device to initialize. </p><p><h3>**resourceName Examples**</h3></p>|

|**Example #**|**Device Type**|**Syntax**|**Variable**|
| :-: | :-: | :-: | :-: |
|1|NI-DAQmx device|*myDAQmxDevice*|(*myDAQmxDevice* = device name)|
|2|NI-DAQmx device|DAQ::*myDAQmxDevice*|(*myDAQmxDevice* = device name)|
|3|NI-DAQmx device|DAQ::*2*|(*2* = device name)|
|4|IVI logical name or IVI virtual name|*myLogicalName*|(*myLogicalName* = name)|

|||<p>For NI-DAQmx devices, the syntax is just the device name specified in MAX, as shown in Example 1. Typical default names for NI-DAQmx devices in MAX are Dev1 or PXI1Slot1. You can rename an NI-DAQmx device by right-clicking on the name in MAX and entering a new name.</p><p>An alternate syntax for NI-DAQmx devices consists of DAQ::*NI-DAQmx device name*, as shown in Example 2. This naming convention allows for the use of an NI-DAQmx device in an application that was originally designed for a Traditional NI-DAQ device. For example, if the application expects DAQ::1, you can rename the NI-DAQmx device to 1 in MAX and pass in DAQ::1 for the resource name, as shown in Example 3.</p><p>If you use the DAQ::*n* syntax and an NI-DAQmx device name already exists with that same name, the NI-DAQmx device is matched first.</p><p>You can also pass in the name of an IVI logical name or an IVI virtual name configured with the IVI Configuration utility, as shown in Example 4. A logical name identifies a particular virtual instrument. A virtual name identifies a specific device and specifies the initial settings for the session.</p>|
| :- | :- | :- |

|![](notes.png)|**Note**  NI-DAQmx device names are not case-sensitive. However, all IVI names, such as logical names, are case-sensitive. If you use logical names, driver session names, or virtual names in your program, you must make sure that the name you use matches the name in the IVI Configuration Store file exactly, without any variations in the case of the characters.|
| :- | :- |

||||
| :- | :- | :- |
|channelList|ViConstString|Use only "" or a null pointer. If you specify a channel, NI-SCOPE will return an error.|
|*Output*|||
|Name|Type|Description|
|deviceReady|ViBoolean\*|Returns True if the device is ready to use, or False if the device is still initializing. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_reset**
## **C Function Prototype**
ViStatus niScope\_reset (ViSession vi);
## **Purpose**
Stops the acquisition, releases routes, and all session attributes are reset to their default states. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ResetWithDefaults**
## **C Function Prototype**
ViStatus niScope\_Reset\_With\_Defaults (ViSession vi);
## **Purpose**
Performs a software reset of the device, returning it to the default state and applying any initial default settings from the IVI Configuration Store. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_revision\_query**
## **C Function Prototype**
ViStatus niScope\_revision\_query (ViSession vi, ViChar driverRev[IVI\_MAX\_MESSAGE\_BUF\_SIZE], ViChar instrRev[IVI\_MAX\_MESSAGE\_BUF\_SIZE]);
## **Purpose**
Returns the revision numbers of the instrument driver and instrument firmware. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|driverRev|ViChar[]|Returns the instrument driver software revision numbers in the form of a string; you must pass a ViChar array at least IVI\_MAX\_MESSAGE\_BUF\_SIZE bytes in length.|
|instrRev|ViChar[]|Returns the instrument firmware revision numbers in the form of a string; you must pass a ViChar array at least IVI\_MAX\_MESSAGE\_BUF\_SIZE bytes in length.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_self\_test**
## **C Function Prototype**
ViStatus niScope\_self\_test (ViSession vi, ViInt16\* selfTestResult, ViChar selfTestMessage[IVI\_MAX\_MESSAGE\_BUF\_SIZE]);
## **Purpose**
Runs the instrument self-test routine and returns the test result(s). 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|selfTestResult|ViInt16\*|<p>This control contains the value returned from the instrument self-test. </p><p>**Self-Test Code Description**</p><p>0—Self-test passed </p><p>1—Self-test failed</p>|
|selfTestMessage|ViChar[]|Returns the self-test response string from the instrument. Refer to the device-specific help topics for an explanation of the string contents; you must pass a ViChar array at least IVI\_MAX\_MESSAGE\_BUF\_SIZE bytes in length.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetStreamEndpointHandle**
ViStatus niScope\_GetStreamEndpointHandle (ViSession vi, ViConstString Stream\_Name, ViUInt32 \*Writer\_Handle);
## **Purpose**
Returns a writer endpoint that can be used with NI-P2P to configure a peer-to-peer stream with a digitizer endpoint. 
## **Related topics:**
- Peer-to-Peer Streaming
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|Stream\_Name|ViConstString|The stream endpoint FIFO to configure. Refer to the device-specific documentation for peer-to-peer streaming in the *High-Speed Digitizers Help* for more information. |
|*Output*|||
|Name|Type|Description|
|Writer\_Handle|ViUInt32|Returns a reference to a peer-to-peer writer FIFO that can be used to create a peer-to-peer streaming session. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CableSenseSignalStart**
## **C Function Prototype**
ViStatus niScope\_CableSenseSignalStart (ViSession Instrument\_Handle);
## **Purpose**
Generates the CableSense signal on all channels of an oscilloscope for which the signal is enabled, as configured by the NISCOPE_ATTR_CABLE_SENSE_MODE attribute.

|![](notes.png)|**Note**  The input impedance of the channel(s) to convey the CableSense signal must be set to 50 Ω.|
| :- | :- |
You can call this function only during an acquisition. If you call this function while your oscilloscope is not acquiring, NISCOPE generates an error.
### **Supported Devices**
- PXIe-5110
- PXIe-5111
- PXIe-5113
- PXIe-5160
- PXIe-5162
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_CableSenseSignalStop**
## **C Function Prototype**
ViStatus niScope\_CableSenseSignalStop (ViSession Instrument\_Handle);
## **Purpose**
Disables the CableSense signal on all channels of an oscilloscope for which the signal is enabled.
### **Supported Devices**
- PXIe-5110
- PXIe-5111
- PXIe-5113
- PXIe-5160
- PXIe-5162
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_errorHandler** 
## **C Function Prototype**
ViStatus niScope\_errorHandler (ViSession vi, ViInt32 errorCode, ViChar errorSource[MAX\_FUNCTION\_NAME\_SIZE], ViChar errorDescription[MAX\_ERROR\_DESCRIPTION]);
## **Purpose**
Takes the error code returned by NI-SCOPE functions and returns the interpretation as a user-readable string. 

|![](notes.png)|**Note**  You can pass VI\_NULL as the instrument handle, which is useful to interpret errors after niScope\_init has failed.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|errorCode|ViStatus|The error code that is returned from any of the instrument driver functions.|
|errorSource[]|ViChar|<p>Specifies the function in which the error occurred. You can pass in a string no longer than MAX\_FUNCTION\_NAME\_SIZE. If you pass in a valid string, this source is included in the **errorDescription** string. For example: </p><p>"Error <**errorCode**> at <**errorSource**>"</p><p>If you pass in NULL or an empty string, this parameter is ignored.</p>|
|*Output*|||
|Name|Type|Description|
|errorDescription[]|ViChar|Returns the interpreted error code as a user readable message string; you must pass a ViChar array at least MAX\_ERROR\_DESCRIPTION bytes in length.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetError**
## **C Function Prototype**
ViStatus niScope\_GetError (ViSession vi, ViStatus\* errorCode, ViInt32 bufferSize, ViChar[] description);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification. |
| :- | :- |
Reads an error code and message from the error queue. National Instruments digitizers do not contain an error queue. Errors are reported as they occur. Therefore, this function does not detect errors.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|errorCode|ViStatus\*|Pass the Error Code that is returned from any of the instrument driver functions.|
|*Output*|||
|Name|Type|Description|
|bufferSize|ViInt32|<p>Passes the number of bytes in the ViChar array you specify for the Description parameter. </p><p>If the error description, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **bufferSize** – 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the Buffer Size is 4, the function places "123" into the buffer and returns 7. </p><p>If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value.</p><p>If you pass 0, you can pass VI\_NULL for the **description** parameter.</p>|
|description|ViChar[]|<p>Returns the error description for the IVI session or execution thread. </p><p>If there is no description, the function returns an empty string. The buffer must contain at least as many elements as the value you specify with the Buffer Size parameter.</p><p>If you pass 0 for the **bufferSize**, you can pass VI\_NULL for this parameter.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetErrorMessage**
## **C Function Prototype**
ViStatus niScope\_GetErrorMessage (ViSession vi, ViStatus errorCode, ViInt32 bufferSize, ViChar errorMessage[]);
## **Purpose**
Returns the error code from an NI-SCOPE function as a user-readable string. Use VI\_NULL as the default instrument handle. 

You must call this function twice. For the first call, set **bufferSize** to 0 to prevent the function from populating the error message. Instead, the function returns the size of the error string. Use the returned size to create a buffer, then call the function again, passing in the new buffer and setting **bufferSize** equal to the size that was returned in the first function call. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|errorCode|ViStatus|The error code that is returned from any of the instrument driver functions.|
|bufferSize||The number of characters you specify for the **errorMessage** parameter. |
|*Output*|||
|Name|Type|Description|
|errorMessage[]|ViChar|Returns a char buffer that will be populated with the error message. It should be at least as large as the buffer size. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_LockSession** 
## **C Function Prototype**
ViStatus niScope\_LockSession (ViSession vi, ViBoolean\* callerHasLock);
## **Purpose**
Obtains a multithread lock on the instrument session. Before doing so, it waits until all other execution threads have released their locks on the instrument session. Other threads might have obtained a lock on this session in the following ways: 

- Your application called niScope\_LockSession 
- A call to the instrument driver locked the session 
- A call to the IVI engine locked the session 

After your call to niScope\_LockSession returns successfully, no other threads can access the instrument session until you call niScope_UnlockSession. Use niScope\_LockSession and niScope\_UnlockSession around a sequence of calls to instrument driver functions if you require that the instrument retain its settings through the end of the sequence. 

You can safely make nested calls to niScope\_LockSession within the same thread. To completely unlock the session, you must balance each call to niScope\_LockSession with a call to niScope\_UnlockSession. If, however, you use the **callerHasLock** in all calls to niScope\_LockSession and niScope\_UnlockSession within a function, the IVI Library locks the session only once within the function regardless of the number of calls you make to niScope\_LockSession. This allows you to call niScope\_UnlockSession just once at the end of the function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|callerHasLock|ViBoolean\*|<p>This parameter serves as a convenience. If you do not want to use this parameter, pass VI\_NULL. </p><p>Use this parameter in complex functions to keep track of whether you have obtained a lock and therefore need to unlock the session. Pass the address of a local ViBoolean variable. In the declaration of the local variable, initialize it to VI\_FALSE. Pass the address of the same local variable to any other calls you make to niScope_LockSession or niScope_UnlockSession in the same function.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_UnlockSession**
## **C Function Prototype**
ViStatus niScope\_UnlockSession (ViSession vi, ViBoolean\* callerHasLock);
## **Purpose**
Releases a lock that you acquired on an instrument session using niScope LockSession. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|callerHasLock|ViBoolean\*|<p>This parameter serves as a convenience; if you do not want to use this parameter, pass VI\_NULL. </p><p>Use this parameter in complex functions to keep track of whether you have obtained a lock and therefore need to unlock the session; pass the address of a local ViBoolean variable; in the declaration of the local variable, initialize it to VI\_FALSE; pass the address of the same local variable to any other calls you make to niScope\_LockSession or niScope\_UnlockSession in the same function.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **IVI Compliance and Obsolete Functions**
Expand this book to view the IVI compliance and obsolete functions in NI-SCOPE.
<br/>
<br/>

# **niScope\_ClearError**
## **C Function Prototype**
ViStatus niScope\_ClearError (ViSession vi);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Clears the error information for the current execution thread and the IVI session you specify. If you pass VI\_NULL for the Instrument Handle parameter, this function clears the error information only for the current execution thread.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ClearInterchangeWarnings**
## **C Function Prototype**
ViStatus niScope\_ClearInterchangeWarnings (ViSession vi);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Clears the list of current interchange warnings.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureAcquisitionRecord**
## **C Function Prototype**
ViStatus niScope\_ConfigureAcquisitionRecord (ViSession vi, ViReal64 timeperRecord, ViInt32 minNumPoints, ViReal64 acquisitionStartTime);
## **Purpose**
This function is included for compliance with the IviScope Class Specification.

Configures the most commonly configured attributes of the instrument acquisition subsystem.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|timeperRecord|ViReal64|<p>Specifies the time per record.</p><p>Units: Seconds.</p>|
|minNumPoints|ViInt32|<p>Pass the minimum number of points you require in the record for each channel. Call niScope_ActualRecordLength to obtain the actual record length used. </p><p>Valid Values: 1 – available onboard memory</p>|
|acquisitionStartTime|ViReal64|Specifies the position of the first point in the waveform record relative to the trigger event.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureChannel**
## **C Function Prototype**
ViStatus niScope\_ConfigureChannel (ViSession vi, ViConstString channel, ViReal64 range, ViReal64 offset, ViInt32 coupling, ViReal64 probeAttenuation, ViBoolean enabled);
## **Purpose**
This function is included for compliance with the IviScope Class Specification.

Configures the most commonly configured attributes of the instrument's channel subsystem.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel|ViConstString|<p>The channel to configure. For more information, refer to Channel String Syntax. </p><p>Default Value: "0"</p>|
|range|ViReal64|Specifies the voltage range for the specified channel(s).|
|offset|ViReal64|<p>Selects the DC offset added to the specified channel(s).</p><p>Default Value: 0</p>|
|coupling|ViInt32|<p>Specify how you want the digitizer to couple the input signal for the channel. </p><p><h3>**Defined Values** </h3></p><p>NISCOPE\_VAL\_AC (0)</p><p>NISCOPE\_VAL\_DC (1)</p><p>NISCOPE\_VAL\_GND (2)</p><p>A certain amount of delay is required for the coupling capacitor to charge after changing vertical coupling from DC to AC. This delay is typically:</p><p>Low Impedance Source—150 ms<br>10X Probe—1.5 s<br>100X Probe—15 s</p>|
|probeAttenuation|ViReal64|<p>Specifies the probe attenuation for the specified channel(s).</p><p>Default Value: 1.00</p><p>Valid Range: 1.00 – 100</p><p>If you have a probe with *y*X attenuation, set this parameter to *y*. For example, enter a value of 10 for a 10X probe.</p>|
|enabled|ViBoolean|<p>Specify whether to enable the digitizer to acquire data for the channel when you call niScope_InitiateAcquisition or niScope_ReadWaveform. </p><p>Default Value:<br>NISCOPE\_VAL\_TRUE (1)</p><p><h3>**Defined Values**</h3></p><p>NISCOPE\_VAL\_TRUE (1)—Acquire data on this channel<br>NISCOPE\_VAL\_FALSE (0)—Do not acquire data on this channel</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureEdgeTriggerSource**
## **C Function Prototype**
ViStatus niScope\_ConfigureEdgeTriggerSource (ViSession vi, ViConstString source, ViReal64 level, ViInt32 slope);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Sets the edge triggering attributes. An edge trigger occurs when the trigger signal specified with the source parameter passes through the voltage threshold specified with the level parameter and has the slope specified with the slope parameter.

This function affects instrument behavior only if the triggerType is NISCOPE\_VAL\_EDGE. Set the trigger type and trigger coupling before calling this function.

If the trigger source is one of the analog input channels, you must configure the vertical range, vertical offset, vertical coupling, probe attenuation, and the maximum input frequency before calling this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|level|ViReal64|The voltage threshold for the trigger. Refer to NISCOPE_ATTR_TRIGGER_LEVEL for more information.|
|level|ViReal64|The voltage threshold for the trigger. Refer to NISCOPE_ATTR_TRIGGER_LEVEL for more information.|
|slope|ViInt32|Specifies whether you want a rising edge or a falling edge to trigger the digitizer. Refer to NISCOPE_ATTR_TRIGGER_SLOPE for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureRefLevels**
## **C Function Prototype**
ViStatus niScope\_ConfigureRefLevels (ViSession vi, ViReal64 low, ViReal64 mid, ViReal64 high);
## **Purpose**
This function is included for compliance with the IviScope Class Specification.

Configures the reference levels for all channels of the digitizer. The levels may be set on a per channel basis by setting NISCOPE_ATTR_MEAS_CHAN_HIGH_REF_LEVEL, NISCOPE_ATTR_MEAS_CHAN_LOW_REF_LEVEL , and NISCOPE_ATTR_MEAS_CHAN_MID_REF_LEVEL.

This function configures the reference levels for waveform measurements. Call this function before calling niScope_FetchMeasurement to take a rise time, fall time, width negative, width positive, duty cycle negative, or duty cycle positive measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|low|ViReal64|<p>Pass the low reference you want the digitizer to use for waveform measurements.</p><p>Units: Either a percentage or voltage based on NISCOPE_ATTR_MEAS_REF_LEVEL_UNITS. A percentage is calculated with the voltage low and voltage high measurements representing 0% and 100%, respectively.</p><p>Default Value: 10.0</p>|
|mid|ViReal64|<p>Pass the mid reference you want the digitizer to use for waveform measurements.</p><p>Units: Either a percentage or voltage based on NISCOPE_ATTR_MEAS_REF_LEVEL_UNITS. A percentage is calculated with the voltage low and voltage high measurements representing 0% and 100%, respectively.</p><p>Default Value: 50.0</p>|
|high|ViReal64|<p>Pass the high reference you want the digitizer to use for waveform measurements.</p><p>Units: Either a percentage or voltage based on NISCOPE_ATTR_MEAS_REF_LEVEL_UNITS. A percentage is calculated with the voltage low and voltage high measurements representing 0% and 100%, respectively.</p><p>Default Value: 90.0</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTrigger**
## **C Function Prototype**
ViStatus niScope\_ConfigureTrigger (ViSession vi, ViInt32 triggerType, ViReal64 holdoff);
## **Purpose**

|!Note|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Configures the common attributes of the trigger subsystem.

When you use niScope_ReadWaveform, the instrument waits for a trigger. You specify the type of trigger for which the instrument waits with the Trigger Type parameter.

If the instrument requires multiple waveform acquisitions to build a complete waveform, it waits for the length of time you specify with the **holdoff** parameter to elapse since the previous trigger. The instrument then waits for the next trigger.
## **Related topics:**
- Configuring Triggers
- Coercions of Trigger Parameters
- Triggering
- NI-SCOPE Programming Flow
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|triggerType |ViInt32|Specifies the type of trigger for which the digitizer will wait.|
|holdoff |ViReal64|The length of time the digitizer waits after detecting a trigger before enabling NI-SCOPE to detect another trigger. Refer to NISCOPE_ATTR_TRIGGER_HOLDOFF for more information.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerCoupling**
## **C Function Prototype**
ViStatus niScope\_ConfigureTriggerCoupling (ViSession vi, ViInt32 coupling);
## **Purpose**

|![](notes.png)|**Note**  This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Sets the trigger coupling attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|coupling|ViInt32|<p>Specify how you want the instrument to couple the trigger signal. </p><p><h3>**Defined Values**</h3></p><p>NISCOPE\_VAL\_AC (0)</p><p>NISCOPE\_VAL\_DC (1)</p><p>NISCOPE\_VAL\_HF\_REJECT (2)</p><p>NISCOPE\_VAL\_LF\_REJECT (3) </p><p>NISCOPE\_VAL\_AC\_PLUS\_HF\_REJECT (1001)</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTriggerOutput** 
## **C Function Prototype**
ViStatus niScope\_ConfigureTriggerOutput (ViSession vi, ViInt32 triggerEvent, ViConstString triggerOutput);
## **Purpose**

|![](notes.png)|**Note**  This function is obsolete. Consider using niScope_ExportSignal instead.|
| :- | :- |
Configures the digitizer to generate a signal pulse that other digitizers can detect when configured for digital triggering. 

For NI-DAQmx devices, closing the session clears the route. However, if you want to clear the routes before closing the session, call this function again and route the NISCOPE\_VAL\_STOP\_TRIGGER\_EVENT to NISCOPE\_VAL\_NONE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|triggerEvent|ViInt32|Specifies the condition in which this device generates a digital pulse.|
|triggerOutput|ViConstString|<p>Specifies the hardware signal line on which the digital pulse is generated. </p><p>**Valid Values**</p><p>NISCOPE\_VAL\_NO\_EVENT<br>NISCOPE\_VAL\_STOP\_TRIGGER\_EVENT <br>NISCOPE\_VAL\_START\_TRIGGER\_EVENT <br>NISCOPE\_VAL\_END\_OF\_ACQUISITION\_EVENT <br>NISCOPE\_VAL\_END\_OF\_RECORD\_EVENT</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTVTriggerLineNumber**
## **C Function Prototype**
ViStatus niScope\_ConfigureTVTriggerLineNumber (ViSession vi, ViInt32 lineNumber);
## **Purpose**
This function is included for compliance with the IviScope Class Specification.

Configures the TV line upon which the instrument triggers. The line number is absolute and not relative to the field of the TV signal.

This function affects instrument behavior only if the trigger type is set to NISCOPE\_VAL\_TV\_TRIGGER and the TV trigger event is set to NISCOPE\_VAL\_TV\_EVENT\_LINE\_NUMBER. Call niScope_ConfigureTVTriggerSource to set the TV trigger event before calling this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|lineNumber|ViInt32|<p>Specify the line number of the signal you want to trigger off of. The valid ranges of the attribute depend on the signal format configured. </p><p>Default Value: 1</p>|

|**Signal Format**|**Line Numbers**|
| :-: | :-: |
|M-NTSC, 480i, 480p|1 to 525|
|BG/PAL, SECAM, 576i, 576p |1 to 625|
|720p|1 to 750|
|1080i,1080p |1 to 1,125|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ConfigureTVTriggerSource**
## **C Function Prototype**
ViStatus niScope\_ConfigureTVTriggerSource (ViSession vi, ViConstString source, ViInt32 signalFormat, ViInt32 event, ViInt32 polarity);
## **Purpose**

|![](notes.png)|**Note**  This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Configures the instrument for TV triggering. It configures the TV signal format, the event, and the signal polarity.

This function affects instrument behavior only if the trigger type is NISCOPE\_VAL\_TV\_TRIGGER. Set the trigger type and trigger coupling before calling this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|source|ViConstString|<p>Pass the source you want the digitizer to monitor for a trigger. </p><p><h3>**Defined Values** </h3></p><p>"0"—Channel 0<br>"1"—Channel 1<br>NISCOPE\_VAL\_EXTERNAL—Analog External Trigger Input</p>|
|signalFormat|ViInt32|<p>Specifies the Video/TV signal format. </p><p><h3>**Defined Values**</h3></p><p>NISCOPE\_VAL\_NTSC (1)<br>NISCOPE\_VAL\_PAL (2) <br>NISCOPE\_VAL\_SECAM (3)</p>|
|event|ViInt32|<p>Video/TV event to trigger off of.</p><p><h3>**Defined Values**</h3></p><p>NISCOPE\_VAL\_TV\_EVENT\_FIELD1 (1)—trigger on field 1 of the signal<br>NISCOPE\_VAL\_TV\_EVENT\_FIELD2 (2)—trigger on field 2 of the signal<br>NISCOPE\_VAL\_TV\_EVENT\_ANY\_FIELD (3)—trigger on the first field acquired<br>NISCOPE\_VAL\_TV\_EVENT\_ANY\_LINE (4)—trigger on the first line acquired<br>NISCOPE\_VAL\_TV\_EVENT\_LINE\_NUMBER (5)—trigger on a specific line of a video signal. Valid values vary depending on the signal format configured.</p>|
|polarity|ViInt32|<p>Specifies the polarity of the video signal to trigger off of. </p><p><h3>**Defined Values**</h3></p><p>NISCOPE\_VAL\_TV\_POSITIVE (1)<br>NISCOPE\_VAL\_TV\_NEGATIVE (2)</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_error\_message**
## **C Function Prototype**
ViStatus niScope\_error\_message (ViSession vi, ViStatus errorCode, ViChar errorMessage[IVI\_MAX\_MESSAGE\_BUF\_SIZE]);
## **Purpose**
Takes the error code returned by NI-SCOPE functions and returns the interpretation as a user-readable string. You can pass VI\_NULL as the instrument handle, which is useful to interpret errors after niScope_init has failed. 

|![](notes.png)|**Note**  This function is obsolete. Consider using niScope_GetErrorMessage instead. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|errorCode|ViStatus|The error code that is returned from any of the instrument driver functions.|
|*Output*|||
|Name|Type|Description|
|errorMessage[]|ViChar|Returns the interpreted error code as a user-readable string; you must pass a ViChar array at least IVI\_MAX\_MESSAGE\_BUF\_SIZE bytes in length.|

<br/>
<br/>

# **niScope\_error\_query**
## **C Function Prototype**
ViStatus niScope\_error\_query (ViSession vi, ViInt32\* errCode, ViChar[] errMessage);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification. |
| :- | :- |
Reads an error code and message from the error queue. National Instruments digitizers do not contain an error queue. Errors are reported as they occur. Therefore, this function does not detect errors.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|*Output*|||
|Name|Type|Description|
|errCode|ViInt32\*|Returns the error code for the session or execution thread. If you pass 0 for the Buffer Size, you can pass VI\_NULL for this parameter.|
|errMessage|ViChar[]|Formats the error code into a user-readable message string. The array must contain at least 256 elements (ViChar[256]).|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_FetchWaveform**
## **C Function Prototype**
ViStatus niScope\_FetchWaveform (ViSession vi, ViConstString channel, ViInt32 waveformSize, ViReal64[] waveform, ViInt32\* actualPoints, ViReal64\* initialX, ViReal64\* xIncrement);
## **Purpose**

|![](notes.png)|**Note**  This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Returns the waveform from a previously initiated acquisition that the digitizer acquires for the channel you specify. 

niScope_InitiateAcquisition starts an acquisition on the channels that you enable with niScope_ConfigureVertical. The digitizer acquires waveforms for the enabled channels concurrently. You use niScope_AcquisitionStatus to determine when the acquisition is complete. You must call this function separately for each enabled channel to obtain the waveforms.

You can call niScope_ReadWaveform instead of niScope_InitiateAcquisition. niScope_ReadWaveform starts an acquisition on all enabled channels, waits for the acquisition to complete, and returns the waveform for the channel you specify. Call this function to obtain the waveforms for each of the remaining channels.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel|ViConstString|<p>The channel to configure. For more information, refer to Channel String Syntax. </p><p>Default Value: "0"</p>|
|waveformSize|ViInt32|The number of elements to insert into the **waveform** array.|
|*Output*|||
|Name|Type|Description|
|waveform|ViReal64[]|<p>Returns the waveform that the digitizer acquires. </p><p>Units: volts</p><p>Notes:<br>If the digitizer cannot sample a point in the waveform, this function returns an error.</p>|
|actualPoints|ViInt32\*|Indicates the actual number of points the function placed in the **waveform** array.|
|initialX|ViReal64\*|<p>Indicates the time of the first point in the **waveform** array relative to the Reference Position. </p><p>Units: seconds</p><p>For example, if the digitizer acquires the first point in the **waveform** array 1 second before the trigger, this parameter returns the value –1.0. If the acquisition of the first point occurs at the same time as the trigger, this parameter returns the value 0.0.</p>|
|xIncrement|ViReal64\*|<p>Indicates the length of time between points in the **waveform** array. </p><p>Units: seconds</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_FetchWaveformMeasurement**
## **C Function Prototype**
ViStatus niScope\_FetchWaveformMeasurement (ViSession vi, ViConstString channel, ViInt32 measFunction, ViReal64\* measurement);
## **Purpose**

|![](notes.png)|<p>**Notes**  This function is included for compliance with the IviScope Class Specification. </p><p>You can use niScope_ReadWaveformMeasurement instead of this function. niScope_ReadWaveformMeasurement starts an acquisition on all enabled channels, waits for the acquisition to complete, obtains a waveform measurement on the specified channel, and returns the waveform for the specified channel. Call this function separately to obtain any other waveform measurements on a specific channel.</p>|
| :- | :- |
Configure the appropriate reference levels before calling this function. You can configure the low, mid, and high references by setting the following attributes:

NISCOPE_ATTR_MEAS_HIGH_REF 
NISCOPE_ATTR_MEAS_LOW_REF 
NISCOPE_ATTR_MEAS_MID_REF
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel|ViConstString|<p>The channel to configure. For more information, refer to Channel String Syntax. </p><p>Default Value: "0"</p>|
|measFunction|ViInt32|Characteristic of the acquired waveform to be measured.|
|*Output*|||
|Name|Type|Description|
|measurement|ViReal64\*|The measured value.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetChannelName**
## **C Function Prototype**
ViStatus niScope\_GetChannelName (ViSession vi, ViInt32 index, ViInt32 bufferSize, ViChar[] channelString);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Returns the channel string that is in the channel table at an index you specify. Not applicable to National Instruments digitizers.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|index|ViInt32|A 1-based index into the channel table.|
|bufferSize|ViInt32|<p>Passes the number of bytes in the ViChar array you specify for the **description** parameter. </p><p>If the error description, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies BufferSize - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the Buffer Size is 4, the function places "123" into the buffer and returns 7.</p><p>If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value.</p>|
|*Output*|||
|Name|Type|Description|
|channelString|ViChar[]|Returns the channel string that is in the channel table at the index you specify. Do not modify the contents of the channel string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetNextCoercionRecord**
## **C Function Prototype**
ViStatus niScope\_GetNextCoercionRecord (ViSession vi, ViInt32 bufferSize, ViChar[] record);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Returns the coercion information associated with the IVI session. This function retrieves and clears the oldest instance in which the instrument driver coerced a value you specified to another value.

If you set NISCOPE_ATTR_RECORD_COERCIONS to VI\_TRUE, NI-SCOPE keeps a list of all coercions it makes on ViInt32 or ViReal64 values that you pass to instrument driver functions. Use this function to retrieve information from that list.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|bufferSize|ViInt32|<p>Passes the number of bytes in the ViChar array you specify for the Description parameter. </p><p>If the error description, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **bufferSize** – 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the **bufferSize** is 4, the function places "123" into the buffer and returns 7. </p><p>If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value. </p><p>If you pass 0, you can pass VI\_NULL for the Description buffer parameter.</p>|
|*Output*|||
|Name|Type|Description|
|record|ViChar[]|Returns the next coercion record for the IVI session. If there are no coercions records, the function returns an empty string. The buffer must contain at least as many elements as the value you specify with the **bufferSize** parameter.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_GetNextInterchangeWarning**
## **C Function Prototype**
ViStatus niScope\_GetNextInterchangeWarning (ViSession vi, ViInt32 bufferSize, ViChar[] interchangeWarning);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Returns the interchangeability warnings associated with the IVI session. It retrieves and clears the oldest instance in which the class driver recorded an interchangeability warning. Interchangeability warnings indicate that using your application with a different instrument might cause different behavior. 

Use this function to retrieve interchangeability warnings. The driver performs interchangeability checking when NISCOPE_ATTR_INTERCHANGE_CHECK is set to VI\_TRUE. The function returns an empty string in the **interchangeWarning** parameter if no interchangeability warnings remain for the session.

In general, the instrument driver generates interchangeability warnings when an attribute that affects the behavior of the instrument is in a state that you did not specify.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|bufferSize|ViInt32|<p>Passes the number of bytes in the ViChar array you specify for the **Description** parameter. </p><p>If the error description, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **bufferSize**; – 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the Buffer Size is 4, the function places "123" into the buffer and returns 7.</p><p>If you pass a negative number, the function copies the value to the buffer regardless of the number of bytes in the value.</p><p>If you pass 0, you can pass VI\_NULL for the Description buffer parameter.</p>|
|*Output*|||
|Name|Type|Description|
|interchangeWarning|ViChar[]|Returns the next interchange warning for the IVI session. If there are no interchange warnings, the function returns an empty string. The buffer must contain at least as many elements as the value you specify with the **bufferSize** parameter.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_IsInvalidWfmElement**
## **C Function Prototype**
ViStatus niScope\_IsInvalidWfmElement (ViSession vi, ViReal64 elementValue, ViBoolean\* isInvalid);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Determines whether a value you pass from the waveform array is invalid. After the read and fetch waveform functions execute, each element in the waveform array contains either a voltage or a value indicating that the instrument could not sample a voltage.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|elementValue|ViReal64|Pass one of the values from the waveform array returned by the read and fetch waveform functions.|
|*Output*|||
|Name|Type|Description|
|isInvalid|ViBoolean\*|<p>Returns whether the element value is a valid voltage or a value indicating that the digitizer could not sample a voltage.</p><p>Return values:</p><p>VI\_TRUE—The element value indicates that the instrument could not sample the voltage.<br>VI\_FALSE—The element value is a valid voltage.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ReadWaveform**
## **C Function Prototype**
ViStatus niScope\_ReadWaveform (ViSession vi, ViConstString channel, ViInt32 waveformSize, ViInt32 maxtime, ViReal64[] waveform, ViInt32\* actualPoints, ViReal64\* initialX, ViReal64\* xIncrement);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Initiates an acquisition on the channels that you enable with niScope_ConfigureVertical. This function then waits for the acquisition to complete and returns the waveform for the channel you specify. Call niScope_FetchWaveform to obtain the waveforms for each of the remaining enabled channels without initiating another acquisition.

Use niScope_ActualRecordLength to determine the required size for the **waveform** array.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel|ViConstString|<p>The channel to configure. For more information, refer to Channel String Syntax. </p><p>Default Value: "0"</p>|
|waveformSize|ViInt32|The number of elements to insert into the **waveform** array.|
|maxtime|ViInt32|<p>Pass the maximum length of time in which to allow the read waveform operation to complete. </p><p>If the operation does not complete within this time interval, the function returns the **NISCOPE\_ERROR\_MAX\_TIME\_EXCEEDED** error code. When this occurs, you can call niScope_Abort to cancel the read waveform operation and return the digitizer to the idle state.</p><p>Units: milliseconds</p><p>Other Defined Values<br>NISCOPE\_VAL\_MAX\_TIME\_NONE <br>NISCOPE\_VAL\_MAX\_TIME\_INFINITE</p>|
|*Output*|||
|Name|Type|Description|
|waveform|ViReal64[]|Returns the waveform that the digitizer acquires.<br>Units: volts|
|actualPoints|ViInt32\*|Indicates the actual number of points the function placed in the **waveform** array.|
|initialX|ViReal64\*|<p>Indicates the time of the first point in the **waveform** array relative to the Reference Position. </p><p>Units: seconds</p><p>For example, if the digitizer acquires the first point in the **waveform** array 1 second before the trigger, this parameter returns the value –1.0. If the acquisition of the first point occurs at the same time as the trigger, this parameter returns the value 0.0.</p>|
|xIncrement|ViReal64\*|<p>Indicates the length of time between points in the **waveform** array. </p><p>Units: seconds</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ReadWaveformMeasurement**
## **C Function Prototype**
ViStatus niScope\_ReadWaveformMeasurement (ViSession vi, ViConstString channel, ViInt32 measFunction, ViInt32 maxTime, ViReal64\* measurement);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
Initiates a new waveform acquisition and returns a specified waveform measurement from a specific channel.

This function initiates an acquisition on the channels that you enable with the niScope_ConfigureVertical function. It then waits for the acquisition to complete, obtains a waveform measurement on the channel you specify, and returns the measurement value. You specify a particular measurement type, such as rise time, frequency, or voltage peak-to-peak. 

You can call the niScope_FetchWaveformMeasurement function separately to obtain any other waveform measurement on a specific channel without initiating another acquisition. 

You must configure the appropriate reference levels before calling this function. Configure the low, mid, and high references by calling niScope_ConfigureRefLevels or by setting the following attributes:

NISCOPE_ATTR_MEAS_HIGH_REF 
NISCOPE_ATTR_MEAS_LOW_REF 
NISCOPE_ATTR_MEAS_MID_REF
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
|channel|ViConstString|<p>The channel to configure. For more information, refer to Channel String Syntax. </p><p>Default Value: "0"</p>|
|measFunction|ViInt32|The scalar measurement to perform.|
|maxTime|ViInt32|<p>Pass the maximum length of time in which to allow the read waveform operation to complete. </p><p>If the operation does not complete within this time interval, the function returns the **NISCOPE\_ERROR\_MAX\_TIME\_EXCEEDED** error code. When this occurs, you can call niScope_Abort to cancel the read waveform operation and return the digitizer to the idle state.</p><p>Units: milliseconds</p>|
|*Output*|||
|Name|Type|Description|
|measurement|ViReal64\*|The measured value.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_ResetInterchangeCheck**
## **C Function Prototype**
ViStatus niScope\_ResetInterchangeCheck (ViSession vi);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification.|
| :- | :- |
When developing a complex test system that consists of multiple test modules, it is generally a good idea to design the test modules so that they can run in any order. To do so requires ensuring that each test module completely configures the state of each instrument it uses.

If a particular test module does not completely configure the state of an instrument, the state of the instrument depends on the configuration from a previously executed test module. 
If you execute the test modules in a different order, the behavior of the instrument and therefore the entire test module is likely to change.

This change in behavior is generally instrument-specific and represents an interchangeability problem. You can use this function to test for such cases. After you call this function, the interchangeability checking algorithms in the specific driver ignore all previous configuration operations. 
By calling this function at the beginning of a test module, you can determine whether the test module has dependencies on the operation of previously executed test modules. 

This function does not clear the interchangeability warnings from the list of previously recorded interchangeability warnings. If you want to guarantee that niScope_GetNextInterchangeWarning only returns those interchangeability warnings that are generated after calling this function, you must clear the list of interchangeability warnings.

You can clear the interchangeability warnings list by repeatedly calling niScope_GetNextInterchangeWarning until no more interchangeability warnings are returned. If you are not interested in the content of those warnings, you can call niScope_ClearInterchangeWarnings.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |

<br/>
<br/>

# **niScope\_SendSWTrigger**
## **C Function Prototype**
ViStatus niScope\_SendSWTrigger (ViSession vi);
## **Purpose**

|![](notes.png)|**Note**   This function is included for compliance with the IviScope Class Specification. Consider using niScope_SendSoftwareTriggerEdge instead.|
| :- | :- |
Sends a command to trigger the digitizer. Call this function after you call niScope_ConfigureTriggerSoftware.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|The instrument handle you obtain from niScope_init that identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|Status|ViStatus|Reports the status of this operation. To obtain a text description of the status code, call niScope_GetErrorMessage. To obtain additional information concerning the error condition, use niScope_GetError and niScope_ClearError. The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
