# iOS9のATS設定

このガイドでは、新しいアプリでiOS9から導入した「App Transport Security（ATS）」の設定手順を説明します。

「ATS」とは、アプリやWEB上でのセキュアな接続のために利用できる機能で、  
「ATS」が有効の場合、"http"での通信が行えなくなります。  
通信がすべて"https"縛りとなり、広告配信にも影響して参ります。  
「ATS」を無効にしていただければ、Xcode7で作成したアプリに関しても従来通り広告配信が可能となります。

## ATSの設定手順
Info.plist にキーと値を追加することで ATS を無効にします。
1. アプリの Info.plist ファイルのトップレベルに下記キーを追加します。
NSAppTransportSecurity (Dictionary)

2. NSAppTransportSecurityレベル下に下記キーを追加してYESに設定します。
NSAllowsArbitraryLoads (Boolean)

![image](images/info_plist_ats.png)

