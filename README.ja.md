# ESP32-C5 Wi-Fi SDR（2.4 GHz / 5 GHz）

[English](README.md) | **日本語**

ESP32-C5 の内蔵 Wi-Fi 6 デュアルバンド無線を SDR として使い、2.4 GHz 帯と 5 GHz 帯の
スペクトラム・ウォーターフォール・パケットのバーストを PC 上で表示するアプリです。
ESP32-S3 でも動きます（2.4 GHz 帯のみ。[対応チップ](#対応チップ)を参照）。

- ファームウェア: [ESPARGOS/esp-sdr](https://github.com/ESPARGOS/esp-sdr)（GPL-3.0）の公式ビルド済みイメージ
- PC アプリ: Python（PySide6 + PySide6-Fluent-Widgets + pyqtgraph。旧版は tkinter + matplotlib）。このリポジトリのコード
- プロトコルと実装は [ESPARGOS/esp-sdr](https://github.com/ESPARGOS/esp-sdr) を参考にしています（[謝辞](#謝辞)）

## スクリーンショット

**ライブモード（2.4 GHz、ch6）**: スペクトラム（ピークホールドと平均）、ウォーターフォール、1 回の取得内の受信電力の時間変化

![ライブモード 2.4 GHz](docs/screenshot_live_2.4ghz.png)

**バンドスイープ（5 GHz、5150–5895 MHz）**: 帯域全体のスペクトラムと、20 MHz チャンネルごとの活動量と検出率

![バンドスイープ 5 GHz](docs/screenshot_sweep_5ghz.png)

## かんたんスタート

**必要なもの**: ESP32-C5 または ESP32-S3 の開発ボード（フラッシュ 2 MB 以上）、USB ケーブル、Python 3.10 以上の PC
（C5 は Windows、S3 は macOS で動作確認済み）

1. **ライブラリを入れる**（初回のみ）
   ```powershell
   pip install -r requirements.txt
   ```
2. **ボードをつなぐ**: ボードの「USB」端子（ネイティブ USB）を PC につなぎ、デバイスマネージャーなどで COM 番号を確認します。
   **COM 番号は PC によって異なります**（同じ PC でも、つなぐ USB ポートで変わることがあります）。この README の `COM6` / `COM7` は例なので、自分の PC で表示された番号を使ってください。
   macOS では `/dev/cu.usbmodem101` のような名前です（`ls /dev/cu.usbmodem*` で確認できます）。
3. **ファームウェアを書き込む**（初回のみ）: 公式イメージを自動でダウンロードし、SHA-256 を確認してから書き込みます。
   ```powershell
   python flash_c5.py COM7      # COM7 は自分のポートに置き換える
   python flash_c5.py COM7 --chip esp32s3   # ESP32-S3 の場合
   ```
   ボードに入っているプログラムは上書きされます。チップが `--chip` の指定と違うときは、esptool が書き込まずに停止します。
4. **起動する**: ポートは自動で見つけます。`run_sdr.bat` をダブルクリックしても起動できます。
   ```powershell
   python sdr_fluent.py
   ```

**基本の操作**
- 上部の「ライブ」で 1 つの周波数を、「バンドスイープ」で 2.4 GHz 帯や 5 GHz 帯の全体を表示します
- 右のパネルで中心周波数・チャンネル・ゲインなどを変えます
- グラフを **クリック** するとマーカーを置き、**ダブルクリック** するとその周波数に同調し、**右クリック** するとマーカーを消します
- 「I/Q 保存」で受信データを `recordings/` に保存します
- 左下の **設定** → 「言語」で日本語と英語をその場で切り替えられます（選んだ言語は次回も使われます）

うまくいかないとき: 「ESP-SDR を実行中のデバイスが見つかりません」と出たら、手順 3 の書き込みが済んでいるか、
ポートを `python sdr_fluent.py COM7` のように指定して試してください。

## 構成

| ファイル | 内容 |
| --- | --- |
| `sdr_fluent.py` | **GUI アプリ（WinUI 3 / Fluent Design 風）**。PySide6 + PySide6-Fluent-Widgets + pyqtgraph |
| `sdr_app.py` | 旧 GUI（tkinter + matplotlib）。追加ライブラリなしで動く版 |
| `sdr_core.py` | 受信スレッドと信号処理（両 GUI で共通） |
| `espsdr.py` | ESP-SDR シリアルプロトコルのドライバ（`INFO` / `FREQ` / `GAIN` / `BANDWIDTH` / `CAP16` など） |
| `i18n.py` | 表示言語（日本語 / 英語）の翻訳表と切り替え（両 GUI で共通） |
| `wifi_channels.py` | 2.4 / 5 GHz の Wi-Fi チャンネル表（20/40/80/160 MHz、U-NII-1〜4） |
| `flash_c5.py` | ESP32-C5 / ESP32-S3 にファームウェアを書き込むスクリプト（SHA-256 検証つき） |
| `run_sdr.bat` / `run_sdr_classic.bat` | Fluent 版 / 旧版の起動用 |
| `firmware/` | ファームウェアイメージ（`flash_c5.py` が公式サイトからダウンロード。リポジトリには含めません） |
| `recordings/` | 「I/Q 保存」で保存した I/Q データ（リポジトリには含めません） |

### Fluent 版の画面

- 左のナビゲーション: **スペクトラム** / **デバイス**（接続情報・ログ・保存フォルダ）/ **設定**（言語、ライト・ダーク・システムのテーマ、滝表示の配色）
- 上部: ライブ / バンドスイープの切り替え、ポート選択、接続、一時停止、I/Q 保存
- 統計カード: 中心周波数・取得レート・RMS・クリップ・ゲイン（スイープ時はバンド・1 スイープの時間・回数）
- 右パネル: 周波数 / 受信 / ゲイン / 表示の設定カード
- グラフは横方向にドラッグで移動、ホイールで拡大
- **クリック**: マーカーを置き、その周波数・チャンネル・平均レベル・ピーク（dBFS）を表示（受信に合わせて更新。マーカーはドラッグで移動）
- **ダブルクリック**: その周波数に同調（平均・ピークはリセット）／ **右クリック**: マーカーを消す

## 対応チップ

| | ESP32-C5 | ESP32-S3 |
| --- | --- | --- |
| バンド | 2.4 GHz と 5 GHz | 2.4 GHz |
| サンプルレート | 80/40/20/10/8/4 MS/s | 80/40/16 MS/s |
| アナログ帯域 | 11〜48 MHz | 13〜69 MHz |
| アプリの同調範囲 | 100〜6000 MHz | 1850〜2750 MHz |
| 書き込みコマンド | `flash_c5.py PORT` | `flash_c5.py PORT --chip esp32s3` |

アプリは接続したボードにチップの種類（`INFO`）と対応範囲（`LIMITS?`）を問い合わせ、使える設定だけを表示します。
ファームウェアは 100〜6000 MHz の周波数を受け付けますが、S3 が実際に受信できるのは 2.4 GHz 付近だけなので
（[実測範囲](https://github.com/ESPARGOS/esp-sdr/blob/main/docs/rx-controls.md#measured-reception-range)）、アプリで同調範囲を制限しています。

## 使い方（コマンドの詳細）

以下の `COM6` / `COM7` は、自分の COM 番号に置き換えてください（番号は PC によって異なります）。

```powershell
pip install -r requirements.txt     # 初回のみ
python flash_c5.py COM6             # 初回のみ: ファームウェアをダウンロードして書き込み（ESP32-C5）
python flash_c5.py COM6 --chip esp32s3  # ESP32-S3 の場合
python sdr_fluent.py                # 起動（ポートは自動検出）。run_sdr.bat でも可
python sdr_fluent.py --light        # ライトテーマで起動
python sdr_fluent.py --lang en      # 英語で起動（ja / en。指定しなければ前回の言語、初回は OS の言語）
python sdr_app.py                   # 旧 GUI（tkinter）
python sdr_app.py COM7 --freq 5180  # ポートと周波数を指定
python sdr_app.py COM7 --sweep 5    # 5 GHz 帯スイープで起動（--sweep 2.4 も可）
python sdr_app.py --samples 2048    # 1 回の取得サンプル数（既定 4096）
# --freq / --sweep / --samples / --lang は両方の GUI で使えます
```

ボードの **「USB」端子（ネイティブ USB Serial/JTAG）** での接続を推奨します。
「UART」端子（CH343、2 Mbaud）でも動きますが、転送速度が約半分になります。

| 接続 | 実効転送速度 | 更新レート（8192 サンプル） |
| --- | --- | --- |
| ネイティブ USB | 256 kB/s | 約 15 回/秒（4096: 28 回/秒、2048: 52 回/秒） |
| UART / CH343 | 133 kB/s | 約 8 回/秒 |

ネイティブ USB は PC 側が DTR をオンにしないとデータを送らないため、`espsdr.py` は Espressif の
USB（VID 0x303A）のときだけ DTR をオンにします（RTS はオフのままなので、ボードはリセットされません）。

## 機能

**ライブモード**（中心周波数固定）
- スペクトラム（平均とピークホールド）、ウォーターフォール
- 1 回の取得内の受信電力の時間変化（Wi-Fi パケットのバーストが見える）
- Wi-Fi チャンネルの帯表示と、選んだチャンネル幅（20/40/80/160 MHz）のハイライト
- スペクトラムやウォーターフォールをクリックするとマーカーでレベルを表示、ダブルクリックでその周波数へ同調（旧 GUI はクリックで同調）
- サンプルレート 80/40/20/10/8/4 MS/s、FFT 256〜2048、アナログ帯域 11〜48 MHz（ESP32-C5 の場合。S3 は[対応チップ](#対応チップ)を参照）
- AGC と手動ゲイン（C5 は 0〜83。範囲はボードから取得）、DC 除去、LO オフセット
- I/Q 保存（`.npy`、GNU Radio / inspectrum で読める `.cfile`、メタデータ `.json`）

**バンドスイープモード**（帯域全体）
- 2.4 GHz（2400–2500 MHz）: 7 ステップ、約 0.5 秒/スイープ
- 5 GHz（5150–5895 MHz、ch36–177）: 39 ステップ、約 1.6 秒/スイープ（USB・4096 サンプル時。UART では約 2.7 秒）
- 20 MHz チャンネルごとの活動量（ピーク − ノイズフロア）と検出率 %

## 実機で確認した特性と注意点

- **更新レート**: 処理時間のほぼすべてがシリアル転送です（PC 側の FFT は 0.1 ms）。ネイティブ USB でも 256 kB/s が上限です。
- **観測は「間欠的なスナップショット」**: 1 回の取得は 80 MS/s × 8192 サンプル ≈ 100 µs。
  取得と取得の間は受信していないため、すべてのパケットが写るわけではありません（ピークホールドで補えます）。
- **通過帯域**: 平坦なのは中心 ±22 MHz 程度。80 MS/s でも両端はロールオフします。
  80 MHz と 160 MHz のチャンネルは一度に全幅を見られません（スイープを使ってください）。
- **5 GHz の LO 漏れ**: 5.45 GHz 以上では LO 周辺 ±5 MHz に局部発振器の漏れ（すそ）が出ます。
  スイープでは LO から 10〜20 MHz 離れた区間だけをつなぎ合わせて、これを避けています。
  ライブで見たいチャンネルが LO と重なるときは「LO オフセット」を ±12 / ±16 MHz にしてください。
- **スイープ中のゲイン**: AGC はステップごとにゲインを変えてしまい、段差になるため、スイープ中は
  常に手動ゲイン（初期値 60。実測でノイズフロアが見え、飽和しにくい値）を使います。
- **レベル**: dBFS は未校正の相対値です（dBm ではありません）。
- 5 GHz での受信は、各国の電波法の範囲内（受信のみ）で行ってください。このファームウェアは送信しません。

## プロトコル概要（`espsdr.py`）

改行で終わる ASCII コマンドを送り、テキストの応答を受け取ります。`CAP16 <n> <rate>` の応答は
`DATA <n> <crc32> <µs>` のあとに `n×2` バイト（符号付き 8 bit の I, −Q の繰り返し）が続き、
CRC32（zlib 互換）で検証します。ファームウェアは Q の符号を反転して送るため、`espsdr.py` で元に戻しています
（戻さないと、スペクトラムが LO を中心に左右反転します）。レートのインデックスは 0〜5 が 80/40/20/10/8/4 MS/s、6 が 16 MS/s です。
チップが対応するレートは `LIMITS?` で分かります。詳細は[参考資料](#参考資料)を参照してください。

## 描画の仕組み（高速化）

- 描画 1 回のあいだに届いた取得はすべてまとめて反映します（平均・ピーク・ウォーターフォールの行）。描画が遅くてもデータを捨てません。
- 軸・目盛り・チャンネル表示は背景としてキャッシュし、毎フレームは線とウォーターフォール画像だけを描き直します（matplotlib の blit）。
- 1 秒あたりに観測できる信号量は、転送速度で決まる約 11〜12 万サンプル/秒（80 MS/s の約 0.15%）が上限です。
  サンプル数を減らすと更新回数は増えますが、1 回の観測時間は短くなります。

## 謝辞

このプロジェクトは [ESPARGOS/esp-sdr](https://github.com/ESPARGOS/esp-sdr) を参考にしています。

- ESP32-C5 / ESP32-S3 側で動くファームウェアは esp-sdr の公式ビルド済みイメージをそのまま使います（[公式インストーラ](https://espargos.net/espsdr/app/firmware/) から `flash_c5.py` でダウンロード）。
- `espsdr.py` のシリアルプロトコル（コマンド、`CAP16` の応答形式、レートのインデックスなど）は、esp-sdr の README と `docs/rx-controls.md` をもとに実装しました。

esp-sdr のファームウェアは GPL-3.0 で配布されています。ソースコードは上記のリポジトリから入手できます。

## 参考資料

esp-sdr のドキュメント（英語）:

- [protocol.md](https://github.com/ESPARGOS/esp-sdr/blob/main/docs/protocol.md): コマンド、レートのインデックス、`CAP16` のサンプル形式 `(I, -Q)`
- [rx-controls.md](https://github.com/ESPARGOS/esp-sdr/blob/main/docs/rx-controls.md): `LIMITS?`、ゲイン、チップごとの帯域、受信できる周波数の実測範囲
- [Supported chips](https://github.com/ESPARGOS/esp-sdr#supported-chips): チップごとのバンドとサンプルレート

## ライセンス

このリポジトリのコードは [GNU General Public License v3.0](LICENSE)（GPL-3.0-or-later）で公開しています。

主な依存ライブラリのライセンス（pip でインストールするもので、このリポジトリには含めていません）:

| ライブラリ | ライセンス |
| --- | --- |
| PySide6 | LGPL-3.0 |
| PySide6-Fluent-Widgets | GPL-3.0（商用利用には別途ライセンスが必要） |
| pyqtgraph | MIT |
| numpy / pyserial | BSD |
| matplotlib | Matplotlib License（PSF ベース） |
| esptool | GPL-2.0-or-later（別プロセスとして実行） |
