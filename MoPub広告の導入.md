## 対応OS

MoPubはAndroid 4.1以上の端末に配信されます。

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

    repositories {
        jcenter()
        maven { url 'http://cdnp.ad-stir.com/m2' }
    }
    dependencies {
        compile 'com.google.android.gms:play-services-ads:x.x.x'

        // 利用するadstirのSDKバージョンを設定します
        def adstir_version = "x.x.x"
        compile "com.ad-stir.webviewsdk:adstir-webviewsdk:${adstir_version}"
        compile "com.ad-stir.mediationadapter:adstir-mediationadapter-mopub:${adstir_version}"

        // ご利用されているSupport Libraryのバージョンを記述してください
        // 28系では動作しない可能性があります。
        def support_library_version = "x.x.x"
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
repositories {
  ...
  jcenter()
}

dependencies {
  ...

  // com.android.support配下のライブラリのバージョンはプロジェクト内で同一バージョンを指定する必要があります
  compile 'com.mopub.volley:mopub-volley:1.1.0'
  compile 'com.android.support:recyclerview-v7:x.x.x'
  // compile 'com.google.android.exoplayer:exoplayer:r1.5.6' // adstir sdk 2.10.3未満
  compile 'com.google.android.exoplayer:exoplayer:r2.4.4' // adstir sdk 2.10.3以降
}
```

### ProGuardの設定
ProGuardを使用しているアプリにはproguard-rules.proに、下記の内容を追加してください。  
この記述が無い場合、adstirの機能を正常に利用することができません。

```
-dontwarn com.mopub.**
-keep class com.mopub.** {*;}
```