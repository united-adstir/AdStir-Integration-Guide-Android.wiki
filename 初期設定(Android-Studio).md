# 初期設定（Android Studio）
## Google Play serviceのセットアップ
本SDKでは、[Google Play services](https://developer.android.com/google/play-services/index.html)の機能を使用しているため、セットアップが必要です。

1. 「Tools -> Android -> SDK Manager -> Android SDK -> SDK Tools」の**Google Play services**にチェックを入れ、[OK]をクリックしてください。
Installedと表記されている場合はインストール済みですので、次に進んでください。　　
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Google_play_services_tutorial_android_studio_01.png" width="640">

2. 「File -> Project Structure -> app -> Dependencies」より、**com.google.android.gms:play-services-ads:[ver.]**を追加してください。  
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Google_play_services_tutorial_android_studio_02.png" width="640">

## SDKの準備
1. 管理画面にログインして、対象の枠の「タグ/SDK」を選択してください。
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Adstir_sdk_tutorial_01.png" width="960">

2. 「SDKダウンロード」より「Adstir SDK(Android/AAR形式)」をダウンロードしてください。

3. 「SDKパラメータ」より「メディアID」および「枠No」を取得してください。
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Adstir_sdk_tutorial_02_aar.png" width="960">

## SDKの追加
1. [SDKの準備](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A(Android-Studio)#sdk%E3%81%AE%E6%BA%96%E5%82%99)でダウンロードした圧縮ファイルを展開してください。

2. 展開したフォルダの中にある .aarファイルを「File -> New -> New Module -> Import JAR / AAR Package」よりインポートしてください。  
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Adstir_sdk_install_01.png" width="640">　　

3. 「File -> Project Structure -> app -> Dependencies」に、2.でインポートしたモジュールを追加してください。  
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Adstir_sdk_install_02.png" width="640">　　

## パーミッションの追加
AndroidManifest.xmlへ以下の設定を追加してください。
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

* サンプル
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.test.testapplication">

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

## ProGuardの設定
ProGuardを使用しているアプリにはproguard-rules.proに、下記の内容を追加してください。  
この記述が無い場合、AdStirの機能を正常に利用することができません。
```
-keep class com.google.android.gms.ads.** {*;}
-keep class com.ad_stir.** {*;}
```

## 広告の導入
* [スマートフォンバナー広告](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%B3%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5)
* [アイコン広告](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%A2%E3%82%A4%E3%82%B3%E3%83%B3%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5)
* [ネイティブ広告](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5)
* [動画視聴型インセンティブ広告](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/Android%E3%82%A2%E3%83%97%E3%83%AA%E3%81%B8%E3%81%AE%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E3%82%A4%E3%83%B3%E3%82%BB%E3%83%B3%E3%83%86%E3%82%A3%E3%83%96%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5%EF%BC%88Android-Studio%EF%BC%89)
* [全画面インタースティシャル広告](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/Android%E3%82%A2%E3%83%97%E3%83%AA%E3%81%B8%E3%81%AE%E5%85%A8%E7%94%BB%E9%9D%A2%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%82%B9%E3%83%86%E3%82%A3%E3%82%B7%E3%83%A3%E3%83%AB%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5%EF%BC%88Android-Studio%EF%BC%89)
