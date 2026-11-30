---
url: /ko/mod/env/boot.md
---
# x env boot

지정한 pkg 애플리케이션에 해당 환경 변수를 주입합니다. 예를 들어 java의 JAVA_HOME

## 예시

JAVA_HOME 등 java용 환경 변수 주입

```sh
x env boot java
```

## 사용법

```sh
x env boot <#1>
```

## 인자

| 인자 | 설명 |
| ------- | ------- |
| `#1` | pkg 애플리케이션 및 버전, 형식: &lt;패키지 이름&gt;=&lt;버전 번호&gt; |
