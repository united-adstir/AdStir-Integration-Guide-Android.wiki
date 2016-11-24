## SDKの更新
**SDKを更新する際はパッケージに含まれる全てのSDKを更新してください。
バージョンの異なるSDKをご利用の場合、正常に動作しない可能性があります。**

現在、諸般の事情により、提携ネットワーク「Vungle」について、SDKのバンドルを中止しています。
ご迷惑をお掛けいたしますが、古いバージョンのSDKからアップデートされるお客様は、古いバージョンのVungle SDKとアダプタを削除いただき、ご利用いただきますようお願い申し上げます。

```
vungle-publisher-adaptive-id-3.3.5.jar
dagger-2.1.jar
javax.inject-1.jar
androidwebviewmediation-videoreward-vungle.aar
```

これに伴い、下記の例外が発生する事がありますが、動作には影響ございませんので、そのままご利用くださいませ。

```
java.lang.ClassNotFoundException: com.ad_stir.interstitial.mediationadapter.Vungle
```

## 対応OS
Android4.1以上

## 利用準備

### 初期設定
Google Play Servicesの設定、およびSDKの取得については[初期設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A(Android-Studio))をご覧ください。

### プロジェクトの設定
Compile SDK Version は API18以上に設定してください。

![Compile SDK Version は API18以上に設定してください。](https://raw.githubusercontent.com/united-adstir/AdStir-Integration-Guide-Android/master/img/compile_sdk_version.png)

### ライブラリ追加
SDKの中にある .aarファイル .jarファイルをそれぞれ File -> New -> New Module -> Import JAR / AAR Package よりインポートしてください。File -> Project Structure -> app -> Dependenciesにそれらのモジュールを追加してください。

armeabiフォルダは　Project Root -> app -> src -> main -> jniLibs に配置してください。

![armeabiフォルダは　Project Root -> app -> src -> main -> jniLibs に配置してください。](https://github.com/united-adstir/AdStir-Integration-Guide-Android/blob/master/img/jni_libs.png?raw=true)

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

# nend
-keep class net.nend.android.** { *; }
-dontwarn net.nend.android.**

# imobile
-keep class jp.co.imobile.** {*;}
-dontwarn jp.co.imobile.**

-keepattributes EnclosingMethod

```

### 広告の設定

```java
// 下記のインポートが必要です
import com.ad_stir.interstitial.AdstirInterstitial;
import com.ad_stir.interstitial.AdstirInterstitialListener;

private AdstirInterstitial interstitial;

// 全画面インタースティシャルのリスナーです
private AdstirInterstitialListener listener = new AdstirInterstitialListener() {
    @Override
    public void onLoad(int spot_no) {}
    @Override
    public void onFailed(int spot_no) {}
    @Override
    public void onStart(int spot_no) {}
    @Override
    public void onStartFailed(int spot_no) {}
    @Override
    public void onFinished(int spot_no) {}
    @Override
    public void onClose(int spot_no) {}
};

@Override
// 広告の読み込み
protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
	setContentView(R.layout.xxxx);

	// このアクティビティで使用するスポットIDについて、初期化処理を行います。
	int[] spotIds = { 1, 2 };
	AdstirInterstitial.init(this, "MEDIA-xxxxxx", spotIds);
	// スポットIDごとにインスタンスを生成します。ここでは1についてのみ生成します。
	adstirInterstitial = new AdstirInterstitial(this, "MEDIA-xxxxxx", 1);
	// 上で定義したリスナーを登録します。
	adstirInterstitial.setAdstirInterstitialListener(listener);
	// 広告を読み込みます。
	adstirInterstitial.load();	
}

// 広告の一時停止等
@Override
protected void onResume() {
	if(adstirInterstitial != null) adstirInterstitial.resume();
	super.onResume();
}

@Override
protected void onPause() {
	if(adstirInterstitial != null) adstirInterstitial.pause();
	super.onPause();
}

@Override
protected void onDestroy() {
	if(adstirInterstitial != null) adstirInterstitial.destroy();
	super.onDestroy();
}



```
## ライブラリ詳細

### public class AdstirInterstitial
全画面インタースティシャル広告を呼び出すオブジェクトです。

#### public static void init(Activity activity, String mediaId, int[] spotNoArray)
全画面インタースティシャル広告を初期化するスタティックメソッドです。一番最初に呼び出してください。Activityインスタンスと、メディアID、使用するスポットNOの配列を指定します。

* activity  Activityインスタンスを指定してください。
* mediaId  管理画面から取得したメディアIDを指定してください。
* spotNoArray  管理画面から取得した枠Noの配列を指定してください。

#### public AdstirInterstitial(Activity activity, String mediaId, int spotNo) 
コンストラクターです。Activityインスタンスと、メディアID、広告を表示するスポットNOひとつを指定します。

* activity  Activityインスタンスを指定してください。
* mediaId  管理画面から取得したメディアIDを指定してください。
* spotNo  管理画面から取得した枠Noを指定してください。

#### public void setAdstirInterstitialListener(AdstirVideoRewardListener listener)

リスナーを設定します。広告の読み込み時に実行する処理などを指定することが出来ます。

* AdstirInterstitialListener listener  リスナーを設定してください。

#### public void setAppVersion(String appVersion)

御社のアプリのバージョンを指定することができます。任意の文字列を指定してください。

* String appVersion 御社のアプリのバージョンを指定してください。

#### public void setLocation(Location location)

ユーザーの位置情報を指定することが出来ます。

* Location location  Locationインスタンスを指定してください。

#### public void load()

設定された情報にもとづいて、広告の読み込みを行います。

#### public void show()

全画面インタースティシャル広告を開始します。

#### public void pause()

動作を一時停止します。
ActivityのonPauseでご使用ください。

#### public void resume()

動作の一時停止を解除します。
ActivityのonResumeでご使用ください。

#### public void destroy()

ActivityのonDestoryでご使用ください。

### public interface AdstirInterstitialListener

全画面インタースティシャルの各イベントを通知するインターフェイスです。

#### public void onLoad(int spot_no)

広告読み込み完了時に呼び出されます。

#### public void onFailed(int spot_no)

広告読み込み失敗時に呼び出されます。

#### public void onStart(int spot_no)

広告開始時に呼び出されます。

#### public void onFinished(int spot_no)

広告終了時に呼び出されます。

#### public void onClose(int spot_no)

広告が閉じられるときに呼び出されます。

## よくある質問	

### java.lang.ClassNotFoundExceptionが発生します

アダプタが正しく配置されていない場合、java.lang.ClassNotFoundExceptionが発生することがございます。上記のマニュアルをご覧いただき、アダプタ及びSDKが正常に配置されていることをご確認くださいますようお願いいたします。

### Unable to find AppLovin SDK key. というエラーが出る

こちらのエラーは無視していただいて問題ありません。

```
Unable to find AppLovin SDK key. Please add meta-data android:name="applovin.sdk.key" android:value="YOUR_SDK_KEY_HERE" into AndroidManifest.xml.
```

AppLovinのSDKが出力している「AndroidManifest.xmlにAppLovinで発行したSDK KEYを設定してください」というエラーですが、SDK KEYはAdStir SDK内で正常に渡されております。ご安心ください。