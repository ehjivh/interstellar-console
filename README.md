# Interstellar Console

Interstellar Console (ISC) は、みさと天文台がライブ投影業務のために開発した、
Stellarium 用の無料・オープンソースのプラネタリウム・コンソール／アドオンです。
ドームスクリーンおよび平面スクリーンに対応し、星座表示、天体案内、投影設定などを
GUI から操作できます。

## 本家およびこの README について

本家（公式ページ）は次の URL です。

<http://www.obs.jp/isc/index.ja.html>

この README は、本リポジトリが本家の配布内容をコピーしたものであることを明記する
ために作成したものです。詳しい機能、導入手順、対応環境、最新情報については本家の
公式ページを参照してください。

## 対応環境

- Stellarium 24.4 / 25.4
- ホストマシン：Windows 10/11（64-bit）
- リモートマシン：Windows 10/11、macOS

## 使い方

1. 対応する Stellarium のバージョンに合わせて、`24.4` または `25.4` のディレクトリ
   を使用します。
2. Stellarium をインストールします。
3. 本リポジトリの ISC ファイルを Stellarium の環境へ配置します。
4. `isc_gui.exe`、`isc_dome.exe`、または `isc_navigator.exe` を用途に応じて起動します。

環境ごとの詳細な配置方法や設定は、公式ページの導入手順を確認してください。

## ライセンス

ISC 本体は GNU General Public License version 3（またはそれ以降）で提供されます。
詳細は [LICENCE.interstellar-console.txt](LICENCE.interstellar-console.txt) を参照してください。

`art/` ディレクトリの星座絵は ISC と組み合わせて使用する場合に限りライセンスされます。
詳細は [LICENCE.art.txt](LICENCE.art.txt) を参照してください。

Copyright (C) 2025-2026 Misato Observatory
