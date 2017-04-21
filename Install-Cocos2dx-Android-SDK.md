# スタートガイド

このガイドでは、アプリにGeniee Cocos2dx-Android広告 SDK のインストール手順を説明します。

インストール手順:

1. Geniee Cocos2dx　SDK のダウンロード
2. Geniee Android　SDK のダウンロード
3. jarライブラリの配置
4. マニフェストファイルの記述

## Geniee Cocos2dx SDK のダウンロード

以下の URL から Geniee Cocos2dx SDK をダウンロードします。

- **[Geniee-Cocos2dx-Plugin](https://github.com/geniee-ssp/Geniee-Cocos2dx-Plugin/releases)**

## Geniee Android SDK のダウンロード

以下の URL から Geniee Cocos2dx SDK をダウンロードします。

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

## jarライブラリの配置

1. Geniee Android SDK を解凍します。

2. プロジェクトに広告SDKを追加します。
  - proj.android-studio/app/libs/ フォルダーが存在しない場合、必要に応じて作成します。
  - proj.android-studio/app/libs/ フォルダに GenieeAdsSDK / jar ファイルをコピーします。
    - `GNAdSDK-<version_number>.jar`
  - `app/build.gradle`の'dependencies'に追加します。
    - `compile files('libs/GNAdSDK-x.x.x.jar')`
  - 'Project Structure'の'Dependencies'に追加されていることを確認します。
3. プロジェクトにGoogle Play Services SDKを追加します。
  - Google Play Services SDK既に導入済み場合、追加必要ない。
  - 追加方法１（推奨）
    - Google Developers公式サイト[Setting Up Google Play Services](https://developers.google.com/android/guides/setup)
    - `app/build.gradle`の'dependencies'に追加します。
    - `compile 'com.google.android.gms:play-services-ads:8.1.0'`
    - 'Project Structure'の'Dependencies'に追加されていることを確認します。
![image](images/add-sdk.png)
    ```java
    dependencies {
        compile fileTree(include: ['*.jar'], dir: 'libs')
        compile 'com.android.support:appcompat-v7:24.2.0'
        compile 'com.android.support.constraint:constraint-layout:1.0.0-alpha7'
        compile 'com.google.android.gms:play-services-ads:8.1.0'
        compile files('libs/GNAdSDK-x.x.x.jar')
    }
    ```
![image](images/build-path.png)

## マニフェストファイルの記述
マニフェストファイル AndroidManifest.xml に必要情報を記述します。

1. SDKが使用する Google Play Services SDK 情報を記述します。
    - マニフェストファイルの`<application>`に記述します。
    ```java
    <meta-data android:name="com.google.android.gms.version"
	android:value="@integer/google_play_services_version"/>
	```

2. SDKが使用するインターネットのパーミッションを記述します。
    ```java
    <uses-permission android:name="android.permission.INTERNET"/>
	```

3. SDKが使用するネットワーク接続状態確認のパーミッションを記述します。
    ```java
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
	```

4. SDKが使用する Google Play Services SDK のパーミッションを記述します。
    ```java
    <uses-permission android:name="com.google.android.providers.gsf.permission.READ_GSERVICES" />
	```

5. SDKが使用する位置情報取得パーミッションを記述します。（オプション）
    - 「ACCESS_COARSE_LOCATION」、「ACCESS_FINE_LOCATION」どちらか一方の記述でも問題ありません。
    - 位置情報利用しない場合については記述不要です。
    ```java
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
	```