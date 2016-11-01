## 対応OS

Android 2.3.3 以降必須  

## プロジェクトへのSDKの追加

以前のバージョンのSDKを利用されている場合は、必ず関連するファイルを全て削除してください。

1. File -> New -> New Module -> Import .JAR/.AAR Package より`adstirwebview.aar`を追加します。
1. File -> Project Structure -> app -> Dependencies より`adstirwebview`,`com.google.android.gms:play-services-ads:[ver.]`を追加します。

### Amazonモバイル広告を利用される場合
1. File -> New -> New Module -> Import .JAR/.AAR Package より`amazon-ads-5.7.1.1.jar`,`androidwebviewmediation-webview-amazon.aar`を追加します。
1. File -> Project Structure -> app -> Dependencies より`amazon-ads-5.7.1.1`,`androidwebviewmediation-webview-amazon`を追加します。


## 広告の設置
実装方法の詳細については[こちら](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/quick-start)を参照してください。
### SDKの実装

- activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:ads="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.ad_stir.dfpimpltest.MainActivity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World!" />

    <!-- ここでは、320x50サイズのバナー広告を表示します。 -->
    <!-- サイズについての詳細は、営業担当者からお知らせ致します。 -->
    <com.google.android.gms.ads.doubleclick.PublisherAdView
        android:id="@+id/publisherAdView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerHorizontal="true"
        android:layout_alignParentBottom="true"
        ads:adSize="BANNER"
        ads:adUnitId="@string/banner_ad_unit_id">
    </com.google.android.gms.ads.doubleclick.PublisherAdView>

</RelativeLayout>
```

- string.xml  
```xml
<resources>
    <string name="app_name">DFPimpltest</string>
    <string name="hello_world">Hello world!</string>
    <string name="action_settings">Settings</string>

    <!-- 実際に配信に使用するAd Unit IDは、営業担当者から別途お知らせ致します。-->
    <!-- こちらはテスト用のIDになります。-->
    <string name="banner_ad_unit_id">/34264398/united_adstir_sample_android_87407/banner</string>
</resources>
```

- MainActivity.java
```java
package com.ad_stir.dfpimpltest;

import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;

import com.google.android.gms.ads.doubleclick.PublisherAdRequest;
import com.google.android.gms.ads.doubleclick.PublisherAdView;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        com.amazon.device.ads.AdRegistration.enableTesting(true);
        com.amazon.device.ads.AdRegistration.enableLogging(true);

        PublisherAdView mPublisherAdView = (PublisherAdView) findViewById(R.id.publisherAdView);
        PublisherAdRequest adRequest = new PublisherAdRequest.Builder().build();
        mPublisherAdView.loadAd(adRequest);
    }
}

```

## パーミッションの追加
AndroidManifest.xmlへ以下の設定を追加してください。
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

## ProGuardの設定
ProGuardを使用しているアプリにはproguard-rules.proに、下記の内容を追加してください。  
この記述が無い場合、AdStirの機能を正常に利用することができません。
```
-keep class com.ad_stir.** {*;}
-keep class com.google.android.gms.ads.** {*;}

# Amazonモバイル広告を利用される場合はこちらも記述してください
-dontwarn com.amazon.**
-keep class com.amazon.** {*;}
```

### 対応している広告サイズ

- バナー広告
  - 320x50
  - 320x100
  - 300x250

## よくある質問

### 初回読み込み時だけ広告が表示されない(Cocos2d-x)

以下のようにsetAdListenerを設定し、onAdLoaded(広告読み込み完了)時にView.GONE、View.VISIBLEを切り替えることで、表示されるようになります。

```java
mPublisherAdView.setAdListener(new AdListener() {
    @Override
    public void onAdLoaded() {
        super.onAdLoaded();
        mPublisherAdView.setVisibility(View.GONE);
        mPublisherAdView.setVisibility(View.VISIBLE);
        mPublisherAdView.setAdListener(null);
    }
});
mPublisherAdView.loadAd(adRequest);
```

## 更新履歴
2016年10月18日 よくある質問を追加しました。