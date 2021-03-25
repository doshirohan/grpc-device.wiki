# Table of Contents

## [Home](https://github.com/ni/grpc-device/wiki)

**[Creating and Setting Up a gRPC Server](https://github.com/ni/grpc-device#downloading-a-release)**
  
**[Server Security Support](https://github.com/ni/grpc-device/wiki/Server-Security-Support)**

**[Creating a gRPC Client](https://github.com/ni/grpc-device/wiki/Creating-a-gRPC-Client)**

**[gRPC Client Examples](https://github.com/ni/grpc-device/wiki/gRPC-Client-Examples)**

**[Session Utilities API Reference](https://github.com/ni/grpc-device/wiki/Session-Utilities-API-Reference)**

**[Driver Documentation](https://github.com/ni/grpc-device/wiki/Driver-Documentation)**

<a href="https://github.com/ni/grpc-device/wiki/Driver-Documentation">Driver Documentation</a>

<details>
  <summary><a href="https://github.com/ni/grpc-device/wiki/C-API-Documentation">C API Docs</a></summary>
  <blockquote>
    <!--  --------------NI-SCOPE details block------------------- -->
    <details>
      <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-C-Function-Reference">NI-SCOPE</a></summary>
      <blockquote>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Setup-Functions">Setup Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Setup-Functions#niScope_init">niScope_init</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Setup-Functions#niScope_InitWithOptions">niScope_InitWithOptions</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Setup-Functions#niScope_close">niScope_close</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Setup-Functions#niScope_LockSession">niScope_LockSession</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Setup-Functions#niScope_UnlockSession">niScope_UnlockSession</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions">Configure Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_AutoSetup">niScope_AutoSetup</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureAcquisition">niScope_ConfigureAcquisition</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureHorizontalTiming">niScope_ConfigureHorizontalTiming</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureChanCharacteristics">niScope_ConfigureChanCharacteristics</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureVertical">niScope_ConfigureVertical</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ActualMeasWfmSize">niScope_ActualMeasWfmSize</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ActualNumWfms">niScope_ActualNumWfms</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ActualRecordLength">niScope_ActualRecordLength</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_SampleMode">niScope_SampleMode</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_SampleRate">niScope_SampleRate</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerDigital">niScope_ConfigureTriggerDigital</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerEdge">niScope_ConfigureTriggerEdge</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerGlitch">niScope_ConfigureTriggerGlitch</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerHysteresis">niScope_ConfigureTriggerHysteresis</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerImmediate">niScope_ConfigureTriggerImmediate</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerRunt">niScope_ConfigureTriggerRunt</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerSoftware">niScope_ConfigureTriggerSoftware</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerVideo">niScope_ConfigureTriggerVideo</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerWidth">niScope_ConfigureTriggerWidth</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureTriggerWindow">niScope_ConfigureTriggerWindow</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_SendSoftwareTriggerEdge">niScope_SendSoftwareTriggerEdge</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_AdjustSampleClockRelativeDelay">niScope_AdjustSampleClockRelativeDelay</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureClock">niScope_ConfigureClock</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ExportSignal">niScope_ExportSignal</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_GetEqualizationFilterCoefficients">niScope_GetEqualizationFilterCoefficients</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_GetFrequencyResponse">niScope_GetFrequencyResponse</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ConfigureEqualizationFilterCoefficients">niScope_ConfigureEqualizationFilterCoefficients</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ImportAttributeConfigurationFile">niScope_ImportAttributeConfigurationFile</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ExportAttributeConfigurationFile">niScope_ExportAttributeConfigurationFile</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ImportAttributeConfigurationBuffer">niScope_ImportAttributeConfigurationBuffer</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Configure-Functions#niScope_ExportAttributeConfigurationBuffer">niScope_ExportAttributeConfigurationBuffer</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions">Attribute Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_SetAttributeViInt32">niScope_SetAttributeViInt32</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_SetAttributeViInt64">niScope_SetAttributeViInt64</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_SetAttributeViReal64">niScope_SetAttributeViReal64</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_SetAttributeViString">niScope_SetAttributeViString</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_SetAttributeViBoolean">niScope_SetAttributeViBoolean</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_SetAttributeViSession">niScope_SetAttributeViSession</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_GetAttributeViInt32">niScope_GetAttributeViInt32</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_GetAttributeViInt64">niScope_GetAttributeViInt64</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_GetAttributeViReal64">niScope_GetAttributeViReal64</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_GetAttributeViString">niScope_GetAttributeViString</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_GetAttributeViBoolean">niScope_GetAttributeViBoolean</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_GetAttributeViSession">niScope_GetAttributeViSession</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_CheckAttributeViInt32">niScope_CheckAttributeViInt32</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_CheckAttributeViInt64">niScope_CheckAttributeViInt64</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_CheckAttributeViReal64">niScope_CheckAttributeViReal64</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_CheckAttributeViString">niScope_CheckAttributeViString</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_CheckAttributeViBoolean">niScope_CheckAttributeViBoolean</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Attribute-Functions#niScope_CheckAttributeViSession">niScope_CheckAttributeViSession</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions">Acquisition Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_Abort">niScope_Abort</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_AcquisitionStatus">niScope_AcquisitionStatus</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_Commit">niScope_Commit</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_Fetch">niScope_Fetch</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_FetchComplex">niScope_FetchComplex</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_FetchComplexBinary16">niScope_FetchComplexBinary16</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_FetchBinary8">niScope_FetchBinary8</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_FetchBinary16">niScope_FetchBinary16</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_FetchBinary32">niScope_FetchBinary32</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_GetNormalizationCoefficients">niScope_GetNormalizationCoefficients</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_GetScalingCoefficients">niScope_GetScalingCoefficients</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_InitiateAcquisition">niScope_InitiateAcquisition</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Functions#niScope_Read">niScope_Read</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Measurement-Functions">Measurement Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Measurement-Functions#niScope_AddWaveformProcessing">niScope_AddWaveformProcessing</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Measurement-Functions#niScope_ClearWaveformMeasurementStats">niScope_ClearWaveformMeasurementStats</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Measurement-Functions#niScope_ClearWaveformProcessing">niScope_ClearWaveformProcessing</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Measurement-Functions#niScope_FetchArrayMeasurement">niScope_FetchArrayMeasurement</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Measurement-Functions#niScope_FetchMeasurement">niScope_FetchMeasurement</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Measurement-Functions#niScope_FetchMeasurementStats">niScope_FetchMeasurementStats</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Measurement-Functions#niScope_ReadMeasurement">niScope_ReadMeasurement</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions">Calibrate Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalSelfCalibrate">niScope_CalSelfCalibrate</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalAdjustAccessoryGainAndOffset">niScope_CalAdjustAccessoryGainAndOffset</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalAdjustCompensationAttenuator">niScope_CalAdjustCompensationAttenuator</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalAdjustDCM">niScope_CalAdjustDCM</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalAdjustFrequencyResponse">niScope_CalAdjustFrequencyResponse</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalAdjustOffsetRange">niScope_CalAdjustOffsetRange</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalAdjustRange">niScope_CalAdjustRange</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalAdjustVCXO">niScope_CalAdjustVCXO</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalChangePassword">niScope_CalChangePassword</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalEnd">niScope_CalEnd</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalFetchCount">niScope_CalFetchCount</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalFetchDate">niScope_CalFetchDate</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalFetchMiscInfo">niScope_CalFetchMiscInfo</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalFetchTemperature">niScope_CalFetchTemperature</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalMeasureRISDistribution">niScope_CalMeasureRISDistribution</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalSetAccessorySource">niScope_CalSetAccessorySource</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalStart">niScope_CalStart</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Calibrate-Functions#niScope_CalStoreMiscInfo">niScope_CalStoreMiscInfo</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons">Utility Funcitons</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons#niScope_ResetDevice">niScope_ResetDevice</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons#niScope_Disable">niScope_Disable</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons#niScope_ProbeCompensationSignalStart">niScope_ProbeCompensationSignalStart</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons#niScope_ProbeCompensationSignalStop">niScope_ProbeCompensationSignalStop</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons#niScope_IsDeviceReady">niScope_IsDeviceReady</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons#niScope_reset">niScope_reset</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons#niScope_ResetWithDefaults">niScope_ResetWithDefaults</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons#niScope_revision_query">niScope_revision_query</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons#niScope_self_test">niScope_self_test</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons#niScope_GetStreamEndpointHandle">niScope_GetStreamEndpointHandle</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons#niScope_CableSenseSignalStart">niScope_CableSenseSignalStart</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Utility-Funcitons#niScope_CableSenseSignalStop">niScope_CableSenseSignalStop</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Error-Handling-Functions">Error Handling Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Error-Handling-Functions#niScope_errorHandler">niScope_errorHandler</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Error-Handling-Functions#niScope_GetError">niScope_GetError</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Error-Handling-Functions#niScope_GetErrorMessage">niScope_GetErrorMessage</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions">IVI Compliance Or Obsolete Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ClearError">niScope_ClearError</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ClearInterchangeWarnings">niScope_ClearInterchangeWarnings</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ConfigureAcquisitionRecord">niScope_ConfigureAcquisitionRecord</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ConfigureChannel">niScope_ConfigureChannel</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ConfigureEdgeTriggerSource">niScope_ConfigureEdgeTriggerSource</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ConfigureRefLevels">niScope_ConfigureRefLevels</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ConfigureTrigger">niScope_ConfigureTrigger</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ConfigureTriggerCoupling">niScope_ConfigureTriggerCoupling</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ConfigureTriggerOutput">niScope_ConfigureTriggerOutput</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ConfigureTVTriggerLineNumber">niScope_ConfigureTVTriggerLineNumber</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ConfigureTVTriggerSource">niScope_ConfigureTVTriggerSource</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_error_message">niScope_error_message</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_error_query">niScope_error_query</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_FetchWaveform">niScope_FetchWaveform</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_FetchWaveformMeasurement">niScope_FetchWaveformMeasurement</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_GetChannelName">niScope_GetChannelName</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_GetNextCoercionRecord">niScope_GetNextCoercionRecord</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_GetNextInterchangeWarning">niScope_GetNextInterchangeWarning</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_IsInvalidWfmElement">niScope_IsInvalidWfmElement</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ReadWaveform">niScope_ReadWaveform</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ReadWaveformMeasurement">niScope_ReadWaveformMeasurement</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_ResetInterchangeCheck">niScope_ResetInterchangeCheck</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Compliance-Or-Obsolete-Functions#niScope_SendSWTrigger">niScope_SendSWTrigger</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes">Vertical Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_CHANNEL_ENABLED">NISCOPE_ATTR_CHANNEL_ENABLED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_VERTICAL_RANGE">NISCOPE_ATTR_VERTICAL_RANGE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_VERTICAL_OFFSET">NISCOPE_ATTR_VERTICAL_OFFSET</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_MAX_INPUT_FREQUENCY">NISCOPE_ATTR_MAX_INPUT_FREQUENCY</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_VERTICAL_COUPLING">NISCOPE_ATTR_VERTICAL_COUPLING</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_INPUT_IMPEDANCE">NISCOPE_ATTR_INPUT_IMPEDANCE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_PROBE_ATTENUATION">NISCOPE_ATTR_PROBE_ATTENUATION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_CHANNEL_TERMINAL_CONFIGURATION">NISCOPE_ATTR_CHANNEL_TERMINAL_CONFIGURATION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_DIGITAL_GAIN">NISCOPE_ATTR_DIGITAL_GAIN</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_DIGITAL_OFFSET">NISCOPE_ATTR_DIGITAL_OFFSET</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_BANDPASS_FILTER_ENABLED">NISCOPE_ATTR_BANDPASS_FILTER_ENABLED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_DITHER_ENABLED">NISCOPE_ATTR_DITHER_ENABLED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_FLEX_FIR_ANTIALIAS_FILTER_TYPE">NISCOPE_ATTR_FLEX_FIR_ANTIALIAS_FILTER_TYPE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_HIGH_PASS_FILTER_FREQUENCY">NISCOPE_ATTR_HIGH_PASS_FILTER_FREQUENCY</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Vertical-Attributes#NISCOPE_ATTR_INTERLEAVING_OFFSET_CORRECTION_ENABLED">NISCOPE_ATTR_INTERLEAVING_OFFSET_CORRECTION_ENABLED</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes">Horizontal Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_MIN_SAMPLE_RATE">NISCOPE_ATTR_MIN_SAMPLE_RATE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_HORZ_MIN_NUM_PTS">NISCOPE_ATTR_HORZ_MIN_NUM_PTS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_HORZ_NUM_RECORDS">NISCOPE_ATTR_HORZ_NUM_RECORDS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_HORZ_RECORD_REF_POSITION">NISCOPE_ATTR_HORZ_RECORD_REF_POSITION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_HORZ_SAMPLE_RATE">NISCOPE_ATTR_HORZ_SAMPLE_RATE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_HORZ_RECORD_LENGTH">NISCOPE_ATTR_HORZ_RECORD_LENGTH</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_ENABLE_TIME_INTERLEAVED_SAMPLING">NISCOPE_ATTR_ENABLE_TIME_INTERLEAVED_SAMPLING</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_HORZ_ENFORCE_REALTIME">NISCOPE_ATTR_HORZ_ENFORCE_REALTIME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_ALLOW_MORE_RECORDS_THAN_MEMORY">NISCOPE_ATTR_ALLOW_MORE_RECORDS_THAN_MEMORY</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_RIS_NUM_AVERAGES">NISCOPE_ATTR_RIS_NUM_AVERAGES</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_RIS_METHOD">NISCOPE_ATTR_RIS_METHOD</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_POLL_INTERVAL">NISCOPE_ATTR_POLL_INTERVAL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_REF_TRIG_TDC_ENABLE">NISCOPE_ATTR_REF_TRIG_TDC_ENABLE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_HORZ_TIME_PER_RECORD">NISCOPE_ATTR_HORZ_TIME_PER_RECORD</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Horizontal-Attributes#NISCOPE_ATTR_ACQUISITION_START_TIME">NISCOPE_ATTR_ACQUISITION_START_TIME</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes">Trigger Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_TYPE">NISCOPE_ATTR_TRIGGER_TYPE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_SOURCE">NISCOPE_ATTR_TRIGGER_SOURCE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_END_OF_RECORD_TO_ADVANCE_TRIGGER_HOLDOFF">NISCOPE_ATTR_END_OF_RECORD_TO_ADVANCE_TRIGGER_HOLDOFF</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_EXPORTED_REF_TRIGGER_OUTPUT_TERMINAL">NISCOPE_ATTR_EXPORTED_REF_TRIGGER_OUTPUT_TERMINAL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_REF_TRIGGER_TERMINAL_NAME">NISCOPE_ATTR_REF_TRIGGER_TERMINAL_NAME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_LEVEL">NISCOPE_ATTR_TRIGGER_LEVEL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_MODIFIER">NISCOPE_ATTR_TRIGGER_MODIFIER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_AUTO_TRIGGERED">NISCOPE_ATTR_TRIGGER_AUTO_TRIGGERED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_HYSTERESIS">NISCOPE_ATTR_TRIGGER_HYSTERESIS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_DELAY_TIME">NISCOPE_ATTR_TRIGGER_DELAY_TIME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_HOLDOFF">NISCOPE_ATTR_TRIGGER_HOLDOFF</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_SLOPE">NISCOPE_ATTR_TRIGGER_SLOPE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_COUPLING">NISCOPE_ATTR_TRIGGER_COUPLING</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_IMPEDANCE">NISCOPE_ATTR_TRIGGER_IMPEDANCE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_START_TO_REF_TRIGGER_HOLDOFF">NISCOPE_ATTR_START_TO_REF_TRIGGER_HOLDOFF</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_GLITCH_CONDITION">NISCOPE_ATTR_GLITCH_CONDITION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_GLITCH_POLARITY">NISCOPE_ATTR_GLITCH_POLARITY</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_GLITCH_WIDTH">NISCOPE_ATTR_GLITCH_WIDTH</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_RUNT_HIGH_THRESHOLD">NISCOPE_ATTR_RUNT_HIGH_THRESHOLD</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_RUNT_LOW_THRESHOLD">NISCOPE_ATTR_RUNT_LOW_THRESHOLD</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_RUNT_POLARITY">NISCOPE_ATTR_RUNT_POLARITY</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_RUNT_TIME_CONDITION">NISCOPE_ATTR_RUNT_TIME_CONDITION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_RUNT_TIME_HIGH_LIMIT">NISCOPE_ATTR_RUNT_TIME_HIGH_LIMIT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_RUNT_TIME_LOW_LIMIT">NISCOPE_ATTR_RUNT_TIME_LOW_LIMIT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_WIDTH_CONDITION">NISCOPE_ATTR_WIDTH_CONDITION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_WIDTH_HIGH_THRESHOLD">NISCOPE_ATTR_WIDTH_HIGH_THRESHOLD</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_WIDTH_LOW_THRESHOLD">NISCOPE_ATTR_WIDTH_LOW_THRESHOLD</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_WIDTH_POLARITY">NISCOPE_ATTR_WIDTH_POLARITY</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_WINDOW_MODE">NISCOPE_ATTR_TRIGGER_WINDOW_MODE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_WINDOW_LOW_LEVEL">NISCOPE_ATTR_TRIGGER_WINDOW_LOW_LEVEL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TRIGGER_WINDOW_HIGH_LEVEL">NISCOPE_ATTR_TRIGGER_WINDOW_HIGH_LEVEL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TV_TRIGGER_SIGNAL_FORMAT">NISCOPE_ATTR_TV_TRIGGER_SIGNAL_FORMAT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TV_TRIGGER_LINE_NUMBER">NISCOPE_ATTR_TV_TRIGGER_LINE_NUMBER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TV_TRIGGER_POLARITY">NISCOPE_ATTR_TV_TRIGGER_POLARITY</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_TV_TRIGGER_EVENT">NISCOPE_ATTR_TV_TRIGGER_EVENT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_ENABLE_DC_RESTORE">NISCOPE_ATTR_ENABLE_DC_RESTORE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_REF_TRIGGER_DETECTOR_LOCATION">NISCOPE_ATTR_REF_TRIGGER_DETECTOR_LOCATION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Trigger-Attributes#NISCOPE_ATTR_REF_TRIGGER_MINIMUM_QUIET_TIME">NISCOPE_ATTR_REF_TRIGGER_MINIMUM_QUIET_TIME</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Clocking-Attributes">Clocking Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Clocking-Attributes#NISCOPE_ATTR_INPUT_CLOCK_SOURCE">NISCOPE_ATTR_INPUT_CLOCK_SOURCE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Clocking-Attributes#NISCOPE_ATTR_REF_CLK_RATE">NISCOPE_ATTR_REF_CLK_RATE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Clocking-Attributes#NISCOPE_ATTR_OUTPUT_CLOCK_SOURCE">NISCOPE_ATTR_OUTPUT_CLOCK_SOURCE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Clocking-Attributes#NISCOPE_ATTR_SAMP_CLK_TIMEBASE_SRC">NISCOPE_ATTR_SAMP_CLK_TIMEBASE_SRC</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Clocking-Attributes#NISCOPE_ATTR_SAMP_CLK_TIMEBASE_RATE">NISCOPE_ATTR_SAMP_CLK_TIMEBASE_RATE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Clocking-Attributes#NISCOPE_ATTR_SAMP_CLK_TIMEBASE_DIV">NISCOPE_ATTR_SAMP_CLK_TIMEBASE_DIV</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Clocking-Attributes#NISCOPE_ATTR_SAMP_CLK_TIMEBASE_MULT">NISCOPE_ATTR_SAMP_CLK_TIMEBASE_MULT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Clocking-Attributes#NISCOPE_ATTR_EXPORTED_SAMPLE_CLOCK_OUTPUT_TERMINAL">NISCOPE_ATTR_EXPORTED_SAMPLE_CLOCK_OUTPUT_TERMINAL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Clocking-Attributes#NISCOPE_ATTR_CLOCK_SYNC_PULSE_SOURCE">NISCOPE_ATTR_CLOCK_SYNC_PULSE_SOURCE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Clocking-Attributes#NISCOPE_ATTR_PLL_LOCK_STATUS">NISCOPE_ATTR_PLL_LOCK_STATUS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Clocking-Attributes#NISCOPE_ATTR_OSCILLATOR_PHASE_DAC_VALUE">NISCOPE_ATTR_OSCILLATOR_PHASE_DAC_VALUE</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes">Synchronization Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_5V_OUT_OUTPUT_TERMINAL">NISCOPE_ATTR_5V_OUT_OUTPUT_TERMINAL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_MASTER_ENABLE">NISCOPE_ATTR_MASTER_ENABLE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_ACQ_ARM_SOURCE">NISCOPE_ATTR_ACQ_ARM_SOURCE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_END_OF_ACQUISITION_EVENT_OUTPUT_TERMINAL">NISCOPE_ATTR_END_OF_ACQUISITION_EVENT_OUTPUT_TERMINAL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_END_OF_ACQUISITION_EVENT_TERMINAL_NAME">NISCOPE_ATTR_END_OF_ACQUISITION_EVENT_TERMINAL_NAME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL">NISCOPE_ATTR_EXPORTED_START_TRIGGER_OUTPUT_TERMINAL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_ARM_REF_TRIG_SRC">NISCOPE_ATTR_ARM_REF_TRIG_SRC</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_EXPORTED_ADVANCE_TRIGGER_OUTPUT_TERMINAL">NISCOPE_ATTR_EXPORTED_ADVANCE_TRIGGER_OUTPUT_TERMINAL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_ADV_TRIG_SRC">NISCOPE_ATTR_ADV_TRIG_SRC</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_ADVANCE_TRIGGER_TERMINAL_NAME">NISCOPE_ATTR_ADVANCE_TRIGGER_TERMINAL_NAME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_END_OF_RECORD_EVENT_OUTPUT_TERMINAL">NISCOPE_ATTR_END_OF_RECORD_EVENT_OUTPUT_TERMINAL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_END_OF_RECORD_EVENT_TERMINAL_NAME">NISCOPE_ATTR_END_OF_RECORD_EVENT_TERMINAL_NAME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_READY_FOR_ADVANCE_EVENT_OUTPUT_TERMINAL">NISCOPE_ATTR_READY_FOR_ADVANCE_EVENT_OUTPUT_TERMINAL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_READY_FOR_ADVANCE_EVENT_TERMINAL_NAME">NISCOPE_ATTR_READY_FOR_ADVANCE_EVENT_TERMINAL_NAME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_READY_FOR_START_EVENT_OUTPUT_TERMINAL">NISCOPE_ATTR_READY_FOR_START_EVENT_OUTPUT_TERMINAL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_READY_FOR_START_EVENT_TERMINAL_NAME">NISCOPE_ATTR_READY_FOR_START_EVENT_TERMINAL_NAME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_READY_FOR_REF_EVENT_OUTPUT_TERMINAL">NISCOPE_ATTR_READY_FOR_REF_EVENT_OUTPUT_TERMINAL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_READY_FOR_REF_EVENT_TERMINAL_NAME">NISCOPE_ATTR_READY_FOR_REF_EVENT_TERMINAL_NAME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Synchronization-Attributes#NISCOPE_ATTR_START_TRIGGER_TERMINAL_NAME">NISCOPE_ATTR_START_TRIGGER_TERMINAL_NAME</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes">Acquisition Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_BINARY_SAMPLE_WIDTH">NISCOPE_ATTR_BINARY_SAMPLE_WIDTH</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_RESOLUTION">NISCOPE_ATTR_RESOLUTION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_ACQUISITION_TYPE">NISCOPE_ATTR_ACQUISITION_TYPE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_SAMPLE_MODE">NISCOPE_ATTR_SAMPLE_MODE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_FETCH_RELATIVE_TO">NISCOPE_ATTR_FETCH_RELATIVE_TO</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_FETCH_OFFSET">NISCOPE_ATTR_FETCH_OFFSET</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_FETCH_RECORD_NUMBER">NISCOPE_ATTR_FETCH_RECORD_NUMBER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_FETCH_NUM_RECORDS">NISCOPE_ATTR_FETCH_NUM_RECORDS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_FETCH_MEAS_NUM_SAMPLES">NISCOPE_ATTR_FETCH_MEAS_NUM_SAMPLES</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_POINTS_DONE">NISCOPE_ATTR_POINTS_DONE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_RECORDS_DONE">NISCOPE_ATTR_RECORDS_DONE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_DATA_TRANSFER_BLOCK_SIZE">NISCOPE_ATTR_DATA_TRANSFER_BLOCK_SIZE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_BACKLOG">NISCOPE_ATTR_BACKLOG</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_ENABLED_CHANNELS">NISCOPE_ATTR_ENABLED_CHANNELS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_RIS_IN_AUTO_SETUP_ENABLE">NISCOPE_ATTR_RIS_IN_AUTO_SETUP_ENABLE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_DATA_TRANSFER_MAXIMUM_BANDWIDTH">NISCOPE_ATTR_DATA_TRANSFER_MAXIMUM_BANDWIDTH</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Acquisition-Attributes#NISCOPE_ATTR_DATA_TRANSFER_PREFERRED_PACKET_SIZE">NISCOPE_ATTR_DATA_TRANSFER_PREFERRED_PACKET_SIZE</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes">Waveform Measurements Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_OTHER_CHANNEL">NISCOPE_ATTR_MEAS_OTHER_CHANNEL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_ARRAY_GAIN">NISCOPE_ATTR_MEAS_ARRAY_GAIN</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_ARRAY_OFFSET">NISCOPE_ATTR_MEAS_ARRAY_OFFSET</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_HYSTERESIS_PERCENT">NISCOPE_ATTR_MEAS_HYSTERESIS_PERCENT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_LAST_ACQ_HISTOGRAM_SIZE">NISCOPE_ATTR_MEAS_LAST_ACQ_HISTOGRAM_SIZE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_VOLTAGE_HISTOGRAM_SIZE">NISCOPE_ATTR_MEAS_VOLTAGE_HISTOGRAM_SIZE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_VOLTAGE_HISTOGRAM_LOW_VOLTS">NISCOPE_ATTR_MEAS_VOLTAGE_HISTOGRAM_LOW_VOLTS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_VOLTAGE_HISTOGRAM_HIGH_VOLTS">NISCOPE_ATTR_MEAS_VOLTAGE_HISTOGRAM_HIGH_VOLTS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_TIME_HISTOGRAM_SIZE">NISCOPE_ATTR_MEAS_TIME_HISTOGRAM_SIZE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_TIME_HISTOGRAM_LOW_VOLTS">NISCOPE_ATTR_MEAS_TIME_HISTOGRAM_LOW_VOLTS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_TIME_HISTOGRAM_HIGH_VOLTS">NISCOPE_ATTR_MEAS_TIME_HISTOGRAM_HIGH_VOLTS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_TIME_HISTOGRAM_LOW_TIME">NISCOPE_ATTR_MEAS_TIME_HISTOGRAM_LOW_TIME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_TIME_HISTOGRAM_HIGH_TIME">NISCOPE_ATTR_MEAS_TIME_HISTOGRAM_HIGH_TIME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_POLYNOMIAL_INTERPOLATION_ORDER">NISCOPE_ATTR_MEAS_POLYNOMIAL_INTERPOLATION_ORDER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_INTERPOLATION_SAMPLING_FACTOR">NISCOPE_ATTR_MEAS_INTERPOLATION_SAMPLING_FACTOR</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_FILTER_TYPE">NISCOPE_ATTR_MEAS_FILTER_TYPE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_FILTER_TAPS">NISCOPE_ATTR_MEAS_FILTER_TAPS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_FIR_FILTER_WINDOW">NISCOPE_ATTR_MEAS_FIR_FILTER_WINDOW</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_FILTER_WIDTH">NISCOPE_ATTR_MEAS_FILTER_WIDTH</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_FILTER_ORDER">NISCOPE_ATTR_MEAS_FILTER_ORDER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_FILTER_CUTOFF_FREQ">NISCOPE_ATTR_MEAS_FILTER_CUTOFF_FREQ</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_FILTER_CENTER_FREQ">NISCOPE_ATTR_MEAS_FILTER_CENTER_FREQ</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_FILTER_RIPPLE">NISCOPE_ATTR_MEAS_FILTER_RIPPLE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_FILTER_TRANSIENT_WAVEFORM_PERCENT">NISCOPE_ATTR_MEAS_FILTER_TRANSIENT_WAVEFORM_PERCENT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_CHAN_LOW_REF_LEVEL">NISCOPE_ATTR_MEAS_CHAN_LOW_REF_LEVEL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_CHAN_MID_REF_LEVEL">NISCOPE_ATTR_MEAS_CHAN_MID_REF_LEVEL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Waveform-Measurements-Attributes#NISCOPE_ATTR_MEAS_CHAN_HIGH_REF_LEVEL">NISCOPE_ATTR_MEAS_CHAN_HIGH_REF_LEVEL</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes">Onboard Signal Processing Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTR_DDC_ENABLED">NISCOPE_ATTR_DDC_ENABLED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTR_DDC_DATA_PROCESSING_MODE">NISCOPE_ATTR_DDC_DATA_PROCESSING_MODE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTR_DDC_FREQUENCY_TRANSLATION_ENABLED">NISCOPE_ATTR_DDC_FREQUENCY_TRANSLATION_ENABLED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTR_DDC_CENTER_FREQUENCY">NISCOPE_ATTR_DDC_CENTER_FREQUENCY</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTR_FETCH_INTERLEAVED_IQ_DATA">NISCOPE_ATTR_FETCH_INTERLEAVED_IQ_DATA</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTR_DDC_Q_SOURCE">NISCOPE_ATTR_DDC_Q_SOURCE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTR_DDC_FREQUENCY_TRANSLATION_PHASE_I">NISCOPE_ATTR_DDC_FREQUENCY_TRANSLATION_PHASE_I</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTR_DDC_FREQUENCY_TRANSLATION_PHASE_Q">NISCOPE_ATTR_DDC_FREQUENCY_TRANSLATION_PHASE_Q</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTR_EQUALIZATION_FILTER_ENABLED">NISCOPE_ATTR_EQUALIZATION_FILTER_ENABLED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTR_EQUALIZATION_NUM_COEFFICIENTS">NISCOPE_ATTR_EQUALIZATION_NUM_COEFFICIENTS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTR_FRACTIONAL_RESAMPLE_ENABLED">NISCOPE_ATTR_FRACTIONAL_RESAMPLE_ENABLED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Onboard-Signal-Processing-Attributes#NISCOPE_ATTR_OVERFLOW_ERROR_REPORTING">NISCOPE_ATTR_OVERFLOW_ERROR_REPORTING</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes">Peer To Peer Streaming Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_ENABLED">NISCOPE_ATTR_P2P_ENABLED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_CHANNELS_TO_STREAM">NISCOPE_ATTR_P2P_CHANNELS_TO_STREAM</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_ENDPOINT_SIZE">NISCOPE_ATTR_P2P_ENDPOINT_SIZE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_SAMPLES_AVAIL_IN_ENDPOINT">NISCOPE_ATTR_P2P_SAMPLES_AVAIL_IN_ENDPOINT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_MOST_SAMPLES_AVAIL_IN_ENDPOINT">NISCOPE_ATTR_P2P_MOST_SAMPLES_AVAIL_IN_ENDPOINT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_SAMPLES_TRANSFERRED">NISCOPE_ATTR_P2P_SAMPLES_TRANSFERRED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_ENDPOINT_OVERFLOW">NISCOPE_ATTR_P2P_ENDPOINT_OVERFLOW</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_FIFO_ENDPOINT_COUNT">NISCOPE_ATTR_P2P_FIFO_ENDPOINT_COUNT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_ONBOARD_MEMORY_ENABLED">NISCOPE_ATTR_P2P_ONBOARD_MEMORY_ENABLED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_STREAM_RELATIVE_TO">NISCOPE_ATTR_P2P_STREAM_RELATIVE_TO</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_SAMPLES_TRANSFERRED_PER_RECORD">NISCOPE_ATTR_P2P_SAMPLES_TRANSFERRED_PER_RECORD</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_MANUAL_CONFIGURATION_ENABLED">NISCOPE_ATTR_P2P_MANUAL_CONFIGURATION_ENABLED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_DATA_TRANS_PERMISSION_ADDR">NISCOPE_ATTR_P2P_DATA_TRANS_PERMISSION_ADDR</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_DATA_TRANS_PERMISSION_ADDR_TYPE">NISCOPE_ATTR_P2P_DATA_TRANS_PERMISSION_ADDR_TYPE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_DESTINATION_WINDOW_ADDR">NISCOPE_ATTR_P2P_DESTINATION_WINDOW_ADDR</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_DESTINATION_WINDOW_ADDR_TYPE">NISCOPE_ATTR_P2P_DESTINATION_WINDOW_ADDR_TYPE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_DESTINATION_WINDOW_SIZE">NISCOPE_ATTR_P2P_DESTINATION_WINDOW_SIZE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_NOTIFY_PUSH_MESSAGE_ON">NISCOPE_ATTR_P2P_NOTIFY_PUSH_MESSAGE_ON</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_NOTIFY_MESSAGE_PUSH_ADDR">NISCOPE_ATTR_P2P_NOTIFY_MESSAGE_PUSH_ADDR</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_NOTIFY_MESSAGE_PUSH_ADDR_TYPE">NISCOPE_ATTR_P2P_NOTIFY_MESSAGE_PUSH_ADDR_TYPE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Peer-To-Peer-Streaming-Attributes#NISCOPE_ATTR_P2P_NOTIFY_MESSAGE_PUSH_VALUE">NISCOPE_ATTR_P2P_NOTIFY_MESSAGE_PUSH_VALUE</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Device-Attributes">Device Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Device-Attributes#NISCOPE_ATTR_DEVICE_TEMPERATURE">NISCOPE_ATTR_DEVICE_TEMPERATURE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Device-Attributes#NISCOPE_ATTR_SERIAL_NUMBER">NISCOPE_ATTR_SERIAL_NUMBER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Device-Attributes#NISCOPE_ATTR_SIGNAL_COND_GAIN">NISCOPE_ATTR_SIGNAL_COND_GAIN</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Device-Attributes#NISCOPE_ATTR_SIGNAL_COND_OFFSET">NISCOPE_ATTR_SIGNAL_COND_OFFSET</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Device-Attributes#NISCOPE_ATTR_CABLE_SENSE_MODE">NISCOPE_ATTR_CABLE_SENSE_MODE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Device-Attributes#NISCOPE_ATTR_CABLE_SENSE_VOLTAGE">NISCOPE_ATTR_CABLE_SENSE_VOLTAGE</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes">IVI Or Obsolete Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_BANDWIDTH">NISCOPE_ATTR_BANDWIDTH</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_CACHE">NISCOPE_ATTR_CACHE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_CHANNEL_COUNT">NISCOPE_ATTR_CHANNEL_COUNT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_DRIVER_SETUP">NISCOPE_ATTR_DRIVER_SETUP</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_GROUP_CAPABILITIES">NISCOPE_ATTR_GROUP_CAPABILITIES</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_INSTRUMENT_FIRMWARE_REVISION">NISCOPE_ATTR_INSTRUMENT_FIRMWARE_REVISION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_INSTRUMENT_MANUFACTURER">NISCOPE_ATTR_INSTRUMENT_MANUFACTURER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_INSTRUMENT_MODEL">NISCOPE_ATTR_INSTRUMENT_MODEL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_INTERCHANGE_CHECK">NISCOPE_ATTR_INTERCHANGE_CHECK</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_LOGICAL_NAME">NISCOPE_ATTR_LOGICAL_NAME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_MEAS_HIGH_REF">NISCOPE_ATTR_MEAS_HIGH_REF</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_MEAS_LOW_REF">NISCOPE_ATTR_MEAS_LOW_REF</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_MEAS_MID_REF">NISCOPE_ATTR_MEAS_MID_REF</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_MEAS_PERCENTAGE_METHOD">NISCOPE_ATTR_MEAS_PERCENTAGE_METHOD</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_MEAS_REF_LEVEL_UNITS">NISCOPE_ATTR_MEAS_REF_LEVEL_UNITS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_NUM_CHANNELS">NISCOPE_ATTR_NUM_CHANNELS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_QUERY_INSTRUMENT_STATUS">NISCOPE_ATTR_QUERY_INSTRUMENT_STATUS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_RANGE_CHECK">NISCOPE_ATTR_RANGE_CHECK</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_RECORD_COERCIONS">NISCOPE_ATTR_RECORD_COERCIONS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_RESOURCE_DESCRIPTOR">NISCOPE_ATTR_RESOURCE_DESCRIPTOR</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_SIMULATE">NISCOPE_ATTR_SIMULATE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION">NISCOPE_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION">NISCOPE_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_SPECIFIC_DRIVER_DESCRIPTION">NISCOPE_ATTR_SPECIFIC_DRIVER_DESCRIPTION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_SPECIFIC_DRIVER_PREFIX">NISCOPE_ATTR_SPECIFIC_DRIVER_PREFIX</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_SPECIFIC_DRIVER_REVISION">NISCOPE_ATTR_SPECIFIC_DRIVER_REVISION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_SPECIFIC_DRIVER_VENDOR">NISCOPE_ATTR_SPECIFIC_DRIVER_VENDOR</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IVI-Or-Obsolete-Attributes#NISCOPE_ATTR_SUPPORTED_INSTRUMENT_MODELS">NISCOPE_ATTR_SUPPORTED_INSTRUMENT_MODELS</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Instrument-Capabilities-Attributes">Instrument Capabilities Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Instrument-Capabilities-Attributes#NISCOPE_ATTR_MAX_RIS_RATE">NISCOPE_ATTR_MAX_RIS_RATE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Instrument-Capabilities-Attributes#NISCOPE_ATTR_MAX_REAL_TIME_SAMPLING_RATE">NISCOPE_ATTR_MAX_REAL_TIME_SAMPLING_RATE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-Instrument-Capabilities-Attributes#NISCOPE_ATTR_ONBOARD_MEMORY_SIZE">NISCOPE_ATTR_ONBOARD_MEMORY_SIZE</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-IF-Digitizer-Attributes">IF Digitizer Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-If-Digitizer-Attributes#NISCOPE_ATTR_DEVICE_NUMBER">NISCOPE_ATTR_DEVICE_NUMBER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SCOPE-If-Digitizer-Attributes#NISCOPE_ATTR_FETCH_INTERLEAVED_DATA">NISCOPE_ATTR_FETCH_INTERLEAVED_DATA</a></li>
          </ul>
        </details>
      </blockquote>
    </details>
    <!--  --------------NI-SWITCH details block------------------- -->
    <details>
      <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-C-Function-Reference">NI-SWITCH</a></summary>
      <blockquote>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Setup-Functions">Setup Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Setup-Functions#niSwitch_close">niSwitch_close</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Setup-Functions#niSwitch_InitWithOptions">niSwitch_InitWithOptions</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Setup-Functions#niSwitch_init">niSwitch_init</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Setup-Functions#niSwitch_InitWithTopology">niSwitch_InitWithTopology</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions">Attribute Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_SetAttributeViBoolean">niSwitch_SetAttributeViBoolean</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_SetAttributeViInt32">niSwitch_SetAttributeViInt32</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_GetAttributeViBoolean">niSwitch_GetAttributeViBoolean</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_GetAttributeViReal64">niSwitch_GetAttributeViReal64</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_CheckAttributeViString">niSwitch_CheckAttributeViString</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_SetAttributeViReal64">niSwitch_SetAttributeViReal64</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_GetAttributeViInt32">niSwitch_GetAttributeViInt32</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_CheckAttributeViReal64">niSwitch_CheckAttributeViReal64</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_CheckAttributeViSession">niSwitch_CheckAttributeViSession</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_CheckAttributeViBoolean">niSwitch_CheckAttributeViBoolean</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_CheckAttributeViInt32">niSwitch_CheckAttributeViInt32</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_SetAttributeViString">niSwitch_SetAttributeViString</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_SetAttributeViSession">niSwitch_SetAttributeViSession</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_GetAttributeViString">niSwitch_GetAttributeViString</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Attribute-Functions#niSwitch_GetAttributeViSession">niSwitch_GetAttributeViSession</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Route-Functions">Route Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Route-Functions#niSwitch_IsDebounced">niSwitch_IsDebounced</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Route-Functions#niSwitch_Connect">niSwitch_Connect</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Route-Functions#niSwitch_ConnectMultiple">niSwitch_ConnectMultiple</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Route-Functions#niSwitch_GetPath">niSwitch_GetPath</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Route-Functions#niSwitch_DisconnectAll">niSwitch_DisconnectAll</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Route-Functions#niSwitch_SetPath">niSwitch_SetPath</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Route-Functions#niSwitch_CanConnect">niSwitch_CanConnect</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Route-Functions#niSwitch_WaitForDebounce">niSwitch_WaitForDebounce</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Route-Functions#niSwitch_DisconnectMultiple">niSwitch_DisconnectMultiple</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Route-Functions#niSwitch_Disconnect">niSwitch_Disconnect</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scan-Functions">Scan Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scan-Functions#niSwitch_SendSoftwareTrigger">niSwitch_SendSoftwareTrigger</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scan-Functions#niSwitch_WaitForScanComplete">niSwitch_WaitForScanComplete</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scan-Functions#niSwitch_Scan">niSwitch_Scan</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scan-Functions#niSwitch_AbortScan">niSwitch_AbortScan</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scan-Functions#niSwitch_ConfigureScanTrigger">niSwitch_ConfigureScanTrigger</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scan-Functions#niSwitch_RouteTriggerInput">niSwitch_RouteTriggerInput</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scan-Functions#niSwitch_IsScanning">niSwitch_IsScanning</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scan-Functions#niSwitch_InitiateScan">niSwitch_InitiateScan</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scan-Functions#niSwitch_SetContinuousScan">niSwitch_SetContinuousScan</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scan-Functions#niSwitch_RouteScanAdvancedOutput">niSwitch_RouteScanAdvancedOutput</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scan-Functions#niSwitch_ConfigureScanList">niSwitch_ConfigureScanList</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Relay-Functions">Relay Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Relay-Functions#niSwitch_GetRelayName">niSwitch_GetRelayName</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Relay-Functions#niSwitch_RelayControl">niSwitch_RelayControl</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Relay-Functions#niSwitch_GetRelayCount">niSwitch_GetRelayCount</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Relay-Functions#niSwitch_GetRelayPosition">niSwitch_GetRelayPosition</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions">Utility Functions</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_reset">niSwitch_reset</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_LockSession">niSwitch_LockSession</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_self_test">niSwitch_self_test</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_Commit">niSwitch_Commit</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_error_message">niSwitch_error_message</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_ClearError">niSwitch_ClearError</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_GetNextCoercionRecord">niSwitch_GetNextCoercionRecord</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_GetNextInterchangeWarning">niSwitch_GetNextInterchangeWarning</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_GetError">niSwitch_GetError</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_ClearInterchangeWarnings">niSwitch_ClearInterchangeWarnings</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_error_query">niSwitch_error_query</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_GetChannelName">niSwitch_GetChannelName</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_Disable">niSwitch_Disable</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_revision_query">niSwitch_revision_query</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_ResetWithDefaults">niSwitch_ResetWithDefaults</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_UnlockSession">niSwitch_UnlockSession</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_InvalidateAllAttributes">niSwitch_InvalidateAllAttributes</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Utility-Functions#niSwitch_ResetInterchangeCheck">niSwitch_ResetInterchangeCheck</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants">Value Constants</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE8">NISWITCH_VAL_REARCONNECTOR_MODULE8</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE12">NISWITCH_VAL_FRONTCONNECTOR_MODULE12</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE2">NISWITCH_VAL_REARCONNECTOR_MODULE2</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL0">NISWITCH_VAL_TTL0</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE9">NISWITCH_VAL_REARCONNECTOR_MODULE9</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE3">NISWITCH_VAL_FRONTCONNECTOR_MODULE3</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE10">NISWITCH_VAL_REARCONNECTOR_MODULE10</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE7">NISWITCH_VAL_REARCONNECTOR_MODULE7</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE12">NISWITCH_VAL_REARCONNECTOR_MODULE12</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_BREAK_BEFORE_MAKE">NISWITCH_VAL_BREAK_BEFORE_MAKE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#VI_TRUE">VI_TRUE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_MASTER">NISWITCH_VAL_MASTER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_NONE">NISWITCH_VAL_NONE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE4">NISWITCH_VAL_REARCONNECTOR_MODULE4</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL1">NISWITCH_VAL_TTL1</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE5">NISWITCH_VAL_FRONTCONNECTOR_MODULE5</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#VI_FALSE">VI_FALSE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_RISING_EDGE">NISWITCH_VAL_RISING_EDGE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE5">NISWITCH_VAL_REARCONNECTOR_MODULE5</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL7">NISWITCH_VAL_TTL7</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL2">NISWITCH_VAL_TTL2</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE1">NISWITCH_VAL_FRONTCONNECTOR_MODULE1</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE6">NISWITCH_VAL_REARCONNECTOR_MODULE6</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR">NISWITCH_VAL_REARCONNECTOR</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_BREAK_AFTER_MAKE">NISWITCH_VAL_BREAK_AFTER_MAKE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL4">NISWITCH_VAL_TTL4</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_SINGLE">NISWITCH_VAL_SINGLE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE7">NISWITCH_VAL_FRONTCONNECTOR_MODULE7</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE10">NISWITCH_VAL_FRONTCONNECTOR_MODULE10</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_SW_TRIG_FUNC">NISWITCH_VAL_SW_TRIG_FUNC</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_PXI_STAR">NISWITCH_VAL_PXI_STAR</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_EXTERNAL">NISWITCH_VAL_EXTERNAL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE11">NISWITCH_VAL_REARCONNECTOR_MODULE11</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE9">NISWITCH_VAL_FRONTCONNECTOR_MODULE9</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE4">NISWITCH_VAL_FRONTCONNECTOR_MODULE4</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE8">NISWITCH_VAL_FRONTCONNECTOR_MODULE8</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE2">NISWITCH_VAL_FRONTCONNECTOR_MODULE2</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_SLAVE">NISWITCH_VAL_SLAVE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL3">NISWITCH_VAL_TTL3</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FALLING_EDGE">NISWITCH_VAL_FALLING_EDGE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE11">NISWITCH_VAL_FRONTCONNECTOR_MODULE11</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL6">NISWITCH_VAL_TTL6</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE3">NISWITCH_VAL_REARCONNECTOR_MODULE3</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_TTL5">NISWITCH_VAL_TTL5</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR_MODULE6">NISWITCH_VAL_FRONTCONNECTOR_MODULE6</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_REARCONNECTOR_MODULE1">NISWITCH_VAL_REARCONNECTOR_MODULE1</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_FRONTCONNECTOR">NISWITCH_VAL_FRONTCONNECTOR</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Value-Constants#NISWITCH_VAL_IMMEDIATE">NISWITCH_VAL_IMMEDIATE</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Channel-Configuration-Attributes">Channel Configuration Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Channel-Configuration-Attributes#NISWITCH_ATTR_ANALOG_BUS_SHARING_ENABLE">NISWITCH_ATTR_ANALOG_BUS_SHARING_ENABLE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Channel-Configuration-Attributes#NISWITCH_ATTR_IS_SOURCE_CHANNEL">NISWITCH_ATTR_IS_SOURCE_CHANNEL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Channel-Configuration-Attributes#NISWITCH_ATTR_IS_CONFIGURATION_CHANNEL">NISWITCH_ATTR_IS_CONFIGURATION_CHANNEL</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes">IVI Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_QUERY_INSTRUMENT_STATUS">NISWITCH_ATTR_QUERY_INSTRUMENT_STATUS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_INTERCHANGE_CHECK">NISWITCH_ATTR_INTERCHANGE_CHECK</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_SPECIFIC_DRIVER_VENDOR">NISWITCH_ATTR_SPECIFIC_DRIVER_VENDOR</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_LOGICAL_NAME">NISWITCH_ATTR_LOGICAL_NAME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_GROUP_CAPABILITIES">NISWITCH_ATTR_GROUP_CAPABILITIES</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_SIMULATE">NISWITCH_ATTR_SIMULATE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_RECORD_COERCIONS">NISWITCH_ATTR_RECORD_COERCIONS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_DRIVER_SETUP">NISWITCH_ATTR_DRIVER_SETUP</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_INSTRUMENT_MODEL">NISWITCH_ATTR_INSTRUMENT_MODEL</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION">NISWITCH_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MINOR_VERSION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_SPECIFIC_DRIVER_DESCRIPTION">NISWITCH_ATTR_SPECIFIC_DRIVER_DESCRIPTION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_SPECIFIC_DRIVER_PREFIX">NISWITCH_ATTR_SPECIFIC_DRIVER_PREFIX</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_RANGE_CHECK">NISWITCH_ATTR_RANGE_CHECK</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_INSTRUMENT_FIRMWARE_REVISION">NISWITCH_ATTR_INSTRUMENT_FIRMWARE_REVISION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_CACHE">NISWITCH_ATTR_CACHE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION">NISWITCH_ATTR_SPECIFIC_DRIVER_CLASS_SPEC_MAJOR_VERSION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_CHANNEL_COUNT">NISWITCH_ATTR_CHANNEL_COUNT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_SUPPORTED_INSTRUMENT_MODELS">NISWITCH_ATTR_SUPPORTED_INSTRUMENT_MODELS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_SPECIFIC_DRIVER_REVISION">NISWITCH_ATTR_SPECIFIC_DRIVER_REVISION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_IO_RESOURCE_DESCRIPTOR">NISWITCH_ATTR_IO_RESOURCE_DESCRIPTOR</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-IVI-Attributes#NISWITCH_ATTR_INSTRUMENT_MANUFACTURER">NISWITCH_ATTR_INSTRUMENT_MANUFACTURER</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Matrix-Configuration-Attributes">Matrix Configuration Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Matrix-Configuration-Attributes#NISWITCH_ATTR_NUM_OF_ROWS">NISWITCH_ATTR_NUM_OF_ROWS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Matrix-Configuration-Attributes#NISWITCH_ATTR_NUM_OF_COLUMNS">NISWITCH_ATTR_NUM_OF_COLUMNS</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes">Module Characteristics Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_MAX_SWITCHING_DC_CURRENT">NISWITCH_ATTR_MAX_SWITCHING_DC_CURRENT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_CHARACTERISTIC_IMPEDANCE">NISWITCH_ATTR_CHARACTERISTIC_IMPEDANCE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_MAX_CARRY_AC_POWER">NISWITCH_ATTR_MAX_CARRY_AC_POWER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_IS_DEBOUNCED">NISWITCH_ATTR_IS_DEBOUNCED</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_MAX_CARRY_DC_CURRENT">NISWITCH_ATTR_MAX_CARRY_DC_CURRENT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_BANDWIDTH">NISWITCH_ATTR_BANDWIDTH</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_POWER_DOWN_LATCHING_RELAYS_AFTER_DEBOUNCE">NISWITCH_ATTR_POWER_DOWN_LATCHING_RELAYS_AFTER_DEBOUNCE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_TEMPERATURE">NISWITCH_ATTR_TEMPERATURE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_MAX_AC_VOLTAGE">NISWITCH_ATTR_MAX_AC_VOLTAGE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_MAX_CARRY_AC_CURRENT">NISWITCH_ATTR_MAX_CARRY_AC_CURRENT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_SETTLING_TIME">NISWITCH_ATTR_SETTLING_TIME</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_MAX_DC_VOLTAGE">NISWITCH_ATTR_MAX_DC_VOLTAGE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_SERIAL_NUMBER">NISWITCH_ATTR_SERIAL_NUMBER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_WIRE_MODE">NISWITCH_ATTR_WIRE_MODE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_MAX_SWITCHING_AC_CURRENT">NISWITCH_ATTR_MAX_SWITCHING_AC_CURRENT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_MAX_SWITCHING_AC_POWER">NISWITCH_ATTR_MAX_SWITCHING_AC_POWER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_MAX_CARRY_DC_POWER">NISWITCH_ATTR_MAX_CARRY_DC_POWER</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_NUMBER_OF_RELAYS">NISWITCH_ATTR_NUMBER_OF_RELAYS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Module-Characteristics-Attributes#NISWITCH_ATTR_MAX_SWITCHING_DC_POWER">NISWITCH_ATTR_MAX_SWITCHING_DC_POWER</a></li>
          </ul>
        </details>
        <details>
          <summary><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes">Scanning Configuration Attributes</a></summary>
          <ul>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_CONTINUOUS_SCAN">NISWITCH_ATTR_CONTINUOUS_SCAN</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_MASTER_SLAVE_SCAN_ADVANCED_BUS">NISWITCH_ATTR_MASTER_SLAVE_SCAN_ADVANCED_BUS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_SCAN_DELAY">NISWITCH_ATTR_SCAN_DELAY</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_IS_WAITING_FOR_TRIG">NISWITCH_ATTR_IS_WAITING_FOR_TRIG</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_IS_SCANNING">NISWITCH_ATTR_IS_SCANNING</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_TRIGGER_MODE">NISWITCH_ATTR_TRIGGER_MODE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_PARSED_SCAN_LIST">NISWITCH_ATTR_PARSED_SCAN_LIST</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_TRIGGER_INPUT">NISWITCH_ATTR_TRIGGER_INPUT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_SCAN_ADVANCED_POLARITY">NISWITCH_ATTR_SCAN_ADVANCED_POLARITY</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_SCAN_ADVANCED_OUTPUT">NISWITCH_ATTR_SCAN_ADVANCED_OUTPUT</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_CABLED_MODULE_SCAN_ADVANCED_BUS">NISWITCH_ATTR_CABLED_MODULE_SCAN_ADVANCED_BUS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_HANDSHAKING_INITIATION">NISWITCH_ATTR_HANDSHAKING_INITIATION</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_MASTER_SLAVE_TRIGGER_BUS">NISWITCH_ATTR_MASTER_SLAVE_TRIGGER_BUS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_CABLED_MODULE_TRIGGER_BUS">NISWITCH_ATTR_CABLED_MODULE_TRIGGER_BUS</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_SCAN_LIST">NISWITCH_ATTR_SCAN_LIST</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_DIGITAL_FILTER_ENABLE">NISWITCH_ATTR_DIGITAL_FILTER_ENABLE</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_TRIGGER_INPUT_POLARITY">NISWITCH_ATTR_TRIGGER_INPUT_POLARITY</a></li>
            <li><a href="https://github.com/ni/grpc-device/wiki/NI-SWITCH-Scanning-Configuration-Attributes#NISWITCH_ATTR_SCAN_MODE">NISWITCH_ATTR_SCAN_MODE</a></li>
          </ul>
        </details>
      </blockquote>
    </details>
  </blockquote>
</details>