# Liveou

[English](README.md) · [Português](README.pt.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Svenska](README.sv.md) · [Čeština](README.cs.md) · [Magyar](README.hu.md) · [Ελληνικά](README.el.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [עברית](README.he.md) · [فارسی](README.fa.md) · [اردو](README.ur.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.fil.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · **日本語** · [한국어](README.ko.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

**視聴者も一緒に共有するライブ動画。** スマートフォン、テレビ、パソコンから、サーバーあり・なしで、ローカルネットワークでもインターネット経由でも配信でき、ブラウザを含むあらゆる機器で視聴できます。

このリポジトリには Liveou の使い方ガイドとテストプログラムがあります。コードは含まれていません。それぞれの使い方を説明し、試した人の報告を集める場所です。

- サイト: https://liveou.net
- ヘルプ: https://liveou.net/help
- WordPress プラグイン: https://liveou.net/wordpress
- [お手持ちのスマホで礼拝をライブ配信](https://liveou.net/go/church-ja.html)
- [自分のライブチャンネルを数分で](https://liveou.net/go/channel-ja.html)
- [チャンネルを開いて、どこからでも視聴](https://liveou.net/go/watch-ja.html)

## できること

- **サーバーなしで、ローカルネットワークで配信。** 配信する機器(スマートフォン、テレビ、パソコン)が、同じ Wi-Fi で視聴する全員に配信します。アカウントもインターネットも不要です。
- **サーバーなしで、インターネットに配信。** 同じ機器が liveou.net を経由せずに、ネットワーク外の人にも配信できます。方法は 3 つあります。
  - **自動:**「インターネットに公開」をオンにすると、アプリがルーターにポートを開くよう依頼します。
  - **ルーターでポート転送:** アプリで固定ポートを選び、ルーターでそのポートを配信する機器に転送します。
  - **無料トンネル:** ポートを開けないネットワーク向け。60 分間使えます。
- **liveou.net で配信。** ネットワークを公開したくない、またはできないときは、Liveou サーバーを待ち合わせ場所として使います。
- **何もインストールせずに視聴。** リンクや QR コードでチャンネルがブラウザで開きます。
- **時間をさかのぼる。** 動画が保存されている間は、視聴者がチャンネル内で巻き戻せます。
- **連続チャンネル。** チャンネルは何日も配信を続けられ、いつから配信中かが画面に表示されます。
- **自分のサイトにチャンネルを埋め込む。** WordPress プラグインか短いコードで。
- **パスワード保護。** パスワードを知っている人だけがチャンネルを開けます。

## アプリ

2 つのアプリ、31 言語に対応:

- **Liveou Player**: 視聴用。
- **Liveou Broadcast**: 配信用(視聴も可能)。

| プラットフォーム | ダウンロード |
| --- | --- |
| Android(スマートフォン・タブレット) | [Player](https://liveou.net/dl/Liveou_Player_Android) · [Broadcast](https://liveou.net/dl/Liveou_Broadcast_Android) |
| Android TV・Google TV | 同じ Android アプリをテレビのストアから |
| iPhone・iPad | [Player](https://liveou.net/dl/Liveou_Player_iOS) · [Broadcast](https://liveou.net/dl/Liveou_Broadcast_iOS) |
| Mac・Windows・Linux | https://liveou.net |
| ブラウザ | `liveou.net/チャンネル名` を開く |
| WordPress | https://liveou.net/wordpress |

## 2 分で始める

**視聴:** ブラウザで https://liveou.net/TestChannel44 を開きます。24 時間配信しているテストチャンネルです。

**配信:**

1. Liveou Broadcast をインストールします。
2. チャンネル名とカメラ(または機器の画面)を選びます。
3. サーバーを選びます: **内蔵**(機器そのもの。ローカルネットワークにもインターネットにも)または **外部**(liveou.net)。
4. **配信を開始** をタップします。
5. **QR コード** を見せるか、視聴者にリンクを送ります。

## ガイド

- [配信方法: サーバーあり・なし](guias/ja/formas-de-transmitir.md)
- [Android と Android TV](guias/ja/android.md)
- [iPhone と iPad](guias/ja/iphone.md)
- [Mac・Windows・Linux](guias/ja/computador.md)
- [ブラウザでの視聴と QR コード](guias/ja/navegador.md)
- [WordPress とサイト用コード](guias/ja/sites.md)

## 試して、結果を教えてください

Liveou は好きなように使ってください。決まったシナリオや時間はありません。私たちにとって一番役立つのは、多くの視聴者がいるとき、さまざまなネットワークや機器で、サーバーあり・なしでどう動くかを知ることです。

- [テストのアイデア](testes/ja/ideias.md): まだよく分かっていない状況。きっかけが欲しい方に。
- [報告のしかた](testes/ja/como-relatar.md): 役立つ報告にするために書いてほしいこと。

問題やテスト結果を報告するには、テンプレートのいずれかで *issue* を作成してください。質問やアイデアは *Discussions* タブへ。

**報告にチャンネルのパスワード、Premium コード、ペアリングコードを絶対に書かないでください。**

## 言語

このページはアプリの 31 言語で読めます。ガイドは `guias/` フォルダにあり、言語ごとにサブフォルダがあります。

[English](README.md) · [Português](README.pt.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Svenska](README.sv.md) · [Čeština](README.cs.md) · [Magyar](README.hu.md) · [Ελληνικά](README.el.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [עברית](README.he.md) · [فارسی](README.fa.md) · [اردو](README.ur.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.fil.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · **日本語** · [한국어](README.ko.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)
