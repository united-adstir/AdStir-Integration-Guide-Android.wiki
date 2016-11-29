スマートフォンバナー広告を呼び出すクラスです。

# Class Methods
* [[AdstirMraidView|AdstirMraidView-Class-Reference#adstirmraidview]]
* [[setListener|AdstirMraidView-Class-Reference#setlistener]]

***

## AdstirMraidView
コンストラクタです。管理画面から取得したメディアIDと枠Noを設定してください。  
枠サイズは、管理画面で登録した枠サイズと同じものを設定してください。  
Adsizeについては[[こちら|AdSize Class Reference]]をご覧ください。

```java
public AdstirMraidView(Activity activity, String mediaId, int spotNo, AdSize size)
```

### Parameters
* _activity_
    * アクティビティ
* _mediaId_
    * メディアID
* _spotNo_
    * 枠No
* _size_
    * 枠サイズ

*** 

## AdstirMraidView
コンストラクタです。管理画面から取得したメディアIDと枠Noを設定してください。  
枠サイズは、管理画面で登録した枠サイズと同じものを設定してください。  
Adsizeについては[[こちら|AdSize Class Reference]]をご覧ください。

```java
AdstirMraidView(Activity activity, String mediaId, int spotNo, AdSize size, long refreshInterval)
```

### Parameters
* _activity_
    * アクティビティ
* _mediaId_
    * メディアID
* _spotNo_
    * 枠No
* _size_
    * 枠サイズ
* _refreshInterval_
    * 広告リフレッシュ秒

***

## setListener
リスナーを設定します。  
Listenerについては[[こちら|Listener-Class-Reference]]をご覧ください。
```java
public void setListener(Listener listener)
```
### Parameters
* _listener_
    * リスナー

***

## Adsize Class Reference
広告枠サイズ用のオブジェクトです。

### Fields
* [Size320x50](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%B3%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#size320x50)
* [Size300x250](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%B3%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#size300x250)
* [Size320x100](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%B3%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#size320x100)
* [Size300x100](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%B3%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#size300x100)
* [SizeFullScreen](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%B3%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#sizefullscreen)

***

#### Size320x50
横320x縦50の広告枠サイズ用のオブジェクト
```java
public static final AdSize　Size320x50
```

***

#### Size300x250
横300x縦250の広告枠サイズ用のオブジェクト
```java
public static final AdSize　Size300x250
```

***

#### Size320x100
横320x縦100の広告枠サイズ用のオブジェクト
```java
public static final AdSize　Size320x100
```

***

#### Size300x100
横300x縦100の広告枠サイズ用のオブジェクト
```java
public static final AdSize　Size300x100
```

***

#### SizeFullScreen
全画面の広告枠サイズ用のオブジェクト
```java
public static final AdSize　SizeFullScreen
```

***

### Methods  

* [Adsize](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%B3%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#adsize)

***

#### Adsize
コンストラクタです。管理画面で登録した枠サイズと同じものを設定してください。
```java
public AdSize(int width, int height)
```
##### Parameters
* _width_
    * 広告枠の横サイズ
* _height_
    * 広告枠の縦サイズ

***

## Listener Class Reference
スマートフォンバナー広告用のリスナーです。

### Methods
* [onPresentAdScreen](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%B3%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#onpresentadscreen)
* [onDismissAdScreen](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%B3%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#ondismissadscreen)
* [onLeaveApplication](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%B3%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5#onleaveapplication)

***

#### onPresentAdScreen
広告が全画面になった時に呼び出されるメソッドです。
```java
public void onPresentAdScreen(AdstirMraidView view)
```

*** 

#### onDismissAdScreen
全画面で表示されている広告が元のサイズに戻った時に呼び出されるメソッドです。
```java
public void onDismissAdScreen(AdstirMraidView view)
```

***

#### onLeaveApplication
広告によってアプリケーションから離れた時に呼び出されるメソッドです。
```java
public void onLeaveApplication(AdstirMraidView view)
```

***
