## 対応OS

AdColonyはAndroid 4.4以上の端末に配信されます。

## AdCorsa対応SDKの準備

バンドル版の入手は、担当または[お問い合わせフォーム](https://ja.ad-stir.com/contact "お問い合わせフォーム")よりご連絡ください。

`AdColonyはadstir SDK 2.10.1までのバージョンと、2.13.1以降のバージョンで利用できます。`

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
        compile 'com.google.android.gms:play-services-ads:x.x.x'

        // 利用するadstirのSDKバージョンを設定します
        def adstir_version = "x.x.x"
        compile "com.ad-stir.webviewsdk:adstir-webviewsdk:${adstir_version}"
        compile "com.ad-stir.mediationadapter:adstir-mediationadapter-adcolony:${adstir_version}"
    }
```

### 2. 手動でSDKを追加した場合
1. File -> New -> New Module -> Import .JAR/.AAR Package より`adcolony-x.x.x.aar`,`androidwebviewmediation-adapter-adcolony.aar`を追加します。
2. File -> Project Structure -> app -> Dependencies より`adcolony-x.x.x`,`androidwebviewmediation-adapter-adcolony`を追加します。

### ProGuardの設定
ProGuardを使用しているアプリにはproguard-rules.proに、下記の内容を追加してください。  
この記述が無い場合、adstirの機能を正常に利用することができません。

```
-keepclassmembers class * { 
    @android.webkit.JavascriptInterface <methods>; 
}

# Keep ADCNative class members unobfuscated
-keepclassmembers class com.adcolony.sdk.ADCNative** {
    *;
}
```