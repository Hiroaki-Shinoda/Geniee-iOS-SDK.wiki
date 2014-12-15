## iOS ネイティブ広告の実装
ネイティブ広告は、完成した広告レイアウトを提供するのではなく、広告コンテンツ(部品)を提供することにより、オリジナルデザインで広告を配信する事ができます。タイトルや説明テキスト、アイコンなど、好きなデザインで配信する事が可能です。
広告インプレッション、広告クリックのトラキングは、広告SDKで処理します。

## 実装準備
ネイティブ広告の実装準備は、下記スタートガイドより、Geniee SDK をプロジェクトにインストール必要です。
[スタートガイド](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

## 使用クラス
iOS ネイティブ広告配信には、下記クラスを使用します。
- GNNativeAdRequest 非同期でネイティブ広告を取得するクラス
- GNNativeAd ネイティブ広告の情報を提供するクラス

## ネイティブ広告の取得

1. `GNNativeAdRequest.h`と`GNNativeAd.h`ををインポートします。
    ```objc
    #import "GNNativeAdRequest.h"
    #import "GNNativeAd.h"
    ```

2. `GNNativeAdRequest`の変数を宣言します。
    ```objc
    GNNativeAdRequest *_nativeAdRequest;
    ```

3. `GNNativeAdRequest` のインスタンスを初期化します。
    ```objc
    _nativeAdRequest = [[GNNativeAdRequest alloc] initWithID:@"YOUR_SSP_APP_ID"];
    ```

4. `GNNativeAdRequest`のdelegateを設定します。
ネイティブ広告取得の成功、失敗は、delegate経由で通知されます。
    ```objc
    _nativeAdRequest.delegate = self;
    ```

5. ネイティブ広告をロードします。
    ```objc
    [_nativeAdRequest loadAds];
    ```

UITableViewControllerの実装例：

    ```objc
    #import "GNNativeAdRequest.h"
    #import "GNNativeAd.h"

    @interface MyTableViewController () <GNNativeAdRequestDelegate>
    {
        GNNativeAdRequest *_nativeAdRequest;
    }
    @end

    @implementation MyTableViewController

    - (void)viewDidLoad {
        [super viewDidLoad];

        _nativeAdRequest = [[GNNativeAdRequest alloc] initWithID:@"YOUR_SSP_APP_ID"];
        _nativeAdRequest.delegate = self;
        [_nativeAdRequest loadAds];
    }
    @end
    ```