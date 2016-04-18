# アプリ内のWebViewに広告を表示させる

WebViewを用いてアプリケーションを構築する場合に、SDKを用いずに広告を表示する方法を説明します。
* [共通の設定](#section_common)
* [UIWebView の場合](#section_uiwebview)
* [WKWebView の場合](#section_wkwebview)

## <a name="section_common">共通の設定

### App Transport Security の設定

App Transport Security を無効に設定します。アプリの Info.plist に以下の記述を追記してください。

```
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>
```

### 広告タグを貼る

対象のWebページのHTMLの広告を表示したい箇所に広告タグを貼ります。

```
<script type="text/javascript" src="http://(広告).js"></script>
```

#### 外部ブラウザ起動用キーワードの設定
管理画面で登録済みの外部ブラウザ起動用キーワード文字列をアプリ側にも設定します。アプリで読み込むHTMLファイルのheaderタグ内で最初に、以下のように設定します。管理画面で設定したキーワード文字列を配列で指定してください(キーワードが一つの場合でも同様です)。

```
<script>
    var clickkeywords = window.clickkeywords || {};
    clickkeywords = ["opensafari", "browser_open"];
</script>
```

管理画面で設定済みの外部ブラウザ起動用キーワード文字列は、広告のURLにパラメータとして付加されます。後述しますが、この文字列を含むURLを広告と判定し、広告をタップした際に外部ブラウザで開くように別途実装します。

## <a name="section_uiwebview">UIWebView の場合

### サンプル

サンプルは[こちら](https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/master/forWebViewApp/SDKlessUIWebView.zip)からダウンロードできます。

### ソースの取り込み

[こちら](https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/master/forWebViewApp)で提供されている以下のファイルをXcodeプロジェクトに取り込みます。
 - GNAdWebviewJavascript.h
 - GNAdWebviewJavascript.m
 - gnjssdk.js

### HTMLファイルの編集

広告を表示するページのHTMLの`<head>`タグ内に以下を記載します。

```
<script type='text/javascript' src='gnjssdk.js'></script>
```

### Objective-Cコードの編集

WebViewを表示する画面のViewControllerに以下の対応をしてください。
GNAdWebviewJavascriptを初期化し、初期化時にwebViewと外部ブラウザ起動用キーワードの配列を渡します。
外部ブラウザ起動用キーワードは、あらかじめ管理画面でゾーンID毎に登録している文字列です。複数の広告を表示する場合に複数の文字列が必要になるため配列で渡します。

```
// 例
@implementation ViewController {
    UIWebView *webView;
    GNAdWebviewJavascript *webViewJsAd;
}

- (void)viewDidLoad {
// 略¥
    webViewJsAd = [[GNAdWebviewJavascript alloc] initWithWebView:webView];

    NSURL *url = [[NSBundle mainBundle] URLForResource:@"test" withExtension:@"html"];
    [webView loadRequest:[NSURLRequest requestWithURL:url]];
}
```

### ログ出力
WebViewで読み込むHTMLページの`<head>`タグ内に、以下を記載しtrueを指定すると、ログ出力されます。IDFAやLATの値が正しいか確認する際に使用してください。記載がないか、falseの場合は出力されません。

```
<script type='text/javascript'>geparams.debuglog = true;</script>
```

## <a name="section_wkwebview">WKWebView の場合

### サンプル

サンプルは[こちら](https://github.com/geniee-ssp/Geniee-iOS-SDK/tree/master/forWebViewApp/SDKlessWKWebView.zip)からダウンロードできます。

### Objective-Cコードの編集

#### IDFAとLATの取得コード
IDFAとLATの値を取得するために以下のコードを実装します。

```
@import AdSupport;
```

```
// 例

- (NSString *)bundleId {
    return [[[NSBundle mainBundle] infoDictionary] objectForKey:@"CFBundleIdentifier"];
}

- (BOOL)canTracking {
    if (NSClassFromString(@"ASIdentifierManager")) {
        return [[ASIdentifierManager sharedManager] isAdvertisingTrackingEnabled];
    }
    return NO;
}

- (NSString *)idfa {
    if (NSClassFromString(@"ASIdentifierManager")) {
        return [[[ASIdentifierManager sharedManager] advertisingIdentifier]
            UUIDString];
    }
    return @"";
}
```

WKWebViewを表示する画面のViewControllerに以下のコードを実装します。

#### viewDidLoadの実装

viewDidLoad内に、下記に示すコードを実装します。WKWebViewでのHTMLページのロードが開始される前に、IDFAとLATの値をjavascriptコードの形でWKWebViewに渡しています。WKWebViewはページロード前に渡されたJavaScriptコードを実行します。

```
@interface ViewController () <WKNavigationDelegate, WKScriptMessageHandler>

@end

@implementation ViewController {
    WKWebView *webView;
    NSArray *keywords;
}
```

```
- (void)viewDidLoad {
// 略
    NSString *setParams =
        [NSString stringWithFormat:@"var geparams = window.geparams || {}; "
                                   @"geparams.lat = %@; geparams.idfa = '%@'; geparams.bundle = '%@';",
                                   ![self canTracking] ? @(true) : @(false), [self idfa], [self bundleId]];

    WKUserScript *userScriptSetParams = [[WKUserScript alloc]
          initWithSource:setParams
           injectionTime:WKUserScriptInjectionTimeAtDocumentStart
        forMainFrameOnly:YES];

    NSString *getKeywords =
        [NSString stringWithFormat:@"window.webkit.messageHandlers.bridgeKeywords.postMessage(clickkeywords);"];
    WKUserScript *userScriptKeywords = [[WKUserScript alloc]
          initWithSource:getKeywords
           injectionTime:WKUserScriptInjectionTimeAtDocumentEnd
        forMainFrameOnly:YES];

    WKUserContentController *userContentController =
        [[WKUserContentController alloc] init];
    [userContentController addUserScript:userScriptSetParams];
    [userContentController addUserScript:userScriptKeywords];
    [userContentController addScriptMessageHandler:self name:@"bridgeKeywords"];
// 略
}

- (void)userContentController:(WKUserContentController *)userContentController
      didReceiveScriptMessage:(WKScriptMessage *)message {
    if ([message.name isEqualToString:@"bridgeKeywords"]) {
        if ([message.body isKindOfClass:[NSArray class]]) {
            keywords = [NSArray arrayWithArray:message.body];
        }
    }
}
```

#### 広告タップ時の対応

広告表示後に、広告をタップするとリンク先を外部ブラウザで開くための対応をします。
ViewControllerにWKNavigationDelegateを実装し、decidePolicyForNavigationActionメソッド内で、管理画面で登録した外部ブラウザ起動用キーワード文字列があるURLを読み込む際に外部ブラウザで開くようにします。以下のコードを参照してください。

```
// 例
- (void)webView:(WKWebView *)webView
    decidePolicyForNavigationAction:(WKNavigationAction *)navigationAction
                    decisionHandler:(void (^)(WKNavigationActionPolicy))decisionHandler {
    NSURL *url = navigationAction.request.URL;
    NSString *urlString = [url absoluteString];
    for (NSString *keyword in keywords) {
        if ([urlString rangeOfString:keyword].location != NSNotFound) {
            [[UIApplication sharedApplication] openURL:url];
            decisionHandler(WKNavigationActionPolicyCancel);
            return;
        }
    }
    decisionHandler(WKNavigationActionPolicyAllow);
}
```

### ログ出力
WebViewで読み込むHTMLページの`<head>`タグ内に、以下を記載しtrueを指定すると、ログ出力されます。IDFAやLATの値が正しいか確認する際に使用してください。記載がないか、falseの場合は出力されません。

```
<script type='text/javascript'>geparams.debuglog = true;</script>
```