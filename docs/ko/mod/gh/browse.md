---
url: /ko/mod/gh/browse.md
---
# x gh browse

웹 브라우저에서 GitHub 소스 열기

## 예시

브라우저로 현재 디렉터리의 GitHub 저장소 열기

```sh
x gh browse
```

브라우저로 지정한 &lt;owner&gt;/&lt;repo&gt; GitHub 저장소 열기

```sh
x gh browse --repo <owner>/<repo>
```

브라우저로 지정한 &lt;owner&gt;/&lt;repo&gt; GitHub 저장소의 &lt;issue-number&gt; issue 열기

```sh
x gh browse --repo <owner>/<repo> <issue-number>
```

## 사용법

```sh
x gh browse|b <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | issue 또는 pull request 번호 |
