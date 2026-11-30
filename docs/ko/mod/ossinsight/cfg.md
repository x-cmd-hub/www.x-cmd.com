---
url: /ko/mod/ossinsight/cfg.md
---
# x ossinsight cfg

ossinsight 모듈 설정 관리

## 하위 명령

| 이름 | 설명 |
| ------- | ------- |
| [x ossinsight cfg get](#x-ossinsight-cfg-get) | 설정 항목 가져오기 |
| [x ossinsight cfg set](#x-ossinsight-cfg-set) | OSSInsight 모듈 설정 |
| [x ossinsight cfg ls](#x-ossinsight-cfg-ls) | 현재 설정 전체 보기 |


### x ossinsight cfg get

설정 항목 가져오기


- **사용법**:

```sh
x ossinsight cfg|--cfg get
```

### x ossinsight cfg set

OSSInsight 모듈 설정


- **사용법**:

```sh
x ossinsight cfg|--cfg set
```

### x ossinsight cfg ls

현재 설정 전체 보기


- **예시**:

현재 설정 보기

```sh
x ossinsight cfg ls
```

엔드포인트 설정 보기

```sh
x ossinsight cfg get endpoint
```

- **사용법**:

```sh
x ossinsight cfg|--cfg ls
```