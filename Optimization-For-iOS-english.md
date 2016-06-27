## Optimization of Ad Delivery

It realises optimal ad delivery to use IDFA and Position information, etc.  
And we can maximize revenue to your Ad-Zone.

## Use IDFA (Identification For Advertisers)

- Use "IDFA" function added from iOS 6.  
- Use the IDFA, which is generated at each terminal for ad delivery.  
- Version of the available terminal：later version iOS 6.0 
- Restriction of using IDFA
    - Turn on the "Limit Ad Tracking" in user each terminal, then IDFA can not be used.

## Use "GeoLocation" Location Information (optional)

It is available SDK 1.4.0 or a later version.

1. Set "geoLocationEnable" parameter to "YES"  
    ```objc
    _adView.geoLocationEnable = YES;
    ```

2. Add Two Keys in App's Info.plist. (Necessary to add iOS8)  
    - NSLocationWhenInUseUsageDescription  
    - NSLocationAlwaysUsageDescription  
![image](images/geo-plist.png)

3. User will be asked to obtain permission of the location information, only on the first time using the app
    - String of additional key is displayed.  
![image](images/geo-dialog.png)