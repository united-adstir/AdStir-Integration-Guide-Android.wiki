# Androidアプリへの動画視聴型インセンティブ広告の導入（Android Studio）

## 対応OS
Android4.1以上

## 利用準備
### SDKの入手
弊社担当者に直接、または[お問い合わせフォーム](https://ja.ad-stir.com/contact/)よりご連絡いただき、Eclipse用の
SDKを入手してください。

### SDKパラメータ
管理画面にログインして、対象の枠の「タグ/SDK」よりSDKパラメータを取得します。

### ライブラリ追加
SDKの中にある .aarファイル .jarファイルをそれぞれ File -> New -> New Module -> Import JAR / AAR Package よりインポートしてください。File -> Project Structure -> app -> Dependenciesにそれらのモジュールを追加してください。
armeabiフォルダは　Project Root -> app -> src -> main -> jniLibs に配置してください。

### Google Play servicesのセットアップ
本SDKでは、[Google Play services](https://developer.android.com/google/play-services/index.html)の機能を使用しているため、セットアップが必要です。
File -> Project Structure -> app -> Dependenciesより、**com.google.android.gms:play-services-ads:[ver.]**を追加してください。