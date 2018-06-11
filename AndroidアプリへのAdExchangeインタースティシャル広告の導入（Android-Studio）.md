こちらの[[変更履歴|変更履歴]]をご覧になってから導入を開始してください。

**SDKを更新する際はパッケージに含まれる全てのSDKを更新してください。
バージョンの異なるSDKをご利用の場合、正常に動作しない可能性があります。**

## 対応OS

Android 4.4 以上
**adstir SDK 2.12.0よりadstirの広告はAndroid 4.4以上の端末にのみ配信されます。**

## 対応提携ネットワークについて

提携対応ネットワークについては[[こちら|提携対応NW]]をご覧ください。

# 利用準備

## 初期設定

[[初期設定|初期設定(Android Studio)]]をご覧になり、adstir SDKをプロジェクトへ導入してください。
__提携対応ネットワークを導入する場合は[[こちら|提携対応NW#各広告ネットワークの導入]]を参考に提携対応ネットワークを導入してください。__

## プロジェクトの設定

Compile SDK Version は API18以上に設定してください。

![Compile SDK Version は API18以上に設定してください。](https://raw.githubusercontent.com/united-adstir/AdStir-Integration-Guide-Android/master/img/compile_sdk_version.png)

### ProGuardの設定

Proguardを使用しているアプリには[[導入した提携ネットワーク|提携対応NW#各広告ネットワークの導入]]の各Proguardもしくは、
[動画視聴型広告使用時のProguard設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E5%BA%83%E5%91%8A%E4%BD%BF%E7%94%A8%E6%99%82%E3%81%AEProguard%E8%A8%AD%E5%AE%9A)の追加をお願いいたします。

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

[FAQ](FAQ)をご覧ください。
