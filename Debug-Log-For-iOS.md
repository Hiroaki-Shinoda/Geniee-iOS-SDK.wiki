## Debugログ出力

SDK 導入トラブルの解析には、Debugログ出力することで、原因を特定することができます。  
ただし、アプリリリース時にはログを出力しないようご注意下さい。

## Debugログ出力の設定

全てのログ出力フラグを設定します。
    ```objc
    _adView.GNAdlogPriority = GNLogPriorityInfo;
    ```

ログ出力フラグ設定一覧
    |  ログ出力フラグ       |  定義の意味               |
    |------------------------|--------------------------|
    GNLogPriorityInfo | 全てのログを出力
    GNLogPriorityWarn | WRANとERRORを出力
    GNLogPriorityNone | ログを出力しない