# Liveou

[English](README.md) · [Português](README.pt.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Svenska](README.sv.md) · [Čeština](README.cs.md) · [Magyar](README.hu.md) · [Ελληνικά](README.el.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [עברית](README.he.md) · [فارسی](README.fa.md) · [اردو](README.ur.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.fil.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · [日本語](README.ja.md) · **한국어** · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

**시청자도 함께 공유하는 라이브 영상.** 휴대폰, TV, 컴퓨터에서 서버가 있든 없든, 로컬 네트워크에서든 인터넷으로든 방송하고, 브라우저를 포함한 어떤 기기에서도 시청할 수 있습니다.

이 저장소에는 Liveou 사용 가이드와 테스트 프로그램이 있습니다. 코드는 없습니다. 각 사용 방법을 설명하고 직접 써 본 사람들의 보고를 모으는 곳입니다.

- 웹사이트: https://liveou.net
- 도움말: https://liveou.net/help
- WordPress 플러그인: https://liveou.net/wordpress
- [지금 쓰는 휴대폰으로 예배를 생중계하세요](https://liveou.net/go/church-ko.html)
- [몇 분 만에 나만의 라이브 채널을](https://liveou.net/go/channel-ko.html)
- [채널을 열고 어디서든 시청하세요](https://liveou.net/go/watch-ko.html)

## 할 수 있는 것

- **서버 없이 로컬 네트워크에서 방송.** 방송하는 기기(휴대폰, TV, 컴퓨터)가 같은 Wi-Fi에서 시청하는 모든 사람에게 영상을 제공합니다. 계정도 인터넷도 필요 없습니다.
- **서버 없이 인터넷으로 방송.** 같은 기기가 liveou.net을 거치지 않고 네트워크 밖의 사람에게도 영상을 제공할 수 있습니다. 방법은 세 가지입니다.
  - **자동:** "인터넷에 공개"를 켜면 앱이 라우터에 포트를 열어 달라고 요청합니다.
  - **라우터에서 포트 포워딩:** 앱에서 고정 포트를 고르고, 라우터에서 그 포트를 방송하는 기기로 포워딩합니다.
  - **무료 터널:** 포트를 열 수 없는 네트워크용. 60분 동안 유지됩니다.
- **liveou.net으로 방송.** 네트워크를 열고 싶지 않거나 열 수 없을 때 Liveou 서버를 만남의 장소로 사용합니다.
- **아무것도 설치하지 않고 시청.** 링크나 QR 코드로 브라우저에서 채널이 열립니다.
- **시간 되돌리기.** 영상이 보관되는 동안 시청자가 채널에서 되감을 수 있습니다.
- **연속 채널.** 채널은 며칠씩 방송될 수 있으며, 화면에 언제부터인지 표시됩니다.
- **내 웹사이트에 채널 넣기.** WordPress 플러그인이나 짧은 코드로.
- **비밀번호 보호.** 비밀번호가 있는 사람에게만 채널이 열립니다.

## 앱

두 개의 앱, 31개 언어:

- **Liveou Player**: 시청용.
- **Liveou Broadcast**: 방송용(시청도 가능).

| 플랫폼 | 다운로드 |
| --- | --- |
| Android(휴대폰, 태블릿) | [Player](https://liveou.net/dl/Liveou_Player_Android) · [Broadcast](https://liveou.net/dl/Liveou_Broadcast_Android) |
| Android TV, Google TV | 같은 Android 앱을 TV 스토어에서 |
| iPhone, iPad | [Player](https://liveou.net/dl/Liveou_Player_iOS) · [Broadcast](https://liveou.net/dl/Liveou_Broadcast_iOS) |
| Mac, Windows, Linux | https://liveou.net |
| 브라우저 | `liveou.net/채널이름` 열기 |
| WordPress | https://liveou.net/wordpress |

## 2분 만에 시작하기

**시청:** 브라우저에서 https://liveou.net/TestChannel44 을 엽니다. 24시간 방송하는 테스트 채널입니다.

**방송:**

1. Liveou Broadcast를 설치합니다.
2. 채널 이름과 카메라(또는 기기 화면)를 고릅니다.
3. 서버를 고릅니다: **내장**(기기 자체, 로컬 네트워크와 인터넷 모두) 또는 **외부**(liveou.net).
4. **방송 시작**을 누릅니다.
5. **QR 코드**를 보여 주거나 시청자에게 링크를 보냅니다.

## 가이드

- [방송 방법: 서버 있음과 없음](guias/ko/formas-de-transmitir.md)
- [Android와 Android TV](guias/ko/android.md)
- [iPhone과 iPad](guias/ko/iphone.md)
- [Mac, Windows, Linux](guias/ko/computador.md)
- [브라우저 시청과 QR 코드](guias/ko/navegador.md)
- [WordPress와 웹사이트용 코드](guias/ko/sites.md)

## 써 보고 어땠는지 알려 주세요

Liveou는 원하는 대로 쓰세요. 정해진 시나리오나 시간은 없습니다. 저희에게 가장 도움이 되는 것은 시청자가 많을 때, 다양한 네트워크와 기기에서, 서버가 있을 때와 없을 때 어떻게 동작하는지 아는 것입니다.

- [테스트 아이디어](testes/ko/ideias.md): 아직 잘 모르는 상황들. 시작점이 필요하다면.
- [보고하는 방법](testes/ko/como-relatar.md): 유용한 보고를 위해 적어 주실 내용.

문제나 테스트 결과를 보고하려면 템플릿 중 하나로 *issue*를 여세요. 질문과 아이디어는 *Discussions* 탭을 이용하세요.

**보고에 채널 비밀번호, Premium 코드, 페어링 코드를 절대 올리지 마세요.**

## 언어

이 페이지는 앱의 31개 언어로 제공됩니다. 가이드는 `guias/` 폴더에 있으며, 언어별 하위 폴더가 있습니다.

[English](README.md) · [Português](README.pt.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Svenska](README.sv.md) · [Čeština](README.cs.md) · [Magyar](README.hu.md) · [Ελληνικά](README.el.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [עברית](README.he.md) · [فارسی](README.fa.md) · [اردو](README.ur.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · [Filipino](README.fil.md) · [Tiếng Việt](README.vi.md) · [ไทย](README.th.md) · [日本語](README.ja.md) · **한국어** · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)
