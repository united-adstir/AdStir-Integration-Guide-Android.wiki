ネイティブ広告のリクエストを行うクラスです。

# Class Methods
* [[AdstirNativeAd|AdstirNativeAd-Class-Reference#adstirnativead]]
* [[setSponsoredText|AdstirNativeAd-Class-Reference#setsponsoredtext]]
* [[setTitleLength|AdstirNativeAd-Class-Reference#settitlelength]]
* [[setDescriptionLength|AdstirNativeAd-Class-Reference#setdescriptionlength]]
* [[setCtaLength|AdstirNativeAd-Class-Reference#setctalength]]
* [[setImage|AdstirNativeAd-Class-Reference#setimage]]
* [[setIcon|AdstirNativeAd-Class-Reference#seticon]]
* [[setRating|AdstirNativeAd-Class-Reference#setrating]]
* [[setRating|AdstirNativeAd-Class-Reference#setrating]]
* [[setListener|AdstirNativeAd-Class-Reference#setlistener]]
* [[denyVideoOnMobileConnection|AdstirNativeAd-Class-Reference#denyvideoonmobileconnection]]
* [[getAd|AdstirNativeAd-Class-Reference#getad]]
* [[destroy|AdstirNativeAd-Class-Reference#destroy]]

***

## AdstirNativeAd
コンストラクタです。管理画面から取得したメディアIDと枠Noを設定してください。  
コンテキストには、Activityなどを設定してください。 
```java
public AdstirNativeAd(Context context, String mediaId, int spotNo)
```
### Parameters
* _context_
    * コンテキスト
* _mediaId_
    * メディアID
* _spotNo_
    * 枠No

***

## setSponsoredText
スポンサー表記の設定をします。
ネイティブ広告ガイドラインで規定されているスポンサー表記を実装した通りに設定してください。
```java
public void setSponsoredText(String sponsoredText)
```
### Parameters
* _sponsoredText_
    * スポンサー表記

***  

## setTitleLength
タイトルの設定をします。タイトルを要求するときは設定してください。 
* 現在は設定する必要はありません。 
```java
public void setTitleLength(Integer titleLength)
```
### Parameters
* _titleLength_
    * 表示できる最大の文字列長

***  

## setDescriptionLength
説明文の設定をします。
説明文を要求するときは設定してください。  
* 現在は設定する必要はありません。
```java
public void setDescriptionLength(Integer descriptionLength)
```
### Parameters
* _descriptionLength_
    * 表示できる最大の文字列長

***  

## setCtaLength
CTAボタンテキストの設定をします。
CTAボタンテキストを要求するときは設定してください。  
```java
public void setCtaLength(Integer ctaLength)
```
### Parameters
* _ctaLength_
    * 最大の文字列長

***  

## setImage
バナー画像の設定をします。バナー画像を要求するときはtrueを設定してください。  
* 現在は設定する必要はありません。
```java
public void setImage(boolean image)
```
### Parameters
* _image_
    * バナー画像の有無

***  

## setIcon
アイコン画像の設定をします。アイコン画像を要求するときはtrueを設定してください。
```java
public void setIcon(boolean icon)
```
### Parameters
* _icon_
    * アイコン画像の有無

***  

## setRating
レーティングの設定をします。レーティングを要求するときはtrueを設定してください。
```java
public void setRating(boolean rating)
```
### Parameters
* _rating_
    * レーティングの有無

***  

## setListener
ネイティブ広告のレスポンスを受け取るListenerの設定をします。  
AdstirNativeAdListenerの詳細については[[こちら|AdstirNativeAdListener-Interface-Reference]]をご覧ください。

```java
public void setListener(AdstirNativeAdListener listener)
```
### Parameters
* _listener_
    * リスナー

***  

## denyVideoOnMobileConnection
モバイル回線を使用している際に動画広告を拒否するかを設定します。
```java
public void denyVideoOnMobileConnection(boolean b)
```
### Parameters
* _b_
    * trueの際に、モバイル回線の場合には動画広告を拒否します。

***  

## getAd
ネイティブ広告のリクエストを行います。  
必ず全ての設定を行ったあとで呼び出してください。  
```java
public void getAd()
```

***  

## destroy
ネイティブ広告の破棄を行います。  
```java
public void destroy()
```

***  
