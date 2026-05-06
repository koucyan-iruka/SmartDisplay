# K SmartDisplay

iPad などのタブレットを家庭用スマートディスプレイとして使うための、ブラウザで動く Web アプリです。  
カレンダー・時計・天気・ニュースをまとめて表示します。

## スクリーンショット

| メイン画面 | ニュース画面 |
|---|---|
| カレンダー・時計・天気を一画面に表示 | NHK NEWS WEB の最新記事を表示 |

## 機能

- **日めくりカレンダー** — 西暦・和暦（令和/平成/昭和）・曜日・祝日名を表示
- **時計** — 秒単位でリアルタイム更新
- **天気** — OpenWeatherMap API を使って現在の気温・天気・体感温度・湿度・風速を表示
- **ニュース** — NHK NEWS WEB（または任意の RSS）をスライド表示
- **ダークモード** — 自動（18〜6 時）・常にライト・常にダークを切替可能
- **プリセット都市** — 札幌〜那覇の 10 都市をワンタップで選択
- **GPS 位置情報** — 現在地の天気を自動取得
- **イースターエッグ** — クリスマス・元日に効果音が鳴る

## 動作環境

- モダンブラウザ（Chrome、Safari、Firefox など）
- iPad 2（iOS 9 / 1024×768）以降でも動作するよう設計

## セットアップ

### 1. リポジトリを取得

```bash
git clone https://github.com/koucyan-iruka/SmartDisplay.git
cd SmartDisplay
```

### 2. ファイルをサーバーに配置（またはローカルで開く）

ビルド不要です。`index.html` をブラウザで直接開くか、任意の Web サーバーに配置してください。

```bash
# Python 3 の場合
python3 -m http.server 8080
# → http://localhost:8080 をブラウザで開く
```

### 3. OpenWeatherMap API キーを取得

1. [OpenWeatherMap](https://openweathermap.org/api) に登録して無料の API キーを取得
2. 画面右上の ⚙ ボタンから設定を開く
3. API キーと表示したい地点（緯度・経度）を入力して保存

設定は `localStorage` に保存されるため、次回以降は自動で読み込まれます。

## ファイル構成

```
SmartDisplay/
├── index.html          # メイン画面（カレンダー・時計・天気）
├── news.html           # ニュース画面
├── icon.png            # ファビコン
├── fonts/
│   ├── Geom.ttf            # 数字用フォント
│   ├── NotoSans-Regular.ttf
│   └── BIZUDPMincho-Regular.ttf
├── icons/              # 天気アイコン（PNG）
│   ├── sunny.png
│   ├── cloudy.png
│   ├── rain.png
│   └── ...
└── sounds/
    ├── happynewyear.mp3
    └── merryxmas.mp3
```

## 設定項目

### メイン画面（⚙ ボタン）

| 項目 | 説明 |
|---|---|
| OpenWeatherMap API Key | 天気取得に必要な API キー |
| プリセット | 主要 10 都市から緯度・経度を自動入力 |
| 緯度・経度 | 天気を表示したい地点の座標 |
| ダークモード | 自動 / 常にライト / 常にダーク |

### ニュース画面（⚙ ボタン）

| 項目 | 説明 |
|---|---|
| RSS URL | 取得する RSS フィード（デフォルト: NHK NEWS WEB） |
| カード切替間隔 | ニュースカードのスライド間隔（5〜120 秒） |
| RSS 更新間隔 | フィードを再取得する間隔（5〜60 分） |
| 表示モード | ライト / ダーク / 自動 |

## 使用 API・外部サービス

| サービス | 用途 |
|---|---|
| [OpenWeatherMap](https://openweathermap.org/api) | 天気情報（要 API キー） |
| [holidays-jp.github.io](https://holidays-jp.github.io/) | 日本の祝日データ |
| NHK NEWS WEB RSS | ニュースフィード（デフォルト） |

## ライセンス

このリポジトリにはライセンスファイルがありません。ご利用の際はリポジトリオーナーにご確認ください。
