## 対応OS

Nendは4.1以上の端末に配信されます。

## 対応SDKの準備

バンドル版の入手は、担当または[お問い合わせフォーム](https://ja.ad-stir.com/contact "お問い合わせフォーム")よりご連絡ください。

## プロジェクトへSDKの追加

初期設定でbuild.gradleへ記述してSDKを追加した場合は1.で、手動でSDKを追加した場合は2.でプロジェクトへSDKを追加します。

### 1. build.gradleへ記述してSDKを追加した場合

アプリケーションのモジュールディレクトリにある`build.gradle`を開き、`repositories`セクションを追加し、`dependencies`セクションへ以下のように追記します。
バージョンは[[変更履歴|変更履歴]]よりご選択ください。

Android Support Library 28系は非推奨です。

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
        compile "com.ad-stir.mediationadapter:adstir-mediationadapter-nend:${adstir_version}"

        // ご利用されているSupport Libraryのバージョンを記述してください
        // 28系は非推奨です。
        def support_library_version = "x.x.x"
        configurations.all {
            resolutionStrategy.force "com.android.support:recyclerview-v7:${support_library_version}"
            resolutionStrategy.force "com.android.support:cardview-v7:${support_library_version}"
            resolutionStrategy.force "com.android.support:percent:${support_library_version}"
        }
    }
```

### 2. 手動でSDKを追加した場合
1. File -> New -> New Module -> Import .JAR/.AAR Package より`nendSDK-x.x.x.jar`,`androidwebviewmediation-adapter-nend.aar`を追加します。
2. File -> Project Structure -> app -> Dependencies より`nendSDK-x.x.x`,`androidwebviewmediation-adapter-nend`を追加します。

#### gradleの設定

手動でSDKを追加した場合、app/build.gradleに以下の行を追加します。

```gradle
repositories {
  ...
  jcenter()
}

dependencies {
  ...
  compile 'com.android.support:recyclerview-v7:x.x.x'
  compile 'com.android.support:cardview-v7:x.x.x'
  compile 'com.android.support:percent:x.x.x'
}
```

### ProGuardの設定
ProGuardを使用しているアプリにはproguard-rules.proに、下記の内容を追加してください。  
この記述が無い場合、adstirの機能を正常に利用することができません。

```
-keep class net.nend.** {*;}
-dontwarn net.nend.**
```