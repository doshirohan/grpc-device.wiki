# Configure Clock Functions
  - [**niFgen\_ConfigureReferenceClock**](#niFgen_ConfigureReferenceClock)
  - [**niFgen\_ConfigureSampleClockSource**](#niFgen_ConfigureSampleClockSource)
  - [**niFgen\_ConfigureClockMode**](#niFgen_ConfigureClockMode)
  - [**niFgen\_AdjustSampleClockRelativeDelay**](#niFgen_AdjustSampleClockRelativeDelay)
# **niFgen\_ConfigureReferenceClock**
ViStatus niFgen\_ConfigureReferenceClock (ViSession vi, ViConstString referenceClockSource, ViReal64 referenceClockFrequency);
## **Purpose**
Configures the signal generator Reference Clock source and frequency. The signal generator uses the Reference Clock to tune the Sample Clock timebase of the signal generator so that the frequency stability and accuracy of the Sample Clock timebase matches that of the Reference Clock.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|referenceClockSource|ViConstString|Specifies the source for the Reference Clock. For example, when you set this parameter to "ClkIn," the signal generator uses the signal it receives at its CLK IN front panel connector as the Reference Clock. The Reference Clock phase-locks with the signal generator Sample Clock timebase to allow the frequency stability and accuracy of the Sample Clock timebase to match that of the Reference Clock.<p></p><p>**Note:**   The following **Defined Values** are examples of possible Reference Clock sources. For a complete list of the Reference Clock sources available on your device, refer to the Routes topic for your device or the **Device Routes** tab in MAX.</p><p>**Default Value**: "None" </p><p>**Defined Values** :</p> |



|"None"|No Reference Clock|
| :- | :- |
|"PXI\_Clk"|10 MHz backplane Reference Clock|
|"ClkIn"|CLK IN front panel connector|
|"OnboardReferenceClock"|Onboard Reference Clock|
|"RTSI7"|RTSI line 7|
|"RefIn"|REF IN front panel connector|

|Name|Type|Description|
| :- | :- | :- |
|referenceClockFrequency|ViReal64|<p>The Reference Clock frequency in hertz. </p><p>**Default Value**: 10000000</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_ConfigureSampleClockSource**
ViStatus niFgen\_ConfigureSampleClockSource (ViSession vi, ViConstString sampleClockSource);
## **Purpose**
Sets the source of the Sample Clock (Update Clock) of the signal generator.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|sampleClockSource|ViConstString|Specifies the Sample Clock source the signal generator uses.<p></p><p>**Note:**   The following **Defined Values** are examples of possible Sample Clock sources. For a complete list of the Sample Clock sources available on your device, refer to the Routes topic for your device or the **Device Routes** tab in MAX.</p><p>**Default Value**: "OnboardClock"</p><p>**Defined Values:** </p> |




|"OnboardClock"|Onboard Clock|
| :- | :- |
|"ClkIn"|CLK IN front panel connector|
|"PXI\_Star"|PXI star trigger line|
|"PXI\_Trig0"|PXI trigger line 0 or RTSI line 0|
|"PXI\_Trig1"|PXI trigger line 1 or RTSI line 1|
|"PXI\_Trig2"|PXI trigger line 2 or RTSI line 2|
|"PXI\_Trig3"|PXI trigger line 3 or RTSI line 3|
|"PXI\_Trig4"|PXI trigger line 4 or RTSI line 4|
|"PXI\_Trig5"|PXI trigger line 5 or RTSI line 5|
|"PXI\_Trig6"|PXI trigger line 6 or RTSI line 6|
|"PXI\_Trig7"|PXI trigger line 7 or RTSI line 7|
|"DDC\_ClkIn"|Sample Clock from DDC connector|



## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niFgen\_ConfigureClockMode**
ViStatus niFgen\_ConfigureClockMode (ViSession vi, ViInt32 clockMode);
## **Purpose**
Selects the clock mode for the signal generator. 

Some signal generators allow you to switch the Sample Clock to High-Resolution or Automatic Sampling mode with this function.

When you select NIFGEN\_VAL\_DIVIDE\_DOWN, NI-FGEN rounds the sample rate to a frequency that can be achieved by dividing down the board clock (Sample Clock timebase). However, if you select NIFGEN\_VAL\_HIGH\_RESOLUTION, you can set the sample rate to any value. If you select NIFGEN\_VAL\_AUTOMATIC, NI-FGEN selects the clock mode based on the sample rate, using divide-down sampling when possible.

**Note:**  The signal generator must not be in the Generating state when you call this function.

You must call the niFgen_ConfigureOutputModefunction to set the **outputMode** parameter to NIFGEN\_VAL\_OUTPUT\_SEQ, NIFGEN\_VAL\_OUTPUT\_ARB, or NIFGEN\_VAL\_OUTPUT\_SCRIPT before calling this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|clockMode|ViInt32|<p>Sets the clock mode of the signal generator.</p><p></p><p>**Default Value**: NIFGEN\_VAL\_HIGH\_RESOLUTION (NI 5450, NI 5451), NIFGEN\_VAL\_DIVIDE\_DOWN (all other devices)</p><p>**Defined Values**:</p> |


|NIFGEN\_VAL\_DIVIDE\_DOWN|**Divide down sampling**—Sample rates are generated by dividing the source frequency.|
| :- | :- |
|NIFGEN\_VAL\_HIGH\_RESOLUTION|**High resolution sampling**—Sample rate is generated by a high-resolution clock source.|
|NIFGEN\_VAL\_AUTOMATIC|**Automatic Selection**—NI-FGEN selects between the divide-down and high-resolution clocking modes.|

## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niFgen\_AdjustSampleClockRelativeDelay**
ViStatus niFgen\_AdjustSampleClockRelativeDelay (ViSession vi, ViReal64 adjustmentTime);
## **Purpose**
Delays (or phase shifts) the Sample Clock, which delays the generated signal. Delaying the Sample Clock can be useful when synchronizing the output of multiple modules or when intentionally phase shifting the output relative to a fixed reference, such as the PLL Reference Clock. 

Adjustment time can be positive or negative, but it must be less than or equal to the Sample Clock period. The delay takes effect immediately after this function is called. To delay an external Sample Clock, use the NIFGEN_ATTRIBUTE_SAMPLE_CLOCK_ABSOLUTE_DELAY attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. **vi** is obtained from the niFgen_init, niFgen_InitWithOptions, or niFgen_InitializeWithChannels functions and identifies a particular instrument session.|
|adjustmentTime|ViReal64|<p>Specifies the amount of time to adjust the Sample Clock delay. </p><p>**Units**: Seconds</p><p>**Default Value**: 0</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. You can examine the status code from each call to an NI-FGEN function to determine if an error occurred. To obtain a text description of the status code, call the niFgen_error_message function. To obtain additional information about the error condition, call the niFgen_GetError function. To clear the error information from NI-FGEN, call the niFgen_ClearError function. <br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



