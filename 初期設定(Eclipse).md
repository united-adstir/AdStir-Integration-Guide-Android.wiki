# 初期設定（Eclipse）

## Google Play serviceのセットアップ
本SDKでは、[Google Play services](https://developer.android.com/google/play-services/index.html)の機能を使用しているため、セットアップが必要です。

1. 「Window -> Android SDK Manager」の**Google Play services**にチェックを入れ、[Install XX Packages...]をクリックしてください。
Installedと表記されている場合はインストール済みですので、次に進んでください。　　  
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Google_play_services_tutorial_eclipse_01.png" width="640">
2. 「File -> Import -> Existing Android Code Into Workspace」を選択して、[Next]をクリックしてください。    
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Google_play_services_tutorial_eclipse_02.png" width="640">
3. [Browse...]をクリックして、` <android-sdk-home>/extras/google/google_play_services/libproject/google-play-services_lib `を選択してください。**google-play-services_lib**にチェックが入っていることが確認し、[Finish]をクリックしてください。**google-play-services_lib**がインストールされていない場合は、[Android Studio](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A(Android-Studio))を使用してください。  
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Google_play_services_tutorial_eclipse_03.png" width="640">  
4. 組み込むアプリケーションのプロパティを開いてください。  
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Google_play_services_tutorial_eclipse_04.png" width="320">  
5. Libraryセクションの[Add]をクリックしてください。
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Google_play_services_tutorial_eclipse_05.png" width="640">　　  
6. google-play-services_libを選択肢、[OK]をクリックしてください。  
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Google_play_services_tutorial_eclipse_06.png" width="640">  
7. Libraryセクションに、google-play-services_libが追加されていることを確認し、[OK]をクリックしてください。  
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Google_play_services_tutorial_eclipse_07.png" width="640">　　

## SDKの準備
1. 管理画面にログインして、対象の枠の「タグ/SDK」を選択してください。
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Adstir_sdk_tutorial_01.png" width="960">

2. 「SDKダウンロード」より「Adstir SDK(Android/JAR形式)」をダウンロードしてください。

3. 「SDKパラメータ」より「メディアID」および「枠No」を取得してください。
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Adstir_sdk_tutorial_02_jar.png" width="960">

## SDKの追加
1. [SDKの準備](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A(Eclipse)#sdk%E3%81%AE%E6%BA%96%E5%82%99)でダウンロードした圧縮ファイルを展開してください。

2. 展開したフォルダの中にある .jarファイルをプロジェクトのlibsフォルダへ設置してください。 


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
ProGuardを使用しているアプリにはproguard-project.txtに、下記の内容を追加してください。  
この記述が無い場合、AdStirの機能を正常に利用することができません。
```
-keep class com.google.android.gms.ads.** {*;}
-keep class com.ad_stir.** {*;}
```

## 広告の導入
* [スマートフォンバナー広告](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%B3%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5)
* [アイコン広告](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%A2%E3%82%A4%E3%82%B3%E3%83%B3%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5)
* [ネイティブ広告](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5)
* [インタースティシャル広告](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%82%B9%E3%83%86%E3%82%A3%E3%82%B7%E3%83%A3%E3%83%AB%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5)
* [動画視聴型インセンティブ広告](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/Android%E3%82%A2%E3%83%97%E3%83%AA%E3%81%B8%E3%81%AE%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E3%82%A4%E3%83%B3%E3%82%BB%E3%83%B3%E3%83%86%E3%82%A3%E3%83%96%E5%BA%83%E5%91%8A%E3%81%AE%E5%B0%8E%E5%85%A5%EF%BC%88Eclipse%EF%BC%89)