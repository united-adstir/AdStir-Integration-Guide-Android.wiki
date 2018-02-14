こちらの[[変更履歴|変更履歴]]をご覧になってから導入を開始してください。

**SDKを更新する際はパッケージに含まれる全てのSDKを更新してください。
バージョンの異なるSDKをご利用の場合、正常に動作しない可能性があります。**

__SDK 2.10.0より、初期化を行うクラスが変更されています。[[APIリファレンス|AdstirVideoAds-Class-Reference]]、[[広告の設置|Androidアプリへの動画視聴型インセンティブ広告の導入（Android-Studio）#広告の設定]]をご確認していただき、実装の修正をお願いいたします。__

## 対応OS
Android4.1以上

## 対応提携ネットワークについて

提携対応ネットワークについては[[こちら|提携対応NW]]をご覧ください。

# 利用準備

## 動画視聴型インセンティブ広告の初期設定
Google Play Servicesの設定、およびSDKの取得については[[初期設定|初期設定(Android Studio)]]をご覧ください。
提携対応ネットワークを導入する場合は[[こちら|提携対応NW#各広告ネットワークの導入]]を参考に提携対応ネットワークを導入してください。

## プロジェクトの設定
Compile SDK Version は API18以上に設定してください。

![Compile SDK Version は API18以上に設定してください。](https://raw.githubusercontent.com/united-adstir/AdStir-Integration-Guide-Android/master/img/compile_sdk_version.png)

***

### ProGuardの設定
ProGuardを使用しているアプリには[[導入した提携ネットワーク|提携対応NW#各広告ネットワークの導入]]の各ProGuardもしくは、
[動画視聴型広告使用時のProguard設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E5%BA%83%E5%91%8A%E4%BD%BF%E7%94%A8%E6%99%82%E3%81%AEProguard%E8%A8%AD%E5%AE%9A)の追加をお願いいたします。

# 広告の設定

1. メディアユーザIDの設定を行う
1. 動画広告の初期化を行う
1. 動画リワード広告のインスタンスを生成
1. リスナーの生成
1. 動画リワード広告の読み込み
1. 動画リワード広告の再生

### 1.メディアユーザIDの設定を行う
サーバーサイドで成果通知を受け取る場合、メディアユーザーIDを設定します。
メディアユーザIDの設定は、`動画リワード広告の再生`よりも前までに設定する必要があります。

```java
// サーバーサイドで成果通知を受け取る場合、メディアユーザーIDを設定します。
// ここでは例として、メールアドレスを指定していますが、任意のID(半角英数記号)が利用可能です。
AdstirVideoAds.setMediaUserID("xxx@xxx.xx"); 
```

### 2.動画広告の初期化を行う

はじめに、`AdstirVideoAds.init()`を使い、プロジェクトで利用する全ての動画広告の初期化を同時に行います。動画リワードと[[全画面インタースティシャル|Androidアプリへの全画面インタースティシャル広告の導入（Android Studio）]]を併用する場合は、同時に初期化を行う必要があります。

```java
// 使用する動画リワードと全画面インタースティシャルの全てのスポットIDについて、初期化処理を行います。
int[] spotIds = { 1, 2 };
AdstirVideoAds.init(this, "MEDIA-xxxxxx", spotIds);
```

### 3.動画リワード広告のインスタンスを生成

`AdstirVideoReward`のインスタンスを生成します。
```java
// スポットIDごとにインスタンスを生成します。ここでは1についてのみ生成します。
AdstirVideoReward adstirVideoReward = new AdstirVideoReward(this, "MEDIA-xxxxxx", 2);
```

### 4.リスナーの生成

動画リワード広告のイベント通知を行うリスナーのインスタンスを生成します。

```java
// リスナーの定義
AdstirVideoRewardListener listener = new AdstirVideoRewardListener() {
    // 広告の読み込みが完了した際に再生を開始します。
    public void onLoad(int spot_no) {
        // 動画の読み込みが完了した時の処理を書きます
    }
    public void onFailed(int spot_no) {
        // 動画の読み込みが失敗した時の処理を書きます
    }
    public void onStart(int spot_no) {
        // 動画の再生が開始した時の処理を書きます
    }
    public void onStartFailed(int spot_no) {
        // 動画の再生が失敗した時の処理を書きます
    }
    public void onFinished(int spot_no) {
        // 動画の再生が終了した時の処理を書きます
    }
    public void onReward(int spot_no) {
        // リワードが発生した時の処理を書きます
    }
    public void onRewardCanceled(int spot_no) {
        // リワードの発生が失敗した時の処理を書きます
    }
    public void onClose(int spot_no) {
        // 動画がとじらられた時の処理を書きます
    }
};

// 上で定義したリスナーを登録します。
adstirVideoReward.setAdstirVideoRewardListener(listener);
```

### 5.動画リワード広告の読み込み

動画リワード広告の読み込みを行います。

```java
// 動画リワード広告を読み込みます。
adstirVideoReward.load();
```

### 6.動画リワード広告の再生

読み込みが完了した動画リワード広告を再生します。
動画の再生後、もう一度動画を再生するためには`5.動画リワード広告の読み込み`を行う必要があります。

```java
// 再生可能状態を確認してから再生します。
if(adstirVideoReward.canShow()){
    adstirVideoReward.showRewardVideo();
}
```

## 動画リワード広告の実装例

動画リワード広告の実装例になります。

```java
// 下記のインポートが必要です
import com.ad_stir.interstitial.AdstirVideoAds;
import com.ad_stir.videoreward.AdstirVideoReward;
import com.ad_stir.videoreward.AdstirVideoRewardListener;

private static final String TAG = "Adstir";

private boolean isRewarded = false;
private AdstirVideoReward adstirVideoReward;

// リスナーの定義
private AdstirVideoRewardListener listener = new AdstirVideoRewardListener() {
    // 広告の読み込みが完了した際に再生を開始します。
    public void onLoad(int spot_no) {
      // ロードが完了した時の処理を記述できます。
      // この例ではロードが完了した時に再生ボタンを有効にします。 
      showButton.setEnabled(true);
    }

    public void onFailed(int spot_no) {
        // スタートが失敗した時の処理を記述できます。
    }
    public void onStart(int spot_no) {
        // 動画が再生された時の処理を記述できます。
    }
    public void onStartFailed(int spot_no) {
        // 動画の再生が失敗した時の処理を記述できます。
    }
    public void onFinished(int spot_no) {
        // 動画の再生が終了した時の処理を記述できます。
    }
    public void onReward(int spot_no) {
        // リワードが付与された時の処理を記述できます。
        isRewarded = true;
    }
    public void onRewardCanceled(int spot_no) {
        // リワードが付与されなかった時の処理を記述できます。
    }
    public void onClose(int spot_no) {
        // 動画が閉じられた時の処理を記述できます。
    }
};


@Override
// 広告の読み込み
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.xxxx);

    // サーバーサイドで成果通知を受け取る場合、メディアユーザーIDを設定します。
    // ここでは例として、メールアドレスを指定していますが、任意のID(半角英数記号)が利用可能です。
    AdstirVideoAds.setMediaUserID("xxx@xxx.xx"); 
    // 使用する動画リワードと全画面インタースティシャルの全てのスポットIDについて、初期化処理を行います。
    int[] spotIds = { 1, 2 };
    AdstirVideoAds.init(this, "MEDIA-xxxxxx", spotIds);
    // スポットIDごとにインスタンスを生成します。ここでは1についてのみ生成します。
    adstirVideoReward = new AdstirVideoReward(this, "MEDIA-xxxxxx", 1);
    // 上で定義したリスナーを登録します。
    adstirVideoReward.setAdstirVideoRewardListener(listener);
    // 広告を読み込みます。
    adstirVideoReward.load();

    showButton = (Button) findViewById(show_button);
    showButton.setEnabled(false);
    showButton.setOnClickListener(new View.OnClickListener() {
      @Override
      public void onClick(View v) {
        // ボタンをタップした時に再生を開始します
        if (adstirVideoReward.canShow()) {
            adstirVideoReward.show();
        }
      }
    });
}

// 広告の一時停止等
@Override
protected void onResume() {
    if(adstirVideoReward != null) {
        adstirVideoReward.resume();
    }
    if(isRewarded) {
        isRewarded = false;
        Log.d(TAG, "Reward success.");
    }
    super.onResume();
}

@Override
protected void onPause() {
    if(adstirVideoReward != null) adstirVideoReward.pause();
    super.onPause();
}

@Override
protected void onDestroy() {
    if(adstirVideoReward != null) adstirVideoReward.destroy();
    super.onDestroy();
}
```

## ライブラリ詳細
[[APIリファレンス|AdStirAds-API-Reference#動画視聴型インセンティブ広告]]をご覧ください。

## 成果のコールバックURLへの通知

AdStirでは、インセンティブ付与の通知を、任意のコールバックURLに行うことが可能です。
付与するインセンティブの単位と額は、任意の値に変更可能です。
`AdstirVideoReward.setMediaUserID("xxx@xxx.xx");` でユーザーIDを設定していない場合には通知されませんので、ご注意ください。

[動画インセンティブ付与をコールバックURLに通知する](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E3%82%A4%E3%83%B3%E3%82%BB%E3%83%B3%E3%83%86%E3%82%A3%E3%83%96%E4%BB%98%E4%B8%8E%E3%82%92%E3%82%B3%E3%83%BC%E3%83%AB%E3%83%90%E3%83%83%E3%82%AFURL%E3%81%B8%E9%80%9A%E7%9F%A5%E3%81%99%E3%82%8B)

# よくあるご質問

[FAQ](FAQ)をご覧ください。
