## Optimization of Ad Delivery

It realize optimal ad delivery to use IDFA and Position information, etc.  
And we can maximize revenue your Ad-Zone.

## Use IDFA (Identification For Advertisers)

- You use "IDFA" function added from iOS 6.  
- Use the IDFA, which is generated at each terminal for ad delivery.  
- Version of the available terminal：Version iOS 6.0 after  
- Restriction of using IDFA
    - Turn on the "Limit Ad Tracking" in user each terminal. Then IDFA is not used.

## Use "GeoLocation" Location Information (OPTION)

It is available SDK 1.4.0 or a later version.

1. Set "geoLocationEnable" parameter to "YES"  
    ```objc
    _adView.geoLocationEnable = YES;
    ```

2. Add Two Keys in App's Info.plist. (Necessary to add iOS8)  
    - NSLocationWhenInUseUsageDescription  
    - NSLocationAlwaysUsageDescription  
![image](images/geo-plist.png)

3. User is required approval to get location information only when you started App at first time.  
    - String of additional key is displayed.  
![image](images/geo-dialog.png)