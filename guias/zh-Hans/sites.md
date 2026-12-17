# WordPress 和网站代码

## WordPress

1. 在 [liveou.net/wordpress](https://liveou.net/wordpress) 下载插件（文件 `liveou-player.zip`，不要解压）。
2. 在后台：**插件 → 安装插件 → 上传插件**，选择文件，然后点击 **立即安装** 和 **启用**。
3. 在页面或文章中添加一个 **简码** 区块，内容为：

```
[liveou channel="频道名"]
```

最常用的选项：

| 选项 | 示例 | 作用 |
| --- | --- | --- |
| `width` | `width="100%"` | 宽度，像素或 % |
| `height` | `height="360"` | 高度，像素 |
| `ratio` | `ratio="9:16"` | 视频比例 |
| `sticky` | `sticky="0"` | 关闭滚动时角落的小窗口 |
| `corner` | `corner="bottom-left"` | 小窗口所在角落 |
| `muted` | `muted="1"` | 静音开始 |
| `server` | `server="myserver.cn:8000"` | 其他 Liveou 服务器 |

当访客滚动页面、视频离开屏幕时，视频会缩小在角落继续播放，并带有 × 可关闭。

插件页面列出了所有选项和最常见问题的解决方法。

## 任何网站（HTML）

把下面的代码粘贴到页面中，并修改频道名称：

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="频道名" controls></liveou-player>
```

访客直接在浏览器中观看，并互相分享视频：你的网站不会为视频消耗带宽。

**https 网站（小锁）：** 频道的服务器也必须使用 https。浏览器会在 https 网站中阻止只有 IP 和端口的服务器。

**你的网站上没有广告：** 网站版 Premium 会为所有访客去除播放器中的广告。把代码写在 `site-code`（HTML）或 `code`（WordPress）属性中。
