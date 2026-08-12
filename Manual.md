# AppLovin MAXカスタムアダプター（iOS）導入手順書

## 確認済みSDKバージョン

- **maio SDK**： 2.2.2
- **AppLovin MAX SDK**： 13.6.3
- **AppLovin-maio-CustomAdapter-iOS**： 2.2.0.0.1

※ カスタムアダプターはmaio SDKとは独立してアップデートが行われます。公式アダプターのように、SDKのバージョン番号を元にした採番はされませんので、一対一の対応はしていません。機能追加や不具合修正に伴い、maio SDKもしくはカスタムアダプターの片方のみがバージョンアップされる場合があります。最新のバージョンは上記（またはリリースノート）をご確認ください。

## AppLovin MAX管理画面登録手順

### 1. カスタムネットワークを登録する

1. AppLovin MAX管理画面の**MANAGE > Networks**を開き、ページ最下部の**Click here to add a Custom Network**をクリックしてください。
   ![STEP1-1](https://github.com/user-attachments/assets/3c8bcdc7-8fb7-43d5-9e0c-2380f6bfff23)
2. **Custom Network Name**と**Adapter Class Name**を入力してください。
   ![STEP1-2](https://github.com/user-attachments/assets/a8caeddf-9f57-4d45-885f-08e1092aa3e3)
    1. OSを分けずに登録する場合
        - **Custom Network Name**： maioであると認識できる任意の名称 （例）maio_CustomAdapter
        - **iOS Adapter Class Name**： `AppLovinMaioMediationAdapter`
        - **Android / Fire OS Adapter Class Name**： `jp.maio.adapter.applovin.AppLovinMediationAdapter`
    2. OSを分けてiOSのみを登録する場合
        - **Custom Network Name**： maioであると認識できる任意の名称 （例）maio_CustomAdapter
        - **iOS Adapter Class Name**： `AppLovinMaioMediationAdapter`
3. **Save**ボタンをクリックしてください。**Manage Networks**に登録内容が反映されていれば完了です。

### 2. Ad Unitでmaioを設定する

1. <strong>MANAGE > Ad Units（MAX Ad Units）</strong>を開いてください。
   ![STEP2-1](https://github.com/user-attachments/assets/ad1a5074-15bf-4165-abbb-185471d10244)
2. アプリを選択し、**Custom Networks**からmaioを選択してください。
   ![STEP2-2](https://github.com/user-attachments/assets/6ef6b1cf-83ba-4dab-b379-0ede83c06aec)
3. **Status**を有効にし、以下の項目を入力してください。
   ![STEP2-3](https://github.com/user-attachments/assets/17b789af-82a8-42c3-8fad-d6e2000884ad)
    - **App ID**： 任意。
    - **Placement ID**： maioのゾーンID。maio管理画面の「ゾーン管理」からご確認いただけます。
      ※現在maio管理画面でご登録いただけるのは、動画リワード/動画インタースティシャルのみになります。バナー/MRECの利用を希望される場合は、担当営業までご連絡ください。
    - **Custom Parameters**： 入力不要。
    - **CPM Price**
        - リワード / インタースティシャル： maio管理画面の「ゾーン管理」のフロアプライス（CPM）からご確認いただくか、担当営業までご連絡ください。
        - Banner / MREC： maio管理画面レポートの実績CPMをご参考にいただくか、担当営業までご連絡ください。
    - **Country Targeting**： 任意。

## 実装手順

### 1. カスタムアダプターを導入する

1. プロジェクトのPodfileに以下の内容を追加します。
   ```
   pod 'AppLovinSDK'
   pod 'MaioSDK-v2'
   pod 'AppLovinMaioMediationAdapter'
   ```
2. コマンドラインから`pod install`を実行します。

> [!CAUTION]
> Xcode 14以降に追加されたUser Script Sandboxingを事前に無効化する必要があります。
> 
> Xcodeで**Build Settings**を開き、**User Script Sandboxing**を"No"に設定してください。

#### Swift Package Managerによる導入

Swift Package Managerによる配布に対応しています。

Package URLに以下を入力して追加してください。

```txt
https://github.com/imobile/AppLovin-maio-CustomAdapter-iOS
```

### 2. SDKを初期化する

以下のドキュメントを参考に、`application:applicationDidFinishLaunching:`メソッド内でSDKを初期化してください。SDK Keyにつきましては、AppLovinダッシュボードの**Account > General > Keys**にてご確認ください。

https://developers.applovin.com/ja/max/ios/overview/integration/#sdk%E3%82%92%E5%88%9D%E6%9C%9F%E5%8C%96%E3%81%99%E3%82%8B-1

### 3. 広告表示処理を実装する

以下のドキュメントを参考に、広告表示処理を実装してください。ユニットIDにつきましては、AppLovinダッシュボードの<strong>MANAGE > Ad Units（MAX Ad Units）</strong>にてご確認ください。

- [リワード広告](https://developers.applovin.com/ja/max/ios/ad-formats/rewarded-ads/)
- [インタースティシャル広告](https://developers.applovin.com/ja/max/ios/ad-formats/interstitial-ads/)
- [バナーおよびMREC広告](https://developers.axon.ai/ja/max/ios/ad-formats/banner-and-mrec-ads/)

## maio動作確認時の注意点

- カスタムネットワークでは、AppLovin MAXのMediation Debuggerの機能はご利用いただけません。
- 動作確認はテスト用ユニットを発行し、Placement IDに以下のゾーンEIDを設定してお試しください。
    - **リワード**
        - **Placement ID**： `DemoPublisherZone`
    - **インタースティシャル**
        - **Placement ID**： `DemoPublisherZoneSkippable`
    - **Banner**
        - **Placement ID**： `iOSDemoBanner320x50`
    - **MREC**
        - **Placement ID**： `iOSDemoBanner300x250`


>[!CAUTION]
> AppLovin MAXの管理画面で、Test DeviceのTest Modeが設定されている場合はオフにしてください。
