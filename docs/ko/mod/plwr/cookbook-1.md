---
url: /ko/mod/plwr/cookbook-1.md
---

# 웹페이지를 스크린샷하는 방법

최근에 재미있는 사이트를 소셜 미디어에 공유해야 했습니다. 일부 사이트는 외부 링크를 제대로 알아보지 못합니다. 이미지는 핵심을 빨리 보여 주고, 메모로 두기도 좋습니다. 그래서 웹페이지를 이미지로 내보내 공유하는 편한 방법이 필요했습니다.

웹페이지를 이미지로 바꾸는 방법을 세 가지 상황에 맞춰 적습니다.

## x-cmd 명령줄: `x plwr shot`

Playwright를 기반으로 합니다.

## 가장 간단한 방법 -- 브라우저 확장

한꺼번에 처리할 필요가 없다면 브라우저 확장이 가장 간단합니다.

지금은 GoFullPage를 씁니다.

브라우저 확장은 브라우저 설정(예를 들어 프록시)도 그대로 따를 수 있습니다. 그에 비해 `x plwr shot`은 현재 브라우저 설정을 쓰지 않습니다.

어떤 브라우저 확장이든, 쓰기 전에 요구하는 권한을 꼼꼼히 보세요.

## 그밖의 온라인 변환

아래 사이트에는 광고가 있습니다. 개인정보도 주의하세요.

- [freeconvert](https://www.freeconvert.com/webpage-to-jpg): 세부 매개변수 설정이 있음
- [i2img](https://www.i2img.com/url-to-image): 800px, 1280px, 1440px를 지원하고 jpeg, png, webp를 고를 수 있음

직접 검색해도 됩니다.

- DuckDuckGo에서 [webpage to picture 검색](https://duckduckgo.com/?q=webpage+to+picture)
- Bing에서 [webpage to picture 검색](https://www.bing.com/search?q=webpage+to+picture)

## 채택하지 않은 다른 방법

채택하지 않았다고 해서 안 되거나 나쁘다는 뜻은 아닙니다. 아직 시험해 보지 않았고, 프로젝트 품질도 더 살펴보지 않았을 뿐입니다.

이런 방법에는 HTML을 제대로 그리는 일이 필요하다고 봅니다. 그래서 널리 쓰이는 주류 브라우저 프레임워크가 필요합니다. 너무 오래되었거나 흔하지 않은 방법은 세부에서 문제가 납니다.

그래서 Qt WebKit 기반의 CutyCapt는 쓰지 않았습니다.

https://superuser.com/questions/280552/how-can-i-render-a-website-as-an-image-from-the-shell
