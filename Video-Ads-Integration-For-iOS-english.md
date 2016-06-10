### Implementation of Video Ads

Video ads are as well as interstitial ads, full-screen advertising, start-up of the application, video of pre-roll, such as level reading of the game, will be displayed at the time of screen switching apps.

## Ready for Implementation
Implementation preparation of video ads following Start guide,
it is necessary to install a Geniee SDK to the project. 
[Start Guide](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

## Class and protocol
iOS video ad delivery use this following class.
- GNAdVideo   Asynchronous retrieve the video ads, the class for display
- GNAdVideoDelegate   Interstitial cycle event processing protocol

## Initialization of video ads

0. Add `GNAdSDK.framework` to project. [Start Guide](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

1. Import `GNAdVideo.h`.
    ```objc
    #import <GNAdSDK/GNAdVideo.h>
    ```

2. Apply `GNAdVideoDelegate` protocol.
    ```objc
    @interface MyViewController : UIViewController<GNAdVideoDelegate>
    {
    }
    ```

3. Declare a variable of `GNAdVideo`.
    ```objc
    GNAdVideo *_videoAd;
    ```

4. Initializes an instance of `GNAdVideo`.
    ```objc
    _videoAd = [[GNAdVideo alloc] initWithID:@"YOUR_SSP_APP_ID_FOR_VIDEO"];
    ```
YOUR_SSP_APP_ID sets management ID of AdsZone in Geniee.

5. Set the delegate of `GNAdVideo`. 
Video ad processing cycle events will be notified via delegate.
Set `GNAdVideoDelegate` the instance variable adopted protocol.
    ```objc
    _videoAd.delegate = self;
    ```

6. Set the rootViewController of `GNAdVideo`.
    ```objc
    _videoAd.rootViewController = self;
    ```

7. When you release the instance of `GNAdVideo`, and set the delegate to `nil`.
    ```objc
    - (void)dealloc
    {
        _videoAd.delegate = nil;
    }
    ```

- Example Implementation of MyViewController：
    ```objc
    // MyViewController.h

    #import <GNAdSDK/GNAdVideo.h>

    @interface MyViewController : UIViewController<GNAdVideoDelegate>
    {
       GNAdVideo *_videoAd;
    }
    @end
    ```

    ```objc
    //  MyViewController.m

    @implementation MyViewController

    - (void)viewDidLoad {
        [super viewDidLoad];

        _videoAd = [[GNAdVideo alloc] initWithID:@"YOUR_SSP_APP_ID_FOR_VIDEO"];
        _videoAd.delegate = self;
        _videoAd.rootViewController = self;
    }

    - (void)dealloc
    {
        _videoAd.delegate = nil;
    }
    @end
    ```

## Video ads load

Load the video ad display for the tag from Ad server.
GNAdVideo is preloaded before display, it is recommended that you use at the appropriate time to prepare for the ad has been completed.
- If it success to load, it will be notified by `onGNAdVideoReceiveSetting` callback function of delegate.
- If it fail to load, it will be notified by `onGNAdVideoFailedToReceiveSetting` callback function of delegate.

    ```objc
    [_videoAd load];
    ```

## Display of video ads

When you are ready to display video ads, you must see if you are ready before displaying.
- In the following example, to display the video ads at the time of the screen transition.

    ```objc
    - (void)showEventFunc
    {
        if ([_videoAd isReady]) {
            [_videoAd show:self];
        }
    }
    ```

    - Parameter `self`：Variable of ViewController of the current screen

## Update of video ads

Display of new video ad, you will need to display to re-load the ad.

## Set of alternative interstitial ads

- Video ad when there is no stock or acquisition failure, you can display an alternative interstitial ads.
- Setting of alternative interstitial ads, set management ID of interstitial placements.

    ```objc
    [_videoAd setAlternativeInterstitialAppID:@"YOUR_SSP_APP_ID_FOR_INTERSTITIAL"];
    ```

## GNAdVideoDelegate protocol

- `GNAdVideoDelegate`のコールバック関数実装し、広告処理サイクルイベントを受け取ります。

    ```objc
    @protocol GNAdVideoDelegate <NSObject>

    @required

    /// 広告データの読み込みが完了した時に送られます。
    - (void)onGNAdVideoReceiveSetting;

    @optional

    /// ネットワークエラー等の原因で広告の読み込みに失敗した時に送られます。
    - (void)onGNAdVideoFailedToReceiveSetting;

    /// 動画広告画面が閉じられる直後に送られます。
    - (void)onGNAdVideoClose;

    /// 管理画面より、広告画面に設置したボタンがタップされ、
    /// 代替インタースティシャル広告画面が閉じられる直後に送られます。
    /// タップされたボタンの番号は、`nButtonIndex`パラメータで通知されます。
    - (void)onGNAdVideoButtonClick:(NSUInteger)nButtonIndex;

    @end
    ```

## SwiftからiOS SDK の利用について

SwiftからiOS SDK (Objective-C) クラスを利用するには、Objective-C bridging headerと呼ばれるファイルに
ヘッダファイルのインポート文を書くことで可能です。
- `<プロジェクト名>-Bridging-Header.h`ファイルをプロジェクトに追加します。
- `<プロジェクト名>-Bridging-Header.h`ファイルにインポート文を記述します。

    ```objc
    #import <GNAdSDK/GNAdVideo.h>
    ````
- ファイル名をプロジェクトの「Build Settings」に設定します。  
設定には、プロジェクトルートでターゲットを選択し、「Build Settings」->「Swift Compiler - Code Generattion」->「Objective-C bridging header」に　`<プロジェクト名>-Bridging-Header.h`を設定します。  
![image](images/swift-bridging.png)