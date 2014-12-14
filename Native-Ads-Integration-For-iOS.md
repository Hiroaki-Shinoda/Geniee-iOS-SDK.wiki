## iOS ネイティブ広告の実装
ネイティブ広告は、完成した広告レイアウトを提供するのではなく、広告コンテンツ(部品)を提供することにより、オリジナルデザインで広告を配信する事ができます。タイトルや説明テキスト、アイコンなど、好きなデザインで配信する事が可能です。
広告インプレッション、広告クリックのトラキングは、広告SDKで処理します。

## 前提条件
ネイティブ広告実装の前提条件は、下記スタートガイドより、Geniee SDK をプロジェクトにインストールする必要です。
[スタートガイド](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

## 使用クラス
iOS ネイティブ広告配信には、下記クラスを使用します。
- GNNativeAdRequest 非同期でネイティブ広告を取得するクラス
- GNNativeAd ネイティブ広告のレンダリング情報を提供するクラス

## ネイティブ広告の取得

1. `GNNativeAdRequest` クラスの `initWithID:` 関数を使用して初期化します。

    ```objc
    GNNativeAdRequest *_nativeAdRequest = [[GNNativeAdRequest alloc] initWithID:@"YOUR_SSP_APP_ID"];
    ```

