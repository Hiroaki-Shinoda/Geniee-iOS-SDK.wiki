## Debugログ出力

SDK 導入トラブルの解析には、Debugログ出力することで、原因を特定することができます。  
ただし、アプリリリース時にはログを出力しないようご注意下さい。

## Debugログ出力の設定

- ログ出力フラグを設定します。
    ```objc
    _adView.GNAdlogPriority = GNLogPriorityInfo;
    ```

- ログ出力フラグの設定一覧

    |  ログ出力フラグ   |  出力レベル  |
    |---------------- |------------|
    GNLogPriorityInfo | 全てのログを出力
    GNLogPriorityWarn | WRANとERRORを出力
    GNLogPriorityNone | ログを出力しない
<<<<<<< HEAD
=======

## ログのレベルに応じた出力メッセージ

- ログレベル：ERROR

    | コード | 出力条件 | 出力メッセージ |
    |-------|--------|-------------|
    | E001 | GNAdView初期化時に引数adSizeにnullを指定 | Please set adSizeType argument. |

- ログレベル：WARN

- ログレベル：INFO
>>>>>>> FETCH_HEAD
