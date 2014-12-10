# スタートガイド

このガイドでは、アプリにGeniee 広告 SDK をインストール手順を説明します。

インストール手順:

1. Geniee SDK をダウンロードします。
1. Geniee SDK を Xcode プロジェクトに追加します。

## Geniee SDK をダウンロードする

以下の URL から Geniee iOS SDK をダウンロードします。

- **[Geniee iOS SDK.zip](https://github.com/geniee-ssp/Geniee-iOS-SDK/releases)**

## Geniee SDK を Xcode プロジェクトに追加する

1. Geniee iOS SDK を解凍します。
2. プロジェクトにファイルを追加します。  
Xcodeのプロジェクトエクスプローラーのプロジェクトアイコンを右クリックし、［Add Files to.. ］より、GNAdSDK フォルダを追加します。  
("Copy items if needed"のチェックを入れる)  
![image](images/add-file.jpg)  
![image](images/add-sdk.jpg)
3. 必要なフレームワークを追加します。  
必要なフレームワークが、アプリケーションプロジェクトに追加されていることを確認します。  
フレームワークを追加するには、プロジェクト設定を開き、［Build Phases］を選択し、［Link Binary With Libraries］を展開して、次のフレームワークを追加します。
	* `UIkit.framework`
	* `AdSupport.framework`
	* `CoreGraphics.framework`
	* `CoreLocation.framework`
	* `CoreTelephony.framework`
	* `libxml2.dylib`
	* `SystemConfiguration.framework`
	* `AVFoundation.framework`
	* `AudioToolbox.framework`
	* `CoreFoundation.framework`
	* `CoreMedia.framework`
	* `QuartzCore.framework`
	* `MessageUI.framework`
	* `Foundation.framework`
	* `iAd.framework`