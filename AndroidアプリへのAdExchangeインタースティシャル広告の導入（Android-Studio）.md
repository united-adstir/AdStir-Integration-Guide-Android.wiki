## SDKの更新
**SDKを更新する際はパッケージに含まれる全てのSDKを更新してください。
バージョンの異なるSDKをご利用の場合、正常に動作しない可能性があります。**

## 対応OS
Android 4.1 以上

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
}
```

SDKの中にある .aarファイル .jarファイルをそれぞれ File -> New -> New Module -> Import JAR / AAR Package よりインポートしてください。File -> Project Structure -> app -> Dependenciesにそれらのモジュールを追加してください。

armeabi, armeabi-v7a, arm64-v8a, x86, x86_64フォルダは　Project Root -> app -> src -> main -> jniLibs に配置してください。

![armeabi, armeabi-v7a, arm64-v8a, x86, x86_64フォルダの配置](https://github.com/united-adstir/AdStir-Integration-Guide-Android/blob/master/img/jni_libs.png?raw=true)

### AndroidManifest.xmlの設定
AAR版を使う場合には自動的にマージされるため設定は必要ありませんが、JAR版を使用される場合には、こちらの[動画視聴型広告使用時のAndroidManifest.xml](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E5%BA%83%E5%91%8A%E4%BD%BF%E7%94%A8%E6%99%82%E3%81%AEAndroidManifest.xml)を参考に実装をお願いいたします。

### ProGuardの設定
ProGuardを使用しているアプリには[動画視聴型広告使用時のProguard設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E5%BA%83%E5%91%8A%E4%BD%BF%E7%94%A8%E6%99%82%E3%81%AEProguard%E8%A8%AD%E5%AE%9A)の追加をお願いいたします。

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
import com.google.android.gms.ads.AdListener;
import com.google.android.gms.ads.doubleclick.PublisherAdRequest;
import com.google.android.gms.ads.doubleclick.PublisherInterstitialAd;

private PublisherInterstitialAd mPublisherInterstitialAd;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_dfp);

    mPublisherInterstitialAd = new PublisherInterstitialAd(this);

    // 実際に使用するAd Unit Idは営業担当者から別途お知らせ致します。
    mPublisherInterstitialAd.setAdUnitId("xxxxxxxxxxxxxxxxxxxxxxxx");
    mPublisherInterstitialAd.setAdListener(new AdListener() {
        @Override
        public void onAdClosed() {
        }

        @Override
        public void onAdLoaded() {
            mPublisherInterstitialAd.show();
        }

        public void onAdFailedToLoad(int errorCode) {
        }

        public void onAdLeftApplication() {
        }

        public void onAdOpened() {
        }
    });
    PublisherAdRequest adRequest = new PublisherAdRequest.Builder()
            .build();
    mPublisherInterstitialAd.loadAd(adRequest);
}
```
## ライブラリ詳細

### public final class PublisherInterstitialAd
インタースティシャル広告を呼び出すためのクラスです。
機能の詳細はGoogleの公式ドキュメントでご確認いただけます。
https://developers.google.com/android/reference/com/google/android/gms/ads/doubleclick/PublisherInterstitialAd

### public abstract class AdListener
ロード完了などのコールバックを設定するクラスです。
各コールバックの詳細はGoogleの公式ドキュメントでご確認いただけます。
https://developers.google.com/android/reference/com/google/android/gms/ads/AdListener

## よくある質問

### java.lang.ClassNotFoundExceptionが発生します

アダプタが正しく配置されていない場合、java.lang.ClassNotFoundExceptionが発生することがございます。上記のマニュアルをご覧いただき、アダプタ及びSDKが正常に配置されていることをご確認くださいますようお願いいたします。

### Unable to find AppLovin SDK key. というエラーが出る

こちらのエラーは無視していただいて問題ありません。

```
Unable to find AppLovin SDK key. Please add meta-data android:name="applovin.sdk.key" android:value="YOUR_SDK_KEY_HERE" into AndroidManifest.xml.
```

AppLovinのSDKが出力している「AndroidManifest.xmlにAppLovinで発行したSDK KEYを設定してください」というエラーですが、SDK KEYはAdStir SDK内で正常に渡されております。ご安心ください。