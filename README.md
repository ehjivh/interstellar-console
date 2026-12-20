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

- Stellarium 24.4 / 25.4（Qt5版）
- Tcl/Tk 8.6 または 9
- ホストマシン：Windows 10/11（64-bit）
- リモートマシン：Windows 10/11、macOS（最大9台）

## 使い方

1. Tcl/Tk 8.6 または 9 をインストールします。
2. Stellarium 24.4 または 25.4（Qt5版）を、「全ユーザー」向けに、
   既定のインストール先へインストールします。
3. Stellarium のバージョンに対応する `setup-24.4.exe` または
   `setup-25.4.exe` を実行します。バージョンの組み合わせを誤ると
   正常に動作しません。
4. セットアップでデスクトップに作成される `isc_navigator`、`isc_dome`、
   `isc_gui` のショートカットから、用途に応じて起動します。

リモートマシンの設定を含む詳細な導入手順は、公式ページを確認してください。

## ライセンス

ISC 本体は GNU General Public License version 3（またはそれ以降）で提供されます。
詳細は [LICENCE.interstellar-console.txt](LICENCE.interstellar-console.txt) を参照してください。

`art/` ディレクトリの星座絵は ISC と組み合わせて使用する場合に限りライセンスされます。
詳細は [LICENCE.art.txt](LICENCE.art.txt) を参照してください。

Copyright (C) 2025-2026 Misato Observatory

---

## English

Interstellar Console (ISC) is a free, open-source planetarium console / add-on
for [Stellarium](https://stellarium.org/), developed by the Misato
Astronomical Observatory
(Kimino Town, Wakayama, Japan) for its regular live planetarium projections.
Simply by adding ISC to Stellarium, you can build a digital planetarium system
for both dome screens (horizontal and tilted) and flat screens.

ISC has been used for the regular live shows at the Misato
Astronomical Observatory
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

- Stellarium 24.4 / 25.4 (Qt5 build)
- Tcl/Tk 8.6 or 9
- Host machine: Windows 10/11 (64-bit)
- Remote machines: Windows 10/11, macOS (up to 9 machines)

### Getting started

1. Install Tcl/Tk 8.6 or 9.
2. Install Stellarium 24.4 or 25.4 (Qt5 build) for all users, keeping
   the default installation location.
3. Run `setup-24.4.exe` or `setup-25.4.exe`, matching your Stellarium
   version. An incorrect combination will not work properly.
4. Launch ISC from the `isc_navigator`, `isc_dome`, or `isc_gui`
   shortcut created on the desktop by the setup, depending on your use.

For remote-machine setup and full installation instructions, see the
official website.

### License

ISC itself is provided under the GNU General Public License version 3
(or any later version). See
[LICENCE.interstellar-console.txt](LICENCE.interstellar-console.txt)
for details.

The constellation art in the `art/` directory is licensed only for use
together with Interstellar Console. See
[LICENCE.art.txt](LICENCE.art.txt) for details.

Copyright (C) 2025-2026 Misato Observatory
