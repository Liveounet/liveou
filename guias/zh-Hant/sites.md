# WordPress 和網站程式碼

## WordPress

1. 在 [liveou.net/wordpress](https://liveou.net/wordpress) 下載外掛（檔案 `liveou-player.zip`，不要解壓縮）。
2. 在控制台：**外掛 → 安裝外掛 → 上傳外掛**，選擇檔案，然後按一下 **立即安裝** 和 **啟用**。
3. 在頁面或文章中加入一個 **短代碼** 區塊，內容為：

```
[liveou channel="頻道名稱"]
```

最常用的選項：

| 選項 | 範例 | 作用 |
| --- | --- | --- |
| `width` | `width="100%"` | 寬度，像素或 % |
| `height` | `height="360"` | 高度，像素 |
| `ratio` | `ratio="9:16"` | 影片比例 |
| `sticky` | `sticky="0"` | 關閉捲動時角落的小視窗 |
| `corner` | `corner="bottom-left"` | 小視窗所在的角落 |
| `muted` | `muted="1"` | 靜音開始 |
| `server` | `server="myserver.tw:8000"` | 其他 Liveou 伺服器 |

當訪客捲動頁面、影片離開畫面時，影片會縮小在角落繼續播放，並附有 × 可關閉。

外掛頁面列出所有選項和最常見問題的解決方法。

## 任何網站（HTML）

把下面的程式碼貼到頁面中，並修改頻道名稱：

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="頻道名稱" controls></liveou-player>
```

訪客直接在瀏覽器中觀看，並互相分享影片：你的網站不會為影片消耗頻寬。

**https 網站（鎖頭）：** 頻道的伺服器也必須使用 https。瀏覽器會在 https 網站中封鎖只有 IP 和連接埠的伺服器。

**你的網站不顯示廣告：** 網站版 Premium 會為所有訪客移除播放器中的廣告。把代碼寫在 `site-code`（HTML）或 `code`（WordPress）屬性中。
