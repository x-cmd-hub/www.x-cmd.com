---
url: /ko/mod/webtop/rm.md
---
# x webtop rm

webtop 컨테이너 삭제

## 예시

이름이 x-webtop-40000인 컨테이너 삭제

```sh
x webtop container rm x-webtop-40000
```

접미사 이름이 40000인 컨테이너 삭제

```sh
x webtop container rm 40000
```

ID가 1c574bbf68f1인 컨테이너 삭제

```sh
x webtop container rm --id 1c574bbf68f1
```

## 사용법

```sh
x webtop rm <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | 컨테이너 |
