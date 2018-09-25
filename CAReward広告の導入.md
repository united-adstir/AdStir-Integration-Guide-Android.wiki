## 対応OS

CARewardはadstir SDK 2.12.0以降をお使いの場合はAndroid 4.4以上の端末に配信されます。
adstir SDK 2.12.0未満をお使いの場合はAndroid 4.1以上の端末に配信されます。

\* CAReward SDKは2.13.0以降にはバンドルされません。

## 対応SDKの準備

バンドル版の入手は、担当または[お問い合わせフォーム](https://ja.ad-stir.com/contact "お問い合わせフォーム")よりご連絡ください。

## プロジェクトへSDKの追加

初期設定でbuild.gradleへ記述してSDKを追加した場合は1.で、手動でSDKを追加した場合は2.でプロジェクトへSDKを追加します。

### 1. build.gradleへ記述してSDKを追加した場合

アプリケーションのモジュールディレクトリにある`build.gradle`を開き、`repositories`セクションを追加し、`dependencies`セクションへ以下のように追記します。
バージョンは[[変更履歴|変更履歴]]よりご選択ください。

```gradle
apply plugin: 'com.android.application'
    ...

    repositories {
        jcenter()
        maven { url 'http://cdnp.ad-stir.com/m2' }
    }
    dependencies {
        implementation 'com.google.android.gms:play-services-ads:x.x.x'

        // 利用するadstirのSDKバージョンを設定します
        def adstir_version = "x.x.x"
        implementation "com.ad-stir.webviewsdk:adstir-webviewsdk:${adstir_version}"
        implementation "com.ad-stir.mediationadapter:adstir-mediationadapter-careward:${adstir_version}"
    }
```

### 2. 手動でSDKを追加した場合

1. File -> New -> New Module -> Import .JAR/.AAR Package より`MediaSDK_ver_x_x_x.jar`,`androidwebviewmediation-adapter-careward.aar`を追加します。
2. File -> Project Structure -> app -> Dependencies より`MediaSDK_ver_x_x_x`,`androidwebviewmediation-adapter-careward`を追加します。

### ProGuardの設定

ProGuardを使用しているアプリにはproguard-rules.proに、下記の内容を追加してください。  
この記述が無い場合、adstirの機能を正常に利用することができません。

```
-keepattributes Exceptions,InnerClasses, *Annotation*, Signature, JavascriptInterface, EnclosingMethod

-keep class jp.co.mediasdk.** { *; }
-dontwarn jp.co.mediasdk.**

-keep class com.google.android.gms.** { *; }
-dontwarn com.google.android.gms.**
```