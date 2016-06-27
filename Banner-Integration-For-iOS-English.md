## Implementation of Normal Banner Ads

### Implementation of iOS Banner Ads

Banner Ads are placed on top or under position of application screen.
The size setting of the Ad placement, it can be deployed as an in-line advertising or icon-based advertising.

### Ready for implementation

To implement the banner ads, you need to install Geniee SDK to the project. Please follow the Start Guide for the process. 
[Start Guide](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK-english)

### Class and protocol

iOS banner ad delivery use these following classes;
- GNAdView ---Asynchronous to get a banner ad, the class for display
- GNAdViewDelegate ---Banner advertising cycle event processing protocol

### Acquisition and display of banner ads

0. Add project to `GNAdSDK.framework`[Start Guide](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK-english)

1. Import `GNAdView.h`
    ```objc
    #import <GNAdSDK/GNAdView.h>
    ```

2. Select protocol `GNAdViewDelegate`
    ```objc
    @interface MyViewController : UIViewController<GNAdViewDelegate>
    {
    }
    ```

3. Declare `GNAdView` variable
    ```objc
    GNAdView *_adView;
    ```

4. Initialize an instance of `GNAdView`
    ```objc
    _adView = [[GNAdView alloc] initWithFrame:CGRectMake(0, 20, 320, 50)
                                   adSizeType:GNAdSizeTypeSmall appID:@"YOUR_SSP_APP_ID"];
    ```
in it WithFrame parameter set Advertising screen arrangement region.
ad Size Type parameter set Advertising size type.
"YOUR_SSP_APP_ID" set ManagementID of AdvertisingZone on Geniee.

5. Set delegate of `GNAdView`
The banner advertisement processing cycle event will be notified via the delegate.
Set the instance variable adopted `GNAdViewDelegate` protocol.
    ```objc
    _adView.delegate = self;
    ```

6. Set rootViewController of `GNAdView`
    ```objc
    _adView.rootViewController = self;
    ```

7. Add Advertising on the screen.
    ```objc
    [self.view addSubview:_adView];
    ```

8. load Advertising, and display it.
    ```objc
    [_adView startAdLoop];
    ```

9. When you release the instance of `GNAdView`, it set refresh stop and delegate to `nil`.
    ```objc
    - (void)dealloc
    {
        [_adView stopAdLoop]; 
        _adView.delegate = nil;
    }
    ```

- Example MyViewController's implementation：
    ```objc
    #import <GNAdSDK/GNAdView.h>

    @interface MyViewController : UIViewController<GNAdViewDelegate>
    {
       GNAdView *_adView;
    }
    @end

    @implementation MyViewController

    - (void)viewDidLoad {
        [super viewDidLoad];

        _adView = [[GNAdView alloc] initWithFrame:CGRectMake(0, 20, 320, 50)
                                       adSizeType:GNAdSizeTypeSmall appID:@"YOUR_SSP_APP_ID"];
        _adView.delegate = self;
        _adView.rootViewController = self;
        [self.view addSubview:_adView];

        _adView.center = CGPointMake(self.view.center.x, _adView.center.y);
        [_adView startAdLoop];
    }

    - (void)dealloc
    {
        [_adView stopAdLoop];
        _adView.delegate = nil;
    }
    ```

### Setting of Advertising size type

It can deploy as Icon-based advertising and in-line advertising from AdvertisingZone size type setting.
- Banner-based advertising : GNAdSizeTypeSmall、GNAdSizeTypeTall、GNAdSizeTypeW320H100
- Icon-based advertising   : GNAdSizeTypeW57H57、GNAdSizeTypeW76H76

    |  The definition of adSizeType  |  The meaning of definition  |
    |------------------------|--------------------------|
    GNAdSizeTypeSmall | 320x50
    GNAdSizeTypeTall | 300x250
    GNAdSizeTypeW320H100 | 320x100
    GNAdSizeTypeW57H57 | 57x57
    GNAdSizeTypeW76H76 | 76x76

### Banner Rotation (refresh)

From the management screen, you can set the banner rotation (refresh).  
If you set, it will automatically refreshed with ads interval specified number of seconds (30 to 120).  
If you want to stop the refresh, it will be possible with either the following methods.  
- From the management screen, and disable "Enable banner rotation".  
- Call `stopAdLoop` function.  

    ```objc
    - (void)dealloc
    {
        [_adView stopAdLoop];
        _adView.delegate = nil;
    }
    ```

### `GNAdViewDelegate` protocol

- Implement CallBack function of `GNAdViewDelegate`, you will receive the advertisement processing cycle events.
    ```objc
    @protocol GNAdViewDelegate <NSObject>

    @optional

    /// It will be sent when the reading of the advertising data has been completed.
    - (void)adViewDidReceiveAd:(GNAdView *)adView;

    /// It will be sent to when that failed to read the ad in the cause such as a network error.
    - (void)adView:(GNAdView *)adView didFailReceiveAdWithError:(NSError *)error;

    /// It will be sent immediately before the terminal of the browser by advertising of touch is started.
    - (BOOL)shouldStartExternalBrowserWithClick:(GNAdView *)adView landingURL:(NSString *)landingURL;

    /// Will be sent immediately before the terminal of the browser by advertising of touch is started.
    - (void)adViewWillShowInDefaultBrowser:(GNAdView *)adView;

    /// Ad is tapped, will be sent immediately before the in-app browser is started.
    - (void)adViewWillShowInInternalBrowser:(GNAdView *)adView;

    /// It will be sent immediately before the terminal of the browser is started up by the operation of the in-app browser.
    - (void)adViewWillShiftToDefaultBrowser:(GNAdView *)adView;

    /// It will be sent immediately before the application within the browser is closed.
    - (void)adViewWillTerminateInternalBrowser:(GNAdView *)adView;

    @end
    ```

### Control of screen transition landing page

Landing page of Ads, to start an external browser by default.  
Call Back function implementation of `GNAdViewDelegate`,  
it is possible to start in-app browser with URL of the landing page.  
In addition, by the return value of function, and control that you do not launch an external browser.  
- YES → Start external browser.  
- NO  → Don't start external browser.

    ```objc
    /**
     * Sent before ad begins open landingURL in External Browser.
     *
     * @param adView The GNAdView Ad.
     * @param landingURL The URL of the landing page.
     * @return BOOL YES if the ad should begin start External Browser; otherwise, NO .
     */
    - (BOOL)shouldStartExternalBrowserWithClick:(GNAdView *)adView landingURL:(NSString *)landingURL;
    ```

### Expansion and contraction of the advertising display area

Expansion and contraction of the advertising display area.
- Change of the display area

    ```objc
        _adView = [[GNAdView alloc] initWithFrame:CGRectMake(0, 20, 320, 50)
                                       adSizeType:GNAdSizeTypeSmall appID:@"YOUR_SSP_APP_ID"];
        _adView.delegate = self;
        _adView.rootViewController = self;
        [self.view addSubview:_adView];
        // Expansion of 320x50 banner ad
        // frame:Display area ,adSize:Set in management screen ad sizes
        [_adView showBannerWithFrame:CGRectMake(0, 20, 375, 58)
                                     adSize:CGSizeMake(320, 50)];
        [_adView startAdLoop];
    ```

### For use of the iOS SDK from Swift

To take advantage of the iOS SDK (Objective-C) class from the Swift, is available by writing the import statement of the header files in a file called Objective-C bridging header.
- Add `<ProjectName>-Bridging-Header.h` file to the project.
- Describes the import statement in `<ProjectName>-Bridging-Header.h` file.

    ```objc
    #import <GNAdSDK/GNAdView.h>
    ````
- Set the file name in the "Build Settings" in the project. 
Select target from Project Root, and set `<ProjectName>-Bridging-Header.h` to 「Build Settings」->「Swift Compiler - Code Generation」->「Objective-C bridging header」
![image](images/swift-bridging.png)

- Example implementation of MyViewController.swift：
    ```swift
    import UIKit

    class MyViewController: UIViewController, GNAdViewDelegate {

        var _adView : GNAdView = GNAdView(frame: CGRectMake(0, 20, 320, 50),
                                     adSizeType:GNAdSizeTypeSmall,
                                          appID:"YOUR_SSP_APP_ID")

        override func viewDidLoad() {
            super.viewDidLoad()
            
            _adView.delegate = self
            _adView.rootViewController = self
            //_adView.bgColor = YES
            //_adView.geoLocationEnable = YES
            //_adView.GNAdlogPriority = GNLogPriorityInfo
            _adView.center = CGPointMake(self.view.center.x, _adView.center.y);
            
            self.view.addSubview(_adView)
            _adView.startAdLoop()
        }

        func shouldStartExternalBrowserWithClick(nativeAd: GNAdView, landingURL: String) -> Bool {
            NSLog("ViewController: shouldStartExternalBrowserWithClick : %@.", landingURL);
            return true;
        }
    }
    ```

# Implementation of the simultaneous acquisition of multiple frame advertising
Simultaneous acquisition of multiple ads and implemented is on these following methods;

- In the same time you get the number frame of the ad, and initializes the instance by specifying the AppID of multiple frames.
- You can simultaneously acquire up to 10 frame of the ad.
- Separate each AppID by a comma, please do not put a space between the AppID.

    ```objc
    _adViewRequest = [[GNAdViewRequest alloc] initWithID:@"APPID1,APPID2,APPID3,...,APPID10"];
    ```
- If you want to exclude ads duplicate when you get multiple AdsZones of advertising at the same time,  
  please uncheck "whether to use banner rotation" each AdZones in the management screen.

### Class and protocol  
Ad simultaneous acquisition iOS multiple AdZones, use the following class.  
- GNAdViewRequest → Acquisition class multiple AdZones of the ads in asynchronous  
- GNAdView → Advertising class displays  
- GNAdViewRequestDelegate → Use protocol to receive the advertising load results  

### Get Multiple AdZones of Ads

1. Import `GNAdViewRequest.h` and `GNAdView.h`
    ```objc
    #import <GNAdSDK/GNAdViewRequest.h>
    #import <GNAdSDK/GNAdView.h>
    ```

2. Use `GNAdViewRequestDelegate` protocol
    ```objc
    @interface TableViewController () <GNAdViewRequestDelegate>
    {
    }
    ```

3. Declare the variable of `GNNativeAdRequest`
    ```objc
    GNAdViewRequest *_adViewRequest;
    ```

4. Initialize the instance of `GNNativeAdRequest`
    ```objc
    _adViewRequest = [[GNAdViewRequest alloc] initWithID:@"APPID1,APPID2,APPID3,...,APPID10"];
    ```

5. Set the delegate of `GNAdViewRequestDelegate`
The results of multiple ads load event, you will be notified via the delegate.  
Set the instance variable implements `GNAdViewRequestDelegate` protocol.
    ```objc
    _adViewRequest.delegate = self;
    ```

6. Load the acquisition of multiple ads
    ```objc
    [_adViewRequest loadAds];
    ```

7. Implementation of `GNAdViewRequestDelegate` protocol  
Implement Call Back function of `GNAdViewRequestDelegate`, you will receive the results of native ad load event.  
    ```objc
    - (void)gnAdViewRequestDidReceiveAds:(NSArray*)gnAdViews;
    - (void)gnAdViewRequest:(GNAdViewRequest *)request didFailToReceiveAdsWithError:(NSError *)error;
    ```
Received Advertisement `GNAdView` is passed in `gnAdViews` argument of the array.  
The distribution processing of multiple Ads will be done in `AppID` information of `GNAdView`.  
The number of elements in the array `gridView`：  
    - In case of one `GNAdViewRequest` , when you initialize, specify one App_ID  
    - In case of multi `GNAdViewRequest`,when you initialize, specify multi App_ID

8. When you release the instance of `GNAdViewRequest`and set the delegate to `nil`.
    ```objc
    - (void)dealloc
    {
        _adViewRequest.delegate = nil;
    }
    ```

- Example implementation of UITableViewController：
    ```objc
    #import <GNAdSDK/GNAdViewRequest.h>
    #import <GNAdSDK/GNAdView.h>

    @interface TableViewController () <GNAdViewRequestDelegate>
    {
        GNAdViewRequest *_adViewRequest;
    }
    @property (nonatomic, strong) NSMutableArray *cellDataList;
    @end

    @implementation TableViewController

    - (void)viewDidLoad {
        [super viewDidLoad];

        _adViewRequest = [[GNAdViewRequest alloc] initWithID:@"APPID1,APPID2,APPID3,...,APPID10"];
        _adViewRequest.delegate = self;
        [_adViewRequest loadAds];
    }

    - (void)gnAdViewRequestDidReceiveAds:(NSArray*)gnAdViews
    {
        for (GNAdView *adView in gnAdViews) {
            // You can identify the GNAdView by using the zoneID field of GNAdView.
            //if ([adView.zoneID isEqualToString:@"YOUR_SSP_APP_ID"]) {
            //    [_cellDataList addObject:adView];
            //}
            [_cellDataList addObject:adView];
        }
    }

    - (void)gnAdViewRequest:(GNAdViewRequest *)request didFailToReceiveAdsWithError:(NSError *)error
    {
        NSLog(@"TableViewController: didFailToReceiveAdsWithError : %@.", [error localizedDescription]);
    }
    ```

### Render Advertisements

Render acquired multiple ads  
- In order to Ad Rendering, it must be specifying display area size and ad size.

    ```objc
    - (void)showBannerWithFrame:(CGRect)frame adSize:(CGSize)adSize;
    ```
- frame  → Display area size, area size to display ads in App  
- adSize → Ad size, ad size that you specified when AdZone registered in the management screen

Example Rendering implementation  
- Example implementation of UITableViewController：
    ```objc
    - (NSInteger)numberOfSectionsInTableView:(UITableView *)tableView
    {
        return 1;
    }

    - (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
    {
        return _cellDataList.count;
    }

    - (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
    {
        static NSString *CellIdentifier = @"SampleDataCell";
        TableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:CellIdentifier forIndexPath:indexPath];
        
        if ([[_cellDataList objectAtIndex:indexPath.row] isKindOfClass:[GNAdView class]]) {
            GNAdView *adView = (GNAdView *)[_cellDataList objectAtIndex:indexPath.row];
            if (adView != nil) {
                // remove old adview from cell
                ...
                // add adView to cell
                [cell addSubview:adView];
                // show adView with frame and adsize
                [adView showBannerWithFrame:CGRectMake(0, 0, 320, 50)
                                     adSize:CGSizeMake(320, 50)];
                // start auto-refreshing
                [adView startAdLoop];
                ...
            }
        }　else {
            // Display processing of the cell than GNNativeAd
        }
        return cell;
    }
    ```

### Ad impressions report

Impression of generation timing  
- Advertising of rendering both, will be reported automatically impression is generated.  
- For impressions that has been already reported on advertising, it can not be reported again.  
- New advertising display, re-acquire the advertisement (or refresh) is required.  

### Ad click tracking

- When Ads is clicked, it will start the landing page of advertising in an external browser.  
- Automatically counts the number of times the ad clicks.  

### Control of screen transition landing page

Landing page of the ad, start an external browser by default.  
CallBack function implementation of `GNAdViewRequestDelegate`,  
it is possible to start in-app browser with the URL of the landing page.  
In addition, by the return value of the function, and control that you do not launch an external browser.  
- YES → Start the external browser  
- NO  → Don't start the external browser

    ```objc
    - (BOOL)shouldStartExternalBrowserWithClick:(GNAdView *)gnAdView landingURL:(NSString *)landingURL;
    ```

### Simultaneous re-acquisition of multiple ads  

- New ad, you need to re-acquisition of advertising.
    ```objc
    [_adViewRequest loadAds];
    ```

- Example implementation of UITableViewController：
    ```objc
    - (void)scrollViewDidScroll:(UIScrollView *)scrollView
    {
        [_adViewRequest loadAds];
    }
    ```

- Receive acquisition result in CallBack function of `GNAdViewRequestDelegate`.
    ```objc
    - (void)gnAdViewRequestDidReceiveAds:(NSArray*)gnAdViews;
    - (void)gnAdViewRequest:(GNAdViewRequest *)request didFailToReceiveAdsWithError:(NSError *)error;
    ```

## About using iOS SDK from Swift

You can take advantage of iOS SDK (Objective-C) class from the Swift, is available by writing the import statement of header files in a file called Objective-C bridging header.
- Add `<ProjectName>-Bridging-Header.h` file to project.
- Write Import-Sentence in `<ProjectName>-Bridging-Header.h` file.

    ```objc
    #import <GNAdSDK/GNAdViewRequest.h>
    #import <GNAdSDK/GNAdView.h>
    ````
- Set file name in the "Build Settings" in project.
In settings, select a target in the project root, and set `<ProjectName>-Bridging-Header.h` to 
「Build Settings」->「Swift Compiler - Code Generation」->「Objective-C bridging header」.
![image](images/swift-bridging.png)