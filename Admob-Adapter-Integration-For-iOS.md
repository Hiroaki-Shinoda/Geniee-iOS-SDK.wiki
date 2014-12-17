## AdMobメディエーションAdapterの実装

AdMobメディエーションAdapterは、AdMob広告メディエーションで Geniee SDK から広告を配信するためのライブラリです。

以下の機能を備えています。
- AdMob広告メディエーションに Geniee SDK 広告ネットワークの追加
- AdMob SDKで Geniee アドサーバから配信した広告の表示
- AdMob管理画面で Geniee アプリIDの設定
- AdMobレポート画面で Geniee から配信した広告の表示回数、クリック回数のレポート連携

## AdMobメディエーションAdapterの仕様

- 広告のサイズ  
  320×50  
  320x100  
  300x250  
  468x60  
  728x90  
  120x600

- 広告のリフレッシュ  
  AdMobで設定したリフレッシュ秒数に従って広告がリフレッシュされます。

- 広告の操作方法  
  広告をタップすることにより、広告リンク先に遷移します。

- 広告のリンク先の起動方法  
  デフォルトブラウザアプリで起動します。

## 実装準備

AdMob Adapter 導入に必要な SDK は次の通りです。
- AdMob SDK  
  [AdMob SDK バナーの導入手順](https://developers.google.com/mobile-ads-sdk/docs/admob/fundamentals?hl=ja#ios)
- Geniee SDK  
  [Geniee SDK の導入手順](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

## AdMob メディエーションへの実装

1. AdMob メディエーションの設定

    AdMob管理画面より、AdMob メディエーションを設定します。  
    詳細については、[AdMob メディエーション](https://support.google.com/admob/answer/3124703?hl=ja&rd=1)を参考にしてください。

2. ADMOB メディエーションにカスタム イベントの作成

    AdMob管理画面より、ADMOB メディエーションにカスタム イベントの作成します。  
    詳細については、[カスタム イベントを作成する](https://support.google.com/admob/answer/3083407?hl=ja&ref_topic=3063091)を参考にしてください。  
    - Label : 広告ネットワーク識別名前、任意設定可能。例：Geniee
    - Class Name : GNAdMediationAdapter
    - Parameter : GenieeのアプリID,ログ出力フラグ　（カンマ区切り、「,ログ出力フラグ」の部分が省略可能です）

3. AdMob Adapter ライブラリの追加
