全画面インタースティシャル広告の各イベントを通知するインターフェイスです。

# Instance Methods
* [[onLoad|AdstirInterstitialListener-Interface-Reference#onload]]
* [[onFailed|AdstirInterstitialListener-Interface-Reference#onfailed]]
* [[onStart|AdstirInterstitialListener-Interface-Reference#onstart]]
* [[onStartFailed|AdstirInterstitialListener-Interface-Reference#onstartfailed]]
* [[onFinished|AdstirInterstitialListener-Interface-Reference#onfinished]]
* [[onClose|AdstirInterstitialListener-Interface-Reference#onclose]]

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

## onFailed
広告読み込み失敗時に呼び出されます。

```java
public void onFailed(int spot_no)
```

### Parameters
* _spot\_no_
    * 枠No

*** 

## onStart
動画再生開始時に呼び出されます。

```java
public void onStart(int spot_no)
```

### Parameters
* _spot\_no_
    * 枠No

*** 

## onStartFailed
動画再生失敗時に呼び出されます。

```java
public void onStartFailed(int spot_no)
```

### Parameters
* _spot\_no_
    * 枠No

*** 

## onFinished
動画再生終了時に呼び出されます。

```java
public void onFinished(int spot_no)
```

### Parameters
* _spot\_no_
    * 枠No

*** 

## onClose
動画Viewが閉じられるときに呼び出されます。


```java
public void onClose(int spot_no)
```

### Parameters
* _spot\_no_
    * 枠No

*** 
