---
url: /ko/mod/webtop/restart.md
---
# x webtop restart

Webtop 컨테이너 재시작

## 예시

이름이 x-webtop-40000인 컨테이너 재시작

```sh
x webtop container restart x-webtop-40000
```

접미사 이름이 40000인 컨테이너 재시작

```sh
x webtop container restart 40000
```

ID가 1c574bbf68f1인 컨테이너 재시작

```sh
x webtop container restart --id 1c574bbf68f1
```

## 사용법

```sh
x webtop restart <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 |
