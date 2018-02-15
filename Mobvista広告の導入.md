## Mobvista対応SDKの準備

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

        // Zucksをご利用される場合は以下を追加してください。
        compile "com.ad-stir.mediationadapter:adstir-mediationadapter-mobvista:${adstir_version}"
    }
```

### 2. 手動でSDKを追加した場合
1. File -> New -> New Module -> Import .JAR/.AAR Package より以下のファイルを追加します。
    * `mobvista_alphab.aar`
    * `mobvista_common.aar`
    * `mobvista_mvdownloads.aar`
    * `mobvista_mvjscommon.aar`
    * `mobvista_playercommon.aar`
    * `mobvista_reward.aar`
    * `mobvista_videocommon.aar`
    * `mobvista_videojs.aar`
    * `androidwebviewmediation-adapter-mobvista.aar`
1. File -> Project Structure -> app -> Dependencies より以下を追加します。
    * `mobvista_alphab`
    * `mobvista_common`
    * `mobvista_mvdownloads`
    * `mobvista_mvjscommon`
    * `mobvista_playercommon`
    * `mobvista_reward`
    * `mobvista_videocommon`
    * `mobvista_videojs`
    * `androidwebviewmediation-adapter-mobvista`
