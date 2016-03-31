# アプリ内のWebViewに広告を表示させる

WebViewを用いてアプリケーションを構築する場合に、SDKを用いずに広告を表示する方法を説明します。
* UIWebView の場合
* WKWebView の場合

## UIWebView の場合

### ソースの取り込み

Xcodeプロジェクトに以下のファイルを取り込む。
 - GNAdWebviewJavascript.h
 - GNAdWebviewJavascript.m
 - gnjssdk.js

### HTMLファイルの編集

広告を表示するページのHTMLの`<head>`タグ内に以下を記載する。

```
<script type='text/javascript' src='gnjssdk.js'></script>
```

### Objective-Cコードの編集

WebViewを表示する画面のViewControllerに以下の対応をする。
GNAdWebviewJavascriptを生成し、初期化時にwebViewを渡す。

```
// 例
@implementation ViewController {
    UIWebView *webView;
    GNAdWebviewJavascript *webViewJsAd;
}

- (void)viewDidLoad {
// 略
    webViewJsAd = [[GNAdWebviewJavascript alloc] initWithWebView:webView];

    NSURL *url = [[NSBundle mainBundle] URLForResource:@"test" withExtension:@"html"];
    [webView loadRequest:[NSURLRequest requestWithURL:url]];
}
```

### ログ出力
WebViewで読み込むHTMLページの`<head>`タグ内に、以下を記載する。trueでログ出力し、falseでログ出力しない。

```
<script type='text/javascript'>geparams.debuglog = true;</script>
```

## WKWebView の場合

### IDFAとLATの取得処理を実装する

```
// 例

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

### Objective-Cコードの編集

WKWebViewを表示する画面のViewControllerに以下のコードを実装する。
下記コードでは、WKWebViewでのHTMLページのロード開始前に、Objective-Cのコードで取得したIDFAとLATをjavascriptのコードの形でWKWebViewに渡している。

```
- (void)viewDidLoad {
// 略
    NSString *setParams =
        [NSString stringWithFormat:@"var geparams = window.geparams || {}; "
                                   @"geparams.lat = %@; geparams.idfa = '%@';",
                                   [self canTracking] ? @(1) : @(0), [self idfa]];

    WKUserScript *userScript = [[WKUserScript alloc]
          initWithSource:setParams
           injectionTime:WKUserScriptInjectionTimeAtDocumentStart
        forMainFrameOnly:YES];

    WKUserContentController *userContentController = [[WKUserContentController alloc] init];
    [userContentController addUserScript:userScript];

    WKWebViewConfiguration *configuration = [[WKWebViewConfiguration alloc] init];
    configuration.userContentController = userContentController;
// 略
```

広告表示後に、広告をタップするとリンク先を外部ブラウザで開くための対応を行う。
WKNavigationDelegateを実装し、decidePolicyForNavigationAction内で opensafari=1 という文字列があるURLを読み込む際に外部ブラウザで開くようにする。以下のコードを参照。

```
// 例
- (void)webView:(WKWebView *)webView
    decidePolicyForNavigationAction:(WKNavigationAction *)navigationAction
                    decisionHandler:(void (^)(WKNavigationActionPolicy))decisionHandler {
    NSURL *url = navigationAction.request.URL;
    NSString *urlString = [url absoluteString];
    if ([urlString rangeOfString:@"opensafari=1"].location != NSNotFound) {
        [[UIApplication sharedApplication] openURL:url];
        decisionHandler(WKNavigationActionPolicyCancel);
        return;
    }
    decisionHandler(WKNavigationActionPolicyAllow);
}
```

### ログ出力
WebViewで読み込むHTMLページの`<head>`タグ内に、以下を記載する。trueでログ出力し、falseでログ出力しない。

```
<script type='text/javascript'>geparams.debuglog = true;</script>
```