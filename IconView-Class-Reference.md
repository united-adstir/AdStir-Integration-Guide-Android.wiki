アイコン広告を呼び出すためのクラスです。

# Class Methods
* [[IconView|IconView-Class-Reference#iconview]]
* [[setInterval|IconView-Class-Reference#setinterval]]
* [[setCenter|IconView-Class-Reference#setcenter]]
* [[isCenter|IconView-Class-Reference#iscenter]]
* [[setListener|IconView-Class-Reference#setlistener]]

***

## IconView
コンストラクタです。管理画面から取得したメディアIDと枠Noを設定してください。
```java
IconView(Context context,　String mediaId,　int spotNo, int slotNumber)
```
### Parameters
* _context_
    * コンテキスト
* _mediaId_
    * メディアID
* _spotNo_
    * 枠No
* _slotNumber_
    * アイコン数

*** 

## setInterval
広告のリフレッシュ時間を設定します。
```java
public void setInterval(long sec)
```
### Parameters
* _sec_
    * 広告リフレッシュ秒

*** 

## setCenter
センタリングの設定をします。センタリングする場合はtrueをしない場合はfalseを設定してください。
```java
public void setCenter(boolean center)
```
### Parameters
* _center_
    * センタリングの有無


*** 

## isCenter
センタリングの設定を取得します。
```java
public boolean isCenter()
```


*** 

## setListener
リスナーの設定をします。AdListenerについては[[こちら|AdstirLoadIconListener-Interface-Reference]]をご覧ください。
```java
public void setListener(AdListener listener)
```
### Parameters
* _listener_
    * リスナー


*** 
