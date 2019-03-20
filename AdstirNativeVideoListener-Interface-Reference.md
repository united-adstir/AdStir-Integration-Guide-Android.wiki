ネイティブ動画広告のイベントを通知するリスナークラスです。  

# Methods
* [[onLoad|AdstirNativeVideoListener-Interface-Reference#onload]]
* [[onFailed|AdstirNativeVideoListener-Interface-Reference#onfailed]]
* [[onStart|AdstirNativeVideoListener-Interface-Reference#onstart]]
* [[onStop|AdstirNativeVideoListener-Interface-Reference#onstop]]
* [[onFinish|AdstirNativeVideoListener-Interface-Reference#onfinish]]
* [[onStartFailed|AdstirNativeVideoListener-Interface-Reference#onstartfailed]]

***

## onLoad
ネイティブ動画広告が正常に読み込まれた時に呼び出されるメソッドです。
```java
public void onLoad();
```

*** 

## onFailed
ネイティブ動画広告の読み込みに失敗した時に呼び出されるメソッドです。
ErrorCodeの詳細については[[こちら|ErrorCode-Class-Reference]]をご覧ください。
```java
public void onFailed(ErrorCode code);
```

***

## onStart
ネイティブ動画広告の再生が開始された時に呼び出されるメソッドです。
```java
public void onStart();
```

***

## onStop
ネイティブ動画広告の再生が停止された時に呼び出されるメソッドです。
```java
public void onStop();
```

***

## onFinish
ネイティブ動画広告の再生が終了した時に呼び出されるメソッドです。
```java
public void onFinish();
```

***

## onStartFailed
ネイティブ動画広告の再生に失敗した時に呼び出されるメソッドです。
```java
public void onStartFailed(ErrorCode code);
```

