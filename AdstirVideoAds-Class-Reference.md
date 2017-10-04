動画視聴型インセンティブ広告と全画面インタースティシャル広告の初期化を行うクラスです。

# Static Methods

* [[init|AdstirVideoAds-Class-Reference#init]]
* [[setMediaUserID|AdstirVideoAds-Class-Reference#setMediaUserID]]
* [[getMediaUserID|AdstirVideoAds-Class-Reference#getMediaUserID]]

***

## init

動画視聴型インセンティブ広告、全画面インタースティシャル広告の初期化を行います。[[動画視聴型インセンティブ広告のコンストラクタ|AdstirVideoReward-Class-Reference#adstirvideoreward]]および、[[全画面インタースティシャル広告のコンストラクタ|AdstirInterstitial-Class-Reference#adstirinterstitial]]]より前に呼び出してください。

```java
public static void init(Activity activity, String mediaId, int[] spotNoArray)
```

### Parameters

* _activity_
  * Activity
* _mediaId_
  * メディアID
* _spotNoArray_
  * 動画視聴型インセンティブ広告と全画面インタースティシャル広告の枠Noの配列

***

## setMediaUserID

インセンティブを付与するユーザーのIDを指定します。[[動画視聴型インセンティブ広告のinit|AdstirVideoReward-Class-Reference#init]]より先に呼び出してください。  
サーバーサイドで成果通知を受け取る場合は指定が必須となります。
動画視聴型インセンティブ広告を利用しない場合は設定する必要はありません。
ユーザIDには、ユーザーを一意に識別できるID(半角英数記号)を指定してください。

```java
public static void setMediaUserID(String userId)
```

### Parameters

* _userID_
  * ユーザID

## getMediaUserID

インセンティブを付与するユーザーのIDを取得します。
