---
url: /ko/mod/str/slice.md
---
# x str slice

부분 문자열 추출(인덱스는 0부터 시작). 두 가지 스타일:
- slice: Python 스타일, 시작:끝을 콜론으로 구분(예: 1:3, 0:-1), 음수 인덱스는 끝에서부터 계산
- substr: C 스타일, 시작 위치와 길이를 지정(예: substr str 2 3)

## 사용법

```sh
x str slice|substr
```