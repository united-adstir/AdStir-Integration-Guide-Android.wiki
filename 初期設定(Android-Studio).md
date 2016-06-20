# 初期設定（Android Studio）
## Google Play serviceのセットアップ
本SDKでは、[Google Play services](https://developer.android.com/google/play-services/index.html)の機能を使用しているため、セットアップが必要です。
#### Android SDK Managerの起動
メニューからAndroid SDK Managerを起動してください。
#### Google Play servicesのインストール
Google Play servcesにチェックを入れ、[Install XX Packages...]をクリックします。
すでにInstalledと表記されている場合はインストール済みですので、次に進んでください。
#### Google Play serviceの追加
メニューより「File -> Project Structure」を開き、「app -> Dependencies」より、**com.google.android.gms:play-services-ads:[ver.]**を追加してください。

<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/google_intro.png" width="640">
## SDKの準備
1. 管理画面にログインして、対象の枠の「タグ/SDK」を選択してください。
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/sdk_intro1.png" width="920">

2. 「SDKダウンロード」より「Adstir SDK(Android/AAR形式)」をダウンロードしてください。

3. 「SDKパラメータ」より「メディアID」および「枠No」を取得してください。
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/sdk_intro2.png" width="920">

## SDKの追加
SDKの中にある .aarファイルを File -> New -> New Module -> Import JAR / AAR Package よりインポートしてください。File -> Project Structure -> app -> Dependenciesにそれらのモジュールを追加してください。