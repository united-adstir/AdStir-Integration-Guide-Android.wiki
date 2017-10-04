## 対応OS

Android 2.3.3 以降

## 対応している広告サイズ

- 320x50
- 320x100
- 300x250

## 初期設定
Google Play Servicesの設定、およびSDKの取得については[初期設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A(Android-Studio))をご覧ください。

また、AAR版を使う場合には自動的にマージされるため設定は必要ありませんが、JAR版を使用される場合には、こちらの[バナー広告のAndroidManifest.xml](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AEAndroidManifest%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)を参考に実装をお願いいたします。


### Amazonモバイル広告を利用される場合
1. File -> New -> New Module -> Import .JAR/.AAR Package より`amazon-ads-[version].jar`,`androidwebviewmediation-adapter-amazon.aar`を追加します。
1. File -> Project Structure -> app -> Dependencies より`amazon-ads-[version]`,`androidwebviewmediation-adapter-amazon`を追加します。

ProGuardを使用しているアプリにはproguard-rules.proに、下記の内容を追加してください。  
```
-dontwarn com.amazon.**
-keep class com.amazon.** {*;}
```


### MoPubを利用される場合
MoPubはAndroid 4.1以上の端末に配信されます。

1. File -> New -> New Module -> Import .JAR/.AAR Package より`mopub-sdk.aar`,`androidwebviewmediation-adapter-mopub.aar`を追加します。
2. File -> Project Structure -> app -> Dependencies より`mopub-sdk`,`androidwebviewmediation-adapter-mopub`を追加します。

#### gradleの設定
app/build.gradleに以下の行を追加します。
```gradle
repositories {
  ...
  jcenter()
}

dependencies {
  ...
  compile 'com.mopub.volley:mopub-volley:1.1.0'
  compile 'com.android.support:recyclerview-v7:23.1.1'
  compile 'com.google.android.exoplayer:exoplayer:r1.5.6'
}
```


#### ProGuardの設定
ProGuardを使用しているアプリにはproguard-rules.proに、下記の内容を追加してください。  

```
-dontwarn com.mopub.**
-keep class com.mopub.** {*;}
```

## 広告の設置
実装方法の詳細については[こちら](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/quick-start)を参照してください。

## SDKの実装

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

### 2017年8月9日

 * MoPubをご利用時の設定を追記しました。

### 2016年10月18日

 * よくある質問を追加しました。