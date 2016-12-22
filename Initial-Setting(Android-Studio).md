## Setup `Google Play services`
This SDK depends on [Google Play services](https://developer.android.com/google/play-services/index.html).
You have to setup support library.

1. Open `Tools` -> `Android` -> `SDK Manager` -> `Android SDK` -> `SDK Tools`
Then check the `Google Play services` and click `OK` to install.
When marked as `Installed`, then you have nothing to do.

![Setp 1-1](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Google_play_services_tutorial_android_studio_01.png)

2. Open `File` -> `Project Structure`.
Select `app` tab and add dependency for `com.google.android.gms:play-services-ads:[ver.]`
![Setp 1-2](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Google_play_services_tutorial_android_studio_02.png)

## Download SDK
1. Please log in to our dashboard and open `Get SDK/Code` page.
![Step 2-1](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Adstir_sdk_tutorial_01.png)

2. In `Downlaod SDK` section, choose and download `AdStir SDK(Android/AAR format)`.

3. Check `Media ID` and `Ad Unit No.` in `SDK Parameter` section.
![Step2-3](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/Adstir_sdk_tutorial_02_aar.png)

### ProGuard rules
If you are using ProGuard, please add following rules to `proguard-rules.pro` (or any other configuration file).

```
-keep class com.google.android.gms.ads.** {*;}
-keep class com.ad_stir.** {*;}

-keepattributes EnclosingMethod
```


