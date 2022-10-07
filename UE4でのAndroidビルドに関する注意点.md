* AndroidStudioは4.0をインストールする
* AndroidStudioのSDKManagerからインストールするAndroid SDK Platformは、UE4.27時点ではAPI 31にする
* AndroidStudioのSDKManagerからインストールするSDK Build Toolsは、UE4.27時点では30.0.1にする


* ProjectSettings の Android SDK config 内の Android SDK Level はデフォルトで latest だが、NDK Level を特定のバージョンに固定していたりする場合は注意が必要。ビルドの際にGradleが自動で最新SDKをいれてしまったりするため、NDK Levelに合わせて固定しておきたい場合は matchndk にする。その他特定のバージョンにしたい場合はそれを入力する。
##### その他、追記予定