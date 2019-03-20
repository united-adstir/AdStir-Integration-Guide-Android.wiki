ネイティブ動画広告のクラスです。  

# Class Methods

* [[load|AdstirNativeVideoView-Class-Reference#load]]
* [[setAdstirNativeVideoListener|AdstirNativeVideoView-Class-Reference#setadstirnativevideolistener]]
* [[release|AdstirNativeVideoView-Class-Reference#release]]

***

## load
AdstirNativeVideoをセットして、動画広告を読み込みます。

```java
public void load(AdstirNativeVideo adstirNativeVideo)
```

### Parameters
* _adstirNativeVideo_
    *  動画の再生を行うAdstirNativeVideoのインスタンス

***  

## setAdstirNativeVideoListener
ネイティブ動画広告のイベントを受け取るリスナーの設定をします。
AdstirNativeVideoListenerの詳細については[[こちら|AdstirNativeVideoListener-Interface-Reference]]をご覧ください。

```java
public void setAdstirNativeVideoListener(AdstirNativeVideoListener listener)
```
### Parameters
* _listener_
    * リスナー


***  

## release
動画広告を解放します。

```java
public void release()
```
