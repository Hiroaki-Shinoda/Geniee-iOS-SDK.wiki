# Setting ATS for iOS9

This guide explain the configuration procedure that was introduced from iOS9 with the new app "App Transport Security (ATS)".

If ATS function is enabled, user can't access http connection.
Because this function works to keep secure connection on App and WEB.

ATS permit only https connection, it may result in trouble AdsDelivery.  
ATS is disabled, user has no trouble in case of App made by Xcode7.  
If you can be disable "ATS", it will also be possible to delivery Ads with respect to application created in Xcode7.

## Setting Manual for ATS
1. Add top position following Key in App's Info.plist File.   
`NSAppTransportSecurity` (Dictionary)

2. Add under "NSAppTransportSecurity" following Key, and change "yes".
`NSAllowsArbitraryLoads` (Boolean)

![image](images/info_plist_ats.png)
