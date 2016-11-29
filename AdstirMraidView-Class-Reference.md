スマートフォンバナー広告を呼び出すクラスです。

# Class Methods
* [[AdstirMraidView|AdstirMraidView-Class-Reference#adstirmraidview]]
* [[setListener|AdstirMraidView-Class-Reference#setlistener]]

***

## AdstirMraidView
コンストラクタです。管理画面から取得したメディアIDと枠Noを設定してください。  
枠サイズは、管理画面で登録した枠サイズと同じものを設定してください。  
Adsizeについては[[こちら|AdSize Class Reference]]をご覧ください。  
広告のローテーション時間は60秒になります。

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
最小のローテーション時間は30秒です。0を設定するとローテーションは無効になります。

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
    * ローテーション時間[s]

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