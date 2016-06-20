# 初期設定（Android Studio）
## Google Play serviceのセットアップ
本SDKでは、[Google Play services](https://developer.android.com/google/play-services/index.html)の機能を使用しているため、セットアップが必要です。
#### Android SDK Managerの起動
「Tools -> Android -> SDK Manager」よりAndroid SDK Managerを起動してください。
#### Google Play servicesのインストール
「Android SDK -> SDK Tools」のGoogle Play servicesにチェックを入れ、[OK]をクリックし、手順に従ってインストールを開始します。
すでにInstalledと表記されている場合はインストール済みですので、次に進んでください。

<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/google_intro1.png" width="640">

#### Google Play serviceの追加
「File -> Project Structure」を開き、「app -> Dependencies」より、**com.google.android.gms:play-services-ads:[ver.]**を追加してください。

<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/google_intro2.png" width="640">
## SDKの準備
1. 管理画面にログインして、対象の枠の「タグ/SDK」を選択してください。
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/sdk_intro1.png" width="920">

2. 「SDKダウンロード」より「Adstir SDK(Android/AAR形式)」をダウンロードしてください。

3. 「SDKパラメータ」より「メディアID」および「枠No」を取得してください。
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/sdk_intro2.png" width="920">

## SDKの追加
1. [SDKの準備](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%88%9D%E6%9C%9F%E8%A8%AD%E5%AE%9A(Android-Studio)#sdk%E3%81%AE%E6%BA%96%E5%82%99)でダウンロードした圧縮ファイルを展開してください。
2. 展開したフォルダの中にある .aarファイルをFile -> New -> New Module -> Import JAR / AAR Package よりインポートしてください。  
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/sdk_install1.png" width="640">
3. File -> Project Structure -> app -> Dependenciesにそれらのモジュールを追加してください。  
<img src="https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/images/sdk_install2.png" width="640">