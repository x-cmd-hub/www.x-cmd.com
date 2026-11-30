---
url: /ko/mod/tldr/cookbook-3.md
---

# tldr 클라이언트 생태계와 선택

x-cmd 는 여러 명령줄 tldr 뷰어를 제공하지만, 구성 가능성과 생태계의 풍부함 면에서는 tlrc 같은 공식 클라이언트가 더 많은 장점을 줍니다.

## 공식 추천 tldr 클라이언트

### tldr 웹 애플리케이션

https://tldr.inbrowser.app/

### tlrc: Rust 공식 클라이언트

https://github.com/tldr-pages/tlrc

```bash
x install tlrc
```

```bash
tldr openai
```

### Python 공식 클라이언트

```bash
x pipx tldr openai
```

```bash
pip install tldr

tldr openai
```

### npm 공식 클라이언트

```bash
x npx tldr openai
```

```bash
npm install -g tldr

tldr openai
```

## 위 클라이언트에서 x-cmd 모듈 TLDR 보기

```bash
x tldr --inject tlrc
```

## oh my x 공식 위챗 계정 검색

```bash
tldr
```
