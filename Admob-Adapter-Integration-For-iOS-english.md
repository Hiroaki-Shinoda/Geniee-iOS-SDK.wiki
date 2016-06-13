## Delivery AdMob SDK via Geniee Ads

You can deliver Geniee Ads from AdMob SDK, use AdMob-Mediation-Adapter.

It have following function.
- Add Geniee AdNetwork to AdMob Advertising mediation  
- Display delivered Ads from Geniee-AdServers in the AdMob SDK  
- Setting Geniee App ID in AdMob ManagementScreen  
- Display ClickCounts, Ads delivered from Geniee in AdMob-ReportScreen.

## AdMob-Mediation-Adapter specifications

- Size Banner Ads  
  320×50  
  320x100  
  300x250  

- Refresh Ads  
  Refresh ads according to refresh-seconds setting in AdMob.

- How to operate Ads  
  Tapped Ads, move to Ad's link forward.

- Start how to Ad's link forward.  
  Start from Default Browser App.

## Setup to Install

o AdMob Adapter installation of SDK required for installation is as follows.

1. Install AdMob SDK
  [AdMob SDK StartGuide](https://developers.google.com/mobile-ads-sdk/docs/admob/ios/quick-start?hl=ja)

2. Implementation of AdMob SDK banner ads  
  [AdMob SDK バナー広告の実装](https://developers.google.com/mobile-ads-sdk/docs/admob/ios/banner?hl=ja)

3. Install Geniee SDK
  [Geniee SDK StartGuide](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

## AdMob SDK 経由 Geniee 広告配信の実装

1. AdMob メディエーションの設定

    AdMob管理画面より、AdMob メディエーションを設定します。  
    詳細手順：[AdMob メディエーションの設定](https://support.google.com/admob/answer/3124703?hl=ja&rd=1)

2. ADMOB メディエーションにカスタム イベントの作成

    AdMob管理画面より、カスタム イベントを作成します。  
    カスタム イベントに Adapter の情報を設定します。  
    詳細手順：[カスタム イベントの作成](https://support.google.com/admob/answer/3083407?hl=ja&ref_topic=3063091)

    - Label : 広告ネットワーク識別名前、任意設定可能。例：Geniee
    - Class Name : `GNAdMediationAdapter`
    - Parameter : GenieeのAppID,ログ出力フラグ　（カンマ区切り、「,ログ出力フラグ」の部分が省略可能です）

3. GNAdMediationAdapterライブラリの追加

    libAdsMediation/GNAdAdMobAdapter下の `libGNAdMediationAdapter-(version_number).a` をプロジェクトに追加します。  
    追加には、プロジェクトの「Build Phases」→「Link Binary With Libraries」にリンク追加します。

4. ビルド設定の「Other Linker Flags」に `-ObjC` の指定

    アプリのターゲットのビルド設定にある「Other Linker Flags」に `-ObjC` を追加します。

## AdMob SDK バナー広告の実装例

- AdMob SDK バナー広告の実装より、メディエーションの広告を配信できます。
    ```objc
    //  MyViewController.h

    #import <UIKit/UIKit.h>
    @class GADBannerView;
    @class GADBannerViewDelegate;

    @interface ViewController : UIViewController <GADBannerViewDelegate> {
        GADBannerView *bannerView_;
    }
    @end
    ```

    ```objc
    //  MyViewController.m
    @import GoogleMobileAds;

    #import "ViewController.h"

    @implementation MyViewController

    - (void)viewDidLoad
    {
        [super viewDidLoad];
        
        // Create a view of the standard size at the top of the screen.
        _bannerView = [[GADBannerView alloc] initWithFrame:CGRectMake(0.0,20.0,
                                                         GAD_SIZE_320x50.width,
                                                         GAD_SIZE_320x50.height)];
    
        // Change the ad unit ID to AdMob_Mediation_ID.
        _bannerView.adUnitID = @"YOUR_ADMOB_BANNER_UNIT_ID";
        _bannerView.delegate = self;
        _bannerView.rootViewController = self;
        [self.view addSubview:_bannerView];
    
        _bannerView.center = CGPointMake(self.view.center.x, _bannerView.center.y);
        // Load the ads with a general ad request.
        [_bannerView loadRequest:[GADRequest request]];
    }

    #pragma mark GADBannerViewDelegate impl

    // We've received an ad successfully.
    - (void)adViewDidReceiveAd:(GADBannerView *)adView {
        NSLog(@"Received ad successfully");
    }

    - (void)adView:(GADBannerView *)view
 didFailToReceiveAdWithError:(GADRequestError *)error {
        NSLog(@"Failed to receive ad with error: %@", [error localizedFailureReason]);
    }

    @end