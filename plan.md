# iOSアプリ開発指示：Wi-Fiスペクトラムアナライザー

## プロジェクト概要

### アプリ名

WiFiSpectrumAnalyzer

### 対象環境

- Platform: iOS 14.0+
- Language: Swift 5.0+
- Architecture: MVVM
- デザイン: Apple Human Interface Guidelines準拠

### 参考デザイン

- グラフスタイル: https://kantanmusen.sakura.ne.jp/cn927.oak/13_047.htm
- バンド選択UI: Yahoo!ニュース風の横スクロールタブ（Liquid UI）
- 全体: Apple HIG準拠 (https://developer.apple.com/jp/design/tips/)

-----

## 画面構成

### グラフタブ

```
┌─────────────────────────────────────┐
│  Wi-Fi Spectrum                     │ ← ナビゲーションバー
├─────────────────────────────────────┤
│  2.4GHz    [5GHz]    6GHz          │ ← Liquid UIバンド選択
│  ──────    ━━━━━    ─────          │   (選択中は太字+青下線)
├─────────────────────────────────────┤
│                                     │
│                                     │
│  [スペクトラムグラフ]               │
│  - 細かいグリッド                   │
│  - 塗りつぶし山型グラフ             │
│  - 山のてっぺんにSSID               │
│                                     │
│                                     │
│                                     │
├─────────────────────────────────────┤
│  📊 グラフ   📋 リスト   ⚙️ 設定   │ ← フッタータブ
└─────────────────────────────────────┘
```

### リストタブ

```
┌─────────────────────────────────────┐
│  Wi-Fi Spectrum                     │
├─────────────────────────────────────┤
│  2.4GHz    [5GHz]    6GHz          │
├─────────────────────────────────────┤
│  🟢 DIGIFIBRA-AOvz          📶📶📶 │
│     Ch 1 • -60 dBm • 40 MHz        │
├─────────────────────────────────────┤
│  🔵 MOVISTAR_BA00A120       📶📶   │
│     Ch 11 • -75 dBm • 20 MHz       │
├─────────────────────────────────────┤
│  🟡 Yotsuya-WiFi            📶     │
│     Ch 6 • -85 dBm • 40 MHz        │
├─────────────────────────────────────┤
│                 (スクロール可能)     │
├─────────────────────────────────────┤
│  📊 グラフ   📋 リスト   ⚙️ 設定   │
└─────────────────────────────────────┘
```

### 設定タブ

```
┌─────────────────────────────────────┐
│  設定                               │
├─────────────────────────────────────┤
│  2.4GHz    [5GHz]    6GHz          │
├─────────────────────────────────────┤
│  ╔══ スキャン設定 ═══════════════╗ │
│  ║  スキャン間隔: 3.0秒           ║ │
│  ║  [－]  ━━●━━━  [＋]            ║ │
│  ╚════════════════════════════════╝ │
│                                     │
│  ╔══ 表示設定 ═════════════════╗   │
│  ║  SSIDラベルを表示      [✓]    ║ │
│  ║  ソート順: 信号強度 ▼         ║ │
│  ╚════════════════════════════════╝ │
│                                     │
│  ╔══ アプリ情報 ═══════════════╗   │
│  ║  バージョン           1.0.0   ║ │
│  ╚════════════════════════════════╝ │
├─────────────────────────────────────┤
│  📊 グラフ   📋 リスト   ⚙️ 設定   │
└─────────────────────────────────────┘
```

-----

## 詳細UI仕様

### 1. ナビゲーションバー

- タイトル: “Wi-Fi Spectrum”
- 表示モード: `.inline`
- ツールバー: なし

### 2. バンド選択（Liquid UI）

#### デザイン

- Yahoo!ニュース風の横スクロールタブ
- 3つのバンドのみ: **2.4GHz**, **5GHz**, **6GHz**

#### スタイル

**選択中:**

- フォント: `.system(size: 16, weight: .bold)`
- 色: `.accentColor` (青)
- 下線: 2-3pt太さ、青色

**非選択:**

- フォント: `.system(size: 16, weight: .regular)`
- 色: `.secondary` (グレー)
- 下線: なし

#### レイアウト

- 高さ: 44pt (HIG推奨)
- タブ間隔: 20pt
- 左右パディング: 16pt
- 背景: 透明またはシステム背景色

### 3. フッタータブバー

#### タブ構成

1. **📊 グラフ** - スペクトラムグラフ表示
1. **📋 リスト** - ネットワーク一覧
1. **⚙️ 設定** - アプリ設定

#### スタイル

- システムタブバー使用
- アイコン: SF Symbols
  - グラフ: `chart.bar.fill`
  - リスト: `list.bullet`
  - 設定: `gearshape.fill`
- 選択色: `.accentColor`

### 4. スペクトラムグラフ

#### グラフ仕様

```
  -30 dBm ┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─
          │ │ │ │ │ │ │ │ │ │ │ │ │
  -40 dBm ┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─┼─
          │ │🟢│ │ │ │ │ │ │ │🔵│ │
  -50 dBm ┼─┼█┼─┼─┼─┼─┼─┼─┼─┼█┼─┼─
          │🟢███🟢SSID      🔵███🔵
  -60 dBm ┼████████┼─┼─┼─┼████████
          ██████████│ │ │██████████
  -70 dBm ████████████┼─┼████████████
          ████████████│🟡████████████
  -80 dBm ████████████████████████████
          ████████████████████████████
  -90 dBm ┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─
          1  2  3  4  5  6  7  8  9 10 11
```

#### グリッド

- **垂直線**: 各チャンネルごと
  - 色: `.secondary.opacity(0.2)`
  - 太さ: 0.5pt
- **水平線**: 5dBm間隔（-30 ~ -100dBm）
  - 10dBm間隔: `.secondary.opacity(0.3)`, 1.0pt
  - 5dBm間隔: `.secondary.opacity(0.15)`, 0.5pt

#### ネットワーク曲線

- **形状**: ガウシアン曲線（山型）
- **塗りつぶし**: グラデーション
  - 上部（ピーク）: `networkColor.opacity(0.7)`
  - 中間: `networkColor.opacity(0.4)`
  - 下部: `networkColor.opacity(0.1)`
- **輪郭線**: `networkColor.opacity(0.9)`, 2pt

#### SSIDラベル配置

- **位置**: 山のてっぺん（ピーク）
- **スタイル**:
  - フォント: `.system(size: 10, weight: .bold)`
  - 文字色: `.white`
  - 影: `.black.opacity(0.5)`, radius 2
- **背景**: ネットワーク色の半透明カプセル

#### 軸ラベル

**Y軸（左側）:**

- 範囲: -30 ~ -100dBm
- 間隔: 10dBm
- フォント: `.system(size: 10, design: .monospaced)`
- 色: `.secondary`

**X軸（下部）:**

- チャンネル番号
  - 2.4GHz: 1-14
  - 5GHz: 36, 40, 44, 48, 52, 56, 60, 64, 100-144, 149-165
  - 6GHz: 1, 5, 9, 13… (4間隔)
- フォント: `.system(size: 10, design: .monospaced)`
- 色: `.secondary`

#### ネットワーク色生成

```swift
func colorForNetwork(bssid: String) -> Color {
    let hue = Double(bssid.hashValue % 360) / 360.0
    return Color(hue: hue, saturation: 0.7, brightness: 0.9)
}
```

または固定パレット:

```swift
let colors: [Color] = [
    Color(red: 0.2, green: 0.8, blue: 0.2),  // 緑
    Color(red: 0.2, green: 0.4, blue: 1.0),  // 青
    Color(red: 1.0, green: 0.7, blue: 0.0),  // オレンジ
    Color(red: 1.0, green: 0.2, blue: 0.2),  // 赤
    Color(red: 0.6, green: 0.2, blue: 1.0),  // 紫
    Color(red: 0.0, green: 0.8, blue: 0.8),  // シアン
    Color(red: 1.0, green: 0.4, blue: 0.6),  // ピンク
]
```

### 5. ネットワークリスト

#### リストアイテムデザイン

```
┌─────────────────────────────────────┐
│ 🟢  DIGIFIBRA-AOvz            📶📶📶 │
│     Ch 1 • -60 dBm • 40 MHz        │
│     AE:7A:4D:54:17:17              │
└─────────────────────────────────────┘
```

#### スタイル

- **色インジケーター**: 12pt円、ネットワーク色
- **SSID**: `.system(size: 16, weight: .semibold)`
- **詳細情報**: `.system(size: 13)`, `.secondary`
  - チャンネル番号
  - 信号強度（dBm）
  - チャンネル幅（MHz）
- **BSSID**: `.system(size: 11, design: .monospaced)`, 薄いグレー
- **信号強度アイコン**: SF Symbols
  - -50dBm以上: `wifi.3` (強)
  - -70dBm以上: `wifi.2` (中)
  - それ以下: `wifi.1` (弱)

#### レイアウト

- 背景: `.secondarySystemGroupedBackground`
- 角丸: 10pt
- パディング: 上下8pt、左右12pt
- アイテム間隔: 8pt

#### ソート

- デフォルト: 信号強度順（強い順）
- 設定で変更可能: 信号強度 / チャンネル順 / 名前順

### 6. 設定画面

#### スキャン設定

- **スキャン間隔**: 1.0 ~ 10.0秒（0.5秒刻み）
  - UI: Stepper
  - デフォルト: 3.0秒

#### 表示設定

- **SSIDラベルを表示**: Toggle（デフォルト: ON）
- **ソート順**: Picker（信号強度/チャンネル/名前）

#### アプリ情報

- バージョン番号

-----

## データモデル

### WiFiNetwork

```swift
struct WiFiNetwork: Identifiable {
    let id: UUID
    let ssid: String               // ネットワーク名
    let bssid: String              // MACアドレス
    let rssi: Int                  // 信号強度 (dBm)
    let channel: Int               // チャンネル番号
    let channelWidth: ChannelWidth // 20/40/80/160 MHz
    let band: WiFiBand             // 2.4/5/6 GHz
    let securityType: String       // WPA2/WPA3など
    let timestamp: Date            // スキャン時刻
}
```

### ChannelWidth

```swift
enum ChannelWidth: Int {
    case mhz20 = 20
    case mhz40 = 40
    case mhz80 = 80
    case mhz160 = 160
}
```

### WiFiBand

```swift
enum WiFiBand {
    case band2_4GHz
    case band5GHz
    case band6GHz
}
```

-----

## 技術仕様

### 使用API・フレームワーク

#### Wi-Fiスキャン

```swift
import NetworkExtension
import CoreLocation
```

**使用API:**

- `NEHotspotNetwork` (iOS 13+)
- 位置情報サービス

**取得可能な情報:**

- SSID、BSSID、RSSI、チャンネル番号、チャンネル幅、セキュリティタイプ

**注意:** チャンネル幅が取得できない場合は、そのネットワークは表示しないか、デフォルト値（20MHz）を使用する。

#### グラフ描画

- **Canvas** (SwiftUI) - 高パフォーマンス描画
- **Core Graphics** - カスタム描画
- **Metal加速**: `.drawingGroup()`

#### UI

- **SwiftUI** (iOS 14+)
- **Combine** - リアクティブプログラミング

### 権限設定

#### Info.plist

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>Wi-Fiネットワーク情報を取得するために位置情報が必要です</string>

<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>Wi-Fiネットワーク情報を取得するために位置情報が必要です</string>
```

#### Capabilities

- Access WiFi Information

### アーキテクチャ: MVVM

#### Model

- `WiFiNetwork`, `WiFiBand`, `ChannelWidth`

#### ViewModel

- `WiFiScannerViewModel`
  - `@Published var networks: [WiFiNetwork]`
  - `@Published var isScanning: Bool`
  - `@Published var errorMessage: String?`
  - `func startScanning(interval: TimeInterval)`
  - `func stopScanning()`

#### View

- `ContentView`: タブビューのルート
- `SpectrumGraphView`: グラフ表示
- `NetworkListView`: リスト表示
- `SettingsView`: 設定画面
- `BandSelector`: バンド選択UI

#### Service

- `WiFiScanService`
  - `func fetchNetworks() async -> [WiFiNetwork]`
  - `func requestLocationPermission()`

-----

## 主要機能の実装概要

### 1. Wi-Fiスキャン

#### スキャンフロー

1. 位置情報権限をリクエスト
1. `NEHotspotNetwork` でスキャン
1. 取得データをパース → `WiFiNetwork` モデルに変換
1. ViewModelに通知

#### 定期スキャン

- `Timer` で指定間隔ごとにスキャン（デフォルト: 3秒）
- バックグラウンド時は停止

#### 重複排除

- BSSIDで識別、最新データで上書き

### 2. グラフ描画

#### 描画フロー

1. `Canvas` で背景・グリッド描画
1. ネットワークごとにガウシアン曲線計算
1. 塗りつぶし → 輪郭線 → ラベルの順で描画

#### ガウシアン曲線計算

```
y = amplitude * exp(-((x - center)^2) / (2 * sigma^2))

where:
  amplitude = rssi (dBm)
  center = チャンネル中心周波数
  sigma = channelWidth / 4.0
```

#### チャンネル → X座標変換

```swift
func channelToX(_ channel: Int, width: CGFloat) -> CGFloat {
    let minChannel: Int
    let maxChannel: Int
    
    switch band {
    case .band2_4GHz:
        minChannel = 1
        maxChannel = 14
    case .band5GHz:
        minChannel = 36
        maxChannel = 165
    case .band6GHz:
        minChannel = 1
        maxChannel = 233
    }
    
    let range = CGFloat(maxChannel - minChannel)
    return width * CGFloat(channel - minChannel) / range
}
```

#### RSSI → Y座標変換

```swift
func rssiToY(_ rssi: Int, height: CGFloat) -> CGFloat {
    let minRssi: CGFloat = -100
    let maxRssi: CGFloat = -30
    let range = maxRssi - minRssi
    
    let normalized = (CGFloat(rssi) - minRssi) / range
    return height * (1.0 - normalized)
}
```

#### Canvas描画の主要関数

- `drawGrid(context: inout GraphicsContext, size: CGSize)`
- `drawNetworkCurve(network: WiFiNetwork, context: inout GraphicsContext, size: CGSize)`
- `drawPeakLabel(network: WiFiNetwork, context: inout GraphicsContext, size: CGSize)`
- `drawAxisLabels(context: inout GraphicsContext, size: CGSize)`

### 3. リスト表示

#### データフロー

1. ViewModelから`networks`を受け取る
1. 選択されたバンドでフィルタ
1. ソート設定に従って並び替え
1. `List` で表示

### 4. 設定の永続化

#### UserDefaults

```swift
@AppStorage("scanInterval") private var scanInterval: Double = 3.0
@AppStorage("showSSIDLabels") private var showSSIDLabels = true
@AppStorage("sortBy") private var sortBy = "signal"
```

-----

## エラーハンドリング

### 想定エラー

1. 位置情報権限が拒否された
1. Wi-Fi機能がオフ
1. スキャンタイムアウト
1. ネットワーク情報取得失敗

### エラー型

```swift
enum WiFiScanError: LocalizedError {
    case permissionDenied
    case wifiDisabled
    case scanFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .permissionDenied:
            return "位置情報の権限が必要です"
        case .wifiDisabled:
            return "Wi-Fiがオフになっています"
        case .scanFailed(let reason):
            return "スキャン失敗: \(reason)"
        }
    }
}
```

-----

## パフォーマンス最適化

### グラフ描画

- `Canvas` 使用で高速描画
- `.drawingGroup()` でMetal加速
- 不要な再描画を避ける

### スキャン

- 前回との差分のみ更新
- 古いデータ（30秒以上前）は削除

### メモリ管理

- ネットワーク数が多い場合は表示制限（上位50件など）

-----

## HIG準拠チェックリスト

### レイアウト

- ✅ タップターゲット44pt以上
- ✅ 推奨マージン16pt
- ✅ Safe Areaを考慮

### カラー

- ✅ システムカラー使用
- ✅ ダークモード完全対応
- ✅ 十分なコントラスト比

### タイポグラフィ

- ✅ San Franciscoフォント
- ✅ 適切なフォントウェイト

### インタラクション

- ✅ スムーズなアニメーション（0.2-0.3秒）

### アクセシビリティ

- ✅ VoiceOverラベル
- ✅ 十分な色コントラスト

-----

## プロジェクト構造

```
WiFiSpectrumAnalyzer/
├── App/
│   ├── WiFiSpectrumAnalyzerApp.swift
│   └── ContentView.swift
├── Models/
│   ├── WiFiNetwork.swift
│   ├── WiFiBand.swift
│   └── ChannelWidth.swift
├── ViewModels/
│   └── WiFiScannerViewModel.swift
├── Views/
│   ├── Graph/
│   │   ├── SpectrumGraphView.swift
│   │   ├── BandSelector.swift
│   │   └── NetworkCurveShape.swift
│   ├── List/
│   │   ├── NetworkListView.swift
│   │   └── NetworkListItem.swift
│   └── Settings/
│       └── SettingsView.swift
├── Services/
│   └── WiFiScanService.swift
├── Utilities/
│   ├── ChannelMapper.swift
│   ├── ColorGenerator.swift
│   └── GraphCalculations.swift
└── Resources/
    ├── Assets.xcassets
    └── Info.plist
```

-----

## 実装優先順位

### Phase 1: 基本機能（1-2日）

- [ ] プロジェクトセットアップ
- [ ] データモデル作成
- [ ] WiFiScanService実装い
- [ ] 簡易リスト表示
- [ ] 位置情報権限処理

### Phase 2: グラフ機能（2-3日）

- [ ] SpectrumGraphView実装
- [ ] グリッド描画
- [ ] ガウシアン曲線計算
- [ ] ネットワーク曲線描画
- [ ] SSIDラベル配置（山のてっぺん）
- [ ] 色生成ロジック

### Phase 3: UI完成（1-2日）

- [ ] タブバー実装
- [ ] バンド選択UI（Liquid UI）
- [ ] リスト表示の洗練
- [ ] 設定画面実装
- [ ] ダークモード対応

### Phase 4: 最適化・テスト（1日）

- [ ] パフォーマンスチューニング
- [ ] エラーハンドリング強化
- [ ] HIG準拠チェック
- [ ] 実機テスト

-----

## テスト項目

### ユニットテスト

- [ ] チャンネル → X座標変換
- [ ] RSSI → Y座標変換
- [ ] ガウシアン曲線計算
- [ ] 色生成の一意性
- [ ] ネットワークソート

### 統合テスト

- [ ] Wi-Fiスキャン動作
- [ ] 権限処理フロー
- [ ] エラーハンドリング
- [ ] データ永続化

### UIテスト

- [ ] タブ切り替え
- [ ] バンド切り替え
- [ ] グラフ表示
- [ ] リスト表示・ソート
- [ ] 設定変更

-----

## ビルド・実行手順

### 1. Xcodeプロジェクト作成

- iOS App
- Interface: SwiftUI
- Language: Swift
- Minimum Deployment: iOS 14.0

### 2. Info.plist設定

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>Wi-Fiネットワーク情報を取得するために位置情報が必要です</string>
```

### 3. Capabilities追加

- Signing & Capabilities → + Capability → Access WiFi Information

### 4. ビルド・実行

- **実機必須**（シミュレーターではWi-Fi情報取得不可）

-----

## 既知の制限事項

### iOS APIの制限

- チャンネル幅の取得が不完全な場合がある
- バックグラウンドスキャンは制限される
- 他ネットワークの詳細情報（トラフィック量など）は取得不可

### 対応策

- チャンネル幅: 取得できない場合はデフォルト20MHzを使用
- スキャン間隔: ユーザーが調整可能に
- 情報の限界: UIで明示的に説明

-----

## デリバラブル

完成時に提供するもの:

1. **ソースコード** - 上記構造に従ったSwiftプロジェクト
1. **README.md** - ビルド手順、使用方法
1. **スクリーンショット** - 各画面のキャプチャ
1. **テスト結果** - 実機での動作確認レポート

-----

## 参考資料

### Apple公式

- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [NEHotspotNetwork Documentation](https://developer.apple.com/documentation/networkextension/nehotspotnetwork)
- [Core Location Documentation](https://developer.apple.com/documentation/corelocation)
- [Canvas Documentation](https://developer.apple.com/documentation/swiftui/canvas)

### Wi-Fi規格

- **2.4GHz帯**: チャンネル1-14（日本）
- **5GHz帯**: チャンネル36-165（W52/W53/W56）
- **6GHz帯**: チャンネル1-233（Wi-Fi 6E）
- **チャンネル幅**: 20/40/80/160MHz

-----

## 注意事項

- **実機必須**: シミュレーターではWi-Fi情報取得不可
- **位置情報権限**: 必ず取得すること
- **HIG準拠**: Apple審査を通すため厳守
- **パフォーマンス**: グラフ描画の最適化重要
- **エラー処理**: ユーザーフレンドリーなメッセージ

-----

## 補足：主要な計算式

### ガウシアン曲線の詳細計算

```
各ネットワークについて、チャンネル範囲全体で曲線を計算:

for each x in xRange:
    distance = |x - centerChannel|
    sigma = channelWidth / 4.0
    amplitude = rssi
    y = amplitude * exp(-(distance^2) / (2 * sigma^2))
```

### 座標変換の詳細

**2.4GHz帯:**

- チャンネル1-14をグラフ幅に均等配分
- チャンネル1 = 0%位置、チャンネル14 = 100%位置

**5GHz帯:**

- チャンネル36-165を線形マッピング

**Y軸:**

- -100dBm = 下端（100%位置）
- -30dBm = 上端（0%位置）
- 線形補間

### ラベル重なり回避アルゴリズム

```
1. ネットワークを信号強度順にソート（強い順）
2. 強いネットワークから順にラベル配置
3. 既存ラベルと重なる場合:
   - 上下に15ptずつずらして再試行
   - 最大10回まで試行
   - それでも重なる場合はそのまま配置
```

-----

## コーディング規約

### 命名規則

- クラス・構造体: PascalCase（例: `WiFiNetwork`）
- 変数・関数: camelCase（例: `scanInterval`）
- 定数
