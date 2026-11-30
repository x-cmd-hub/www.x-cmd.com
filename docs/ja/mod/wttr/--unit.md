---
url: /ja/mod/wttr/--unit.md
---
# x wttr --unit

温度と風速の単位を全体設定する。既定では adapt（自動判別） パラメータを使用する

## 使用例

服务器根据请求地址采用合适的单位

```sh
x wttr --unit adapt
```

风速以千米每小时计量，温度采用摄氏温度

```sh
x wttr --unit metric
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x wttr --unit adapt](#x-wttr-unit-adapt) | 服务器根据请求地址采用合适的单位 |
| [x wttr --unit uscs](#x-wttr-unit-uscs) | 风速以英里每小时计量，温度采用华氏温度 |
| [x wttr --unit metric](#x-wttr-unit-metric) | 风速以千米每小时计量，温度采用摄氏温度 |
| [x wttr --unit METRIC](#x-wttr-unit-metric) | 风速以米每秒计量，温度采用摄氏温度 |


### x wttr --unit adapt

服务器根据请求地址采用合适的单位


- **使用方法**:

```sh
x wttr --unit adapt
```

### x wttr --unit uscs

风速以英里每小时计量，温度采用华氏温度


- **使用方法**:

```sh
x wttr --unit uscs
```

### x wttr --unit metric

风速以千米每小时计量，温度采用摄氏温度


- **使用方法**:

```sh
x wttr --unit metric
```

### x wttr --unit METRIC

风速以米每秒计量，温度采用摄氏温度


- **使用方法**:

```sh
x wttr --unit METRIC
```