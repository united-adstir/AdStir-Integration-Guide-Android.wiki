# SDKの更新
**SDKを更新する際はパッケージに含まれる全てのSDKを更新してください。
バージョンの異なるSDKをご利用の場合、正常に動作しない可能性があります。**

こちらの[[変更履歴|変更履歴]]をご覧になってから導入を開始してください。

__SDK 2.10.0より、初期化を行うクラスが変更されています。[[APIリファレンス|AdstirVideoAds-Class-Reference]]、[[広告の設置|Androidアプリへの全画面インタースティシャル広告の導入（Android-Studio）#広告の設定]]をご確認していただき、実装の修正をお願いいたします。__

## 対応OS

Android4.1以上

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

***

## ライブラリ追加（おすすめの方法）

こちらを利用することで、対応提携ネットワークのSDKとメディエーションアダプタも自動でライブラリに追加されます。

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
    // 全ての動画リワード広告と全画面インタースティシャル広告の提携ネットワークが導入されます
    compile "com.ad-stir.mediationadapter:adstir-mediationadapter:${adstir_version}"

    // 以下のように、提携ネットワークを指定して導入することも可能です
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

***

## ライブラリ追加（手動）

app/build.gradle の dependencies に以下の行を追加します。

```gradle
repositories {
  jcenter()
}

dependencies {
  ...
  // com.android.support配下のライブラリのバージョンはプロジェクト内で同一バージョンを指定する必要があります
　// ads-lite, またはadsを使用します。10.0.1以上推奨です
  compile 'com.google.android.gms:play-services-ads-lite:10.0.1'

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

# よくある質問

## レポートに表示回数が反映されません

開発版とリリース版のパッケージ名が異なる場合、一部の提携ネットワークで実績の取得が行われないことがございます。
その際は、リリース版と同じパッケージ名に変更いただいた上でテストいただくか、開発版とリリース版のパッケージ名が異なる旨を添えていただき、レポート数値について営業担当にお問い合わせください。

## java.lang.ClassNotFoundExceptionが発生します

アダプタが正しく配置されていない場合、java.lang.ClassNotFoundExceptionが発生することがございます。上記のマニュアルをご覧いただき、アダプタ及びSDKが正常に配置されていることをご確認くださいますようお願いいたします。

## Unable to find AppLovin SDK key. というエラーが出る

こちらのエラーは無視していただいて問題ありません。

```
Unable to find AppLovin SDK key. Please add meta-data android:name="applovin.sdk.key" android:value="YOUR_SDK_KEY_HERE" into AndroidManifest.xml.
```

AppLovinのSDKが出力している「AndroidManifest.xmlにAppLovinで発行したSDK KEYを設定してください」というエラーですが、SDK KEYはAdStir SDK内で正常に渡されております。ご安心ください。

## adstirが利用して入るライブラリと、プロジェクト内で使用して入るライブラリのバージョンが異なり、ビルドできません

```gradle
compile("com.ad-stir.mediationadapter:adstir-mediationadapter:${adstir_version}") {
    exclude group: 'グループ名', module: 'モジュール名'
}
```

build.gradleへ上記のように記述することでライブラリを除外することができます。