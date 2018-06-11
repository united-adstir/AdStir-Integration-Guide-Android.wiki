## 対応OS 

Android 4.4 以上

## 対応提携ネットワークについて

対応提携ネットワークについては[[こちら|対応提携NW]]をご覧ください。

# 利用準備

## 初期設定

[[初期設定|初期設定(Android Studio)]]をご覧になり、adstir SDKをプロジェクトへ導入してください。
__対応提携ネットワークを導入する場合は[[こちら|対応提携NW#各広告ネットワークの導入]]を参考に対応提携ネットワークを導入してください。__

## プロジェクトの設定

Compile SDK Version は API18以上に設定してください。

![Compile SDK Version は API18以上に設定してください。](https://raw.githubusercontent.com/united-adstir/AdStir-Integration-Guide-Android/master/img/compile_sdk_version.png)

## 配信設定

AdXの管理画面で以下のように設定します。

* Label : adstir(例)
* Class Name : com.ad_stir.vi.AdstirVideoRewardMediationAdapter
* Parameter : adstirメディアID,adstir枠No （例: MEDIA-XXXXX,1）

__全画面インタースティシャルや複数の動画リワードと併用する場合は、Parameterに以下のように設定します__

* Parameter : {"mediaId": "adstirメディアID", "spotNo": adstir枠No, "spotNos":[adstirの全ての動画枠No]}
  * 例: {"mediaId": "MEDIA-XXXX", "spotNo": 1, "spotNos":[1,2,3]}


### ProGuardの設定

Proguardを使用しているアプリには[[導入した対応提携ネットワーク|対応提携NW#各広告ネットワークの導入]]の各Proguardもしくは、
[動画視聴型広告使用時のProguard設定](https://github.com/united-adstir/AdStir-Integration-Guide-Android/wiki/%E5%8B%95%E7%94%BB%E8%A6%96%E8%81%B4%E5%9E%8B%E5%BA%83%E5%91%8A%E4%BD%BF%E7%94%A8%E6%99%82%E3%81%AEProguard%E8%A8%AD%E5%AE%9A)の追加をお願いいたします。

# 広告の設定

詳細は[googleのドキュメント](https://developers.google.com/admob/android/rewarded-video)をご覧ください。

実際に使用するAd Unit Idは営業担当者から別途お知らせ致します。