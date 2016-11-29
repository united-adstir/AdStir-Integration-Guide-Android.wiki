ネイティブ広告用のリスナークラスです。  
AdstirNativeAdListenerのメソッドはすべてバックグラウンドスレッドで動作します。  
UIを操作する場合はActivity.runOnUiThreadを利用してください。  

# Methods
* [[onReceived|AdstirNativeAdListener-Interface-Reference#onreceive]]
* [[onFailed|AdstirNativeAdListener-Interface-Reference#onfailed]]

***

## onReceive
広告レスポンスが正常に取得できた時に呼び出されるメソッドです。
```java
public void onReceive(AdstirNativeAdResponse response);
```

*** 

## onFailed
広告レスポンスが正常に取得できなかった時に呼び出されるメソッドです。
```java
public void onFailed();
```

***
