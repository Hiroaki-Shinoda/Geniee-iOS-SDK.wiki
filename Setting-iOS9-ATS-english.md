# Setting ATS for iOS9

This guide explains the configuration procedure that was introduced from iOS9 with the new app "App Transport Security (ATS)".

If ATS function is enabled, user can not access http connection.
Because this function works to keep the connection secured on App and WEB.

ATS permit is only on https connection, it may result trouble on the AdsDelivery.  
ATS is disabled, user has no trouble in case of App made by Xcode7.  
If you can be disabled "ATS", it will also be possible to delivery Ads with respect to application created in Xcode7.

## Setting Manual for ATS
1. Add top position following Key in App's Info.plist File.   
`NSAppTransportSecurity` (Dictionary)

2. Add under "NSAppTransportSecurity" following Key, and change "yes".
`NSAllowsArbitraryLoads` (Boolean)

![image](images/info_plist_ats.png)
