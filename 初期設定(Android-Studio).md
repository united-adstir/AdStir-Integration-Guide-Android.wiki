## Google Play serviceのセットアップ
本SDKでは、[Google Play services](https://developer.android.com/google/play-services/index.html)の機能を使用しているため、セットアップが必要です。

1. `Tools`メニューから、`Android` -> `SDK Manager`とクリックします。
1. `SDK Tools`タブを選択し、`Support Repository`の項目を展開し、`Google Repository`を選択された状態にし、`OK`をクリックし、ライブラリのリポジトリを更新します。
![Setp 1-1](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Google_play_services_tutorial_android_studio_01.png)
1. アプリケーションのモジュールディレクトリにある`build.gradle`を開きます。
`build.gradle`ファイルはモジュール毎に存在しますが、ここではアプリケーションレベルのファイルを選択します。
1. `dependencies`セクションに、Google Play sevicesへの依存情報を追記します。
以下は例となり、他の依存情報がある場合は、下記の`comiple`から始まる行を追記してください。
また、`com.android.support`配下のライブラリのバージョンはプロジェクト内で同一バージョンを指定する必要がありますのでご注意ください。

```gradle
apply plugin: 'com.android.application'
    ...

    repositories {
        jcenter()
    }
    dependencies {
        compile 'com.google.android.gms:play-services-ads:x.x.x'
    }
```

**MoPubをご利用の場合、'play-services-ads:11.2.x'では再生できない場合がありますので、別のバージョンをご利用ください。**

## プロジェクトへSDKの導入
[[build.gradleへ記述してSDKを追加|初期設定(Android-Studio)###build.gradleへ記述してSDKを追加]]もしくは[[手動でSDKを追加|初期設定(Android-Studio)###手動でSDKを追加]]からプロジェクトへSDKを追加してください。

### build.gradleへ記述してSDKを追加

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
        def adstir_version = "2.10.0"
        compile "com.ad-stir.webviewsdk:adstir-webviewsdk:${adstir_version}"
    }
```

### 手動でSDKを追加

#### SDKの準備

1. 管理画面にログインして、対象の枠の「タグ/SDK」を選択してください。
![Step 2-1](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Adstir_sdk_tutorial_01.png)
1. 「SDKダウンロード」より「Adstir SDK(Android/AAR形式)」をダウンロードしてください。
1. 「SDKパラメータ」より「メディアID」および「枠No」を取得してください。
![Step 2-2](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Adstir_sdk_tutorial_02_aar.png)

#### SDKの追加

1. [SDKの準備](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A(Android-Studio)#sdk%E3%81%AE%E6%BA%96%E5%82%99)でダウンロードした圧縮ファイルを展開してください。
1. 展開したフォルダの中にある .aarファイルを「File -> New -> New Module -> Import JAR / AAR Package」よりインポートしてください。
![Step 3-1](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Adstir_sdk_install_01.png)
1. 「File -> Project Structure -> app -> Dependencies」に、2.でインポートしたモジュールを追加してください。
![Step 3-2](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Adstir_sdk_install_02.png)

#### AndroidManifest.xmlの設定
AAR版を使う場合には自動的にマージされるため設定は必要ありませんが、JAR版を使用される場合には、こちらの[動画視聴型広告使用時のAndroidManifest.xml](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E5%BA%83%E5%91%8A%E4%BD%BF%E7%94%A8%E6%99%82%E3%81%AEAndroidManifest.xml)を参考に実装をお願いいたします。

## ProGuardの設定

ProGuardを使用しているアプリにはproguard-rules.proに、下記の内容を追加してください。
この記述が無い場合、AdStirの機能を正常に利用することができません。
また、動画視聴型広告を導入される場合は、[動画視聴型広告使用時のProguard設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E5%BA%83%E5%91%8A%E4%BD%BF%E7%94%A8%E6%99%82%E3%81%AEProguard%E8%A8%AD%E5%AE%9A#careward%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%95%E3%82%8C%E3%82%8B%E9%9A%9B%E3%81%AB%E3%81%AF%E4%BB%A5%E4%B8%8B%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%82%92%E5%BF%85%E3%81%9A%E8%BF%BD%E5%8A%A0%E3%81%97%E3%81%A6%E3%81%8F%E3%81%A0%E3%81%95%E3%81%84)よりCARewardの設定を必ず追記してください。

```proguard
-keep class com.google.android.gms.ads.** {*;}
-keep class com.ad_stir.** {*;}

-keepattributes EnclosingMethod
```


