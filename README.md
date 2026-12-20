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

---

## English

Interstellar Console (ISC) is a free, open-source planetarium console / add-on
for [Stellarium](https://stellarium.org/), developed by Misato Observatory
(Kimino Town, Wakayama, Japan) for its regular live planetarium projections.
Simply by adding ISC to Stellarium, you can build a digital planetarium system
for both dome screens (horizontal and tilted) and flat screens.

ISC has been used for the regular live shows at Misato Observatory
(8 m dome screen) since February 22, 2025.

### Official website

The official website is:

<http://www.obs.jp/isc/index.html>

This repository is a copy of the official distribution. For full details on
features, installation, system requirements, and the latest news, please see
the official website.

### Features

- Released under the GPL; free of charge, no resolution restrictions,
  commercial use permitted
- GUI and projection screen in English and Japanese; the screen also supports
  French, Spanish, Italian, Portuguese, German, Russian, and Traditional
  Chinese (Taiwan)
- Original constellation illustrations, and precise control of star and
  Milky Way rendering, tuned for live projection (twilight, light pollution,
  and moonlight adjustments)
- Individual on/off control of constellation names, lines, and illustrations,
  asterisms, the solar system, nebulae and star clusters (over 600
  astronomical images included), grid lines, and more
- Observation location can be set on major solar-system bodies
- "Navigation Mode" with a compact GUI for desktop use, such as preparing
  stargazing events and astrophotography
- Tab-based control panel designed for live operation in the dark, with large
  buttons and always-visible times (sunset, moonset, astronomical twilight)
- Short startup time; suitable as a backup or recovery system for full-dome
  projection, and for school festivals and similar events

### System requirements

- Stellarium 24.4 / 25.4
- Host machine: Windows 10/11 (64-bit)
- Remote machines: Windows 10/11, macOS (up to 9 machines)

### Getting started

1. Use the `24.4` or `25.4` directory matching your Stellarium version.
2. Install Stellarium.
3. Install the ISC files into your Stellarium environment
   (see the setup instructions on the official website).
4. Launch `isc_gui.exe`, `isc_dome.exe`, or `isc_navigator.exe`
   depending on your use.

### License

ISC itself is provided under the GNU General Public License version 3
(or any later version). See
[LICENCE.interstellar-console.txt](LICENCE.interstellar-console.txt)
for details.

The constellation art in the `art/` directory is licensed only for use
together with Interstellar Console. See
[LICENCE.art.txt](LICENCE.art.txt) for details.

Copyright (C) 2025-2026 Misato Observatory
