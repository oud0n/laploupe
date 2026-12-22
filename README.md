# LapLoupe（ラップルーペ）

LapLoupeは、デジスパイスなどのGPSロガーで記録したサーキット走行を解析するアプリです。ベストラップと別の周を重ねて、ブレーキをかけた位置やコーナーを立ち上がる速度の違いを、車載動画と一緒に確認できます。

[ブラウザで試す](https://oud0n.github.io/laploupe/) · [ダウンロード](#ダウンロード) · [使い方を見る](https://oud0n.github.io/laploupe/help/?lang=ja)

## 画面サンプル

| ラップごとの走行ラインと速度を比較 | 車載動画に重ねるメーターを編集 |
| --- | --- |
| ![ラップ比較画面](public/help/img/d2/desktop-ja-2.webp) | ![メーターの配置を編集する画面](public/help/img/f1/desktop-ja-1.webp) |

## 主な機能

- **ラップ比較** — 最大4周の走行ラインと速度グラフを重ねて、タイム差が広がった区間を探せます。
- **コーナー解析** — コーナーごとの速度やブレーキングを比較し、前後・左右にかかったGをグラフで確認できます。
- **車載動画** — 動画と走行ログを同期し、コース上の位置や速度を映像と一緒に追えます。
- **動画の書き出し** — 速度やGなどのメーターを選び、好みの位置に配置して動画に残せます。
- **ラップタイマー** — 走行中にベストラップとの差を表示し、周回ごとにタイムを音声で知らせます。
- **ライブラリ** — 走行ログと動画をまとめて保管し、過去の走行を振り返れます。
- **ログ変換** — 走行ログをGPX、NMEA、CSV、VBO、KMLなどの形式で書き出せます。

## 対応機器・形式

PC版では、デジスパイスIVをUSBで接続して走行ログを取り込めます。iPhone・iPadのラップタイマーでは、端末のGPSのほか、デジスパイス、RaceBox、Droggerを利用できます。

| ログの種類 | 読み込める形式 |
| --- | --- |
| デジスパイス | .bnx4、.bon4、.binx、.bon、.dtb |
| AiM | .xrk、.xrz、CSV |
| RaceChrono・MoTeC | CSV |
| Garminなど | FIT、TCX |
| iRacing | .ibt |
| その他 | GPX、NMEA、VBO、緯度・経度を含むCSV |

## ダウンロード

| 環境 | 入手先 |
| --- | --- |
| iPhone・iPad | [App Store](https://apps.apple.com/jp/app/id6826272937) |
| Mac（Appleシリコン）・Windows（x64） | [GitHub Releases](https://github.com/oud0n/laploupe/releases/latest) |
| Android（ベータ版） | [GitHub ReleasesからAPKをダウンロード](https://github.com/oud0n/laploupe/releases) |
| ブラウザ（Chrome・Edge） | [インストールせずに使う](https://oud0n.github.io/laploupe/) |

ブラウザ版ではログの解析・変換とロガーの設定ができます。車載動画の同期や書き出しにはアプリ版をご利用ください。

## 使い方

[使い方ガイド](https://oud0n.github.io/laploupe/help/?lang=ja)では、端末ごとの操作を画面付きで紹介しています。

[ラップを比較する](https://oud0n.github.io/laploupe/help/d2-compare.html?lang=ja) · [動画とログを同期する](https://oud0n.github.io/laploupe/help/e2-sync.html?lang=ja) · [メーター付き動画を書き出す](https://oud0n.github.io/laploupe/help/e4-export.html?lang=ja)

- [デジスパイスをMacで使う](https://oud0n.github.io/laploupe/digspice-mac.html)
- [車載動画にメーターを重ねる](https://oud0n.github.io/laploupe/dashware-mac.html)
- [AiM・RaceStudioのログを解析する](https://oud0n.github.io/laploupe/racestudio-mac.html)
- [走行ログとラップを比較する](https://oud0n.github.io/laploupe/track-analyzer-mac.html)
- [iPhoneでラップタイムを測る](https://oud0n.github.io/laploupe/help/b1-timer.html?lang=ja&device=iphone)
- [GPSロガーをBluetoothで接続する](https://oud0n.github.io/laploupe/help/a3-devices.html?lang=ja&device=iphone)
- [ジムカーナ用のコースを作る](https://oud0n.github.io/laploupe/help/i1-course.html?lang=ja&device=iphone)

## 不具合・要望

[GitHub Issues](https://github.com/oud0n/laploupe/issues)へお寄せください。不具合の報告には、お使いの端末・OS・アプリのバージョンと、問題が起きたときの操作を添えてください。

## 開発支援

[BOOTHの「LapLoupe 開発支援」](https://oud0n.booth.pm/items/9330371)から開発を応援できます。

## ライセンス

LapLoupe 2.0以降は、アプリも書き出した動画・画像・解析結果も商用利用できます。アプリ本体の再配布は禁止しています。[利用規約の全文](LICENSE)

LapLoupeは各GPSロガーメーカーとは関係のない非公式アプリです。
