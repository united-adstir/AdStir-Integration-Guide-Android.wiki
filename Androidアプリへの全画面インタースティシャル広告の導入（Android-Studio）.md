# Androidアプリへの動画視聴型インセンティブ広告の導入（Android Studio）

## 対応OS
Android4.1以上

## 利用準備
### SDKのダウンロード
管理画面にログインして、対象の枠の「タグ/SDK」よりSDKをダウンロードしてください。

### SDKパラメータ
管理画面にログインして、対象の枠の「タグ/SDK」よりSDKパラメータを取得します。

### プロジェクトの設定
Compile SDK Version は API18以上に設定してください。

### ライブラリ追加
SDKの中にある .aarファイル .jarファイルをそれぞれ File -> New -> New Module -> Import JAR / AAR Package よりインポートしてください。File -> Project Structure -> app -> Dependenciesにそれらのモジュールを追加してください。

armeabiフォルダは　Project Root -> app -> src -> main -> jniLibs に配置してください。

### Google Play servicesのセットアップ
本SDKでは、[Google Play services](https://developer.android.com/google/play-services/index.html)の機能を使用しているため、セットアップが必要です。
File -> Project Structure -> app -> Dependenciesより、**com.google.android.gms:play-services-ads:[ver.]**を追加してください。

### ProGuardの設定
ProGuardを使用しているアプリには以下の設定の追加をお願いいたします。

```
# adstir
-dontwarn com.ad_stir.**
-keep class com.ad_stir.** { *; }
-keep interface com.ad_stir.** { *; }

# google
-keep class com.google.android.gms.ads.** {*;}

# adcolony
-dontwarn com.jirbo.adcolony.**
-keep class com.jirbo.adcolony.**{*;}

# applovin
-dontwarn com.applovin.**
-keep class com.applovin.**.*

# unity-ads
-keep class com.unity3d.ads.android.**
-keepclassmembers class com.unity3d.ads.android.** { *; }
-keep class com.unity3d.ads.android.**$*
-keepclassmembers class com.unity3d.ads.android.**$* { *; }
-keep class com.applifier.impact.android.ApplifierImpact
-keepclassmembers class com.applifier.impact.android.ApplifierImpact { *; }
-keep interface com.applifier.impact.android.IApplifierImpactListener
-keepclassmembers interface com.applifier.impact.android.IApplifierImpactListener { *; }
-keep enum com.unity3d.ads.android.view.UnityAdsMainView$UnityAdsMainViewAction {
   **[] $VALUES;
   *;
}
-keep public enum com.unity3d.ads.android.campaign.UnityAdsCampaign$UnityAdsCampaignStatus {
   **[] $VALUES;
   *;
}

# maio
-dontwarn jp.maio.**
-keep class jp.maio.** { *; }
-keep interface jp.maio.** { *; }

# vungle
-keep class com.vungle.** { public *; }
-keep class javax.inject.*
-keepattributes *Annotation*
-keepattributes Signature
-keep class dagger.*

# nend
-keep class net.nend.android.** { *; }
-dontwarn net.nend.android.**

# imobile
-keep class jp.co.imobile.** {*;}
-dontwarn jp.co.imobile.**

```

### 広告の設定

```
// 下記のインポートが必要です
import com.ad_stir.interstitial.AdstirInterstitial;
import com.ad_stir.interstitial.AdstirInterstitialListener;

// 全画面インタースティシャルのインスタンスを格納する変数です
private AdstirInterstitial interstitial;

// 全画面インタースティシャルのリスナーです
private AdstirInterstitialListener listener = new AdstirInterstitialListener() {
    @Override
    public void onLoad(int spot_no) {
        // onLoadは全画面インタースティシャル読み込みに成功した時に呼ばれます
        Log.d("onload");
    }

    @Override
    public void onFailed(int spot_no) {
        // onFailedは全画面インタースティシャル読み込みに失敗した時に呼ばれます（実装ミス、もしくは広告切れの可能性があります）
        Log.d("onFailed");
    }

    @Override
    public void onStart(int spot_no) {
        // onStartは全画面インタースティシャルが表示された時に呼ばれます
        Log.d("onStart");
    }

    @Override
    public void onStartFailed(int spot_no) {
        // onStartFailedは全画面インタースティシャル表示に失敗した時に呼ばれます
        Log.d("onStartFailed");
    }

    @Override
    public void onFinished(int spot_no) {
        // onFinishedは全画面インタースティシャル表示が終了した際に呼ばれます。
        Log.d("onFinished");
    }

    @Override
    public void onClose(int spot_no) {
        // onCloseは全画面インタースティシャルが閉じられた時に呼ばれます。
        Log.d("onClose");
    }
};

@Override
// 広告の読み込み
protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
	setContentView(R.layout.xxxx);

	// このアクティビティで使用するスポットIDについて、初期化処理を行います。
	int[] spotIds = { 1, 2 };
	AdstirInterstitial.init(this, "MEDIA-xxxxxx", spotIds);
	// スポットIDごとにインスタンスを生成します。ここでは1についてのみ生成します。
	adstirInterstitial = new AdstirInterstitial(this, "MEDIA-xxxxxx", 1);
	// 上で定義したリスナーを登録します。
	adstirInterstitial.setAdstirInterstitialListener(listener);
	// 広告を読み込みます。
	adstirInterstitial.load();	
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



```
## ライブラリ詳細

### public class AdstirInterstitial
全画面インタースティシャル広告を呼び出すオブジェクトです。

#### public static void init(Activity activity, String mediaId, int[] spotNoArray)
全画面インタースティシャル広告を初期化するスタティックメソッドです。一番最初に呼び出してください。Activityインスタンスと、メディアID、使用するスポットNOの配列を指定します。

* activity  Activityインスタンスを指定してください。
* mediaId  管理画面から取得したメディアIDを指定してください。
* spotNoArray  管理画面から取得した枠Noの配列を指定してください。

#### public AdstirInterstitial(Activity activity, String mediaId, int spotNo) 
コンストラクターです。Activityインスタンスと、メディアID、広告を表示するスポットNOひとつを指定します。

* activity  Activityインスタンスを指定してください。
* mediaId  管理画面から取得したメディアIDを指定してください。
* spotNo  管理画面から取得した枠Noを指定してください。

#### public void setAdstirInterstitialListener(AdstirVideoRewardListener listener)

リスナーを設定します。広告の読み込み時に実行する処理などを指定することが出来ます。

* AdstirInterstitialListener listener  リスナーを設定してください。

#### public void setAppVersion(String appVersion)

御社のアプリのバージョンを指定することができます。任意の文字列を指定してください。

* String appVersion 御社のアプリのバージョンを指定してください。

#### public void setLocation(Location location)

ユーザーの位置情報を指定することが出来ます。

* Location location  Locationインスタンスを指定してください。

#### public void load()

設定された情報にもとづいて、広告の読み込みを行います。

#### public void show()

全画面インタースティシャル広告を開始します。

#### public void pause()

動作を一時停止します。
ActivityのonPauseでご使用ください。

#### public void resume()

動作の一時停止を解除します。
ActivityのonResumeでご使用ください。

#### public void destroy()

ActivityのonDestoryでご使用ください。

### public interface AdstirInterstitialListener

全画面インタースティシャルの各イベントを通知するインターフェイスです。

#### public void onLoad(int spot_no)

広告読み込み完了時に呼び出されます。

#### public void onFailed(int spot_no)

広告読み込み失敗時に呼び出されます。

#### public void onStart(int spot_no)

広告開始時に呼び出されます。

#### public void onFinished(int spot_no)

広告終了時に呼び出されます。

#### public void onClose(int spot_no)

広告が閉じられるときに呼び出されます。

## お問い合わせ

ご不明な点がございましたら、[AdStirサポート](http://ad-stir.com/contact/)までお問い合わせください。
