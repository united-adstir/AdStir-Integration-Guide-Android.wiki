こちらの[[変更履歴|変更履歴]]をご覧になってから導入を開始してください。

**adstir SDK 2.14.6以上をご利用する場合はAndroidXへの移行が必要です。[こちら](https://developer.android.com/jetpack/androidx/migrate?hl=ja#migrate)を参考にAndroidXへ移行をお願いいたします。**

**SDKを更新する際はパッケージに含まれる全てのSDKを更新してください。
バージョンの異なるSDKをご利用の場合、正常に動作しない可能性があります。**

## 対応OS

Android4.4以上
**adstir SDK 2.12.0よりAndroid 4.4以上の端末にのみ配信されます。**

## 対応提携ネットワークについて

対応提携ネットワークについては[[こちら|対応提携NW]]をご覧ください。

# 利用準備

## 全画面インタースティシャル広告の初期設定

[[初期設定|初期設定(Android Studio)]]をご覧になり、adstir SDKをプロジェクトへ導入してください。
__対応提携ネットワークを導入する場合は[[こちら|対応提携NW#各広告ネットワークの導入]]を参考に対応提携ネットワークを導入してください。__

## プロジェクトの設定

Compile SDK Version は API18以上に設定してください。

![Compile SDK Version は API18以上に設定してください。](https://raw.githubusercontent.com/united-adstir/AdStir-Integration-Guide-Android/master/img/compile_sdk_version.png)

***

### Proguardの設定

Proguardを使用しているアプリには[[導入した対応提携ネットワーク|対応提携NW#各広告ネットワークの導入]]の各Proguardもしくは、
[動画視聴型広告使用時のProguard設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E5%BA%83%E5%91%8A%E4%BD%BF%E7%94%A8%E6%99%82%E3%81%AEProguard%E8%A8%AD%E5%AE%9A)の追加をお願いいたします。

# 広告の設定

1. 動画広告の初期化を行う
1. 全画面インタースティシャル広告のインスタンスを生成
1. リスナーの生成
1. 全画面インタースティシャル広告の読み込み
1. 全画面インタースティシャル広告の再生

### 1.動画広告の初期化を行う

はじめ、`AdstirVideoAds.init()`を使い、プロジェクトで利用する全ての動画広告の初期化を同時に行います。[[動画リワード|Androidアプリへの動画視聴型インセンティブ広告の導入（Android Studio）]]と[[全画面インタースティシャル|Androidアプリへの全画面インタースティシャル広告の導入（Android Studio）]]を併用する場合は、同時に初期化を行う必要があります。

```java
// 使用する動画リワードと全画面インタースティシャルの全てのスポットIDについて、初期化処理を行います。
int[] spotIds = { 1, 2 };
AdstirVideoAds.init(this, "MEDIA-xxxxxx", spotIds);
```

### 2.全画面インタースティシャル広告のインスタンスを生成

`AdstirInterstitial`のインスタンスを生成します。
```java
// スポットIDごとにインスタンスを生成します。ここでは1についてのみ生成します。
AdstirInterstitial adstirInterstitial = new AdstirInterstitial(this, "MEDIA-xxxxxx", 2);
```

### 3.リスナーの生成

全画面インタースティシャル広告のイベント通知を行うリスナーのインスタンスを生成します。

```java
// リスナーの定義
private AdstirInterstitialListener listener = new AdstirInterstitialListener() {
    @Override
    public void onLoad(int spot_no) {
      // ロードが完了した時の処理を記述できます。
    }
    @Override
    public void onFailed(int spot_no) {
      // スタートが失敗した時にやりたい処理を記述できます。
    }
    @Override
    public void onStart(int spot_no) {
      // 動画が再生された時にやりたい処理を記述できます。
    }
    @Override
    public void onStartFailed(int spot_no) {
      // 動画の再生が失敗した時にやりたい処理を記述できます。
    }
    @Override
    public void onFinished(int spot_no) {
      // 動画の再生が終了した時にやりたい処理を記述できます。
    }
    @Override
    public void onClose(int spot_no) {
      // 動画が閉じられた時にやりたい処理を記述できます。
    }
  };

// 上で定義したリスナーを登録します。
adstirInterstitial.setAdstirInterstitialListener(listener);
```

### 4.全画面インタースティシャル広告の読み込み

全画面インタースティシャル広告の読み込みを行います。

```java
// 全画面インタースティシャル広告を読み込みます。
adstirInterstitial.load();
```

### 5.全画面インタースティシャル広告の再生

読み込みが完了した全画面インタースティシャル広告を再生します。
動画の再生後、もう一度動画を再生するためには`4.全画面インタースティシャル広告の読み込み`を行う必要があります。

```java
if(adstirInterstitial.canShow()){
    adstirInterstitial.show();
}
```

## 全画面インタースティシャル広告の実装例


```java
// 下記のインポートが必要です
import com.ad_stir.interstitial.AdstirVideoAds;
import com.ad_stir.interstitial.AdstirInterstitial;
import com.ad_stir.interstitial.AdstirInterstitialListener;
  ...
public class MainActivity extends AppCompatActivity {
  ...
  private AdstirInterstitial adstirInterstitial;
  private Button showButton;
  ...
  // 全画面インタースティシャルのリスナーです
  private AdstirInterstitialListener listener = new AdstirInterstitialListener() {
    @Override
    public void onLoad(int spot_no) {
      // ロードが完了した時の処理を記述できます。
      // この例ではロードが完了した時に再生ボタンを有効にします。 
      showButton.setEnabled(true);
    }

    @Override
    public void onFailed(int spot_no) {
      // スタートが失敗した時の処理を記述できます。
    }
    @Override
    public void onStart(int spot_no) {
      // 動画が再生された時の処理を記述できます。
    }
    @Override
    public void onStartFailed(int spot_no) {
      // 動画の再生が失敗した時の処理を記述できます。
    }
    @Override
    public void onFinished(int spot_no) {
      // 動画の再生が終了した時の処理を記述できます。
    }
    @Override
    public void onClose(int spot_no) {
      // 動画が閉じられた時の処理を記述できます。
    }
  };

  @Override
  // 広告の読み込み
  protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.xxxx);

    // 使用する動画リワードと全画面インタースティシャルの全てのスポットIDについて、初期化処理を行います。
    int[] spotIds = { 1, 2 };
    AdstirVideoAds.init(this, "MEDIA-xxxxxx", spotIds);
    // スポットIDごとにインスタンスを生成します。ここでは1についてのみ生成します。
    adstirInterstitial = new AdstirInterstitial(this, "MEDIA-xxxxxx", 1);
    // 上で定義したリスナーを登録します。
    adstirInterstitial.setAdstirInterstitialListener(listener);
    // 広告を読み込みます。
    adstirInterstitial.load();

    showButton = (Button) findViewById(show_button);
    showButton.setEnabled(false);
    showButton.setOnClickListener(new View.OnClickListener() {
      @Override
      public void onClick(View v) {
        // ボタンをタップした時に再生を開始します
        if (adstirInterstitial.canShow()) {
          adstirInterstitial.show();
        }
      }
    });
  }

  // 広告の一時停止等
  @Override
  protected void onResume() {
	  if(adstirInterstitial != null) adstirInterstitial.resume();
	  super.onResume();
  }

  @Override
  protected void onPause() {
	  if(adstirInterstitial != null) adstirInterstitial.pause();
	  super.onPause();
  }

  @Override
  protected void onDestroy() {
	  if(adstirInterstitial != null) adstirInterstitial.destroy();
	  super.onDestroy();
  }
}
```

## ライブラリ詳細
[[APIリファレンス|AdStirAds-API-Reference#全画面インタースティシャル広告]]をご覧ください。

容量は、AdStirSDK組み込み後にビルドしたAPKファイルと、それにネットワークSDKを個別に組み込んでビルドしたAPKファイルの差です。（ProGuardを使用しています。）

# よくあるご質問

[FAQ](FAQ)をご覧ください。