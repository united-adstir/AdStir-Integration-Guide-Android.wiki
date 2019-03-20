ネイティブ広告のレスポンスクラスです。  

# Class Methods

* [[getTitle|AdstirNativeAdResponse-Class-Reference#gettitle]]
* [[getDescription|AdstirNativeAdResponse-Class-Reference#getdescription]]
* [[getCta|AdstirNativeAdResponse-Class-Reference#getcta]]
* [[getImage|AdstirNativeAdResponse-Class-Reference#getimage]]
* [[bindImageToImageView|AdstirNativeAdResponse-Class-Reference#bindimagetoimageview]]
* [[getImageAsBytes|AdstirNativeAdResponse-Class-Reference#getimageasbytes]]
* [[setOnLoadImageListener|AdstirNativeAdResponse-Class-Reference#setonloadimagelistener]]
* [[getIcon|AdstirNativeAdResponse-Class-Reference#geticon]]
* [[bindIconToImageView|AdstirNativeAdResponse-Class-Reference#bindicontoimageview]]
* [[getIconAsBytes|AdstirNativeAdResponse-Class-Reference#geticonasbytes]]
* [[setOnLoadIconListener|AdstirNativeAdResponse-Class-Reference#setonloadiconlistener]]
* [[getRating|AdstirNativeAdResponse-Class-Reference#getrating]]
* [[getVideo|AdstirNativeAdResponse-Class-Reference#getvideo]]
* [[click|AdstirNativeAdResponse-Class-Reference#click]]
* [[impression|AdstirNativeAdResponse-Class-Reference#impression]]

***

## getTitle
タイトルの文字列を返却します。
```java
public String getTitle()
```
### Returns
* _String_
    * タイトル

***  

## getDescription
説明文の文字列を返却します。
```java
public String getDescription()
```
### Returns
* _String_
    * 説明文

***  

## getCta
CTAボタンテキストの文字列を返却します。
```java
public String getCta()
```
### Returns
* _String_
    * CTAボタンテキスト

***  

## getImage
バナー画像URLを返却します。
```java
public String getImage()
```
### Returns
* _String_
    * バナー画像URL

***  

## bindImageToImageView
バナー画像をImageViewに対して設定します。
```java
public void bindImageToImageView(Activity activity, ImageView imageView)
```
### Parameters
* _activity_
    *  
* _imageView_
    *  

***  

## getImageAsBytes
バナー画像のバイト配列での取得を要求します。
```java
public void getImageAsBytes()
```
***  

## setOnLoadImageListener
バナー画像をバイト配列で取得するListenerを設定します。  
AdstirLoadImageListenerの詳細については[[こちら|AdstirLoadImageListener-Interface-Reference]]をご覧ください。
```java
public void setOnLoadImageListener(AdstirLoadImageListener listener)
```
### Parameters
* _listener_
    * リスナー

***  

## getIcon
アイコン画像URLを返却します。
```java
public String getIcon()
```
### Returns
* _String_
    * アイコン画像URL

***  

## bindIconToImageView
アイコン画像をImageViewに対してBitmapを設定します。
```java
public void bindIconToImageView(Activity activity, ImageView imageView)
```
### Parameters
* _activity_
    *  
* _imageView_
    * 

***  

## getIconAsBytes
アイコン画像のバイト配列での取得を要求します。
```java
public void getIconAsBytes()
```
***  

## setOnLoadIconListener
アイコン画像をバイト配列で取得するListenerを設定します。  
AdstirLoadIconListenerの詳細については[[こちら|AdstirLoadIconListener-Interface-Reference]]をご覧ください。
```java
public void setOnLoadIconListener(AdstirLoadIconListener listener)
```
### Parameters
* _listener_
    * リスナー

***  

## getRating
レーティングを返却します。
```java
public double getRating()
```
### Returns
* _double_
    * レーティング

*** 

## getVideo
AdstirNativeVideoオブジェクトを返却します。
```java
public AdstirNativeVideo getVideo()
```
### Returns
* _AdstirNativeVideo_
    * AdstirNativeVideoオブジェクト

***  

## click
広告がクリックされた際clickメソッドを必ず呼び出してください。
```java
public void click()
```
***  

## impression
広告表示する際impressionメソッドを必ず呼び出してください。
```java
public void impression()
```
***  
