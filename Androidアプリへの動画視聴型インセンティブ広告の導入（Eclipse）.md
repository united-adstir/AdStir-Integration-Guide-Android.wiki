## SDKの更新
**SDKを更新する際はパッケージに含まれる全てのSDKを更新してください。
バージョンの異なるSDKをご利用の場合、正常に動作しない可能性があります。**

現在、諸般の事情により、提携ネットワーク「Vungle」について、SDKのバンドルを中止しています。
ご迷惑をお掛けいたしますが、古いバージョンのSDKからアップデートされるお客様は、古いバージョンのVungle SDKとアダプタを削除いただき、ご利用いただきますようお願い申し上げます。

```
vungle-publisher-adaptive-id-3.3.5.jar
dagger-2.1.jar
javax.inject-1.jar
androidwebviewmediation-videoreward-vungle.jar
```

これに伴い、下記の例外が発生する事がありますが、動作には影響ございませんので、そのままご利用くださいませ。

```
java.lang.ClassNotFoundException: com.ad_stir.interstitial.mediationadapter.Vungle
```

## 対応OS
Android4.1以上

## 利用準備

### 初期設定
Google Play Servicesの設定、およびSDKの取得については[初期設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A(Eclipse))をご覧ください。

### プロジェクトの設定
Compile SDK Version は API18以上に設定してください。

### プロジェクトの設定
Project Build Target の API Level は 18以上に設定してください。

### ライブラリ追加
SDKの中にあるadstirwebview.jarとandroidwebviewmediation-videoreward-*.jar、同梱されている動画アドネットワークのSDK全てのファイルを、プロジェクトのlibsフォルダへ設置します。
library projectはインポートして、プロジェクトのProperty->Android->LibraryにAddしてください。

### AndroidManifest.xmlへの記述

> こちらの記述は、バージョンアップすることに内容が変化しますので、バージョンアップするたびに確認してください。

AndroidManifest.xmlへ以下の設定を追加します。

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

また、<application>タグ内部に以下のActivityを定義します。
```xml
<activity android:name="com.jirbo.adcolony.AdColonyOverlay"
	android:configChanges="keyboardHidden|orientation|screenSize"
	android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />
<activity android:name="com.jirbo.adcolony.AdColonyFullscreen"
	android:configChanges="keyboardHidden|orientation|screenSize"
	android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />
<activity android:name="com.jirbo.adcolony.AdColonyBrowser"
	android:configChanges="keyboardHidden|orientation|screenSize"
	android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />

<activity android:name="com.applovin.adview.AppLovinInterstitialActivity" />
<activity android:name="com.applovin.adview.AppLovinConfirmationActivity" />

<activity android:name="com.ad_stir.videoincentive.AdstirFullscreenActivity"
	android:configChanges="fontScale|keyboard|keyboardHidden|locale|mnc|mcc|navigation|orientation|screenLayout|screenSize|smallestScreenSize|uiMode|touchscreen"
	android:theme="@android:style/Theme.Black.NoTitleBar.Fullscreen" />

<activity
    android:name="jp.maio.sdk.android.AdFullscreenActivity"
    android:label="maiosdk"
    android:configChanges="orientation|screenLayout|screenSize|smallestScreenSize"
    android:hardwareAccelerated="true"
    android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >
    <intent-filter>
        <data android:scheme="jp.maio.sdk.android"/>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
    </intent-filter>
</activity>

<activity
    android:name="com.vungle.publisher.FullScreenAdActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>

<activity
    android:name="com.unity3d.ads.adunit.AdUnitActivity"
    android:configChanges="fontScale|keyboard|keyboardHidden|locale|mnc|mcc|navigation|orientation|screenLayout|screenSize|smallestScreenSize|uiMode|touchscreen"
    android:hardwareAccelerated="true"
    android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />
<activity
    android:name="com.unity3d.ads.adunit.AdUnitSoftwareActivity"
    android:configChanges="fontScale|keyboard|keyboardHidden|locale|mnc|mcc|navigation|orientation|screenLayout|screenSize|smallestScreenSize|uiMode|touchscreen"
    android:hardwareAccelerated="false"
    android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />

<activity
    android:name="jp.gmotech.smaad.video.ad.SmaAdVideoActivity"
    android:configChanges="orientation|screenLayout|screenSize|smallestScreenSize"
    android:hardwareAccelerated="true"
    android:label="SmaAD Video Android"
    android:theme="@android:style/Theme.NoTitleBar.Fullscreen">
    <intent-filter>
        <data android:scheme="jp.gmotech.smaad.video.ad" />
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
    </intent-filter>
</activity>

```

### ProGuardの設定
ProGuardを使用しているアプリには以下の設定の追加をお願いいたします。

```
# adstir
-dontwarn com.ad_stir.**
-keep class com.ad_stir.** { *; }
-keep interface com.ad_stir.** { *; }

# google
-keep class com.google.android.gms.ads.** {*;}

# adcolony
-dontwarn com.jirbo.adcolony.**
-keep class com.jirbo.adcolony.**{*;}

# applovin
-dontwarn com.applovin.**
-keep class com.applovin.**.*

# unity-ads
-keepattributes SourceFile,LineNumberTable
-keepattributes JavascriptInterface
-keep class android.webkit.JavascriptInterface {
   *;
}
-keep class com.unity3d.ads.** {
   *;
}

# maio
-dontwarn jp.maio.**
-keep class jp.maio.** { *; }
-keep interface jp.maio.** { *; }

# vungle
-keep class com.vungle.** { public *; }
-keep class javax.inject.*
-keepattributes *Annotation*
-keepattributes Signature
-keep class dagger.*

-keepattributes EnclosingMethod
```

### 広告の設定

```java
// 下記のインポートが必要です
import com.ad_stir.videoreward.AdstirVideoReward;
import com.ad_stir.videoreward.AdstirVideoRewardListener;

private boolean isRewarded = false;

// リスナーの定義
private AdstirVideoRewardListener listener = new AdstirVideoRewardListener() {
	public void onLoad(int spot_no) {};
	public void onFailed(int spot_no) {};
	public void onStart(int spot_no) {};
	public void onStartFailed(int spot_no) {};
	public void onFinished(int spot_no) {};
	public void onReward(int spot_no) {
		isRewarded = true;
	};
	public void onRewardCanceled(int spot_no) {};
	public void onClose(int spot_no) {};
};


@Override
// 広告の読み込み
protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
	setContentView(R.layout.xxxx);

	// サーバーサイドで成果通知を受け取る場合、メディアユーザーIDを設定します。
	// メディアユーザーIDは、AdstirVideoReward.init()の実行前にしか機能しません。
	// ここでは例として、メールアドレスを指定していますが、任意のID(半角英数記号)が利用可能です。
	AdstirVideoReward.setMediaUserID("xxx@xxx.xx"); 
	// このアクティビティで使用するスポットIDについて、初期化処理を行います。
	int[] spotIds = { 1, 2 };
	AdstirVideoReward.init(this, "MEDIA-xxxxxx", spotIds);
	// スポットIDごとにインスタンスを生成します。ここでは1についてのみ生成します。
	adstirVideoReward = new AdstirVideoReward(this, "MEDIA-xxxxxx", 1);
	// 上で定義したリスナーを登録します。
	adstirVideoReward.setAdstirVideoRewardListener(listener);
	// 広告を読み込みます。
	adstirVideoReward.load();	
}

// 広告の一時停止等
@Override
protected void onResume() {
	if(adstirVideoReward != null) adstirVideoReward.resume();
	if(isRewarded) {
		isRewarded = false;
		Log.d(TAG, "Reward success.");
	}
	super.onResume();
}

@Override
protected void onPause() {
	if(adstirVideoReward != null) adstirVideoReward.pause();
	super.onPause();
}

@Override
protected void onDestroy() {
	if(adstirVideoReward != null) adstirVideoReward.destroy();
	super.onDestroy();
}
```
## ライブラリ詳細

### public class AdstirVideoReward
ビデオリワード広告を呼び出すオブジェクトです。

#### public static void init(Activity activity, String mediaId, int[] spotNoArray)
ビデオリワード広告を初期化するスタティックメソッドです。一番最初に呼び出してください。Activityインスタンスと、メディアID、使用するスポットNOの配列を指定します。

* activity  Activityを指定してください。
* mediaId  管理画面から取得したメディアIDを指定してください。
* spotNoArray  管理画面から取得した枠Noの配列を指定してください。

#### public static void setMediaUserID(String userId)

インセンティブを付与するユーザーのIDを指定します。initより先に呼び出してください。
サーバーサイドで成果通知を受け取る場合は指定が必須となります。

* userId ユーザーを一意に識別できるID(半角英数記号)を指定してください。

#### public AdstirVideoReward(Activity activity, String mediaId, int spotNo) 
コンストラクターです。Activityインスタンスと、メディアID、広告を表示するスポットNOひとつを指定します。

* activity  Activityを指定してください。
* mediaId  管理画面から取得したメディアIDを指定してください。
* spotNo  管理画面から取得した枠Noを指定してください。

#### public void setAdstirVideoRewardListener(AdstirVideoRewardListener listener)

リスナーを設定します。広告の読み込み時、リワードの取得時に実行する処理などを指定することが出来ます。

* AdstirVideoRewardListener listener  リスナーを設定してください。

#### public void setAppVersion(String appVersion)

御社のアプリのバージョンを指定することができます。任意の文字列を指定してください。

* String appVersion 御社のアプリのバージョンを指定してください。

#### public void setLocation(Location location)

ユーザーの位置情報を指定することが出来ます。

* Location location  Locationインスタンスを指定してください。

#### public void load()

設定された情報にもとづいて、広告の読み込みを行います。

#### public void showRewardVideo()

ビデオの再生を開始します。

#### public void pause()

動作を一時停止します。
ActivityのonPauseでご使用ください。

#### public void resume()

動作の一時停止を解除します。
ActivityのonResumeでご使用ください。

#### public void destroy()

ActivityのonDestoryでご使用ください。

### public interface AdstirVideoRewardListener

ビデオリワードの各イベントを通知するインターフェイスです。

#### public void onLoad(int spot_no)

広告読み込み完了時に呼び出されます。

#### public void onFailed(int spot_no)

広告読み込み失敗時に呼び出されます。

#### public void onStart(int spot_no)

動画再生開始時に呼び出されます。

#### public void onFinished(int spot_no)

動画再生終了時に呼び出されます。

#### public void onReward(int spot_no)

リワード処理完了時に呼び出されます。

#### public void onRewardCanceled(int spot_no)

リワード処理が出来なかった際に呼び出されます。（広告によっては呼び出されない場合があります。）

#### public void onClose(int spot_no)

動画Viewが閉じられるときに呼び出されます。

## 成果のコールバックURLへの通知

AdStirでは、インセンティブ付与の通知を、任意のコールバックURLに行うことが可能です。
付与するインセンティブの単位と額は、任意の値に変更可能です。
`AdstirVideoReward.setMediaUserID("xxx@xxx.xx");` でユーザーIDを設定していない場合には通知されませんので、ご注意ください。

[動画インセンティブ付与をコールバックURLに通知する](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E3%82%A4%E3%83%B3%E3%82%BB%E3%83%B3%E3%83%86%E3%82%A3%E3%83%96%E4%BB%98%E4%B8%8E%E3%82%92%E3%82%B3%E3%83%BC%E3%83%AB%E3%83%90%E3%83%83%E3%82%AFURL%E3%81%B8%E9%80%9A%E7%9F%A5%E3%81%99%E3%82%8B)

## よくある質問

### java.lang.ClassNotFoundExceptionが発生します

アダプタが正しく配置されていない場合、java.lang.ClassNotFoundExceptionが発生することがございます。上記のマニュアルをご覧いただき、アダプタ及びSDKが正常に配置されていることをご確認くださいますようお願いいたします。

### Unable to find AppLovin SDK key. というエラーが出る

こちらのエラーは無視していただいて問題ありません。

```
Unable to find AppLovin SDK key. Please add meta-data android:name="applovin.sdk.key" android:value="YOUR_SDK_KEY_HERE" into AndroidManifest.xml.
```

AppLovinのSDKが出力している「AndroidManifest.xmlにAppLovinで発行したSDK KEYを設定してください」というエラーですが、SDK KEYはAdStir SDK内で正常に渡されております。ご安心ください。