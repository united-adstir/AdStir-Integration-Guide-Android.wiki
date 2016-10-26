# Androidアプリへのネイティブ広告の導入（フルカスタマイズ）

従来のバナーやアイコン広告等の定型フォーマットと違い、メディアのコンテンツに調和した形で自由にレイアウトを調整して配信する事が可能な広告形式です。

ネイティブ広告の設置に関しては[ネイティブ広告ガイドライン](https://github.com/united-adstir/AdStir-Integration-Guide-Web/wiki/%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96%E5%BA%83%E5%91%8A%E3%82%AC%E3%82%A4%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3 "ネイティブ広告ガイドライン")に従っている必要があります。

## 対応OS

Android 2.3.3 以上 

## 利用準備

### SDKの取得 / パラメータの取得

AdStirにログインして、SDKとパラメータを取得します。

### ライブラリに追加

プロジェクトにAdstir SDKを追加します。

### Google Play Servicesの追加

本SDKでは、Google Play Servicesの機能を使用しております。
プロジェクトにGoogle Play Servicesを追加します。

### Proguardの設定

Proguardを利用する場合は以下の設定を追加してください。

```
-keep class com.ad_stir.** {*;}
-keep class com.google.android.gms.ads.** {*;}
```

### パーミッションの追加

AndroidManifest.xmlに以下のパーミッションを追加します。

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /> 
```

## 広告設置

### Viewの作成

Viewの作成について制限はございませんが、[ネイティブ広告ガイドライン](https://github.com/united-adstir/AdStir-Integration-Guide-Web/wiki/%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96%E5%BA%83%E5%91%8A%E3%82%AC%E3%82%A4%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3 "ネイティブ広告ガイドライン")に従ってください。

### コード例

```java
private AdstirNativeAd nativead;

@Override
protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
	setContentView(R.layout.xxxx);

	// インスタンス生成
	nativead = new AdstirNativeAd(activity,"メディアID",枠No);
	// ガイドラインで規定されているスポンサー表記を、実装した通りに設定してください。
	nativead.setSponsoredText("PR");
	// 広告レスポンスを受け取るListenerを設定
	nativead.setListener(new AdstirNativeAdListener(){
		public void onReceive(final AdstirNativeAdResponse response){
			// 広告レスポンスが正常に取得できた時に行う処理
			// AdstirNativeAdListenerのメソッドはすべてバックグラウンドスレッドで動作します。
			runOnUiThread(new Runnable() {
				public void run() {
					TextView titleView = (TextView) findViewById(R.id.xxxx);
					titleView.setText(response.getTitle());
					TextView descriptionView = (TextView) findViewById(R.id.xxxx);
					descriptionView.setText(response.getDescription());
					ImageView iconView = (ImageView) findViewById(R.id.xxxx);
					response.bindIconToImageView(activity, iconView);
					titleView.setOnClickListener(new View.OnClickListener() {
						public void onClick(View v) {
							// 広告がクリックされたときはclick()を呼びます。
							response.click();
						}
					});
				}
			});
			// 広告を表示するときにimpression()を呼び、インプレッションを送信します。
			response.impression();
		}
		public void onFailed(){
			// 広告レスポンスが正常に取得できなかった時に行う処理
		}
	});
	// 広告を要求
	nativead.getAd();
}

@Override
protected void onDestroy() {
	nativead.destroy();
	super.onDestroy();
}
```

## ライブラリ詳細

### public class AdstirNativeAd

ネイティブ広告のリクエストを行うオブジェクトです。

#### public AdstirNativeAd(Context context, String mediaId, int spotNo)

コンストラクタです。mediaId（メディアID）とspotNo（枠No）を設定します。いずれも管理画面から取得できます。

#### public void setSponsoredText(String sponsoredText)

スポンサー表記を表示する通りに設定してください。（ここで設定された内容が表示されるわけではありません。）

#### public void setTitleLength(int titleLength)

要求するタイトルの長さを設定します。表示できる最大の文字列長を設定してください。

#### public void setDescriptionLength(int descriptionLength)

要求する説明文の長さを設定します。表示できる最大の文字列長を設定してください。

#### public void setCtaLength(int ctaLength)

要求するCTAボタンテキストの長さを設定します。表示できる最大の文字列長を設定してください。

#### public void setImage(boolean image)

バナー画像を要求するときはtrueを設定してください。

#### public void setIcon(boolean icon)

アイコン画像を要求するときはtrueを設定してください。

#### public void setRating(boolean rating)

レーティングを要求するときはtrueを設定してください。

#### public void setListener(AdstirNativeAdListener listener)

ネイティブ広告のレスポンスを受け取るListenerを設定します。
AdstirNativeAdListenerのメソッドはすべてバックグラウンドスレッドで動作します。
UIを操作する場合はActivity.runOnUiThreadを利用してください。

#### public void getAd()

ネイティブ広告のリクエストを行います。必ず全ての設定を行ったあとで呼び出してください。

#### public void destroy()

ネイティブ広告の破棄を行います。

---

### public class AdstirNativeAdResponse

ネイティブ広告のレスポンスオブジェクトです。

#### public String getTitle()

タイトルの文字列を返します。

#### public String getDescription()

説明文の文字列を返します。

#### public String getCta()

CTAボタンテキストの文字列を返却します。

#### public String getImage()

バナー画像URLを返却します。

#### public void bindImageToImageView(Activity activity, ImageView imageView)

バナー画像をImageViewに対してBitmapを設定します。

#### public void getImageAsBytes()

バナー画像のバイト配列での取得を要求します。

#### public void setOnLoadImageListener(AdstirLoadImageListener listener)

バナー画像をバイト配列で取得するListenerを設定します。
setOnLoadImageListenerのメソッドはすべてバックグラウンドスレッドで動作します。UIを操作する場合はActivity.runOnUiThreadを利用してください。

#### public String getIcon()

アイコン画像URLを返却します。

#### public void bindIconToImageView(Activity activity, ImageView imageView)

アイコン画像をImageViewに対してBitmapを設定します。

#### public void getIconAsBytes()

アイコン画像のバイト配列での取得を要求します。

#### public void setOnLoadIconListener(AdstirLoadIconListener listener)

アイコン画像をバイト配列で取得するListenerを設定します。
setOnLoadIconListenerrのメソッドはすべてバックグラウンドスレッドで動作します。UIを操作する場合はActivity.runOnUiThreadを利用してください。

#### public double getRating()

レーティングを返却します。

#### public void click()

広告がクリックされた際に、clickメソッドを必ず呼び出してください。

#### public void impression()

広告表示する際にimpressionメソッドを必ず呼び出してください。

---

### public void AdstirNativeAdListener

ネイティブ広告のリクエスト結果を返すリスナーです。

#### void onReceive(AdstirNativeAdResponse response)

レスポンスが正常に返された場合に呼ばれます。

#### void onFailed()

リクエストに失敗した場合に呼ばれます。

---

### public void AdstirLoadImageListener

ネイティブ広告のバナー画像の読み込み結果を返すリスナーです。

#### void onLoad(byte[] data)

レスポンスが正常に返された場合に呼ばれます。

#### void onFailed()

リクエストに失敗した場合に呼ばれます。

---

### public void AdstirLoadIconListener

ネイティブ広告のアイコン画像の読み込み結果を返すリスナーです。

#### void onLoad(byte[] data)

レスポンスが正常に返された場合に呼ばれます。

#### void onFailed()

リクエストに失敗した場合に呼ばれます。

## お問い合わせ

ご不明な点がございましたら、[AdStirサポート](http://ad-stir.com/contact/)までお問い合わせください。

