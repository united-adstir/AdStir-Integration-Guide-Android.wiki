
# バナー広告のAndroidManifestについて

AdStirのバナー広告では、以下の2つのパーミッションを必要としています。  

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

また、上記以外のパーミッションやactivityの追加等の対応は必要ありません。

***

## AmazonのSDKをバンドルする場合

**弊社よりAmazonのSDKをバンドルするようにご案内させていただいたメディア様のみに関わる内容です。  
その他のメディア様は、この記述の対応は絶対に行わないでください。**

AmazonのSDKをバンドルするようにご案内させていただいたメディア様には、専用にカスタマイズされたSDKを配布させていただいております。  
SDKに含まれる全てのファイルを設置していただいた上で、下記のAndroidManifestに対してパーミッションとActivityを追加する必要があります。  

```
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```

```
<activity android:name="com.amazon.device.ads.AdActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
```
