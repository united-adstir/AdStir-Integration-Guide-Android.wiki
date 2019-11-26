## 対応OS

MoPubはadstir SDK 2.12.0以降をお使いの場合はAndroid 4.4以上の端末に配信されます。
adstir SDK 2.12.0未満をお使いの場合はAndroid 4.1以上の端末に配信されます。

## MoPub対応SDKの準備

バンドル版の入手は、担当または[お問い合わせフォーム](https://ja.ad-stir.com/contact "お問い合わせフォーム")よりご連絡ください。

## プロジェクトへSDKの追加

初期設定でbuild.gradleへ記述してSDKを追加した場合は1.で、手動でSDKを追加した場合は2.でプロジェクトへSDKを追加します。

### 1. build.gradleへ記述してSDKを追加した場合

アプリケーションのモジュールディレクトリにある`build.gradle`を開き、`repositories`セクションを追加し、`dependencies`セクションへ以下のように追記します。
バージョンは[[変更履歴|変更履歴]]よりご選択ください。

```gradle
apply plugin: 'com.android.application'
    ...
android {
        
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

repositories {
    jcenter()
    maven { url 'http://cdnp.ad-stir.com/m2' }
}
dependencies {
    implementation 'com.google.android.gms:play-services-ads:x.x.x'

    // 利用するadstirのSDKバージョンを設定します
    def adstir_version = "x.x.x"
    implementation "com.ad-stir.webviewsdk:adstir-webviewsdk:${adstir_version}"
    implementation "com.ad-stir.mediationadapter:adstir-mediationadapter-mopub:${adstir_version}"

    // ご利用されているSupport Libraryのバージョンを記述してください
    def support_library_version = "27.x.x"
    configurations.all {
        resolutionStrategy.force "com.android.support:recyclerview-v7:${support_library_version}"
        resolutionStrategy.force "com.android.support:support-v4:${support_library_version}"
        resolutionStrategy.force "com.android.support:support-annotations:${support_library_version}"
    }
}
```

### 2. 手動でSDKを追加した場合

1. File -> New -> New Module -> Import .JAR/.AAR Package より`mopub-sdk.aar`,`androidwebviewmediation-adapter-mopub.aar`を追加します。
2. File -> Project Structure -> app -> Dependencies より`mopub-sdk`,`androidwebviewmediation-adapter-mopub`を追加します。

#### gradleの設定

手動でSDKを追加した場合、app/build.gradleに以下の行を追加します。

```gradle
android {
        
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}

repositories {
  ...
  jcenter()
}

dependencies {
  ...

  // com.android.support配下のライブラリのバージョンはプロジェクト内で同一バージョンを指定する必要があります
  // implementation 'com.mopub.volley:mopub-volley:1.1.0' // adstir sdk 2.11.4未満
  // implementation 'com.mopub.volley:mopub-volley:2.0.0' // adstir sdk 2.11.4 以降
  implementation 'com.mopub.volley:mopub-volley:2.1.0' // adstir sdk 2.14.1 以降
  implementation 'com.android.support:recyclerview-v7:x.x.x'
  // implementation 'com.google.android.exoplayer:exoplayer:r1.5.6' // adstir sdk 2.10.3未満
  // implementation 'com.google.android.exoplayer:exoplayer:r2.4.4' // adstir sdk 2.10.3以降
  // implementation 'com.google.android.exoplayer:exoplayer:2.8.2' // adstir sdk 2.13.0以降
  // implementation 'com.google.android.exoplayer:exoplayer:2.8.3' // adstir sdk 2.13.4以降
  implementation 'com.google.android.exoplayer:exoplayer:2.9.5' // adstir sdk 2.14.1以降

  implementation 'com.android.support:recyclerview-v7:27.x.x' // adstir sdk 2.13.0以降
}
```

### ProGuardの設定

ProGuardを使用しているアプリにはproguard-rules.proに、下記の内容を追加してください。  
この記述が無い場合、adstirの機能を正常に利用することができません。

```
# Keep public classes and methods.
-keepclassmembers class com.mopub.** { public *; }
-keep public class com.mopub.**
-keep public class android.webkit.JavascriptInterface {}

# Explicitly keep any custom event classes in any package.
-keep class * extends com.mopub.mobileads.CustomEventBanner {}
-keep class * extends com.mopub.mobileads.CustomEventInterstitial {}
-keep class * extends com.mopub.nativeads.CustomEventNative {}
-keep class * extends com.mopub.nativeads.CustomEventRewardedAd {}

# Keep methods that are accessed via reflection
-keepclassmembers class ** { @com.mopub.common.util.ReflectionTarget *; }

# Support for Android Advertiser ID.
-keep class com.google.android.gms.common.GooglePlayServicesUtil {*;}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient {*;}
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient$Info {*;}

# Support for Google Play Services
# http://developer.android.com/google/play-services/setup.html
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
```