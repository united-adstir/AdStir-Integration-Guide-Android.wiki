## 対応OS 

Android 2.3.3 以上

## 初期設定

[初期設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A(Android-Studio))に従って設定してください。

### MoPubを利用される場合
バンドル版の入手は、担当または[お問い合わせフォーム](https://ja.ad-stir.com/contact "お問い合わせフォーム")よりご連絡ください。
また、MoPubはAndroid 4.1以上の端末に配信されます。

#### プロジェクトへのSDKの追加(build.gradleへ記述してSDKを追加した場合)

アプリケーションのモジュールディレクトリにある`build.gradle`を開き、`repositories`セクションを追加し、`dependencies`セクションへ以下のように追記します。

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
        def adstir_version = "2.10.1"
        compile "com.ad-stir.webviewsdk:adstir-webviewsdk:${adstir_version}"
        compile "com.ad-stir.mediationadapter:adstir-mediationadapter-mopub:${adstir_version}"
    }
```

#### プロジェクトへのSDKの追加(手動でSDKを追加した場合)
1. File -> New -> New Module -> Import .JAR/.AAR Package より`mopub-sdk.aar`,`androidwebviewmediation-adapter-mopub.aar`を追加します。
2. File -> Project Structure -> app -> Dependencies より`mopub-sdk`,`androidwebviewmediation-adapter-mopub`を追加します。

##### gradleの設定

手動でSDKを追加した場合、app/build.gradleに以下の行を追加します。

```gradle
repositories {
  ...
  jcenter()
}

dependencies {
  ...

  // com.android.support配下のライブラリのバージョンはプロジェクト内で同一バージョンを指定する必要があります
  compile 'com.mopub.volley:mopub-volley:1.1.0'
  compile 'com.android.support:recyclerview-v7:x.x.x'
  compile 'com.google.android.exoplayer:exoplayer:r1.5.6'
}
```

#### ProGuardの設定
ProGuardを使用しているアプリにはproguard-rules.proに、下記の内容を追加してください。  
この記述が無い場合、adstirの機能を正常に利用することができません。

```
-dontwarn com.mopub.**
-keep class com.mopub.** {*;}
```


## AdMob設定

AdMobの管理画面では以下のように設定します。

### バナー広告

* Label : adstir(例)
* Class Name : com.ad_stir.webview.AdstirWebViewMediationAdapter
* Parameter : adstirメディアID,adstir枠No （例: MEDIA-XXXXX,1）

### ネイティブ広告

* Label : adstir_native(例)
* Class Name : com.ad_stir.nativead.AdstirNaitveMediationAdapter
* Parameter : adstirメディアID,adstir枠No （例: MEDIA-XXXXX,1）

## 広告の掲載

AdMobのスタートガイドに従って、導入してください。

[Android クイック スタート](https://developers.google.com/mobile-ads-sdk/docs/admob/android/quick-start?hl=ja)