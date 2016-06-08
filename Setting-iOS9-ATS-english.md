# Setting ATS for iOS9

This guide explain the configuration procedure that was introduced from iOS9 with the new app "App Transport Security (ATS)".

「ATS」とは、アプリやWEB上でのセキュアな接続のために利用できる機能で、  
「ATS」が有効の場合、"http"での通信が行えなくなります。  

If This function enable, user can't access connection our systems 

通信がすべて"https"縛りとなり、広告配信にも影響して参ります。  
「ATS」を無効にしていただければ、Xcode7で作成したアプリに関しても従来通り広告配信が可能となります。

## ATSの設定手順
1. アプリの Info.plist ファイルのトップレベルに下記キーを追加します。  
`NSAppTransportSecurity` (Dictionary)

2. NSAppTransportSecurityレベル下に下記キーを追加してYESに変更します。  
`NSAllowsArbitraryLoads` (Boolean)

![image](images/info_plist_ats.png)
