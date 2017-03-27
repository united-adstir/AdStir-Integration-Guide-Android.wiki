## SDKの更新
**SDKを更新する際はパッケージに含まれる全てのSDKを更新してください。
バージョンの異なるSDKをご利用の場合、正常に動作しない可能性があります。**

## 対応OS
Android4.1以上

## 利用準備

### 初期設定
Google Play Servicesの設定、およびSDKの取得については[初期設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A(Android-Studio))をご覧ください。

### プロジェクトの設定
Compile SDK Version は API18以上に設定してください。

![Compile SDK Version は API18以上に設定してください。](https://raw.githubusercontent.com/united-adstir/AdStir-Integration-Guide-Android/master/img/compile_sdk_version.png)

### ライブラリ追加

app/build.gradle の dependencies に以下の行を追加します。
```gradle
dependencies {
  ...
　　　　// ads-lite, またはadsを使用します。
  compile 'com.google.android.gms:play-services-ads-lite:10.0.1'
　　　　// gcm および support-annotationsはAdColony使用時に必要となります。
  compile 'com.google.android.gms:play-services-gcm:10.0.1'
  compile 'com.android.support:support-annotations:24.0.0'
  compile 'com.android.support:appcompat-v7:24.0.0'
}
```

SDKの中にある .aarファイル .jarファイルをそれぞれ File -> New -> New Module -> Import JAR / AAR Package よりインポートしてください。File -> Project Structure -> app -> Dependenciesにそれらのモジュールを追加してください。

armeabi, armeabi-v7a, arm64-v8a, x86, x86_64フォルダは　Project Root -> app -> src -> main -> jniLibs に配置してください。

![armeabi, armeabi-v7a, arm64-v8a, x86, x86_64フォルダの配置](https://github.com/united-adstir/AdStir-Integration-Guide-Android/blob/master/img/jni_libs.png?raw=true)

### ProGuardの設定
ProGuardを使用しているアプリには以下の設定の追加をお願いいたします。
CARewardの使用には導入するアプリのパッケージ名等の設定が必要となりますので、必ず設定してください。

```
# adstir
-dontwarn com.ad_stir.**
-keep class com.ad_stir.** { *; }
-keep interface com.ad_stir.** { *; }
-keepattributes EnclosingMethod

# google
-keep class com.google.android.gms.ads.** { *; }
-keep class android.support.customtabs.** { *; }

# adcolony
-keepclassmembers class * {
    @android.webkit.JavascriptInterface <methods>;
}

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
-dontwarn com.vungle.**
-keep class com.vungle.** { *; }
-keep class javax.inject.*
-keepattributes *Annotation*
-keepattributes Signature
-keep class dagger.*

# tapjoy
-keep class com.tapjoy.** { *; }
-keepattributes JavascriptInterface
-keep class * extends java.util.ListResourceBundle {
protected Object[][] getContents();
}
-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable {
public static final *** NULL;
}
-keepnames @com.google.android.gms.common.annotation.KeepName class *
-keepclassmembernames class * {
@com.google.android.gms.common.annotation.KeepName *;
}
-keepnames class * implements android.os.Parcelable {
public static final ** CREATOR;
}
-keep class com.google.android.gms.ads.identifier.** { *; }
-dontwarn com.tapjoy.internal.**

# careward
-keepattributes Exceptions,InnerClasses, *Annotation*, Signature, JavascriptInterface, EnclosingMethod

-keep class jp.co.mediasdk.** { *; }
-dontwarn jp.co.mediasdk.**

-keep class com.google.android.gms.** { *; }
-dontwarn com.google.android.gms.**

##### 導入するアプリのパッケージ名を設定してください。
-keeppackagenames com.united.adstirsample
-keepdirectories com/united/adstirsample
-keep class com.united.adstirsample.R

# nend
-keep class net.nend.android.** { *; }
-dontwarn net.nend.android.**

# imobile
-keep class jp.co.imobile.** {*;}
-dontwarn jp.co.imobile.**

```

### 広告の設定

```java
// 下記のインポートが必要です
import com.ad_stir.interstitial.AdstirInterstitial;
import com.ad_stir.interstitial.AdstirInterstitialListener;

private AdstirInterstitial adstirInterstitial;

// 全画面インタースティシャルのリスナーです
private AdstirInterstitialListener listener = new AdstirInterstitialListener() {
    @Override
    // 広告の読み込みが完了した際に再生を開始します。 
    public void onLoad(int spot_no) {
        if(adstirInterstitial.canShow()){
            adstirInterstitial.show();
        }
    }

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
[[APIリファレンス|AdStirAds-API-Reference#全画面インタースティシャル広告]]をご覧ください。

## よくある質問	

### レポートに表示回数が反映されません

開発版とリリース版のパッケージ名が異なる場合、一部の提携ネットワークで実績の取得が行われないことがございます。
その際は、リリース版と同じパッケージ名に変更いただいた上でテストいただくか、開発版とリリース版のパッケージ名が異なる旨を添えていただき、レポート数値について営業担当にお問い合わせください。

### java.lang.ClassNotFoundExceptionが発生します

アダプタが正しく配置されていない場合、java.lang.ClassNotFoundExceptionが発生することがございます。上記のマニュアルをご覧いただき、アダプタ及びSDKが正常に配置されていることをご確認くださいますようお願いいたします。

### Unable to find AppLovin SDK key. というエラーが出る

こちらのエラーは無視していただいて問題ありません。

```
Unable to find AppLovin SDK key. Please add meta-data android:name="applovin.sdk.key" android:value="YOUR_SDK_KEY_HERE" into AndroidManifest.xml.
```

AppLovinのSDKが出力している「AndroidManifest.xmlにAppLovinで発行したSDK KEYを設定してください」というエラーですが、SDK KEYはAdStir SDK内で正常に渡されております。ご安心ください。