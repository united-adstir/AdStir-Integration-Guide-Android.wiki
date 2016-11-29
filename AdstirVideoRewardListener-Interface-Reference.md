動画視聴型インセンティブ広告の各イベントを通知するインターフェイスです。

# Instance Methods
* [[AdstirVideoReward|AdstirVideoReward-Class-Reference#adstirvideoreward]]


***

## onLoad
広告読み込み完了時に呼び出されます。

```java
public void onLoad(int spot_no)
```

### Parameters
* _spot\_no_
    * 枠No

*** 



## public void onLoad(int spot_no)

広告読み込み完了時に呼び出されます。

#### public void onFailed(int spot_no)

広告読み込み失敗時に呼び出されます。

#### public void onStart(int spot_no)

動画再生開始時に呼び出されます。

#### public void onFinished(int spot_no)

動画再生終了時に呼び出されます。

#### public void onReward(int spot_no)

リワード処理完了時に呼び出されます。

#### public void onRewardCanceled(int spot_no)

リワード処理が出来なかった際に呼び出されます。（広告によっては呼び出されない場合があります。）

#### public void onClose(int spot_no)

動画Viewが閉じられるときに呼び出されます。
