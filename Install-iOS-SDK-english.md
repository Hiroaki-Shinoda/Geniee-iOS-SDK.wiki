# Getting Started

This guide is explained that the way to install Ads SDK to ios application.

Installation :

1. Download Geniee iOS SDK  
2. Adding the SDK to Xcode Project

## Download Geniee iOS SDK  

Download Geniee iOS SDK form the URL below:

- **[iOS-Ads-SDK](https://github.com/geniee-ssp/Geniee-iOS-SDK/releases)**

## Adding the SDK to Xcode Project

1. Unzipping iOS Ads SDK

2. Adding Ads SDK framework  
Right-click the project-icon in project explore in Xcode and add `GNAdSDK.framework` from [Add Files to.. ]
![image](images/add-sdk.png)

3. Add Framework  
You will need to add some optional and mandatory frameworks to your Xcode project for the SDK to work correctly.
Open the project setting and choose [Build Phases]->[Link Binary With Libraries] and add frameworks below:
    - `UIkit.framework`
    - `AdSupport.framework`
    - `CoreGraphics.framework`
    - `CoreLocation.framework`
    - `CoreTelephony.framework`
    - `libxml2.dylib`
    - `SystemConfiguration.framework`
    - `AVFoundation.framework`
    - `AudioToolbox.framework`
    - `CoreFoundation.framework`
    - `CoreMedia.framework`
    - `QuartzCore.framework`
    - `MessageUI.framework`
    - `Foundation.framework`

4. Add network library (Reachability)
    1. Do not need to add, if Reachability is already included in project or another library.
    2. Add Reachability.h, Reachability.m under libs if Reachability is not used.

5. Add XML analyze library (KissXML)
    1. Do not need to add, if KissXML is already installed or in another library.
    2. Import .h and .m files of KissXML in libs to project.
    3. Add libxml2.dylib framework to project
    4. Add `-lxml2` to [Build Settings]->[Other Linker Flags].
    5. Add `${SDKROOT}/usr/include/libxml2` to [Build Settings]->[Header Search Paths].

6. Using ARC（Automatic Reference Countint）
    1. Enable the ARC option if project that not use ARC.
    2. Choose the target and add `-fobjc-arc` to [Build Settings]->[Linking]->[Other Linker Flags].

7. Disable change the Bitcode
    1. If you are using a version of the Ad SDK less than V.2.1.3, to disabled change the "Enable Bitcode" projects in Xcode7.  
    2. The change, to select a target in the project root, and set "No" to  
       "Build Settings" → "Build Options" → "Enable Bitcode".