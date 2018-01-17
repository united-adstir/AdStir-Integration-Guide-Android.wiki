スワイプインタースティシャル広告を呼び出すクラスです。

# Class Methods
* [[AdstirFullscreenView|AdstirFullscreenView-Class-Reference#adstirmraidview]]
* [[setListener|AdstirFullscreenView-Class-Reference#setlistener]]

***

## AdstirFullscreenView
コンストラクタです。管理画面から取得したメディアIDと枠Noを設定してください。

```java
public AdstirFullscreenView(Activity activity, String mediaId, int spotNo)
```

### Parameters
* _activity_
    * スワイプインタースティシャル広告を配置するアクティビティ
* _mediaId_
    * メディアID
* _spotNo_
    * 枠No

*** 

## setListener
リスナーを設定します。
AdstirFullscreenListenerについては[[こちら|AdstirFullscreenListener-Class-Reference]]をご覧ください。
```java
public void setListener(AdstirFullscreenListener listener)
```
### Parameters
* _listener_
    * リスナー

***