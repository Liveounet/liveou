# WordPress とサイト用コード

## WordPress

1. [liveou.net/wordpress](https://liveou.net/wordpress) からプラグインをダウンロードします(ファイル `liveou-player.zip`。解凍しないでください)。
2. 管理画面で **プラグイン → 新規追加 → プラグインのアップロード** を開き、ファイルを選んで **今すぐインストール**、**有効化** をクリックします。
3. 固定ページか投稿に、次の内容の **ショートコード** ブロックを追加します。

```
[liveou channel="チャンネル名"]
```

よく使うオプション:

| オプション | 例 | 機能 |
| --- | --- | --- |
| `width` | `width="100%"` | 幅(ピクセルまたは %) |
| `height` | `height="360"` | 高さ(ピクセル) |
| `ratio` | `ratio="9:16"` | 動画の形式 |
| `sticky` | `sticky="0"` | スクロール時の隅の小窓をオフ |
| `corner` | `corner="bottom-left"` | 小窓の位置 |
| `muted` | `muted="1"` | 無音で開始 |
| `server` | `server="myserver.jp:8000"` | 別の Liveou サーバー |

訪問者がページをスクロールして動画が画面から外れると、隅に小さく表示されたまま再生が続きます。× で閉じられます。

プラグインのページに、すべてのオプションとよくある問題の解決方法が載っています。

## どんなサイトでも(HTML)

次をページに貼り付け、チャンネル名を変えます。

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="チャンネル名" controls></liveou-player>
```

訪問者はブラウザでそのまま視聴し、動画をお互いに共有します。あなたのサイトは動画のための帯域を使いません。

**https のサイト(鍵マーク):** チャンネルのサーバーも https が必要です。ブラウザは https のサイト内で、IP とポートだけのサーバーをブロックします。

**あなたのサイトに広告を出さない:** サイト向け Premium は、すべての訪問者に対してプレーヤーの広告を消します。コードを `site-code`(HTML)または `code`(WordPress)属性に入れてください。
