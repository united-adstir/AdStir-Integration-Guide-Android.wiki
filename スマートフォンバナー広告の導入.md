# 対応OS
Android 2.3.3 以上

## 利用準備

こちらの[[変更履歴|変更履歴]]をご覧になってから導入を開始してください。

### 初期設定
[初期設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A(Android-Studio))に従って設定してください。

また、AAR版を使う場合には自動的にマージされるため設定は必要ありませんが、JAR版を使用される場合には、こちらの[バナー広告のAndroidManifest.xml](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E3%83%90%E3%83%8A%E3%83%BC%E5%BA%83%E5%91%8A%E3%81%AEAndroidManifest%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)を参考に実装をお願いいたします。

### Amazonモバイル広告を利用される場合
バンドル版の入手は、担当または[お問い合わせフォーム](https://ja.ad-stir.com/contact "お問い合わせフォーム")よりご連絡ください。

#### プロジェクトへのSDKの追加
1. File -> New -> New Module -> Import .JAR/.AAR Package より`amazon-ads-[version].jar`,`androidwebviewmediation-adapter-amazon.aar`を追加します。
2. File -> Project Structure -> app -> Dependencies より`amazon-ads-[version]`,`androidwebviewmediation-adapter-amazon`を追加します。

#### ProGuardの設定
ProGuardを使用しているアプリにはproguard-rules.proに、下記の内容を追加してください。  
この記述が無い場合、AdStirの機能を正常に利用することができません。

```
-dontwarn com.amazon.**
-keep class com.amazon.** {*;}
```

### MoPub広告をご利用される場合

[[こちら|MoPUb広告の導入]]をご覧ください。

## 広告の設置
以下のどちらかの方法で広告を設置してください。

#### XMLにて設置
```xml
<com.ad_stir.webview.AdstirMraidView
  media="メディアID"
  spot="枠No"
  adsize="320,50"
  refresh_interval="広告リフレッシュ秒[整数]"
  android:layout_width="wrap_content"
  android:layout_height="wrap_content" />
```
* adsizeは管理画面で登録した枠サイズと同じものを設定してください。

#### Javaコードにて設置
```java
com.ad_stir.webview.AdstirMraidView view = new com.ad_stir.webview.AdstirMraidView(
    activity,
    "メディアID",
    枠No,
    com.ad_stir.webview.AdstirMraidView.AdSize.Size320x50,
    広告リフレッシュ秒[整数]);
layout.addView(view);
```
* 第4引数は管理画面で登録した枠サイズと同じものを設定してください。

## ライブラリ詳細
[[APIリファレンス|AdStirAds-API-Reference#バナー広告]]をご覧ください。