# SDKの更新

**SDKを更新する際はパッケージに含まれる全てのSDKを更新してください。
バージョンの異なるSDKをご利用の場合、正常に動作しない可能性があります。**

こちらの[[変更履歴|変更履歴]]をご覧になってから導入を開始してください。

## 対応OS
Android 4.1 以上

# 対応提携ネットワークについて
全画面インタースティシャル広告には、下記のネットワークが対応しています。

ネットワーク|Android version|容量(KB)\*
---|---|---
AdCorsa|4.1〜|150
AppLovin|4.1〜|150
Maio|4.1〜|30
Vungle|4.1〜|930
TapJoy|4.3〜|280
imobile|4.1〜|40
MoPub|4.1〜|1100
Nend|4.1〜|350
Mobvista|4.1〜|340

\* 容量は、提携ネットワークのSDKと、メディエーションアダプタを追加したときに増加する概算容量です。

\* Android versionに記載されているバージョン未満の端末の場合、別のネットワークが選択されます。

# 利用準備

## 初期設定
Google Play Servicesの設定、およびSDKの取得については[初期設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A(Android-Studio))をご覧ください。

## プロジェクトの設定
Compile SDK Version は API18以上に設定してください。

![Compile SDK Version は API18以上に設定してください。](https://raw.githubusercontent.com/united-adstir/AdStir-Integration-Guide-Android/master/img/compile_sdk_version.png)

## ライブラリ追加（おすすめの方法）

app/build.gradle に以下の行を追加します。__webviewsdkとmediationadapterのバージョンは同じバージョンを指定してください。__

```gradle
repositories {
  maven { url 'http://cdnp.ad-stir.com/m2' }
  jcenter()
}

dependencies {
    ...
    // 利用するadstirのSDKバージョンを設定します
    def adstir_version = "2.11.2"
    compile "com.ad-stir.webviewsdk:adstir-webviewsdk:${adstir_version}"
    // 全ての提携ネットワークが導入されます
    compile "com.ad-stir.mediationadapter:adstir-mediationadapter:${adstir_version}"

    // 以下のように、提携ネットワークをしてして導入することも可能です
    // compile "com.ad-stir.mediationadapter:adstir-mediationadapter-mobvista:${adstir_version}" // 2.11.2以上
    // compile "com.ad-stir.mediationadapter:adstir-mediationadapter-adcorsa:${adstir_version}" // 2.10.2以上
    // compile "com.ad-stir.mediationadapter:adstir-mediationadapter-applovin:${adstir_version}"
    // compile "com.ad-stir.mediationadapter:adstir-mediationadapter-maio:${adstir_version}"
    // compile "com.ad-stir.mediationadapter:adstir-mediationadapter-vungle:${adstir_version}"
    // compile "com.ad-stir.mediationadapter:adstir-mediationadapter-tapjoy:${adstir_version}"
    // compile "com.ad-stir.mediationadapter:adstir-mediationadapter-mopub:${adstir_version}"
    // compile "com.ad-stir.mediationadapter:adstir-mediationadapter-nend:${adstir_version}"
}
```

### Proguardの設定

Proguardを使用されている場合には、[動画視聴型広告使用時のProguard設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E5%BA%83%E5%91%8A%E4%BD%BF%E7%94%A8%E6%99%82%E3%81%AEProguard%E8%A8%AD%E5%AE%9A#careward%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%95%E3%82%8C%E3%82%8B%E9%9A%9B%E3%81%AB%E3%81%AF%E4%BB%A5%E4%B8%8B%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%82%92%E5%BF%85%E3%81%9A%E8%BF%BD%E5%8A%A0%E3%81%97%E3%81%A6%E3%81%8F%E3%81%A0%E3%81%95%E3%81%84)よりCARewardの設定を必ず追記してください。

## ライブラリ追加（手動）

app/build.gradle の dependencies に以下の行を追加します。

```gradle
dependencies {
  ...
  // ads-lite, またはadsを使用します。
  // com.android.support配下のライブラリのバージョンはプロジェクト内で同一バージョンを指定する必要があります
  compile 'com.google.android.gms:play-services-ads-lite:x.x.x'
  // gcm および support-annotationsはAdColony使用時に必要となります。
  compile 'com.google.android.gms:play-services-gcm:x.x.x'
  compile 'com.android.support:support-annotations:x.x.x'

  // MoPubを利用する場合は以下を追加してください。
  compile 'com.mopub.volley:mopub-volley:1.1.0'
  compile 'com.android.support:recyclerview-v7:x.x.x'
  // compile 'com.google.android.exoplayer:exoplayer:r1.5.6' // adstir sdk 2.10.3未満
  compile 'com.google.android.exoplayer:exoplayer:r2.4.4' // adstir sdk 2.10.3以降

  // Nendをご利用する場合は以下を追加してください。
  compile 'com.android.support:recyclerview-v7:x.x.x'
  compile 'com.android.support:cardview-v7:x.x.x'
  compile 'com.android.support:percent:x.x.x'
}
```

SDKの中にある .aarファイル .jarファイルをそれぞれ File -> New -> New Module -> Import JAR / AAR Package よりインポートしてください。

![](https://github.com/united-adstir/AdStir-Integration-Guide-Android/blob/master/img/import_package.png)

File -> Project Structure -> app -> Dependenciesにそれらのモジュールを追加してください。

![](https://github.com/united-adstir/AdStir-Integration-Guide-Android/blob/master/img/dependencies.png)

armeabi, armeabi-v7a, arm64-v8a, x86, x86_64フォルダは　Project Root -> app -> src -> main -> jniLibs に配置してください。

![armeabi, armeabi-v7a, arm64-v8a, x86, x86_64フォルダの配置](https://github.com/united-adstir/AdStir-Integration-Guide-Android/blob/master/img/jni_libs.png?raw=true)

### AndroidManifest.xmlの設定
AAR版を使う場合には自動的にマージされるため設定は必要ありませんが、JAR版を使用される場合には、こちらの[動画視聴型広告使用時のAndroidManifest.xml](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E5%BA%83%E5%91%8A%E4%BD%BF%E7%94%A8%E6%99%82%E3%81%AEAndroidManifest.xml)を参考に実装をお願いいたします。

### ProGuardの設定
ProGuardを使用しているアプリには[動画視聴型広告使用時のProguard設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E5%BA%83%E5%91%8A%E4%BD%BF%E7%94%A8%E6%99%82%E3%81%AEProguard%E8%A8%AD%E5%AE%9A)の追加をお願いいたします。

# 広告の設定

```java
// 下記のインポートが必要です
import com.google.android.gms.ads.AdListener;
import com.google.android.gms.ads.doubleclick.PublisherAdRequest;
import com.google.android.gms.ads.doubleclick.PublisherInterstitialAd;

private PublisherInterstitialAd mPublisherInterstitialAd;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_dfp);

    mPublisherInterstitialAd = new PublisherInterstitialAd(this);

    // 実際に使用するAd Unit Idは営業担当者から別途お知らせ致します。
    mPublisherInterstitialAd.setAdUnitId("xxxxxxxxxxxxxxxxxxxxxxxx");
    mPublisherInterstitialAd.setAdListener(new AdListener() {
        @Override
        public void onAdClosed() {
        }

        @Override
        public void onAdLoaded() {
            mPublisherInterstitialAd.show();
        }

        public void onAdFailedToLoad(int errorCode) {
        }

        public void onAdLeftApplication() {
        }

        public void onAdOpened() {
        }
    });
    PublisherAdRequest adRequest = new PublisherAdRequest.Builder()
            .build();
    mPublisherInterstitialAd.loadAd(adRequest);
}
```

## ライブラリ詳細

### public final class PublisherInterstitialAd
インタースティシャル広告を呼び出すためのクラスです。
機能の詳細はGoogleの公式ドキュメントでご確認いただけます。
https://developers.google.com/android/reference/com/google/android/gms/ads/doubleclick/PublisherInterstitialAd

### public abstract class AdListener
ロード完了などのコールバックを設定するクラスです。
各コールバックの詳細はGoogleの公式ドキュメントでご確認いただけます。
https://developers.google.com/android/reference/com/google/android/gms/ads/AdListener

## よくある質問

### java.lang.ClassNotFoundExceptionが発生します

アダプタが正しく配置されていない場合、java.lang.ClassNotFoundExceptionが発生することがございます。上記のマニュアルをご覧いただき、アダプタ及びSDKが正常に配置されていることをご確認くださいますようお願いいたします。

### Unable to find AppLovin SDK key. というエラーが出る

こちらのエラーは無視していただいて問題ありません。

```
Unable to find AppLovin SDK key. Please add meta-data android:name="applovin.sdk.key" android:value="YOUR_SDK_KEY_HERE" into AndroidManifest.xml.
```

AppLovinのSDKが出力している「AndroidManifest.xmlにAppLovinで発行したSDK KEYを設定してください」というエラーですが、SDK KEYはAdStir SDK内で正常に渡されております。ご安心ください。