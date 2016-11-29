動画視聴型インセンティブ広告を呼び出すクラスです。


# Class Methods
* [[|AdstirVideoReward-Class-Reference#]]
* [[|AdstirVideoReward-Class-Reference#]]
* [[|AdstirVideoReward-Class-Reference#]]
* [[|AdstirVideoReward-Class-Reference#]]
* [[|AdstirVideoReward-Class-Reference#]]
* [[|AdstirVideoReward-Class-Reference#]]
* [[|AdstirVideoReward-Class-Reference#]]
* [[|AdstirVideoReward-Class-Reference#]]

***

## init
広告の初期化を行います。[[コンストラクタ|AdstirVideoReward-Class-Reference#adstirvideoreward]]より前に呼び出してください。

```java
public static void init(Activity activity, String mediaId, int[] spotNoArray)
```

### Parameters
* _activity_
    * Activity
* _mediaId_
    * メディアID
* _spotNoArray_
    * 枠Noの配列


*** 


* userId ユーザーを一意に識別できるID(半角英数記号)を指定してください。

## setMediaUserID
インセンティブを付与するユーザーのIDを指定します。[[init|AdstirVideoReward-Class-Reference#init]]より先に呼び出してください。
サーバーサイドで成果通知を受け取る場合は指定が必須となります。  
ユーザIDには、ユーザーを一意に識別できるID(半角英数記号)を指定してください。

```java
public static void setMediaUserID(String userId)
```

### Parameters
* _userID_
    * ユーザID

*** 

#### public AdstirVideoReward(Activity activity, String mediaId, int spotNo) 
コンストラクターです。Activityインスタンスと、メディアID、広告を表示するスポットNOひとつを指定します。

* activity  Activityを指定してください。
* mediaId  管理画面から取得したメディアIDを指定してください。
* spotNo  管理画面から取得した枠Noを指定してください。


## AdstirVideoReward
コンストラクタです。

```java
public AdstirVideoReward(Activity activity, String mediaId, int spotNo) 
```

### Parameters
* _activity_
    * アクティビティ
* _mediaId_
    * メディアID
* _spotNo_
    * 枠No


*** 

#### public void setAdstirVideoRewardListener(AdstirVideoRewardListener listener)


## setAdstirVideoRewardListener
リスナーを設定します。広告の読み込み時、リワードの取得時に実行する処理などを指定することが出来ます。  
AdstirVideoRewardListenerの詳細については[[こちら|AdstirVideoRewardListener-Interface-Reference]]をご覧ください。

```java
public void setAdstirVideoRewardListener(AdstirVideoRewardListener listener)
```

### Parameters
* _listener_
    * リスナー

*** 

## setAppVersion
御社のアプリのバージョンを指定することができます。任意の文字列を指定してください。

```java
public void setAppVersion(String appVersion)
```

### Parameters
* _appVersion_
    * アプリのバージョン

*** 

## setLocation
ユーザーの位置情報を指定することが出来ます。

```java
public void setLocation(Location location)
```

### Parameters
* _location_
    * Locationインスタンス

*** 

## load
設定された情報にもとづいて、広告の読み込みを行います。

```java
public void load()
```

*** 

#### 

ビデオの再生を開始します。

## showRewardVideo
ビデオの再生を開始します。

```java
public void showRewardVideo()
```

*** 

## pause
動作を一時停止します。
ActivityのonPauseでご使用ください。

```java
public void pause()
```

*** 

## resume
動作の一時停止を解除します。
ActivityのonResumeでご使用ください。

```java
public void resume()
```

***

## destroy
インスタンスを破棄します。
ActivityのonDestoryでご使用ください。

```java
public void destroy()
```

*** 

