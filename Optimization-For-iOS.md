## 広告SDKの最適化

## IDFA (Identification For Advertisers) の利用

- iOS 6から追加された「IDFA」機能を利用します。
- 広告の配信に各端末で生成された IDFA を使用します。
- 利用可能端末のバージョン：iOS 6.0 以降のバージョン
- IDFAの使用制限について
    - ユーザーの各端末で「追跡型広告を制限」をオンに設定しますと IDFA は使用しません。

## 位置情報 GeoLocation の利用（オプション）

バージョン1.4.0以降のSDKで利用可能です。

1. パラメータ「geoLocationEnable」を「YES」に設定します。
    ```objc
    _adView.geoLocationEnable = YES;
    ```

2. アプリのInfo.plist内に2つキーを追加します。（iOS8では追加必要）
    - NSLocationWhenInUseUsageDescription
    - NSLocationAlwaysUsageDescription
![image](images/geo-plist.png)

3. アプリの初期起動時に、ユーザーは位置情報の取得許可を尋ねられます。
    - 追加したキーの文字列が表示されます。
![image](images/geo-dialog.png)