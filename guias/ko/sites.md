# WordPress와 웹사이트용 코드

## WordPress

1. [liveou.net/wordpress](https://liveou.net/wordpress)에서 플러그인을 내려받습니다(파일 `liveou-player.zip`, 압축을 풀지 마세요).
2. 관리자 화면에서 **플러그인 → 새로 추가 → 플러그인 업로드**로 가서 파일을 고르고 **지금 설치**, **활성화**를 클릭합니다.
3. 페이지나 글에 다음 내용으로 **숏코드** 블록을 추가합니다.

```
[liveou channel="채널이름"]
```

자주 쓰는 옵션:

| 옵션 | 예 | 기능 |
| --- | --- | --- |
| `width` | `width="100%"` | 너비(픽셀 또는 %) |
| `height` | `height="360"` | 높이(픽셀) |
| `ratio` | `ratio="9:16"` | 영상 형식 |
| `sticky` | `sticky="0"` | 스크롤할 때 모서리 작은 창 끄기 |
| `corner` | `corner="bottom-left"` | 작은 창의 위치 |
| `muted` | `muted="1"` | 소리 없이 시작 |
| `server` | `server="myserver.kr:8000"` | 다른 Liveou 서버 |

방문자가 스크롤해서 영상이 화면 밖으로 나가면, 모서리에 작게 계속 재생되며 ×로 닫을 수 있습니다.

플러그인 페이지에 모든 옵션과 흔한 문제의 해결 방법이 있습니다.

## 어떤 웹사이트든(HTML)

다음을 페이지에 붙여 넣고 채널 이름을 바꾸세요.

```html
<script src="https://liveou.net/embed/liveou.js"></script>
<liveou-player channel="채널이름" controls></liveou-player>
```

방문자는 브라우저에서 바로 보고 서로 영상을 공유합니다. 내 웹사이트는 영상에 대역폭을 쓰지 않습니다.

**https 웹사이트(자물쇠):** 채널 서버에도 https가 있어야 합니다. 브라우저는 https 사이트 안에서 IP와 포트뿐인 서버를 차단합니다.

**내 웹사이트에 광고 없음:** 웹사이트용 Premium은 모든 방문자에게 플레이어 광고를 없앱니다. 코드를 `site-code`(HTML) 또는 `code`(WordPress) 속성에 넣으세요.
