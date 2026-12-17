# WordPress and code for websites

## WordPress

1. Download the plugin at [liveou.net/wordpress](https://liveou.net/wordpress) (file `liveou-player.zip`, don't unzip it).
2. In the dashboard: **Plugins → Add New → Upload Plugin**, choose the file and click **Install Now** and **Activate**.
3. On a page or post, add a **Shortcode** block with:

```
[liveou channel="ChannelName"]
```

Most used options:

| Option | Example | What it does |
| --- | --- | --- |
| `width` | `width="100%"` | Width in pixels or % |
| `height` | `height="360"` | Height in pixels |
| `ratio` | `ratio="9:16"` | Video shape |
| `sticky` | `sticky="0"` | Turns off the small corner window when scrolling |
| `corner` | `corner="bottom-left"` | Corner of the small window |
| `muted` | `muted="1"` | Starts muted |
| `server` | `server="myserver.com:8000"` | Another Liveou server |

When a visitor scrolls and the video leaves the screen, it keeps playing small in a corner, with an × to close it.

The plugin page lists every option and the fixes for the most common problems.

## Any website (HTML)

Paste this on the page and change the channel name:

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="ChannelName" controls></liveou-player>
```

Visitors watch right in the browser and share the video with each other: your website uses no bandwidth for the video.

**Website with https (padlock):** the channel's server must also have https. A server with only an IP and port is blocked by browsers inside an https website.

**No ads on your website:** Premium for websites removes the ads from the player for every visitor. Put the code in the `site-code` attribute (HTML) or `code` (WordPress).
