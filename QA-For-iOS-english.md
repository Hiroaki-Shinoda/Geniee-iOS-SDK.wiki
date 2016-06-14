## Frequently Asked Questions (Q&A)

Q: Is there a type of SDK that does not use "ARC".

A: By enabling the ARC to a non-ARC project, you can correctly link SDK of the ARC.  
     [ARC Enable configuration steps](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)  
     In addition, ARC enabled setting will never be short of an impact on the library of other non-ARC.

---

Q: APP_ID to be set in the SDK What kind of ID do.

A: It is management for the ID issued by AdsDeliveryZone from Geniee.

---

Q: Can you tell us the meaning of the type of set to SDK `adSizeType` argument?

A: If you want to know about kind of argument, please see the document [setting of ad size type].

---

Q: AdsZone of 320x100 size has been displayed shifted to upper position on Screen. What do I need to do?

A: It is necessary to set `GNAdSizeTypeW320H100` to `adSizeType` parameters that are in SDK implementation source.

---

Q: `Undefined _OBJC_CLASS_$_ASIdentifierManager`のビルドエラーがあります。

A: Xcodeプロジェクトに`AdSupport.framework`フレームワークを追加お願いします。

---

Q: SDK は、64 bitをサポートできますか。

A: はい、32 bit / 64 bit 両方ををサポートできます。

---

Q: SDK は、swift言語をサポートできますか。

A: はい、Objective-C bridging headerを使用することで、swift言語をサポートできます。

---

Q: 広告が表示されません。

A: 以下を確認していただくようお願いします。
  - SDKに配信用`APP_ID`を設定していますか。
  - `APP_ID`のゾーンにアドソースが登録されていますか。
  - 登録したアドソースの「配信状況」は、「配信中」になっていますか。
  - Debugログ出力を設定した上で、ログには、エラーが発生していますか。
  - 解決できない場合、媒体営業担当までお問い合わせお願いします。（media@geniee.co.jp）