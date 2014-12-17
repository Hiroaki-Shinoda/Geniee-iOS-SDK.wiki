## Geniee SDK メディエーションの実装

Geniee SDK メディエーションは、Geniee SDK で iAd、AdMob などの SDK の広告をアプリに配信できる機能です。
複数のSDKに広告リクエストを配信して最適なネットワークを見つけることができるため、広告掲載率を最大化して収益アップを図ることができます。

以下の機能を備えています。
- Geniee SDK Mediationに iAd、AdMob などの広告 SDK の追加
- Geniee SDK Mediationで、各広告 SDK の配信比率の設定
- Geniee 管理画面で各広告 SDK へのリクエストパラメータの設定
- Geniee レポート画面で各広告 SDK から配信した広告の表示回数のレポートの連携

## Geniee SDK メディエーションの仕様

- 広告のサイズ  
  320×50  
  320x100  
  300x250  
  468x60  
  728x90  
  120x600

- 広告のリフレッシュ  
  Geniee 管理画面で設定したリフレッシュ秒数に従って広告がリフレッシュされます。

- 広告の操作方法  
  広告をタップすることにより、広告リンク先に遷移します。

- 広告のリンク先の起動方法  
  デフォルトブラウザアプリで起動します。

## Geniee SDK メディエーション Adapter の実装

Geniee SDK Mediation の Adapter の実装より、iAd、AdMob などの広告を配信できます。

- [[iAd広告の配信|Geniee-Mediation-Integration-For-iOS-iAd]]
- [[AdMob広告の配信|Geniee-Mediation-Integration-For-iOS-AdMob]]
