# TonexOneController ボード対応とGUI分析

## 📋 対応ボード一覧

このプロジェクトは**11種類の異なるハードウェアプラットフォーム**に対応しています。

### DIY/開発用プラットフォーム

1. **Waveshare 4.3B** - 800x480タッチスクリーンディスプレイ
2. **Waveshare 4.3 Dev** - 開発版（デュアルUSB、開発専用）
3. **Waveshare 3.5B** - 480x320タッチスクリーンディスプレイ
4. **Waveshare 3.5** (非B版) - 480x320タッチスクリーンディスプレイ
5. **Waveshare 1.69** - 240x280ポートレートディスプレイ（タッチあり/なし）
6. **Waveshare 1.9 Touch** - 320x170ランドスケープディスプレイ
7. **Waveshare Zero** - ディスプレイなし、最小/最安オプション
8. **JC3248W535** - 480x320タッチスクリーンディスプレイ
9. **Lilygo T-Display-S3** - 320x170ランドスケープディスプレイ
10. **M5Stack Atom S3R** - 128x128小型LCDディスプレイ
11. **Espressif DevKit-C** - ディスプレイなし

### 商用製品（Pirate Midi Polarシリーズ）

DIYボードと同じプラットフォーム実装を使用:
- **Polar Pico** - Waveshare 1.69プラットフォームを使用
- **Polar Mini** - Waveshare Zeroプラットフォームを使用
- **Polar Plus** - Waveshare 1.69プラットフォームを使用
- **Polar Max** - Waveshare 4.3Bプラットフォームを使用

---

## 🏗️ ボードサポートアーキテクチャ

### アーキテクチャの概要

ボードサポートは**コンパイル時プラットフォーム選択システム**とクリーンな**ハードウェア抽象化レイヤー**を使用して実装されています。

### 主要コンポーネント

#### 1. プラットフォーム抽象化レイヤー

**ファイル**: `source/main/platform_common.h`

すべてのプラットフォームが実装する必要がある共通インターフェース:

```c
void platform_init(i2c_master_bus_handle_t bus_handle, SemaphoreHandle_t I2CMutex, lv_disp_drv_t* pdisp_drv);
void platform_adjust_touch_coords(lv_coord_t* x, lv_coord_t* y);
void platform_adjust_display_flush_area(lv_area_t *area);
void platform_get_icon_coords(int16_t* dest, uint8_t max_entries);
const lv_font_t* platform_get_toast_font(void);
uint16_t platform_get_toast_padding(void);
lv_dir_t platform_adjust_gesture(lv_dir_t gesture);
```

#### 2. プラットフォーム実装ファイル

`source/main/` に配置:

- `platform_ws43.c` - Waveshare 4.3B/4.3Dev
- `platform_ws35b.c` - Waveshare 3.5B
- `platform_ws35.c` - Waveshare 3.5（非B版）
- `platform_ws169.c` - Waveshare 1.69（タッチあり/なし両対応）
- `platform_ws19t.c` - Waveshare 1.9 Touch
- `platform_wszero.c` - Waveshare Zero
- `platform_jc3248w.c` - JC3248W535
- `platform_lgtdisps3.c` - Lilygo T-Display-S3
- `platform_m5atoms3r.c` - M5Stack Atom S3R
- `platform_devkitc.c` - Espressif DevKit-C

各ファイルには、プラットフォーム固有の初期化コード、ディスプレイ設定、タッチコントローラー設定、ハードウェア固有の調整が含まれています。

#### 3. 設定システム

**Kconfig**: `source/main/Kconfig.projbuild`
- すべてのプラットフォーム選択肢と設定オプションを定義
- menuconfigシステムによるプラットフォーム選択
- 機能フラグ（HAS_DISPLAY、HAS_TOUCH、DISPLAY_FULL_UIなど）

**SDKコンフィグファイル**: `source/sdkconfig.*`
- 23種類の異なるボード/バリアント組み合わせ用sdkconfigファイル
- 例:
  - `sdkconfig.ws43B` - Waveshare 4.3B
  - `sdkconfig.ws35b` - Waveshare 3.5B
  - `sdkconfig.pirate43B` - Pirate Midi Polar Max
  - `sdkconfig.piratezero` - Pirate Midi Polar Mini
  - `sdkconfig.m5atoms3r` - M5Stack Atom S3R

#### 4. ハードウェアピン定義

**ファイル**: `source/main/main.h`

各プラットフォーム用の `#if CONFIG_TONEX_CONTROLLER_HARDWARE_PLATFORM_*` ブロックを含む:

- I2Cバス設定
- GPIOピン割り当て
- ディスプレイデータピン
- タッチコントローラーピン
- フットスイッチピン
- MIDI UARTピン
- LEDピン
- SDカードピン

#### 5. ビルドシステム統合

**ファイル**: `source/main/CMakeLists.txt`

- すべてのプラットフォーム実装ファイルをすべてのビルドにコンパイル
- プラットフォームに基づく条件付きUIアセット組み込み:
  - `ui_generated_800x480land/` - 4.3Bディスプレイ用
  - `ui_generated_480x320land/` - 3.5B/3.5/JC3248Wディスプレイ用
  - `ui_generated_280x240land/` - 1.69ランドスケープ用
  - `ui_generated_240x280port/` - 1.69ポートレート用
  - `ui_generated_320x170land/` - 1.9 Touch/Lilygo用
  - `ui_generated_128x128/` - M5Stack Atom S3R用

#### 6. ハードウェアコンポーネントドライバー

I/O拡張器とLEDコントローラー用のカスタムドライバー:

- **CH422G** - I2C GPIOエクスパンダー（Waveshare 4.3Bで使用）
  - ファイル: `CH422G.c/h`
  - フットスイッチ、タッチリセット、LCD制御用の追加GPIOピンを提供

- **SX1509** - I2C GPIOエクスパンダー
  - ファイル: `SX1509.c/h`

- **LP5562** - I2C LEDドライバー
  - ファイル: `LP5562.c/h`

#### 7. ディスプレイ&タッチコントローラーサポート

`source/components/` 内のコンポーネント:

- `esp_lcd_touch_cst328/` - CST328タッチコントローラー
- `esp_lcd_touch_ft6336/` - FT6336タッチコントローラー
- `espressif__esp_lcd_gc9107/` - GC9107ディスプレイドライバー
- ESP-IDFフレームワーク経由でカスタムタッチコントローラーを統合

### プラットフォーム選択フロー

1. **ビルド時**: 開発者がsdkconfigファイルまたはmenuconfigでプラットフォームを選択
2. **コンパイル**: CMakeがプラットフォーム設定に基づいて適切なUIアセットを含める
3. **条件付きコンパイル**: 各platform_*.cファイルが `#if CONFIG_TONEX_CONTROLLER_HARDWARE_PLATFORM_*` を使用して関連コードのみをコンパイル
4. **実行時**: `main.c` が `platform_init()` を呼び出し、正しいプラットフォーム実装に解決
5. **ハードウェア初期化**: プラットフォーム固有のコードがディスプレイ、タッチコントローラー、GPIO、I2Cデバイスを初期化

### ディスプレイカテゴリー

- **フルUI**（800x480、480x320）: 高度なグラフィックス、アンプスキン、タッチスクリーン
- **小型UI**（240x280、320x170）: プリセット名/番号表示
- **超小型UI**（128x128）: 最小限の表示
- **ディスプレイなし**（Zero、DevKit-C）: フットスイッチ/MIDIのみ

### 共通ハードウェア

- すべてESP32-S3マイクロコントローラーベース
- ESP-IDF 5.4.1開発フレームワーク
- FreeRTOSオペレーティングシステム
- LVGLグラフィックスライブラリ
- Tonexペダル制御用USBホスト機能
- Bluetooth/WiFiサポート

---

## 🔧 新しいボードを追加する手順

### 必要な作業

#### ステップ 1: プラットフォーム実装ファイルの作成

`source/main/platform_newboard.c` を作成し、以下の関数を実装:

```c
void platform_init(i2c_master_bus_handle_t bus_handle,
                   SemaphoreHandle_t I2CMutex,
                   lv_disp_drv_t* pdisp_drv) {
    // ハードウェア初期化
    // - ディスプレイドライバー初期化
    // - タッチコントローラー設定
    // - GPIO設定
    // - I2Cデバイス初期化
}

void platform_adjust_touch_coords(lv_coord_t* x, lv_coord_t* y) {
    // タッチ座標の調整/キャリブレーション
}

void platform_adjust_display_flush_area(lv_area_t *area) {
    // ディスプレイフラッシュ領域の調整
}

void platform_get_icon_coords(int16_t* dest, uint8_t max_entries) {
    // UIアイコンの配置座標を返す
}

const lv_font_t* platform_get_toast_font(void) {
    // トースト通知用フォントを返す
}

uint16_t platform_get_toast_padding(void) {
    // トーストパディングを返す
}

lv_dir_t platform_adjust_gesture(lv_dir_t gesture) {
    // ジェスチャー方向の調整（必要に応じて）
}
```

#### ステップ 2: ピン定義の追加

`source/main/main.h` に新しいボード用の設定を追加:

```c
#elif CONFIG_TONEX_CONTROLLER_HARDWARE_PLATFORM_NEWBOARD

// I2C設定
#define I2C_MASTER_SCL_IO           GPIO_NUM_X
#define I2C_MASTER_SDA_IO           GPIO_NUM_X
#define I2C_MASTER_FREQ_HZ          400000

// ディスプレイピン
#define DISPLAY_PIN_NUM_MOSI        GPIO_NUM_X
#define DISPLAY_PIN_NUM_CLK         GPIO_NUM_X
#define DISPLAY_PIN_NUM_CS          GPIO_NUM_X
#define DISPLAY_PIN_NUM_DC          GPIO_NUM_X
#define DISPLAY_PIN_NUM_RST         GPIO_NUM_X
#define DISPLAY_PIN_NUM_BCKL        GPIO_NUM_X

// タッチコントローラーピン
#define TOUCH_PIN_NUM_INT           GPIO_NUM_X
#define TOUCH_PIN_NUM_RST           GPIO_NUM_X

// フットスイッチピン
#define FOOTSWITCH_BANK_DOWN_PIN    GPIO_NUM_X
#define FOOTSWITCH_BANK_UP_PIN      GPIO_NUM_X
#define FOOTSWITCH_PRESET_DOWN_PIN  GPIO_NUM_X
#define FOOTSWITCH_PRESET_UP_PIN    GPIO_NUM_X

// MIDI UART設定
#define UART_NUM_MIDI               UART_NUM_X
#define UART_PIN_MIDI_TX            GPIO_NUM_X
#define UART_PIN_MIDI_RX            GPIO_NUM_X

// その他のピン定義...
#endif
```

#### ステップ 3: Kconfig設定の追加

`source/main/Kconfig.projbuild` に新しいオプションを追加:

```kconfig
config TONEX_CONTROLLER_HARDWARE_PLATFORM_NEWBOARD
    bool "New Board Name"
    help
        Select this for New Board hardware.

        Features:
        - Display: WxH resolution
        - Touch: Yes/No
        - Connectivity: USB/Bluetooth/WiFi
```

#### ステップ 4: sdkconfig設定ファイルの作成

既存のsdkconfigをテンプレートとして `source/sdkconfig.newboard` を作成:

```bash
# プラットフォーム選択
CONFIG_TONEX_CONTROLLER_HARDWARE_PLATFORM_NEWBOARD=y

# ディスプレイ設定
CONFIG_TONEX_CONTROLLER_HAS_DISPLAY=y
CONFIG_TONEX_CONTROLLER_HAS_TOUCH=y
CONFIG_TONEX_CONTROLLER_DISPLAY_FULL_UI=y

# ディスプレイ解像度
CONFIG_TONEX_CONTROLLER_DISPLAY_WIDTH=480
CONFIG_TONEX_CONTROLLER_DISPLAY_HEIGHT=320

# その他の設定...
```

#### ステップ 5: UI生成コードの準備

ディスプレイサイズに応じて:

**オプションA**: 既存のUIを使用（解像度が一致する場合）
- 既存の `ui_generated_*` ディレクトリを再利用

**オプションB**: 新しいUIを作成（新しい解像度の場合）

1. 新しいディレクトリを作成: `ui_design_WxH/`
2. EEZ Studioで新しいプロジェクトを作成
3. UIをデザイン（スクリーン、ウィジェット、レイアウト）
4. Cコードにエクスポート → `source/main/ui_generated_WxH/`

#### ステップ 6: ビルドシステムの統合

`source/main/CMakeLists.txt` に条件付きコンパイルを追加:

```cmake
# 新しいボード用のUIファイル
if(CONFIG_TONEX_CONTROLLER_HARDWARE_PLATFORM_NEWBOARD)
    set(UI_DIR "ui_generated_480x320land")  # または適切なUIディレクトリ
endif()
```

#### ステップ 7: ディスプレイ/タッチドライバーの追加

新しいディスプレイコントローラーやタッチICを使用する場合:

1. `source/components/` に新しいドライバーディレクトリを作成
2. ESP-IDFコンポーネントとして実装
3. `platform_newboard.c` から初期化

#### ステップ 8: ビルドとテスト

```bash
# sdkconfigを選択してビルド
cd source
idf.py -DSDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.newboard" build

# フラッシュ
idf.py flash monitor
```

#### ステップ 9: キャリブレーションと調整

- タッチ座標のキャリブレーション（`platform_adjust_touch_coords`）
- ディスプレイ向きの確認/調整
- カラーフォーマットの確認
- パフォーマンスの最適化（DMA、フレームバッファ設定）

### 必要な知識/スキル

- **C言語**: 組み込みシステム開発
- **ESP-IDF**: Espressifのフレームワーク
- **LVGL**: グラフィックスライブラリの基礎
- **ハードウェア**: SPI/I2C通信、GPIOピンマッピング
- **データシート**: ディスプレイコントローラー、タッチICの仕様書

---

## 🎨 GUI構築とカスタマイズ

### GUI技術スタック

- **GUIライブラリ**: LVGL (Light and Versatile Graphics Library) v8.x
- **デザインツール**: EEZ Studio（ビジュアルUIデザイナー）
- **プラットフォーム**: ESP-IDF 5.5.1（Espressif IoT Development Framework）
- **ハードウェア**: ESP32-S3マイクロコントローラー
- **言語**: C
- **RTOS**: FreeRTOS

### ディレクトリ構造

#### UIデザインプロジェクト（ソース）

```
/home/user/TonexOneController/
├── ui_design_128x128/          # 128x128ディスプレイ（M5 Atom S3R）
├── ui_design_240x280port/      # 240x280ポートレート（Waveshare 1.69"）
├── ui_design_280x240land/      # 280x240ランドスケープ（Waveshare 1.69"回転）
├── ui_design_320x170land/      # 320x170ランドスケープ（LilyGo、Waveshare 1.9"）
├── ui_design_480x320land/      # 480x320ランドスケープ（Waveshare 3.5B、JC3248W）
└── ui_design_800x480land/      # 800x480ランドスケープ（Waveshare 4.3B）

各ディレクトリの構成:
├── Tonex_Controller_*.eez-project     # EEZ Studioプロジェクトファイル
├── Tonex_Controller_*.eez-project-ui-state  # UI状態
├── assets/                            # UI用PNG画像
└── src/ui/                           # 追加UIソース
```

#### 生成されたUIコード（ビルド）

```
/home/user/TonexOneController/source/main/
├── ui_generated_128x128/
├── ui_generated_240x280port/
├── ui_generated_280x240land/
├── ui_generated_320x170land/
├── ui_generated_480x320land/
└── ui_generated_800x480land/

各ディレクトリの生成ファイル:
├── ui.c / ui.h                  # メインUI初期化
├── screens.c / screens.h        # スクリーン定義
├── images.c / images.h          # 画像アセット
├── styles.c / styles.h          # LVGLスタイル
├── actions.h                    # アクション/イベントハンドラ
├── fonts.h                      # フォント宣言
└── ui_image_*.c                 # 個別画像ファイル
```

### GUIスクリーン構成

#### Screen1（メインスクリーン）

- トップパネル: USB/WiFi/BT状態、プロジェクト見出し
- スキン画像表示（カスタマイズ可能なアンプ/ペダルスキン）
- プリセット詳細テキストエリア
- バンクとBPMインジケーター
- エフェクトアイコン（ゲート、コンプ、アンプ、キャブ、EQ、モジュレーション、ディレイ、リバーブ）
- ナビゲーション矢印とキーボード（編集用）
- 設定アイコン

#### 設定スクリーン

タブビューで複数のエフェクトカテゴリー:
- Gateタブ
- Compressorタブ
- Ampタブ
- EQタブ
- Modulationタブ
- Delayタブ
- Reverbタブ
- Globalタブ

### コンポーネントタイプ

- ラベル（プリセット情報、状態、値）
- 画像（アイコン、スキン、状態インジケーター）
- スライダー（パラメーター制御）
- スイッチ（オン/オフトグル）
- ドロップダウン（モード選択）
- テキストエリア（プリセット説明）
- キーボード（テキスト入力）
- タブビュー（設定の整理）

### ビルドプロセス

#### コンパイルフロー

1. **プラットフォーム選択**: Kconfig経由でハードウェアプラットフォームを選択（`source/main/Kconfig.projbuild`）
2. **CMake設定**: `source/main/CMakeLists.txt` がプラットフォームに基づいて正しいUIファイルを条件付きで含める
3. **UIコード生成**: EEZ Studioプロジェクト → Cコード（事前生成済み、リポジトリにチェックイン済み）
4. **LVGL統合**: 生成されたコードがLVGL APIを使用
5. **プラットフォーム初期化**: プラットフォーム固有ファイル（`platform_*.c`）がディスプレイドライバーを初期化
6. **ディスプレイタスク**: `display.c` がLVGLレンダリングとタッチ入力を管理

#### ビルド設定

- **sdkconfigファイル**: プラットフォーム固有の設定（例: `sdkconfig.ws43B`、`sdkconfig.ws35b`）
- **パーティションテーブル**: 異なるボードサイズ用のフラッシュメモリレイアウト
- **スキン画像**: アンプ/ペダルスキン用のプリコンパイル済みバイナリファイル

---

## 🔧 カスタマイズ方法

### 1. 画面サイズのカスタマイズ

新しい解像度を追加する場合:

1. 新しいディレクトリを作成: `ui_design_WIDTHxHEIGHT/`
2. EEZ StudioでUIをデザイン
3. Cコードにエクスポート → `source/main/ui_generated_WIDTHxHEIGHT/`
4. `source/main/CMakeLists.txt` に条件付きコンパイルを追加
5. 必要に応じてKconfigオプションを追加
6. プラットフォーム初期化ファイル `platform_*.c` を作成

### 2. ビジュアルカスタマイズ

#### アンプ/ペダルスキン

- **ソース画像**: `/skins_png/`（PNG形式）
- **コンパイル済み**: `/source/skin_images/`（バイナリ形式）
- **保存場所**: カスタムフラッシュパーティション
- **利用可能**: 100種類以上の異なるアンプ/ペダルスキン
- **選択方法**: タッチスクリーンで選択可能

#### 色/テーマ

- LVGLテーマシステム（カスタムカラーのデフォルトテーマ）
- ダークバックグラウンド（#1f1f1f）
- EEZ Studio経由でカスタムカラーパレット

#### フォント

- 複数のMontserratフォントサイズ（20、24、30、34、36、40、42、48pt）
- `sdkconfig.defaults` で設定

### 3. レイアウトカスタマイズ

#### EEZ Studio使用

ビジュアルエディターでLVGL UIを編集:
- ドラッグ&ドロップでウィジェット配置
- プロパティエディター
- イベント/アクション設定
- Cコードへのエクスポート

#### 画面回転

- 180度回転オプション
- ポートレート/ランドスケープ向き
- プラットフォーム固有（`CONFIG_TONEX_CONTROLLER_SCREEN_ROTATION_DEFAULT_180`）

### 4. 機能トグル

```bash
# Kconfigオプション
CONFIG_TONEX_CONTROLLER_HAS_TOUCH          # タッチスクリーンサポート
CONFIG_TONEX_CONTROLLER_SHOW_BPM_INDICATOR # BPMアニメーション
CONFIG_TONEX_CONTROLLER_WAVESHARE_169_LANDSCAPE # 画面向き
```

### 5. LVGL設定

`sdkconfig.defaults` 経由:

- メモリ管理（カスタムアロケーター、SPIRAM）
- 有効化フォント
- ウィジェット選択（使用しないウィジェットを無効化してスペース節約）
- ファイルシステムサポート（PNG読み込み用POSIX）
- パフォーマンス最適化（IRAM使用）

### 6. タッチスクリーン設定

- 複数のタッチドライバーサポート（GT911、CST816S、CST328、FT6336）
- 設定可能な感度
- ジェスチャーサポート（プリセットナビゲーション用スワイプ）

### 7. ディスプレイドライバーカスタマイズ

プラットフォーム固有ファイルが処理:

- LCD初期化シーケンス
- カラーフォーマット（RGB565、RGB888）
- バッファ設定（シングル/ダブルフレームバッファ）
- SPI/RGBパラレルインターフェース
- バックライト制御
- DMA転送最適化

---

## 📝 実際の作業手順

### 既存UIの修正

1. `.eez-project` ファイルをEEZ Studioで開く
2. ウィジェット、レイアウト、色などを編集
3. Cコードにエクスポート/再生成
4. ファームウェアをリビルド

```bash
cd source
idf.py build
idf.py flash monitor
```

### カスタムスキンの追加

1. `/skins_png/` にPNG画像を追加
2. ビルドプロセスでバイナリ形式に変換
3. カスタムパーティションにフラッシュ

### 色/テーマの調整

以下のいずれかの方法:
- EEZ Studioで編集
- 生成された `styles.c` ファイルを修正
- コード内でLVGLテーマAPIを使用

---

## 📚 重要ファイル一覧

### GUIデザイン関連

- **デザイン**: `ui_design_*/Tonex_Controller_*.eez-project`
- **生成されたUI**: `source/main/ui_generated_*/`
- **ディスプレイドライバー**: `source/main/display.c`, `source/main/display.h`

### プラットフォーム関連

- **プラットフォーム初期化**: `source/main/platform_*.c`
- **共通インターフェース**: `source/main/platform_common.h`
- **ピン定義**: `source/main/main.h`

### 設定関連

- **Kconfig**: `source/main/Kconfig.projbuild`
- **sdkconfig**: `source/sdkconfig.*`
- **ビルド統合**: `source/main/CMakeLists.txt`

### ハードウェアドライバー

- **CH422G**: `source/main/CH422G.c/h` - I2C GPIOエクスパンダー
- **SX1509**: `source/main/SX1509.c/h` - I2C GPIOエクスパンダー
- **LP5562**: `source/main/LP5562.c/h` - I2C LEDドライバー
- **タッチドライバー**: `source/components/esp_lcd_touch_*/`

---

## ✨ アーキテクチャの強み

このプロジェクトのアーキテクチャは、組み込みシステム設計の優れた例です:

### 設計の特徴

✅ **クリーンなハードウェア抽象化レイヤー**
- プラットフォームの違いを分離
- すべてのプラットフォームが共通のアプリケーションコードを共有

✅ **コンパイル時の選択**
- ランタイムオーバーヘッドなし
- 各ビルドに必要なコードのみ含まれる

✅ **UIとロジックの分離**
- UIデザイン（EEZ Studio）
- ビジネスロジック（Cコード）
- ハードウェア抽象化（プラットフォームファイル）

✅ **拡張性**
- 新しいボードの追加が容易
- 既存のプラットフォームファイルをコピーして修正
- ピン定義を変更してビルド

✅ **保守性**
- よく文書化されている（各プラットフォーム用のMarkdownファイル）
- 一貫した命名規則
- モジュラーな構造

✅ **マルチプラットフォームサポート**
- 9種類以上のハードウェアプラットフォームを単一のコードベースでサポート
- ディスプレイサイズ: 128x128から800x480まで
- タッチあり/なし両対応

---

## 🚀 まとめ

TonexOneControllerは、ESP32-S3ベースの音楽エフェクトペダルコントローラーで、優れた設計により:

- **11種類の異なるハードウェア**に対応
- **LVGLベースのリッチなGUI**を提供
- **EEZ Studio**による視覚的なUI設計が可能
- **クリーンなハードウェア抽象化**により新しいボードの追加が容易
- **完全なカスタマイズ性**（スキン、色、レイアウト、機能）

新しいボードを追加する場合は、既存のプラットフォーム実装をテンプレートとして使用し、ハードウェア固有の部分（ピン定義、ディスプレイ/タッチ初期化）を修正することで、比較的簡単に対応できる設計になっています。
