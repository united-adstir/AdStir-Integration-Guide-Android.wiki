# Incentiveized Video Integration Guide(Android Studio)

## Supported OS version
Android 4.0 or later

## SDK download
Get SDK from "Get SDK/Code" page on AdStir site.

## SDK parameter
Get SDK parameter from "Get SDK/Code" page on AdStir site.

### Project Settings
Set Compile SDK Version API18 or later.

### Add library
Import *.aar, *.jar using File -> New -> New Module -> Import JAR / AAR Package.  
Add theese to File -> Project Structure -> app -> Dependencies.

Copy armeabi folder to Project Root -> app -> src -> main -> jniLibs

### Setup Google Play services
AdStir SDK requires [Google Play services](https://developer.android.com/google/play-services/index.html).  
Add "**com.google.android.gms:play-services-ads:[ver.]**" from File -> Project Structure -> app -> Dependencies.

### ProGuard Configuration
If you user ProGuard, please configure following settings.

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

# inmobi
-keep class com.inmobi.** { *; }
-dontwarn com.inmobi.**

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
```

### Integration

```
// import required classes
import com.ad_stir.videoreward.AdstirVideoReward;
import com.ad_stir.videoreward.AdstirVideoRewardListener;

private boolean isRewarded = false;

// Define listner
private AdstirVideoRewardListener listener = new AdstirVideoRewardListener() {
	public void onLoad(int spot_no) {};
	public void onFailed(int spot_no) {};
	public void onStart(int spot_no) {};
	public void onStartFailed(int spot_no) {};
	public void onFinished(int spot_no) {};
	public void onReward(int spot_no) {
		isRewarded = true;
	};
	public void onRewardCanceled(int spot_no) {};
	public void onClose(int spot_no) {};
};


@Override
// Load Ad
protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
	setContentView(R.layout.xxxx);

	// サーバーサイドで成果通知を受け取る場合、メディアユーザーIDを設定します。
	// メディアユーザーIDは、AdstirVideoReward.init()の実行前にしか機能しません。
	// ここでは例として、メールアドレスを指定していますが、任意のIDが利用可能です。
	AdstirVideoReward.setMediaUserID("xxx@xxx.xx"); 
	// このアクティビティで使用するスポットIDについて、初期化処理を行います。
	int[] spotIds = { 1, 2 };
	AdstirVideoReward.init(this, "MEDIA-xxxxxx", spotIds);
	// Create instance per spot ID.
	adstirVideoReward = new AdstirVideoReward(this, "MEDIA-xxxxxx", 1);
	// Add listener defined before.
	adstirVideoReward.setAdstirVideoRewardListener(listener);
	// Start loading...
	adstirVideoReward.load();	
}

// Resume and Pause, Destroy
@Override
protected void onResume() {
	if(adstirVideoReward != null) adstirVideoReward.resume();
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
## Library Details

### public class AdstirVideoReward

#### public static void init(Activity activity, String mediaId, int[] spotNoArray)
Global initialize method. Please call this before creating AdstirVideoReward instance.  
You have to specify all spot numbers you use in app.

* activity : Activity
* mediaId : Medium ID
* spotNoArray : Spot numbers

#### public static void setMediaUserID(String userId)

Set user identifier for Server-Side Callback

* userId : Unique user identifier.

#### public AdstirVideoReward(Activity activity, String mediaId, int spotNo) 
Constructor.

* activity : Activity
* mediaId : Medium ID
* spotNo : Spot number

#### public void setAdstirVideoRewardListener(AdstirVideoRewardListener listener)
Set listener.

* listener : Instance that implementing AdstirVideoRewardListner interface

#### public void setAppVersion(String appVersion)

Set application version.

* appVersion : Application version string

#### public void setLocation(Location location)

ユーザーの位置情報を指定することが出来ます。

* Location location  Locationインスタンスを指定してください。

#### public void load()

設定された情報にもとづいて、広告の読み込みを行います。

#### public void showRewardVideo()

ビデオの再生を開始します。

#### public void pause()

動作を一時停止します。
ActivityのonPauseでご使用ください。

#### public void resume()

動作の一時停止を解除します。
ActivityのonResumeでご使用ください。

#### public void destroy()

ActivityのonDestoryでご使用ください。

### public interface AdstirVideoRewardListener

ビデオリワードの各イベントを通知するインターフェイスです。

#### public void onLoad(int spot_no)

Notify an Ad was loded.

#### public void onFailed(int spot_no)

Notify failed loading Ad.

#### public void onStart(int spot_no)

Notify video was started.

#### public void onFinished(int spot_no)

Notify video was finished.

#### public void onReward(int spot_no)

Notify reward was verified.

#### public void onRewardCanceled(int spot_no)

Notify reward was cancelled.

#### public void onClose(int spot_no)

Notify video was closed.

### Server-Side Callback

AdStirでは、インセンティブ付与の通知を、任意のコールバックURLに行うことが可能です。
付与するインセンティブの単位と額は、任意の値に変更可能ですので、営業担当者までご連絡ください。

#### コールバックURLの設定

コールバックURLの設定は、営業担当者までご連絡ください。
弊社のコールバック仕様は、置換文字列方式となっております。

* required

| Placeholder 	| Value |
|---|---|
| ${TRANSACTION_ID} * 	| AdStir Reward Transaction Identifier |
| ${USER_ID} * 	| Media User ID that set before initialization |
| ${CURRENCY} 	| Incentive Currency |
| ${AMOUNT} 	| Incentive Amount |
| ${IFA} 	| Apple IDFA/Google Play Advertising ID |


> 例： http(s)://aaa.com/bbb?ccc=${TRANSACTION_ID}&ddd=${USER_ID}&eee=${CURRENCY}&fff=${AMOUNT}

```
コールバックURLは大変長くなりますので、コールバックサーバーは長いURLを受け付けられるようにしておいてください。
成果を正常に受け取れた場合は、200 OKを返すように実装してください。
```

#### !!IMPORTANT!!

コールバックは重複して発行されることがありますので、必ずAdStir成果IDに対してユニーク処理を実装するようにしてください。  
IFAは正常に取れない場合がありますので、必ずUSER_IDで成果の付与は行ってください。  
コールバックサーバの呼び出しは、60秒でタイムアウトするよう設定しています。  
タイムアウトや、サーバー接続で200 OK以外のレスポンスが返された場合、1分おきに最大10回リトライをします。   

## Support

[AdStir Contact Form](http://ad-stir.com/contact/)
