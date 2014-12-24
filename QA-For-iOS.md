## よくある質問(Ｑ＆Ａ)

Q: 「ARC」を使わないタイプの SDK はあるか。

A: 非ARCプロジェクトにARCを有効にすることで、ARCのSDKを正しくリンクできます。
    [ARCを有効にする手順](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)  
    また、ARC有効の設定は、他の非ARCのライブラリに影響を及ばすことはありません。

---

Q: SDKに設定する`APP_ID`は、どのようなIDですか。

A: Geniee 側から発行した枠の管理用IDです。

---

Q: SDKに設定する`adSizeType`引数の種類の意味を教えてください。

A: 引数の種類について、[広告のサイズタイプの設定](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Banner-Integration-For-iOS)を参照してください。

---

Q: 320x100サイズの広告枠が上方部にずれて掲載されています。

A: SDK の実装ソースの`adSizeType`パラメータに`GNAdSizeTypeW320H100`を設定してください。

---

Q: `Undefined _OBJC_CLASS_$_ASIdentifierManager`のビルドエラーがあります。

A: Xcodeプロジェクトに`AdSupport.framework`フレームワークを追加してください。

---

Q: インタースティシャル広告の表示を高速化できますか。

A: あらかじめ広告タグをロードしておくことで、[インタースティシャル広告表示の高速化](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Interstitial-Integration-For-iOS)できます。

---

Q: SDK は、64 bitをサポートしていますか。

A: はい、32 bit / 64 bit 両方ををサポートしています。

---

Q: SDK は、swift言語をサポートしていますか。

A: はい、Objective-C bridging headerを使用することで、swift言語をサポートできます。

---

Q: 広告が表示されません。

A: 以下を確認していただくようお願いします。
  - SDKに配信用`APP_ID`を設定していますか？
  - `APP_ID`のゾーンにアドソースを登録していますか？
  - 登録したアドソースの「配信状況」は、「配信中」でしょうか？
  - Debugログ出力を設定した上で、ログには、エラーが発生していますか？