全画面インタースティシャル広告を呼び出すクラスです。

# Static Methods

* ~~[[init|AdstirInterstitial-Class-Reference#init]]~~
  * adstir SDK 2.10.0より動画リワード広告と全画面インタースティシャル広告の初期化が共通になりました。詳しくは[[AdstirVideoAds|AdstirVideoAds-Class-Reference#init]]をご覧ください。

***

## ~~init~~

(__deprecated__)
広告の初期化を行います。[[コンストラクタ|AdstirInterstitial-Class-Reference#adstirinterstitial]]より前に呼び出してください。

このメソッドの代わりに[[こちら|AdstirVideoAds-Class-Reference#init]]をご利用ください

```java
public static void init(Activity activity, String mediaId, int[] spotNoArray)
```

### Parameters

* _activity_
  * アクティビティ
* _mediaId_
  * メディアID
* _spotNoArray_
  * 枠Noの配列

***

# Instance Methods

* [[AdstirInterstitial|AdstirInterstitial-Class-Reference#adstirinterstitial]]
* [[setAdstirInterstitialListener|AdstirInterstitial-Class-Reference#setadstirinterstitiallistener]]
* [[setAppVersion|AdstirInterstitial-Class-Reference#setappversion]]
* [[setLocation|AdstirInterstitial-Class-Reference#setlocation]]
* [[load|AdstirInterstitial-Class-Reference#load]]
* [[show|AdstirInterstitial-Class-Reference#show]]
* [[pause|AdstirInterstitial-Class-Reference#pause]]
* [[resume|AdstirInterstitial-Class-Reference#resume]]
* [[destroy|AdstirInterstitial-Class-Reference#destroy]]

***

## AdstirInterstitial

コンストラクタです。

```java
public AdstirInterstitial(Activity activity, String mediaId, int spotNo) 
```

### Parameters

* _activity_
  * アクティビティ
* _mediaId_
  * メディアID
* _spotNo_
  * 枠No

***

## setAdstirInterstitialListener

リスナーを設定します。広告の読み込み時、リワードの取得時に実行する処理などを指定することが出来ます。  
AdstirInterstitialListenerの詳細については[[こちら|AdstirInterstitialListener-Interface-Reference]]をご覧ください。

```java
public void setAdstirInterstitialListener(AdstirInterstitialListener listener)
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

## show

ビデオの再生を開始します。

```java
public void show()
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
