# Pin Map Functions
  - [**niDigital\_LoadPinMap**](#niDigital_LoadPinMap)
  - [**niDigital\_EnableSites**](#niDigital_EnableSites)
  - [**niDigital\_DisableSites**](#niDigital_DisableSites)
  - [**niDigital\_IsSiteEnabled**](#niDigital_IsSiteEnabled)
# **niDigital\_LoadPinMap**
Pin Map Group 

Loads a pin map file. You can load only a single pin and channel map file during an NI-Digital Pattern Driver session. To switch pin maps, create a new session or call the niDigital\_reset function. 

C Function Prototype: ViStatus niDigital\_LoadPinMap (ViSession vi, ViConstString pinMapFilePath)

|**Parameter**|**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**pinMapFilePath**|Absolute file path to a pin map file created with the Digital Pattern Editor or the NI TestStand Semiconductor Module. |
Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_EnableSites**
Pin Map Group 

Enables the sites you specify. All sites are enabled by default. 

C Function Prototype: ViStatus niDigital\_EnableSites (ViSession vi, ViConstString siteList)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**siteList**|Comma-delimited list of strings in the form of site*N*, where *N* is the site number. If you enter an empty string, the function enables all sites.|
Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_DisableSites**
Pin Map Group 

Disables specified sites. Disabled sites are not included in pattern bursts initiated by the niDigital\_Initiate function or the niDigital\_BurstPattern function, even if the site is specified in the list of pattern burst sites in niDigital\_ConfigurePatternBurstSites function or in the **siteList** input of the niDigital\_BurstPattern function. 

Additionally, if you specify a list of pin or pin group names in a **channelList** parameter in any NI-Digital function, digital pattern instrument channels mapped to disabled sites are not affected by the function. The functions that return per-pin data, such as the niDigital\_PPMU\_Measure function, do not return data for channels mapped to disabled sites.

The digital pattern instrument channels mapped to the sites specified are left in their current state. 

NI TestStand Semiconductor Module requires all sites to always be enabled, and manages the set of active sites without disabling the sites in the digital instrument session. Do not use this function with the Semiconductor Module.

C Function Prototype: ViStatus niDigital\_DisableSites (ViSession vi, ViConstString siteList)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**siteList**|Comma-delimited list of strings in the form of site*N*, where *N* is the site number. If you enter an empty string, the function disables all sites.|

Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
# **niDigital\_IsSiteEnabled**
Pin Map Group 

Checks if a specified site is enabled.

C Function Prototype: ViStatus niDigital\_IsSiteEnabled (ViSession vi, viConstString site, ViBoolean\* enable)

|**Parameter** |**Description**|
| :- | :- |
|**vi**|The specified instrument session the niDigital\_init or niDigital\_InitWithOptions function returns.|
|**site**|Site specified as a string in the form of *siteN*, where *N* is the site number. The function returns an error if more than one site is specified.|
|**enable**|Boolean value that returns whether the site is enabled or disabled.|
Return value: Reports the status of the operation.

**Parent topic:** NI-Digital Pattern Driver C Function Reference
