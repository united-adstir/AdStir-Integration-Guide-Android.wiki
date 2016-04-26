
# バナー広告のAndroidManifestについて

AdStirのバナー広告では、以下の2つのパーミッションを必要としています。  

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

また、上記以外のパーミッションやactivityの追加等の対応は必要ありません。

***

## Amazonモバイル広告API(SDK)がバンドルされたSDKをご利用の場合

SDKに含まれる全てのファイルをプロジェクトに組み込んでいただいた上で、下記のAndroidManifestに対してパーミッションとActivityを追加する必要があります。    
特別に案内の無い限り、この記述は必要ありません。

```xml
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```

```xml
<activity android:name="com.amazon.device.ads.AdActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
```
