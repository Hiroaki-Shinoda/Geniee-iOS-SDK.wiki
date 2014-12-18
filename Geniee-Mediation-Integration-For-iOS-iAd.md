## Geniee メディエーションの iAd Adapter

Geniee メディエーションの iAd Adapterは、Geniee SDK 広告メディエーションで iAd から広告を配信するためのライブラリです。

## 実装準備

iAd Adapter 導入に必要な SDK の導入は次の通りです。

1. Geniee SDK の導入  
  [Geniee SDK スタートガイド](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Install-iOS-SDK)

2. Geniee SDK バナー広告の実装  
  [Geniee SDK バナー広告の実装](https://github.com/geniee-ssp/Geniee-iOS-SDK/wiki/Banner-Integration-For-iOS)

## Geniee メディエーションへの実装

1. AdMob メディエーションの設定

    AdMob管理画面より、AdMob メディエーションを設定します。  
    詳細手順：[AdMob メディエーションを設定する](https://support.google.com/admob/answer/3124703?hl=ja&rd=1)

2. Geniee のAd Source の作成

    Geniee管理画面より、iAd 配信用 `Ad Source` を作成します。  
    `Ad Source` に `Tag` の情報を設定します。  
    `Tag` 欄の入力内容：
    ```html
    <!--geniee_sdk_tagtype_iad-->
    ```

3. `GNAdMediationIAdAdapter`ライブラリの追加

    ライブラリファイル `libGNAdMediationIAdAdapter.a` をプロジェクトに追加します。  
    追加には、プロジェクトの「Build Phases」→「Link Binary With Libraries」にリンク追加します。

4. ビルド設定の `Other Linker Flags` に `-ObjC` の指定

    静的ライブラリをリンクしているため上記の指定が必要になります。  
    上記の指定をしなかった場合には実行例外（unrecognized selector sent to instance XXXX）が発生しますのでご注意下さい。  
    設定には、ターゲットを選択し、「Build Settings」→「Linking」→「Other Linker Flags」に `-ObjC` を追加します。

